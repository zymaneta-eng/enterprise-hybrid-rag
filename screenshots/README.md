# Screenshots

### Automated Test Suite Summary (`pytest -q`)

![Automated test suite output: 15 pytest checks passing](01_tests.png)

### FastAPI Endpoint Execution: `POST /v1/ingest` (Semantic Markdown Chunking)

![Swagger UI execution of POST /v1/ingest indexing democorp_expense_policy into 2 chunks across 2 sections with SHA-256 hash](03_api_call1_post-v1-ingest.png)

### FastAPI Endpoint Execution: `POST /v1/query` (Hybrid Retrieval + CRAG + Citations)

![Swagger UI execution of POST /v1/query returning cited answer, CORRECT CRAG action, relevance score, and RRF/reranked candidates](03_api_call2_post-v1-query.png)

### FastAPI Interactive OpenAPI 3.1 Documentation (`/docs`)

![FastAPI Swagger UI displaying Enterprise Hybrid RAG Service v1.0.0 endpoints and Pydantic v2 data schemas](03_api_docs.png)

### CLI Help & Available Options (`--help`)

![CLI help output listing --ingest, --query, and --eval options](04_cli_1.png)
