# SGBC Internship – Report Context

Reference material for the SGBC internship report, resume bullets and portfolio copy.

| File | What it is |
|---|---|
| [`Internship_Report.md`](Internship_Report.md) | **Final report text** (formal 9-page version handed to the team for the certificate) |
| [`MASTER_INTERNSHIP_CONTEXT.md`](MASTER_INTERNSHIP_CONTEXT.md) | Canonical fact sheet from the NotebookLM notebook, including its rules on what not to claim |
| `README.md` (this file) | Month-by-month log from the official SGBC work report, plus a grouped summary |

**Report rule:** don't invent anything. Use only facts from these sources, add no unsupported percentages, and don't present experiments, dropped ideas or future work as finished.

| | |
|---|---|
| **Intern** | Hiruthik Sudhakar |
| **Role** | LLM / AI Engineering Intern |
| **Organisation** | Sudha Gopalakrishnan Brain Centre (SGBC), IIT Madras |
| **Duration** | 13 May 2026 – 17 Aug 2026 (dates used in the final report) |
| **Next role** | AI intern at Solverminds from 18 Aug 2026 (Astra: LangGraph agentic NL2SQL chatbot, Langfuse, Weaviate) |

## Sources

0. **Claude session "brain-tile-discovery-plugin" (5 Nov 2026):** built the final report from the earlier PDF (`internship-work-summary (1).pdf`), two slide decks, the plugin demo video, a Bitbucket screenshot and the NotebookLM sources. Source of `Internship_Report.md` and `MASTER_INTERNSHIP_CONTEXT.md`.
1. **SGBC "MONTHLY WORK REPORT" Google Sheet** (shared by IIT Madras, `htic.iitm.ac.in`): the official monthly task log. The month-by-month section below copies Hiruthik's entries word for word.
2. `public/SGBC_intern_experience.md`: narrative write-up grouped into three projects.
3. `public/SGBC-experience.txt`: detailed list of 24 work areas.
4. Resume bullets written in an earlier Claude session for the HP / AI Engineer resumes.

---

## Month-by-month log (official work report)

### May 2026 – Onboarding ("New Interns Work Report 2026")
- One week of onboarding and training to understand project objectives, technology stack and applications in use. — Completed
- Implemented a Celery + Redis async workflow in the Discovery Dev service for `model_training` and `wsi_inference`. — Completed
- Helping integrate the new async workflow into the Discovery UI. — Ongoing

### June 2026
- Implemented Redis-based caching for classification model dropdown data to reduce UI latency.
- Increased Celery worker concurrency for ML training and WSI inference workflows and validated execution.
- Optimised async job status response payloads for frontend consumption.
- Implemented Redis-backed caching for async WSI inference results using deterministic cache keys.
- Refactored async WSI result persistence from file-based storage to Redis-backed references.
- Reduced WSI inference payload size through compact response structures and class mapping.
- Developed failed-job cleanup APIs for ML training and WSI inference workflows.
- Documented async processing implementations and integrated validated changes into the development branch.
- Designed and implemented the Similarity Heatmap API from the notebook workflow.
- Added section-level in-memory caching for Milvus embedding retrieval.
- Implemented query-vector lookup caching and optimised the heatmap generation workflow.
- Standardised vector retrieval logic and aligned backend processing with the notebook implementation.
- Fixed duplicate vector retrieval issues using tile- and coordinate-based deduplication.
- Benchmarked large-scale embedding retrieval performance and identified bottlenecks.
- Investigated PyMilvus iterator-based retrieval as an alternative to PK pagination.
- Analysed embedding storage optimisation strategies and compression feasibility.
- Evaluated Redis caching feasibility for large embedding datasets.
- Reviewed embedding status caching architecture using Milvus metadata and Redis.
- Assessed PK/tile-index based cache synchronisation and refresh strategies.
- Reviewed configuration externalisation approaches and runtime compatibility.

*(All Completed.)*

### July 2026
1. Implemented a 3D Similarity Volume generation API by converting the existing notebook workflow into a production-ready backend service.
2. Designed an embedding loading and management pipeline with thread-safe in-memory caching for precomputed section embeddings.
3. Implemented multi-section similarity computation using cosine similarity over preloaded embedding tensors.
4. Developed threshold-based volumetric similarity generation and NumPy streaming responses for frontend visualisation.
5. Optimised similarity computation by pre-normalising embeddings and replacing repeated cosine similarity calculations with matrix multiplication.
6. Removed redundant NumPy-to-PyTorch conversions from the inference pipeline to reduce request latency.
7. Designed and implemented support for multiple query vectors in similarity volume generation using maximum-similarity aggregation.
8. Modularised the 3D similarity service into request models, file loaders, caching utilities, similarity computation and volume generation components.
9. Added configurable thresholding and query handling to make the similarity volume workflow more flexible.
10. Benchmarked memory usage and performance trade-offs of loading complete biosample embedding datasets into RAM.
11. Investigated large-scale tensor stacking strategies to speed up similarity computation across all tissue sections.
12. Evaluated similarity aggregation techniques (max, mean, top-k pooling) for multi-query retrieval quality.
13. Validated cache initialisation and memory footprint for large embedding datasets (~22 GB) under production-like workloads.
14. Investigated HTTP QUERY method support across FastAPI, Starlette, Uvicorn, httptools and h11.
15. Implemented RFC-compliant HTTP QUERY method support by configuring Uvicorn with the h11 parser.
16. Benchmarked httptools vs h11 to measure the performance impact of supporting HTTP QUERY.
17. Documented the HTTP parser benchmark results and compatibility analysis for backend adoption.
18. Investigated dimensionality reduction for high-dimensional UNI2 embeddings using PCA.
19. Developed a workflow for generating reduced-dimension embeddings that stays compatible with existing storage formats.
20. Explored hierarchical embedding search across WSI pyramid levels using recursive parent-child traversal.
21. Implemented and validated recursive candidate search across pyramid levels using fixed-query embedding similarity.
22. Evaluated cross-scale embedding consistency by comparing similarity scores between coarse and fine-resolution tiles.
23. Verified parent-child tile mapping logic across irregular WSI pyramid resolutions and validated traversal correctness.
24. Ran experiments to assess the scale invariance of UNI2 embeddings for hierarchical localisation.
25. Compared fixed-query and adaptive-query embedding strategies for recursive similarity search across pyramid levels.

*(All Completed.)*

### August 2026
1. Developed tooling to map Level-8 WSI tiles to their corresponding Level-0 tiles across the hierarchy (tile "fingerprints").
2. Built an MCP-based WSI tile search workflow for querying and identifying parent-child tile relationships.
3. Implemented job cancellation for long-running Celery jobs (inference and training) in Discovery.
4. Implemented multi-brain querying for the 3D Discovery project.
5. Added the ability to extend the set of supported models in Discovery.
6. Recursively searched for the Level-0 fingerprints of each level's tiles (parent-child tile drill-down).
7. Created an MCP server that returns the count of coverage tiles for any parent-level tile and exposed it over SSE for LibreChat ("AI Researcher").

*(All Completed.)*

---

## Projects (grouped view)

### 1. Discovery Backend Service
Production FastAPI backend behind SGBC's internal discovery tools. Stack: FastAPI, Celery, Redis, MongoDB, Milvus, MLflow, Docker.
- Async training and WSI inference with Celery + Redis: job submit / status / result / cleanup / cancel endpoints, so long inference no longer blocks other APIs.
- Redis caching for async results and UI model metadata; compact WSI result payloads.
- MLflow APIs for training, inference, status tracking and result retrieval; extensible model support.
- Similarity Heatmap API (notebook → FastAPI) with section-level and query-vector caches and deduplication.
- Milvus benchmarking, PyMilvus iterator research, embedding storage and caching feasibility studies.
- HTTP QUERY method support (h11 vs httptools benchmark).

### 2. 3D Discovery
Volumetric similarity maps across whole WSI datasets.
- Volume generation API with a thread-safe, lazily loaded embedding cache (24 h TTL, ~22 GB datasets).
- Pre-normalised embeddings + matrix multiplication instead of repeated cosine similarity.
- Multi-query (max / mean / top-k) aggregation and multi-brain querying.
- PCA on 1536-d UNI2 embeddings.
- Hierarchical / signature-based tile matching across pyramid levels (Level-8 → Level-0 fingerprints).
- MCP tools for tile search and coverage counts, exposed to LibreChat over SSE.

### 3. Plugin Research (thumbnail → WSI embeddings)
Research into cutting inference cost (still in progress): can thumbnail embeddings approximate full WSI embeddings? Covered a literature review, representation-learning architecture design and a planned train-with-both / infer-with-thumbnail pipeline.

### 4. Brain Tile Discovery Plugin
Viewer plugin (the *GeoJSON Drilldown* panel) that maps Level-8 tiles to Level-0 tiles, with configurable thresholds and levels, per-tile coverage tables and level-by-level breakdowns. Repository: `hbp_iitm/plugin_service` → `wsi_tile_signature_discovery` on Bitbucket. Full details are in Section 6 of `Internship_Report.md`.

---

## Skills and tools
**Backend:** Python, FastAPI, Pydantic, Celery, Redis, MongoDB, MLflow, Docker, Uvicorn (h11/httptools)
**AI / data:** Milvus vector DB, similarity search, UNI2 embeddings, PCA, PyTorch/NumPy tensors, WSI pyramids, MCP servers, LibreChat
**Engineering:** async / distributed job processing, caching, benchmarking, research-to-production conversion, technical documentation

## Resume bullets (already used)
- Converted research notebooks into production FastAPI services, including a Milvus-backed similarity heatmap API.
- Built async job processing with Celery and Redis so long whole-slide-image inference no longer blocked the API.
- Integrated MLflow APIs for model training, inference, status tracking and result retrieval in a Dockerised backend.
- Sped up 3D similarity search via normalised-embedding matrix multiplication and a thread-safe embedding cache.
- Researched PCA on 1536-d embeddings and thumbnail-to-WSI representation learning to cut inference cost.
