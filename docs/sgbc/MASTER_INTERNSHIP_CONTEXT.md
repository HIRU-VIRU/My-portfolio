<!-- 'MASTER INTERNSHIP CONTEXT' source from the Google NotebookLM notebook
     'AI Engineering for Biomedical Image Discovery: Internship Report', copied out of the
     'brain-tile-discovery-plugin' Claude session on 5 Nov 2026. It is the canonical fact sheet
     for the report. The copy was read through the browser's accessibility tree, so some long
     lines are cut off at about 100 characters; see the notebook for the full text. -->

```text
MASTER INTERNSHIP CONTEXT
Scalable WSI Production Engineering — SGBC, IIT Madras
--------------------------------------------------------------------------------
1. DOCUMENT PURPOSE
This document is the complete contextual reference for generating an
Internship Completion Report / Work Summary
for an internship at the
Sudha Gopalakrishnan Brain Centre (SGBC), IIT Madras
The report should summarize the technical work performed during the internship, primarily around:
Whole Slide Image (WSI) processing
WSI discovery
WSI tile embeddings
vector similarity search
production backend engineering
FastAPI services
asynchronous ML workloads
MLflow
Milvus
Redis
Celery
Docker
PyTorch
PCA
3D similarity discovery
MCP/tool-based WSI search
signature-based tile matching
AI-assisted engineering workflows
The main technical theme of the internship is:
Transforming computationally intensive, research-oriented WSI workflows into scalable, reusable and 
The final report should follow the
style and level of conciseness of the provided “Work Report Summary – Sushama Kumari”
, while using the WSI engineering work as the actual content source.
The Sushama document is primarily a formatting/content-organization reference: it groups work into p
The uploaded scalable WSI presentation establishes the major project structure around:
Discovery Backend Service
3D Discovery System
Plugin/Signature-Based Research
and describes the overall objective as creating a faster, scalable and cost-efficient WSI ecosystem 
--------------------------------------------------------------------------------
2. INTERNSHIP ROLE
The internship role should be represented as an:
LLM / AI Engineering Intern
The work was not limited to model training.
The internship involved a combination of:
AI engineering
backend engineering
AI tooling
productionization of research workflows
API development
asynchronous processing
vector database integration
WSI embedding pipelines
computational optimization
memory optimization
experimentation
MCP/tool development
system architecture
Dockerized deployment
A central learning progression was moving from:
“Make the research algorithm work”
to:
“Make the research capability usable, reusable, scalable and production-ready.”
--------------------------------------------------------------------------------
3. HIGH-LEVEL INTERNSHIP OBJECTIVE
The overall objective was to improve the WSI discovery ecosystem by reducing the gap between:
research notebooks
and
production AI systems
The work focused on making WSI processing:
modular,
scalable,
asynchronous,
memory-aware,
computationally efficient,
API-accessible,
tool-accessible,
and suitable for integration with larger AI applications.
The overall progression was:
Research Notebook
FastAPI Backend
Asynchronous Processing
Caching and Performance Optimization
3D WSI Discovery
Signature-Based Search
MCP / AI Tooling
--------------------------------------------------------------------------------
4. WHOLE SLIDE IMAGE (WSI) CONTEXT
Whole Slide Images are extremely large biomedical images.
Rather than treating a WSI as one ordinary image, the system divides it into many smaller tiles.
Tiles can exist at different magnification/zoom levels.
Each tile can be associated with:
biosample,
section,
row,
column,
zoom level.
A typical tile identifier has the form:
biosample:section:row:col:level
Example:
580:1060:15:2:2
where:
580
= biosample
1060
= section
= row
= column
= level
The tiles can be passed through a representation model to generate embeddings.
These embeddings can then be used for:
similarity search,
discovery,
heatmap generation,
cross-section comparison,
3D similarity volumes,
cross-level matching,
signature search,
and potentially lower-cost inference.
--------------------------------------------------------------------------------
5. SCALE OF THE DATA
The engineering challenges were strongly influenced by the scale of WSI embedding data.
One major Milvus collection used during development was:
uni2_wsi_tile_embeddings
with approximately:
1536-dimensional vectors
13 million+ vectors
COSINE similarity
IVF_FLAT index
approximately
nlist = 1024
At one WSI configuration:
grid =
188 × 188
tiles per section =
35,344
embedding dimension =
1536
A 3D experiment involved approximately:
104 sections
35,344 tiles/section
1,536 dimensions/tile
This resulted in an embedding dataset exceeding
22 GB
Therefore, performance and memory management were fundamental engineering concerns.
--------------------------------------------------------------------------------
6. MAIN PROJECT STRUCTURE
The internship can be organized into three primary technical projects.
Project 1 — Scalable WSI Discovery Backend
Productionization of WSI research workflows and development of asynchronous ML/WSI processing infras
Project 2 — 3D WSI Discovery and Performance Optimization
Conversion of a 3D similarity research workflow into a backend API, followed by large-scale embeddin
Project 3 — Signature-Based WSI Search and MCP Research
Investigation and implementation of cross-level WSI tile discovery using tile embeddings as signatur
Supporting experiments included:
HTTP QUERY protocol investigation
PCA dimensionality reduction
KML/OpenLayers integration exploration
embedding availability architecture
MLflow API/Jupyter integration
multi-query similarity experiments.
--------------------------------------------------------------------------------
7. PROJECT 1 — SCALABLE WSI DISCOVERY BACKEND
7.1 Existing Problem
The original WSI discovery functionality was primarily implemented as research notebooks and scripts
This created several limitations:
workflows were blocking,
parameters could be hardcoded,
functionality was difficult to reuse,
frontend integration was difficult,
large embedding retrieval was repeated,
long-running inference could block API workers,
and the research workflow was not structured as a production service.
The engineering goal was:
Convert useful notebook functionality into modular backend APIs while preserving the underlying rese
--------------------------------------------------------------------------------
8. BACKEND FAMILIARIZATION
The internship began with understanding the existing discovery backend and its surrounding infrastru
The system involved:
FastAPI
Uvicorn
MongoDB
Redis
Celery
MLflow
Milvus
Docker
Docker Compose
PyTorch
WSI embedding pipelines
This involved understanding:
existing API structure,
backend service organization,
vector database access,
WSI tile indexing,
model/inference workflows,
container configuration,
asynchronous processing requirements,
and data flow between services.
--------------------------------------------------------------------------------
9. NOTEBOOK → FASTAPI PRODUCTIONIZATION
One of the major engineering patterns throughout the internship was:
Take a research notebook and convert its useful logic into a reusable service.
This involved separating:
request handling,
data access,
similarity computation,
caching,
business logic,
and response generation.
Rather than keeping all functionality inside notebook cells, it was structured into service-oriented
This made the workflows suitable for:
frontend integration,
repeated execution,
automated invocation,
API-based access,
and future scaling.
--------------------------------------------------------------------------------
10. SIMILARITY HEATMAP API
A notebook-based similarity heatmap workflow was converted into a FastAPI service.
The service accepts information such as:
tile index,
local row/column position,
vector collection,
grid specification.
The backend retrieves the relevant embedding information and computes similarity against the require
Cosine similarity was used for similarity calculation.
The similarity values are reshaped according to the WSI tile grid.
The result is converted into a heatmap representation suitable for frontend consumption.
The workflow therefore changed from:
Notebook → manual execution → visualization
to:
Frontend/API request → backend computation → heatmap response
--------------------------------------------------------------------------------
11. GRID SPECIFICATION IMPROVEMENT
The heatmap API was modified so that the frontend can explicitly provide the grid specification.
For example:
grid_spec = [338, 285]
This means:
rows = 338
columns = 285
This avoids hardcoding assumptions about the WSI grid inside the backend.
The API therefore became more generic and reusable.
--------------------------------------------------------------------------------
12. HEATMAP CACHING
Repeatedly fetching large embedding datasets from Milvus was inefficient.
An in-memory cache was introduced for expensive data retrieval.
The heatmap workflow used a shorter cache duration, approximately:
3 hours
The objective was to:
reduce repeated Milvus retrieval,
reduce request latency,
avoid unnecessary repeated computation,
and improve responsiveness for repeated queries.
The cache strategy was deliberately different from the later 3D system, where embedding datasets wer
--------------------------------------------------------------------------------
13. LONG-RUNNING WSI INFERENCE PROBLEM
A major backend problem appeared when handling large WSI inference workloads.
If the inference was executed directly inside a FastAPI worker:
API request
large WSI inference
worker remains occupied
This meant that other requests could become blocked.
Running with one Uvicorn worker made this especially obvious.
Increasing the number of API workers improved concurrency in some situations, but created another pr
Multiple large inference processes could consume substantial memory and cause child process instabil
Therefore, simply increasing FastAPI/Uvicorn workers was not considered the correct architectural so
--------------------------------------------------------------------------------
14. REDIS + CELERY ASYNCHRONOUS ARCHITECTURE
The solution was to move long-running operations out of the synchronous HTTP request lifecycle.
Architecture:
Client
FastAPI
Redis Job Queue
Celery Worker
WSI Inference / MLflow
Result / Job Storage
The FastAPI endpoint submits the workload and returns a job identifier.
The actual computation occurs in the background worker.
This makes the API independent from the execution duration of the WSI workload.
--------------------------------------------------------------------------------
15. ASYNC JOB API
Job-oriented APIs were introduced for MLflow training and WSI inference.
Representative endpoints include:
POST /jobs/train_mlflow
POST /jobs/run_wsi_inference_mlflow
GET /jobs
GET /jobs/{job_id}
GET /jobs/{job_id}/status
GET /jobs/{job_id}/result
The submission endpoints return a job ID immediately.
The client can then query:
whether the job is queued,
running,
completed,
failed,
or whether a result is available.
This transforms the workload from a synchronous request into a managed asynchronous job.
--------------------------------------------------------------------------------
16. ASYNC JOB LIFECYCLE
The workflow is:
Client submits a training/inference request.
FastAPI validates the request.
FastAPI creates/submits a job.
A job ID is returned.
Redis queues the task.
Celery worker receives the task.
WSI inference/training runs in the background.
MLflow is used where applicable for model/training/inference integration.
Job state/result is stored.
Client polls the status endpoint.
Client retrieves the completed result.
This approach allows long-running computation without blocking the API layer.
--------------------------------------------------------------------------------
17. MONGODB JOB STATE
MongoDB was used as part of the backend ecosystem for storing application/job information and result
This separates:
job execution,
job metadata,
and HTTP request handling.
The backend therefore becomes a job-oriented system rather than a collection of synchronous scripts.
--------------------------------------------------------------------------------
18. DOCKERIZED DEPLOYMENT
The infrastructure was containerized.
The service ecosystem involved components such as:
discovery backend,
MongoDB,
Redis,
Celery workers.
Docker Compose was used to coordinate the services.
This provided a reproducible environment for:
API execution,
background workers,
Redis queueing,
database services,
and deployment/testing.
--------------------------------------------------------------------------------
19. EMBEDDING AVAILABILITY API
Another backend utility involved exposing whether embeddings are available for a specific WSI sectio
The underlying information comes from the vector database.
The API allows downstream applications/frontend systems to determine whether a section has embedding
This avoids requiring the frontend to understand the internal Milvus data structure.
It also provides the foundation for UI-level embedding availability indicators.
--------------------------------------------------------------------------------
20. EMBEDDING STATUS / FRONTEND INDICATOR EXPLORATION
A related design exploration involved displaying embedding availability directly in the frontend.
The idea was:
Show a visual indicator, such as a green status dot, on a WSI/section thumbnail when embeddings are 
Several architecture options were considered:
Redis SET approach
Maintain a set of available sections/tiles in Redis.
Milvus reconciliation
Periodically inspect Milvus and synchronize availability information.
Celery Beat
Use periodic background reconciliation.
MongoDB materialized state
Maintain application-friendly embedding availability state in MongoDB.
This was an architecture/design exploration rather than a primary completed deliverable.
--------------------------------------------------------------------------------
21. HTTP QUERY EXPERIMENT
An additional backend protocol experiment investigated the HTTP
QUERY
method.
The motivation was to evaluate a query-specific HTTP method for query/search-style API operations.
The investigation included:
FastAPI
Starlette
Uvicorn
httptools
h11
An important observation was that the default Uvicorn parser based on
httptools
did not support the required
QUERY
method in the tested environment.
The
h11
parser supported it.
A benchmark was conducted to compare behavior/performance.
The experiment demonstrated that protocol-level compatibility can matter when designing non-standard
This should be presented as:
HTTP QUERY protocol compatibility and performance benchmarking
rather than claiming that QUERY replaced POST across the production backend.
--------------------------------------------------------------------------------
22. MLflow + JUPYTER INTEGRATION
MLflow APIs were also accessed from Jupyter during development.
This supported:
inspecting runs,
accessing MLflow information,
interacting with the training/inference infrastructure,
and debugging/experimenting with ML workflows.
This is a supporting engineering activity rather than one of the major projects.
--------------------------------------------------------------------------------
23. PROJECT 2 — 3D WSI DISCOVERY
The second major project converted a research notebook into a backend capable of generating a 3D sim
The original notebook contained parameters such as:
biosample =
580
stain =
HEOS
level =
grid =
188 × 188
query section =
1058
query location around
(117, 101)
The production objective was to remove the notebook dependency and create a reusable backend API.
--------------------------------------------------------------------------------
24. 3D SIMILARITY CONCEPT
A WSI section can be represented as a 2D grid:
188 × 188
Each tile contains a 1536-dimensional embedding.
When similarity is calculated for a query tile across multiple sections, the results can be arranged
section × row × column
This produces a volumetric similarity representation.
For example:
104 × 188 × 188
means:
104 sections
188 rows
188 columns
The result can then be visualized as a 3D similarity volume.
--------------------------------------------------------------------------------
25. 3D FASTAPI SERVICE
The notebook functionality was separated into backend components such as:
request models
file loading
sorting
embedding cache
similarity service
volume service
API application
The API accepts parameters for generating the volume.
The output is streamed/returned as NumPy
.npy
data.
This makes the volume generation functionality available to downstream visualization applications.
--------------------------------------------------------------------------------
26. THRESHOLDING
The similarity volume was thresholded.
The working threshold was:
0.30
Values below the threshold were set to zero.
Conceptually:
similarity < 0.30 → 0
This removes low-confidence similarity values and produces a more useful sparse similarity volume.
--------------------------------------------------------------------------------
27. LARGE EMBEDDING DATASET
The 3D system exposed a major memory/I/O problem.
A representative dataset involved:
104 sections
35,344 tiles per section
1,536-dimensional embeddings
The total embedding data was approximately:
22+ GB
Loading this repeatedly for every request would be extremely expensive.
Therefore, the main performance objective became:
Load the embedding dataset once and reuse it.
--------------------------------------------------------------------------------
28. 24-HOUR EMBEDDING CACHE
A dedicated embedding cache was implemented.
The cache uses:
lazy loading,
in-memory storage,
24-hour TTL,
thread-safe access,
per-key synchronization.
The cache key can be represented as:
biosample:stain:level
Example:
580:HEOS:2
--------------------------------------------------------------------------------
29. LAZY LOADING
The embeddings are not loaded until they are required.
First request:
Cache MISS
→ load embedding files
→ convert data
→ normalize
→ cache
→ compute similarity.
Subsequent request:
Cache HIT
→ reuse cached tensors
→ skip disk loading
→ directly perform similarity computation.
This substantially reduces repeated disk I/O.
--------------------------------------------------------------------------------
30. CACHE LOADING OBSERVATION
One representative run involved:
104 sections
22+ GB of embeddings
approximately 30 seconds of initial loading time.
The dataset was then kept in RAM for subsequent requests.
This illustrates the trade-off:
Pay a large one-time memory/I/O cost to dramatically reduce repeated request-time loading.
--------------------------------------------------------------------------------
31. THREAD-SAFE CACHE
Because multiple requests can access the same dataset concurrently, cache loading needed synchroniza
Without locking:
Request A:
→ cache miss
→ starts loading 22 GB
Request B:
→ cache miss
→ starts another 22 GB load
This could create severe memory pressure.
The implementation therefore used thread-safe/per-key locking so that only one load occurs for a giv
This is a concrete example of production engineering for large ML datasets.
--------------------------------------------------------------------------------
32. SIMILARITY OPTIMIZATION
The initial similarity computation relied on repeated cosine similarity calculations.
This created unnecessary overhead.
The optimization was:
Normalize embeddings when they enter the cache.
Normalize the query embedding.
Use matrix multiplication/dot product for similarity.
For normalized vectors:
cosine similarity = dot product
Therefore:
query_normalized @ section_embeddings.T
can directly produce the similarity values.
This is computationally more efficient than repeatedly invoking a generic cosine similarity function
--------------------------------------------------------------------------------
33. REMOVING REPEATED CONVERSIONS
The optimized implementation also removed unnecessary repeated operations such as:
NumPy → Torch conversions inside the hot path,
repeated normalization,
repeated tensor construction,
repeated memory allocation.
Instead:
disk data
Torch tensor
normalize
cache
Then the request path operates directly on the cached tensor.
This reduces:
CPU overhead,
memory copies,
allocation overhead,
request latency.
--------------------------------------------------------------------------------
34. MEMORY TRADE-OFF ANALYSIS
We also examined whether all section embeddings should be stacked into one massive tensor.
The approximate size:
104 × 35,344 × 1,536
is extremely large.
A single combined tensor would be approximately
22+ GB
This led to an explicit engineering trade-off between:
Full stacked tensor
Advantages:
potentially efficient global matrix operations.
Disadvantages:
large contiguous memory requirement,
expensive initial allocation,
high memory pressure.
Section-wise cached tensors
Advantages:
easier memory organization,
individual section access,
more controlled processing.
Disadvantages:
potentially more matrix operations.
The final implementation retained section-aware cached tensors while optimizing their internal repre
--------------------------------------------------------------------------------
35. PCA DIMENSIONALITY EXPERIMENT
A separate experiment investigated whether 1536-dimensional WSI embeddings could be reduced.
Typical embedding matrix:
35,344 × 1,536
PCA was used to investigate lower-dimensional representations.
Experiments included:
PCA with multiple component counts,
low-dimensional representations such as 3D,
storage of PCA-derived embeddings,
investigation of visualization/storage benefits.
The goal was not to replace the production embedding representation immediately.
The goal was to evaluate:
Whether dimensionality reduction could preserve useful structural information while reducing storage
--------------------------------------------------------------------------------
36. PCA STORAGE ORGANIZATION
The PCA experiments considered storing reduced representations according to the existing WSI hierarc
The data organization involved:
biosample,
stain,
section,
tile grid.
An example experimental organization was based around:
580 / HEOS
and PCA-derived versions of the original embedding datasets.
This made it possible to compare original and reduced representations.
--------------------------------------------------------------------------------
37. MULTI-QUERY EXPERIMENT
Another optimization direction investigated multiple query embeddings.
The conceptual computation was:
Q × 1536 @ 1536 × N
where:
= number of query embeddings
= number of candidate tiles.
Possible aggregation methods included:
maximum similarity,
mean similarity,
top-k aggregation.
The purpose was to determine how multiple query tiles could be combined into a single similarity map
However:
This direction was later dropped/deprioritized.
Therefore, it should not be presented as a final production feature.
It may be mentioned as an explored optimization direction.
--------------------------------------------------------------------------------
38. PROJECT 3 — SIGNATURE-BASED WSI TILE SEARCH
The third project was more research-oriented.
The central hypothesis was:
A WSI tile embedding can be used as a signature to identify related tissue representations at anothe
WSIs contain hierarchical representations.
A region at a coarse level corresponds to multiple smaller regions at a finer level.
The project investigated whether embedding similarity can help recover these relationships.
--------------------------------------------------------------------------------
39. SIGNATURE CONCEPT
A signature is essentially a tile representation used as a search query.
General workflow:
Select tile
Extract/obtain tile representation
Generate embedding
Search candidate tiles
Calculate similarity
Identify corresponding/related tiles
This provides a mechanism for discovering tissue regions across WSI levels.
--------------------------------------------------------------------------------
40. QUILTNET / EMBEDDING WORKFLOW
The signature-search research also involved the existing embedding/inference workflow, including
QuiltNet-related processing
The research explored how WSI tile representations could be generated and compared across hierarchic
The system was not merely performing generic database queries.
It involved connecting:
WSI tile
image patch
representation model
embedding
vector similarity
tile relationship
--------------------------------------------------------------------------------
41. EARLY LEVEL-BASED SEARCH EXPERIMENT
An earlier approach investigated taking a tile at a high zoom level and searching across a lower zoo
For example:
Level 8 signature
→ search Level 0
→ identify candidate corresponding tiles.
This was useful for validating whether embedding similarity could identify spatial relationships.
The metrics considered included:
match counts,
unmatched tile anomalies,
spatial consistency.
--------------------------------------------------------------------------------
42. PARENT/CHILD HIERARCHY RESEARCH
Another approach explored hierarchical traversal.
Conceptually:
Level 0
→ find parent
→ inspect children
→ continue through levels.
This could reduce search space by restricting later searches to spatially relevant children.
However:
This approach was explored but was not retained as the final direction.
It should be described as an experimental/considered architecture rather than the final implementati
--------------------------------------------------------------------------------
43. SIGNATURE MODE EVOLUTION
The later Signature Mode workflow became more focused on on-demand hierarchical search.
The design involved:
selecting a starting level,
selecting an ending level,
identifying a signature tile,
obtaining its spatial/image representation,
generating the relevant embedding,
searching candidate representations,
following WSI hierarchy.
The system was designed as an additional capability rather than replacing the existing search workfl
--------------------------------------------------------------------------------
44. 256×256 PATCH EXTRACTION
A concrete part of the Signature Mode workflow was extracting a
256×256 image patch
corresponding to a relevant tile/local position.
The workflow therefore connects spatial coordinates with image content.
Conceptually:
Tile index + local position
→ identify spatial region
→ extract 256×256 patch
→ generate embedding
→ use embedding as signature.
This is important because the signature is tied directly to the actual WSI image region.
--------------------------------------------------------------------------------
45. ON-DEMAND EMBEDDING GENERATION
Rather than requiring every possible candidate tile embedding to already exist, the research workflo
This reduces unnecessary computation.
Instead of:
generate embeddings for everything first
the workflow can become:
identify relevant region → generate required embedding → compare.
This is particularly useful for experimental low-cost discovery.
--------------------------------------------------------------------------------
46. HIERARCHICAL SEARCH
The later direction investigates parent-child relationships between WSI tiles.
A high-level tile represents a larger region.
Its children represent smaller spatial regions.
Therefore, the search can use the WSI hierarchy to progressively narrow the region being considered.
This creates a combination of:
embedding similarity,
spatial relationships,
tile hierarchy.
This is more informative than pure nearest-neighbor search.
--------------------------------------------------------------------------------
47. MCP IMPLEMENTATION
The signature-search capability was exposed through an MCP/tool-oriented workflow.
The purpose of the MCP is to provide a structured interface for an AI agent/tool caller to perform W
This aligns with the internship's LLM/tooling component.
The tool can take WSI tile/search information and perform the corresponding discovery workflow witho
--------------------------------------------------------------------------------
48. CURRENT CONCRETE MCP WORKFLOW
The latest concrete workflow explored/implemented was:
Take tiles at
Level 8
and search them against
Level 0
, then identify/map which Level-0 tiles correspond to each Level-8 tile.
The output conceptually represents:
Level 8 tile
→ corresponding Level 0 tile(s)
This helps determine which lower-level tiles spatially correspond to a high-level signature.
This is the current concrete direction and should be distinguished from earlier recursive-search exp
--------------------------------------------------------------------------------
49. MCP DESIGN PRINCIPLE
The MCP work demonstrates a broader transformation:
Research capability
structured tool
AI-accessible workflow
This makes the WSI discovery functionality more suitable for future agent-based systems.
The important contribution is therefore not just MCP as a protocol.
It is:
Packaging WSI discovery logic as a callable capability that can be incorporated into AI-driven workf
--------------------------------------------------------------------------------
50. BACKWARD COMPATIBILITY
An important implementation consideration was preserving existing workflows.
The new Signature Mode was intended to be additive.
Existing endpoint behavior should continue working.
The new search functionality was introduced separately rather than changing the semantics of existin
This demonstrates attention to:
backward compatibility,
modularity,
incremental feature development,
and safe integration into an existing system.
--------------------------------------------------------------------------------
51. KML / OPENLAYERS EXPLORATION
Another supporting experiment involved integrating WSI heatmap/spatial output with:
KML
OpenLayers.
The purpose was to investigate a wrapper API/front-end visualization path for spatial heatmap data.
This was exploratory and should not be presented as one of the central completed internship projects
--------------------------------------------------------------------------------
52. EMBEDDING STATUS ARCHITECTURE
The internship also involved architectural exploration around efficiently exposing embedding availab
The requirement was essentially:
Indicate whether a WSI section has embeddings available.
Potential architecture:
Milvus
→ periodically inspect available tiles
→ update Redis SETs
→ frontend queries lightweight availability state.
Possible periodic synchronization through Celery Beat was considered.
MongoDB-based materialized state was another option.
This work demonstrates system design thinking around avoiding expensive vector database queries for 
--------------------------------------------------------------------------------
53. OVERALL SYSTEM ARCHITECTURE
The resulting ecosystem can be understood as:
API Layer
FastAPI
Uvicorn
modular service architecture
request validation
Async Processing
Redis
Celery
background workers
job lifecycle
ML Infrastructure
MLflow
PyTorch
embedding generation
inference
Vector Search
Milvus
cosine similarity
IVF_FLAT
1536-dimensional vectors
Application State
MongoDB
job metadata/results
Data Processing
NumPy
PyTorch
PCA
Deployment
Docker
Docker Compose
AI Tooling
MCP
signature search
hierarchical tile discovery
--------------------------------------------------------------------------------
54. ENGINEERING PROBLEMS AND SOLUTIONS
Problem: Notebook-only workflows
Solution:
Convert research logic into modular FastAPI APIs.
Problem: Large WSI inference blocks API workers
Solution:
Move long-running operations into Celery workers behind Redis.
Problem: Multiple workers can cause memory pressure
Solution:
Separate heavy computation from request-serving processes.
Problem: Repeated vector retrieval
Solution:
Use in-memory caching.
Problem: Loading 22+ GB repeatedly
Solution:
Lazy loading + 24-hour embedding cache.
Problem: Concurrent duplicate cache loads
Solution:
Thread-safe per-key locking.
Problem: Repeated cosine similarity overhead
Solution:
Normalize once and use matrix multiplication.
Problem: 1536-dimensional representations
Solution:
Investigate PCA dimensionality reduction.
Problem: Cross-level WSI discovery
Solution:
Explore signature-based embedding search and tile hierarchy.
Problem: Research tools are difficult to invoke manually
Solution:
Expose discovery capabilities through MCP/tool interfaces.
--------------------------------------------------------------------------------
55. PERFORMANCE ENGINEERING LESSONS
A recurring theme was that WSI systems cannot be designed like small CRUD applications.
The system must consider:
memory footprint,
disk I/O,
vector database latency,
model inference cost,
request concurrency,
worker memory,
cache lifetime,
tensor allocation,
repeated data conversion,
and computational complexity.
The internship therefore involved not just implementing features but evaluating their resource behav
--------------------------------------------------------------------------------
56. PRODUCTIONIZATION MINDSET
The most important engineering transformation was:
Research
Notebook
→ hardcoded parameters
→ manual execution
→ blocking computation
Production
API
→ validated input
→ modular services
→ caching
→ asynchronous jobs
→ persistent job state
→ reusable outputs.
This pattern occurred repeatedly across the projects.
--------------------------------------------------------------------------------
57. COMPLETED WORK
The following areas can be presented as completed contributions:
Discovery Backend
backend familiarization
Docker configuration
FastAPI service development
similarity heatmap API
configurable grid specification
Milvus integration
embedding retrieval
caching
MLflow training/inference integration
asynchronous job processing
Redis + Celery pipeline
job management APIs
embedding availability API
HTTP QUERY investigation and benchmarking
3D Discovery
notebook-to-service conversion
volume generation API
multi-section similarity computation
24-hour embedding cache
thread-safe cache
lazy loading
normalized embeddings
matrix multiplication optimization
thresholded similarity volume
NumPy output
PCA experiments
Signature/MCP Research
cross-level tile search research
tile hierarchy analysis
signature-based matching
256×256 patch extraction workflow
on-demand embedding generation
MCP/tool implementation
Level 8 → Level 0 mapping workflow
--------------------------------------------------------------------------------
58. EXPERIMENTAL WORK
The following should be described as experiments rather than definitive production features:
PCA dimensionality reduction
HTTP QUERY protocol
KML/OpenLayers integration
multi-query aggregation
embedding availability architecture
alternative hierarchical search strategies
full thumbnail-only inference research.
--------------------------------------------------------------------------------
59. DROPPED / DEPRIORITIZED APPROACHES
The final report should not accidentally claim these as final implementations.
Recursive level traversal
The idea of:
Level 0
→ parent
→ children
→ next level
was explored but dropped/deprioritized.
Multi-query aggregation
Maximum/mean/top-k aggregation was explored but later deferred.
Full replacement of original embeddings with PCA
PCA was experimental and did not replace the production 1536-dimensional representation.
--------------------------------------------------------------------------------
60. FUTURE / ONGOING DIRECTIONS
Potential future directions include:
stronger cross-level signature matching,
large-scale signature search experiments,
further API performance optimization,
strict performance benchmarking,
improved 3D visualization,
contextual embedding models,
embedding alignment,
thumbnail-only inference evaluation,
improved multi-query strategies,
production-grade MCP workflows.
These should be presented as future work, not completed internship deliverables.
--------------------------------------------------------------------------------
61. SKILLS DEVELOPED
Backend
FastAPI
Uvicorn
REST API design
modular service architecture
asynchronous API patterns
Distributed Systems
Redis
Celery
background workers
job queues
asynchronous execution
job lifecycle management
ML Infrastructure
MLflow
model inference
training workflows
embedding generation
Vector Databases
Milvus
vector retrieval
cosine similarity
IVF_FLAT
tile indexing
Deep Learning / Numerical Computing
PyTorch
NumPy
normalized embeddings
matrix multiplication
PCA
Performance Engineering
caching
lazy loading
memory management
thread safety
disk I/O reduction
tensor optimization
Deployment
Docker
Docker Compose
AI Tooling
MCP
tool-based workflows
AI-accessible backend capabilities
Biomedical Imaging
WSI tiling
multi-level representations
tile hierarchy
spatial similarity
3D similarity volumes
embedding-based discovery
--------------------------------------------------------------------------------
62. STRONGEST INTERNSHIP STORY
The report should communicate this progression:
The internship began with understanding and productionizing existing WSI discovery workflows. Resear
--------------------------------------------------------------------------------
63. ONE-PARAGRAPH PROFESSIONAL SUMMARY
The internship focused on engineering scalable AI infrastructure for Whole Slide Image discovery at 
--------------------------------------------------------------------------------
64. SHORT VERSION FOR A WORK-SUMMARY DOCUMENT
If the final document needs to closely resemble the Sushama template, use the following project orga
Projects Worked On
Scalable WSI Discovery Backend
Converted WSI research notebooks into modular FastAPI services for production-oriented discovery wor
Developed similarity heatmap APIs with Milvus-based embedding retrieval and configurable WSI grid sp
Implemented in-memory caching to reduce repeated embedding retrieval and improve API responsiveness.
Converted long-running MLflow training and WSI inference workflows into asynchronous Redis/Celery jo
Developed vector database utilities for exposing embedding availability at the WSI section level.
Investigated HTTP QUERY protocol support and benchmarked Uvicorn parser compatibility using h11 and 
3D WSI Discovery & Performance Optimization
Converted a notebook-based 3D WSI similarity workflow into a FastAPI volume generation service.
Implemented lazy loading and a thread-safe 24-hour cache for multi-gigabyte WSI embedding datasets.
Optimized similarity computation using pre-normalized embeddings and matrix multiplication.
Generated thresholded 3D similarity volumes across multiple WSI sections for downstream visualizatio
Conducted PCA-based dimensionality reduction experiments on 1536-dimensional WSI embeddings.
Evaluated memory and computational trade-offs for large-scale and multi-query similarity processing.
Signature-Based WSI Search & MCP Research
Investigated WSI tile hierarchy and embedding-based signature matching across magnification levels.
Explored high-level tile signatures for discovering corresponding lower-level WSI regions.
Developed workflows for extracting 256×256 image patches and generating embeddings on demand.
Implemented MCP-based tooling for WSI tile discovery and cross-level search.
Developed a Level-8-to-Level-0 search workflow for mapping high-level tiles to corresponding lower-l
--------------------------------------------------------------------------------
65. REPORTING STYLE RULES FOR NOTEBOOKLM
When generating the final internship completion report:
Focus on what was actually built.
Use technical terminology where it demonstrates engineering depth.
Explain the problem and solution briefly.
Highlight productionization and scalability.
Mention performance/resource considerations.
Distinguish production work from research.
Use project-wise organization.
Keep bullets concise.
Use strong engineering verbs:
Developed
Implemented
Converted
Integrated
Optimized
Designed
Investigated
Prototyped
Evaluated
DO NOT
Invent performance percentages.
Claim an experimental idea was production-ready.
Claim multi-query aggregation was completed.
Claim recursive hierarchical traversal was the final MCP design.
Claim PCA replaced the original embedding representation.
Claim future roadmap items were completed.
Overstate deployment scale.
Turn every experiment into a separate project.
--------------------------------------------------------------------------------
66. FINAL INTERNSHIP NARRATIVE
The complete internship should ultimately be understood as:
Phase 1 — Productionization
Research notebooks
FastAPI services
Phase 2 — Asynchronous Architecture
Blocking WSI inference
Redis + Celery background processing
Phase 3 — Scalability
Repeated huge embedding loads
lazy loading + 24-hour thread-safe caching
Phase 4 — Compute Optimization
Repeated cosine similarity
normalized embeddings + matrix multiplication
Phase 5 — 3D Discovery
2D section similarity
multi-section 3D similarity volumes
Phase 6 — Representation Research
1536-dimensional embeddings
PCA dimensionality experiments
Phase 7 — Intelligent WSI Search
Tile embeddings
signature-based cross-level search
Phase 8 — AI Tooling
Research search workflow
MCP-accessible WSI discovery tool
--------------------------------------------------------------------------------
67. CORE TAKEAWAY
The strongest overall description of the internship is:
Developed scalable production and AI-tooling infrastructure for WSI discovery by bridging research n
The work demonstrates a transition from implementing isolated research workflows to designing system
scalability + performance + memory + concurrency + API design + deployment + AI tooling.
That production-engineering mindset is the central theme of the internship.
```
