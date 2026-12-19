<!-- Final text of the SGBC internship report (formal version, 9-page PDF:
     ~/Downloads/sgbc/Internship_Report_Hiruthik_Sudhakar.pdf), recovered from the
     'brain-tile-discovery-plugin' Claude session on 5 Nov 2026. Figures are not included;
     their captions are kept as quotes. The PDF had a few later layout-only tweaks
     (figure sizes; Docker merged into the 'Backend and deployment' skills row). -->

# Backend Services and AI Tooling for Whole Slide Image Discovery

|              |                                                      |
|--------------|------------------------------------------------------|
| Name         | Hiruthik Sudhakar                                    |
| Role         | LLM / AI Engineering Intern                          |
| Organisation | Sudha Gopalakrishnan Brain Centre (SGBC), IIT Madras |
| Period       | 13 May 2026 to 17 August 2026                        |

------------------------------------------------------------------------

## 1. Summary

This report summarises the work I carried out as an LLM / AI Engineering Intern at the Sudha Gopalakrishnan Brain Centre (SGBC), IIT Madras. Most of the work concerned Whole Slide Image (WSI) discovery. Several useful discovery workflows existed only as research notebooks. My task was to turn them into backend services, tools and plugins that other people and applications could use. A recurring theme was handling the size of the embedding data without running out of memory or blocking the API.

The work is organised into four parts:

1.  **Discovery backend service.** A similarity heatmap API, and asynchronous job processing for MLflow training and WSI inference using Redis and Celery (Section 3).
2.  **3D discovery service.** An API that generates 3D similarity volumes across many sections, with an embedding cache and a faster similarity computation (Section 4).
3.  **Signature-based search and MCP tooling.** Research on matching tiles across magnification levels, exposed through an MCP server and the WSI Protein Discovery plugin (Section 5).
4.  **Brain Tile Discovery plugin.** The Level 8 to Level 0 tile mapping, packaged as a plugin for the platform viewer (Section 6).

Section 7 lists where the code for each part is located.

## 2. Background

A whole slide image is too large to process as a single image, so it is divided into tiles at several zoom levels. Each tile is identified by its biosample, section, row, column and level, written as `biosample:section:row:col:level` (for example `580:1060:15:2:2`). Each tile is passed through a representation model to produce an embedding vector. These embeddings are the basis for similarity search, heatmaps, 3D similarity volumes and cross-level matching.

The amount of data involved is large. The main Milvus collection used during the internship, `uni2_wsi_tile_embeddings`, holds more than 13 million 1536-dimensional vectors, indexed with IVF_FLAT (nlist ≈ 1024) and compared using cosine similarity. A single section with a 188 × 188 grid has 35,344 tiles. One 3D experiment used 104 such sections, giving an embedding dataset of more than 22 GB. Because of this scale, memory use and disk I/O shaped most of the design decisions described in this report.

## 3. Discovery Backend Service

### 3.1 Starting point

The discovery backend powers internal discovery features. At the start of the internship I spent the first week understanding its structure: the FastAPI application, service organisation, the Milvus vector database, MLflow integration, MongoDB, the Docker setup and the existing REST APIs. Several discovery workflows ran only as notebooks. They had hardcoded parameters, repeated embedding retrieval and blocking execution, and so could not be called from the frontend.

### 3.2 Similarity heatmap API

Researchers had a notebook that generated similarity heatmaps, but this was not available through the backend. I converted it into a FastAPI endpoint, with request models, input validation and logging, and moved the notebook logic into reusable service functions. The service takes a tile index, the local row and column position, the vector collection and the grid specification. It retrieves the required embeddings from Milvus, computes cosine similarity, reshapes the scores onto the WSI tile grid and returns the rendered heatmap image (Figure 1).

Two changes made the API easier to reuse and faster to call:

- The grid specification is now passed in by the frontend (for example `grid_spec = [338, 285]`, i.e. 338 rows and 285 columns), instead of being assumed inside the backend.
- Expensive Milvus retrievals are kept in an in-memory cache for about three hours, with background loading, so repeated queries avoid hitting the database again.

> **Figure 1.** Similarity heatmap produced by the discovery service. Each square shows the similarity of a tile to the query tile, drawn over the WSI tile grid.

### 3.3 Asynchronous training and inference jobs

WSI inference can take a long time. When it ran directly inside a FastAPI request, it occupied the worker until it finished, and with a single Uvicorn worker this blocked every other request. Increasing the number of Uvicorn workers helped in some cases. However, several large inference processes running together used a lot of memory and caused child processes to become unstable, so adding workers was not a real fix.

I moved long-running work out of the request cycle. The API now validates the request, places a task on a Redis queue and immediately returns a job ID. A Celery worker picks up the task and runs the WSI inference or MLflow training in the background. Job metadata and results are stored in MongoDB, and the client polls for the status and fetches the result when the job has finished. The endpoints are listed in Table 1. After this change, large inference jobs no longer blocked the rest of the backend.

**Table 1.** Job endpoints added for asynchronous training and inference.

| Endpoint                              | Purpose                              |
|---------------------------------------|--------------------------------------|
| `POST /jobs/train_mlflow`             | Submit an MLflow training job        |
| `POST /jobs/run_wsi_inference_mlflow` | Submit a WSI inference job           |
| `GET /jobs`, `GET /jobs/{job_id}`     | List jobs and view a single job      |
| `GET /jobs/{job_id}/status`           | Queued, running, completed or failed |
| `GET /jobs/{job_id}/result`           | Fetch the result of a completed job  |

### 3.4 Other backend work

- An API that reports whether embeddings exist for a given WSI section, so that frontends do not need to know how the data is stored in Milvus.
- Docker and Docker Compose configuration for the backend, MongoDB, Redis and the Celery workers, along with work on worker management, logging, API organisation and code modularisation.
- Use of the MLflow APIs from Jupyter to inspect runs and debug training and inference workflows.

### 3.5 Experiments

*HTTP QUERY method.* I studied the RFC QUERY method for search-style requests that carry a body. In the tested setup, Uvicorn's default `httptools` parser did not accept QUERY, while the `h11` parser did. I benchmarked the two parsers for latency, compatibility and performance and found no meaningful slowdown with `h11`. This was an investigation only; QUERY did not replace POST in the production backend.

*Embedding status indicator.* I compared designs for showing a small indicator on slide thumbnails when embeddings are available: a Redis set of available sections, periodic reconciliation against Milvus using Celery Beat, and a materialised state kept in MongoDB. I also briefly explored a KML / OpenLayers wrapper for spatial heatmap output.

### 3.6 Remaining work

Stress-test the Celery workers, improve the database reconnection behaviour, and continue optimising API performance in production.

## 4. 3D Discovery Service

### 4.1 Volume generation API

The 3D discovery workflow started as a research notebook with fixed parameters (biosample 580, stain HEOS, a 188 × 188 grid and query section 1058). It computes the similarity of a query tile against every tile in many sections and arranges the result as a volume of shape sections × rows × columns, for example 104 × 188 × 188. I converted it into a FastAPI service and split it into request models, file loading, sorting, an embedding cache, a similarity service and a volume service. The service returns the volume as a NumPy `.npy` file for client-side visualisation. Similarity values below a threshold (0.30 in practice) are set to zero, which removes low-confidence values and gives a sparse volume that is easier to render.

### 4.2 Embedding cache

Loading more than 22 GB of embeddings for each request was not workable, so I added an in-memory cache keyed by `biosample:stain:level` (for example `580:HEOS:2`). It has four properties:

- **Lazy loading.** Data is loaded only on first use.
- **Normalised on load.** Embeddings are normalised as they are loaded.
- **24-hour expiry.** Cached data is dropped after 24 hours.
- **Per-key locking.** Two concurrent requests cannot both start the same 22 GB load.

In one representative run, the first request took about 30 seconds to load 104 sections. Later requests used the data already in memory and skipped disk access entirely.

### 4.3 Similarity computation

The original code called a cosine similarity function repeatedly. Since the cached embeddings are already normalised, cosine similarity reduces to a dot product. The request path now normalises the query once and computes all scores with a single PyTorch matrix multiplication, `query_normalized @ section_embeddings.T`. I also removed NumPy-to-Torch conversions, repeated normalisation and repeated tensor allocation from the request path. Data is converted, normalised and cached once, and requests then work directly on the cached tensors.

### 4.4 Memory layout

I compared two layouts. The first was a single stacked tensor of 104 × 35,344 × 1,536 values, more than 22 GB of contiguous memory. The second kept a separate cached tensor for each section. The stacked tensor allows one large matrix operation but needs a very large single allocation. I kept the section-wise layout because it gives more control over memory use, and optimised its internal representation instead.

### 4.5 Experiments not taken forward

*PCA.* I ran PCA on 35,344 × 1,536 embedding matrices with several component counts, down to three dimensions. I stored the reduced embeddings following the same biosample / stain / section structure (580 / HEOS) so they could be compared with the originals. PCA was useful for visualisation, but it did not replace the 1536-dimensional embeddings used in production.

*Multiple query tiles.* I looked at combining several query embeddings into one similarity map (`Q × 1536 @ 1536 × N`, aggregated by maximum, mean or top-k) and compared their memory and performance trade-offs. This was deferred in favour of single-query volumes.

### 4.6 Remaining work

Support several biosamples at once, connect the output to client-side WebGL volume viewers, and run stricter performance benchmarks.

## 5. Signature-Based Search and MCP Tooling

### 5.1 Approach

A region at a coarse zoom level corresponds to many smaller regions at a finer level. This part of the work tested whether a tile embedding can act as a *signature* for finding the related tissue at another level. The pipeline links a tile to its image patch, the patch to an embedding (using QuiltNet representations), and the embedding to candidate tiles by vector similarity. Given a tile index and a local position, the pipeline crops the matching 256 × 256 image patch with PyTorch and generates its embedding on demand. This avoids computing embeddings for every tile at every level in advance.

### 5.2 Level 8 to Level 0 mapping

The concrete workflow takes tiles at Level 8 and searches them against Level 0, recording which Level 0 tiles correspond to each Level 8 tile. I judged the results by the number of matches, the tiles left unmatched and whether the matches were spatially consistent. I also tried a recursive approach (Level 0 to parent, then to its children, and so on through the levels) to narrow the search space. It was dropped in favour of the direct, coordinate-based mapping.

### 5.3 MCP server and WSI Protein Discovery plugin

I wrapped the signature search in a Model Context Protocol (MCP) server, so that an LLM agent can call it as a tool instead of someone running notebook code. The same workflow is also available in the viewer through the WSI Protein Discovery plugin (Figure 2):

- The user selects a query by tile, image or coordinates and starts a backend session.
- The plugin shows the query tile and lets the user set the start and end levels.
- The search runs in manual or automatic mode.

Signature mode was added alongside the existing endpoints without changing their behaviour.

> **Figure 2.** WSI Protein Discovery plugin. A coordinate-based query from Level 8 to Level 0 in automatic mode. The panel shows the backend query tile, and the neighbouring tiles are coloured by similarity.

### 5.4 Thumbnail research

Running inference on a full WSI is expensive. In parallel, I surveyed the literature and planned an architecture to test a question: could embeddings from lightweight slide thumbnails carry enough context to approximate full WSI embeddings? This work is ongoing. The next steps are prototyping a contextual embedding model, training alignment models between thumbnail and tile embeddings, and comparing thumbnail-only inference against full-WSI baselines.

## 6. Brain Tile Discovery Plugin

### 6.1 Purpose

The Brain Tile Discovery plugin turns the Level 8 to Level 0 mapping from Section 5.2 into a tool that runs inside the platform viewer, so the mapping no longer needs to be run in notebooks. The first version was a minimum viable product (MVP) that produced a static map of which Level 8 tile each Level 0 tile was assigned to (Figure 3). The plugin builds this into an interactive panel with configurable parameters and level-by-level results.

Repository: [`https://bitbucket.org/hbp_iitm/plugin_service/src/master/wsi_tile_signature_discovery/`](https://bitbucket.org/hbp_iitm/plugin_service/src/master/wsi_tile_signature_discovery/)

> **Figure 3.** MVP output: Level 8 to Level 0 assignments with the projected Level 8 grid. Each Level 0 tile is coloured by its assigned Level 8 tile (for example, Tile 8: 67,315 tiles; Tile 7: 53,648; Tile 2: 46,148). Tissue outside the slide and unmatched tissue are shown separately.

### 6.2 Structure

The plugin lives in the `plugin_service` repository as `wsi_tile_signature_discovery`, on the master branch. It contains a `backend` folder, a `frontend` folder, a `notebooks` folder, a `README.md` and a `plugin.json` manifest (Figure 7). In the Translational Clinical Intelligence Platform viewer it appears as the *GeoJSON Drilldown* panel, next to the existing Layers, Applications and Plugins controls.

### 6.3 Inputs and output

The user sets the parameters below and starts the run with *Explore* (Figure 5a):

- the backend URL and the section;
- the mode: *All Tiles*, or *GeoJSON Filtered* to limit the search to annotated regions;
- the similarity threshold and tile size;
- the source, target and stop levels;
- the samples per axis and the minimum coverage;
- whether to use precomputed results.

The results come in three forms:

- **Summary table.** The run settings, followed by a table listing each source tile's row, column, number of Level 0 matches and coverage percentage (Figure 5b).
- **Level-by-level breakdown.** For each intermediate level, the panel shows the active tiles, a coverage map over the whole slide, the parent tiles, Level 0 covered and unmatched counts, and allocations by source tile (Figure 5c).
- **On-slide view.** Coverage percentages are drawn on the slide (Figure 4), and selecting a source tile highlights its Level 0 coverage (Figure 6).

> **Figure 4.** The plugin in the platform viewer. The Level 8 grid (T0 to T14) is overlaid on the section, and the matched Level 0 tissue is coloured by its source tile.

> **Figure 5.** The GeoJSON Drilldown panel: (a) run parameters, (b) Level 0 matches and coverage for each source tile, and (c) coverage maps and counts for the intermediate levels.

### 6.4 Example run

Table 2 gives the values shown in the demonstration run of the plugin on section B-314 SE-731 IHCS (CD68).

**Table 2.** Settings and results from the demonstration run.

| Item                                                    | Value                                                                     |
|---------------------------------------------------------|---------------------------------------------------------------------------|
| Mode                                                    | All Tiles                                                                 |
| Source level / target level / stop level                | 8 / 0 / 4                                                                 |
| Threshold, tile size                                    | 0.90, 256 px                                                              |
| Samples per axis, minimum coverage                      | 17, 0.40                                                                  |
| Source tiles processed                                  | 15 / 15                                                                   |
| Target tiles                                            | 361,228 / 686,224                                                         |
| Highest-ranked source tiles (Level 0 matches, coverage) | Tile 2: 136,362 (37.75%); Tile 8: 76,034 (21.05%); Tile 7: 19,679 (5.45%) |

> **Figure 6.** A single Level 8 tile selected in the viewer, with its Level 0 coverage highlighted across the section.

> **Figure 7.** The `wsi_tile_signature_discovery` folder in the `plugin_service` repository on Bitbucket.

### 6.5 Remaining work

Run the signature matching at a larger scale and benchmark the performance of the cross-level workflow.

## 7. Code and Deployment Locations

**Table 3.** Where the code for each part of the work is located.

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th style="width: 27%">Component</th>
<th style="width: 21%">Host</th>
<th>Path</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Discovery backend</td>
<td>ap6</td>
<td><code>/home/users/hirutik/workspace/hbp_discovery_service</code><br />
served at <code>172.20.23.113:16004</code></td>
</tr>
<tr class="even">
<td>3D discovery backend</td>
<td>ap6</td>
<td><code>/home/users/hirutik/workspace/hbp_discovery_service</code></td>
</tr>
<tr class="odd">
<td>WSI Protein Discovery plugin backend</td>
<td>dgx4, sriram infra container</td>
<td><code>src/workspace/wsi_protien_discovery</code></td>
</tr>
<tr class="even">
<td>Footprint discovery</td>
<td>dgx4, sriram infra container</td>
<td><code>src/workspace/wsi_protien_discovery/wsi_protien_discovery/search_levlel_justification</code></td>
</tr>
<tr class="odd">
<td>Brain Tile Discovery plugin</td>
<td>Bitbucket</td>
<td><code>hbp_iitm/plugin_service/src/master/wsi_tile_signature_discovery</code></td>
</tr>
</tbody>
</table>

## 8. Skills and Learning

The main thing I learned was the difference between getting a research algorithm to work and making it usable by others. A WSI service has to account for memory footprint, disk I/O, vector database latency, inference cost, concurrent requests and cache lifetime. Most of the design decisions in this report came from one of those constraints. Table 4 lists the main tools and techniques I worked with.

**Table 4.** Tools and techniques used during the internship.

| Area                    | Tools and techniques                                                                                                                      |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Backend                 | FastAPI, Uvicorn, REST API design, modular service structure, MongoDB                                                                     |
| Asynchronous processing | Redis job queues, Celery workers, job lifecycle management                                                                                |
| Machine learning        | MLflow training and inference, PyTorch, NumPy, QuiltNet embeddings, PCA, representation learning                                          |
| Vector search           | Milvus, cosine similarity, IVF_FLAT indexing                                                                                              |
| Performance             | Lazy-loading caches with expiry, per-key locking, vectorised similarity, memory layout analysis, benchmarking                             |
| Deployment              | Docker, Docker Compose                                                                                                                    |
| AI tooling and imaging  | MCP server development, viewer plugin development (backend and frontend), WSI tiling, multi-level tile hierarchies, 3D similarity volumes |

## 9. Conclusion

During the internship I converted several WSI discovery workflows from notebooks into services and tools:

- a heatmap API and asynchronous job processing in the discovery backend;
- a 3D volume service with a 24-hour embedding cache and a faster similarity computation;
- an MCP server and the WSI Protein Discovery plugin for signature-based search;
- the Brain Tile Discovery plugin for Level 8 to Level 0 tile mapping in the viewer.

The PCA, HTTP QUERY and multi-query work remained experimental, and the thumbnail-based inference research is still in progress. The remaining work for each part is noted at the end of its section.
