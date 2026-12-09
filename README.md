# 🔎 Enterprise Hybrid RAG Service (`enterprise-hybrid-rag`)

[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![FastAPI 0.110+](https://img.shields.io/badge/FastAPI-0.110%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![Pydantic v2](https://img.shields.io/badge/Validation-Pydantic%20v2-E92063.svg)](https://docs.pydantic.dev/)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and UI/CLI/API previews of the commercial `enterprise-hybrid-rag` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

A self-contained **Hybrid Retrieval-Augmented Generation (RAG) & Corrective RAG (CRAG) knowledge microservice** written in Python (`3.11+`). It combines semantic Markdown/PDF chunking (`DocumentIngestor` + `SemanticChunker`), dual dense + sparse lexical retrieval (`QdrantDenseStore` + `BM25SparseIndex`), **Reciprocal Rank Fusion (`k = 60`)**, two-stage **Cross-Encoder reranking (`Top-20 -> Top-5`)**, a **Corrective RAG relevance gate** with domain synonym expansion and off-domain refusal, mandatory inline `[doc_id, section, p. X]` citations, a SQLite + JSONL LLMOps trace ledger (`LangfuseTracer`), and a **20-question Ragas evaluation harness**.

---

## 🎯 Who It Is For

Designed for **security, platform engineering, compliance, and enterprise knowledge teams** that need deterministic, citation-enforced retrieval over internal policies, incident runbooks, and technical standards:
- Combine **conceptual dense similarity** with **exact lexical BM25 matching** on error codes (`exit code 137`, `OOMKilled`), compliance clauses (`GDPR Article 17`, `SOC2 Type II`), and cryptographic identifiers (`SPIFFE/SPIRE`, `AES-256-GCM`, `RS256`).
- Prevent hallucinated answers on off-domain questions via a calibrated **Corrective RAG relevance threshold** (`default: 0.40`).
- Audit every query with per-span latencies, token counts, and integer micro-USD cost accounting (`1 USD = 1,000,000 micro-USD`).

---

## ✨ Key Features

- **Metadata-Preserving Semantic Ingestion (`ingestion.py`)**:
  - `DocumentIngestor` parses Markdown (tracking `#` headings and `<!-- page: N -->` markers) and PDF documents (`PyMuPDF` / `fitz` when installed, falling back automatically to `pypdf`), computing SHA-256 `doc_hash` digests.
  - `SemanticChunker` splits sections on sentence boundaries when token count exceeds `chunk_size` (`default: 90`) or adjacent hashed n-gram cosine similarity drops below `similarity_threshold` (`0.18` after `min_chunk_tokens=24`), preserving an `overlap_tokens` (`default: 18`) window.
  - Ships with a 5-document multi-page enterprise policy corpus (`zero_trust_security_policy`, `cloud_sla_and_finops_standard`, `gdpr_soc2_data_retention`, `kubernetes_incident_runbook`, `llm_rag_architecture_standard`) indexed at startup.
- **Hybrid Retrieval, RRF & Two-Stage Reranking (`retrieval.py`)**:
  - `QdrantDenseStore`: Computes normalized 128-d character 3-gram + word unigram/bigram dense vectors (`embed_text_dense`) in memory with optional Qdrant collection bootstrap when `QDRANT_URL` and `qdrant-client` are present.
  - `BM25SparseIndex`: Pure-Python `BM25Okapi` index (`k1 = 1.5`, `b = 0.75`) over section titles and chunk text.
  - `ReciprocalRankFusion`: Merges Top-20 dense and Top-20 sparse rankings without score-distribution drift:
    $$\text{RRF\_Score}(d) = \sum_{m \in \{\text{dense}, \text{sparse}\}} \frac{1}{60 + \text{rank}_m(d)}$$
  - `CrossEncoderReranker`: Re-scores the Top-20 RRF pool down to Top-5 using token/prefix coverage (`0.68`), query bigram preservation (`0.18`), normalized RRF prior (`0.14`), and dense cosine signal (`0.10`).
- **Corrective RAG (CRAG) Guardrails & Extractive Citations (`guardrails.py`)**:
  - `CorrectiveRAGEngine` computes `context_relevance_score = 0.65 * top1 + 0.35 * top3_mean`.
  - When relevance is below `relevance_threshold` (`0.40`), `QueryRewriter` expands 12 enterprise domain shorthand terms (`certs`, `login`, `ssh`, `keys`, `downtime`, `budget`, `backup`, `delete`, `pii`, `crash`, `canary`, `hybrid`) and re-retrieves (`REWRITTEN_AND_CORRECT`); if no expansion applies or relevance stays below threshold, the engine refuses generation (`REFUSED_IRRELEVANT_CONTEXT`).
  - `synthesize_cited_answer()` extracts only sentences from chunks within the relevance floor (`rerank_score >= max(0.15, 0.6 * best_score)`), attaching `[doc_id, section, p. X]` to every statement.
- **LLMOps Trace Ledger & 20-Question Evaluation Suite (`observability.py`, `evals/`)**:
  - `LangfuseTracer` persists every `TraceRecord` (with `hybrid_retrieve_and_rerank`, `corrective_rag_guardrail`, and `grounded_synthesis` `TraceSpan` timings and integer micro-USD cost: `2` micro-USD/input token, `8` micro-USD/output token) to SQLite (`data/langfuse_telemetry.db` -> `langfuse_trace_ledger`), JSONL (`data/langfuse_traces.jsonl`), and optionally a live Langfuse server (`LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY`).
  - `evals/run_evals.py` evaluates `evals/dataset_20.json` (`20` golden questions across all 5 corpus documents), achieving `1.0000` Faithfulness, `0.9903` Answer Relevance, and `1.0000` Context Recall offline.

---

## 🏗 System Architecture

```mermaid
flowchart TD
    subgraph Ingestion["1. Semantic Ingestion (src/enterprise_hybrid_rag/ingestion.py)"]
        DOC["Markdown / PDF Documents"] --> ING["DocumentIngestor\n(SHA-256 doc_hash, section, page_number)"]
        ING --> CHK["SemanticChunker\n(chunk_size=90, overlap=18, cosine boundary)"]
        CHK --> DENSE[("QdrantDenseStore\n(128-d n-gram cosine vectors)")]
        CHK --> SPARSE[("BM25SparseIndex\n(BM25Okapi k1=1.5, b=0.75)")]
    end

    subgraph Retrieval["2. Hybrid Retrieval & Reranking (retrieval.py)"]
        Q["RAGQueryRequest"] --> DS["Dense Top-20 Search"]
        Q --> SS["BM25 Top-20 Search"]
        DENSE --> DS
        SPARSE --> SS
        DS --> RRF["ReciprocalRankFusion (rrf_k=60)\nFused Top-20 Pool"]
        SS --> RRF
        RRF --> CE["CrossEncoderReranker\nTop-20 -> Top-5 Candidates"]
    end

    subgraph Guardrails["3. Corrective RAG & LLMOps (guardrails.py / observability.py)"]
        CE --> GATE{"Relevance >= threshold\n(default 0.40)?"}
        GATE -- "Yes (CORRECT)" --> SYN["synthesize_cited_answer()\n[doc_id, section, p. X]"]
        GATE -- "No (Attempt 1)" --> REW["QueryRewriter\n(12-term domain SYNONYM_MAP)"]
        REW -->|"Expanded query"| DS
        REW -->|"No expansion / still < threshold"| REF["REFUSED_IRRELEVANT_CONTEXT"]
        SYN --> TR["LangfuseTracer\nSQLite + JSONL + optional Langfuse SDK"]
        REF --> TR
    end
```

---

## 🔄 Corrective RAG Query Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client (Web UI / REST / CLI)
    participant API as FastAPI / CLI
    participant CRAG as CorrectiveRAGEngine
    participant Ret as HybridRetriever
    participant Rew as QueryRewriter
    participant Tr as LangfuseTracer (SQLite + JSONL)

    Client->>API: POST /v1/query (query, top_k_rrf=20, top_k_rerank=5, relevance_threshold=0.40)
    API->>CRAG: answer_query(RAGQueryRequest)
    CRAG->>Ret: retrieve(query) -> Dense + BM25 -> RRF -> Rerank Top-5
    Ret-->>CRAG: rrf_pool, top_reranked
    CRAG->>CRAG: evaluate_context_relevance()
    alt relevance < threshold
        CRAG->>Rew: rewrite(query)
        alt query expanded via SYNONYM_MAP
            CRAG->>Ret: retrieve(rewritten_query)
            Ret-->>CRAG: re-scored top_reranked_2
        end
    end
    alt final relevance >= threshold
        CRAG->>CRAG: synthesize_cited_answer() -> [doc_id, section, p. X]
    else off-domain / low relevance
        CRAG->>CRAG: Return grounded refusal (0 citations)
    end
    CRAG->>Tr: record_trace(spans, tokens, estimated_cost_micro_usd)
    CRAG-->>Client: RAGQueryResponse (answer, crag_action, citations, trace)
```

---

## 🌐 FastAPI Endpoints (`api.py`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Service liveness check and `indexed_chunks` count. |
| `GET` | `/` | Built-in Tailwind CSS interactive Hybrid RAG Workbench dashboard. |
| `POST` | `/v1/ingest` | Parse and semantically chunk a document (`doc_id`, `content`, `chunk_size`, `overlap_tokens`) into dense + BM25 stores. |
| `POST` | `/v1/query` | Run Hybrid RAG + CRAG verification and return `RAGQueryResponse` with citations and `TraceRecord`. |
| `POST` | `/v1/query/stream` | Stream `retrieval`, chunked `token`, and `done` payloads as Server-Sent Events (`text/event-stream`). |
| `POST` | `/v1/eval` | Execute the 20-question Ragas benchmark (`limit=20`) and return `RagasBenchmarkSummary`. |
| `GET` | `/v1/traces` | Return recent trace ledger rows (`limit=20`) from SQLite `langfuse_trace_ledger`. |

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .
```

### 2. Run Corpus Ingestion, Queries & the 20-Question Benchmark via CLI

```bash
# Index the 5 built-in enterprise policy documents and print store status:
python -m enterprise_hybrid_rag.cli --ingest

# Execute a cited Corrective RAG query from the terminal:
python -m enterprise_hybrid_rag.cli --query "How often must SPIFFE/SPIRE X.509 mTLS certificates be rotated?"

# Run the 20-question Ragas evaluation suite and print Markdown metrics:
python -m enterprise_hybrid_rag.cli --eval
```

### 3. Launch the FastAPI Service & Interactive Workbench

```bash
# Swagger UI at http://127.0.0.1:8000/docs | Web Workbench at http://127.0.0.1:8000/
uvicorn enterprise_hybrid_rag.api:app --host 127.0.0.1 --port 8000
```

### 4. Run Full Stack with Docker Compose (`API + Qdrant + Langfuse + PostgreSQL`)

```bash
docker compose up --build -d
```

---

## ⚙️ Configuration (Environment Variables)

No `.env` file is required for local zero-key execution. Optional storage and telemetry variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `RAG_DATA_DIR` | `data` | Directory for SQLite trace ledger (`langfuse_telemetry.db`) and JSONL log (`langfuse_traces.jsonl`). |
| `QDRANT_URL` | unset | Optional Qdrant server URL (e.g. `http://qdrant:6333` in Docker Compose; requires optional `qdrant-client`). |
| `LANGFUSE_HOST` | unset | Optional Langfuse server host (e.g. `http://langfuse:3000`). |
| `LANGFUSE_PUBLIC_KEY` | unset | Enables forwarding traces to a live Langfuse server when set together with `LANGFUSE_SECRET_KEY` (requires `langfuse` SDK). |
| `LANGFUSE_SECRET_KEY` | unset | Secret key paired with `LANGFUSE_PUBLIC_KEY` for live Langfuse forwarding. |
| `COHERE_API_KEY` | unset | Reserved configuration hook on `CrossEncoderReranker` for custom external Cohere Rerank API integration. |

---

## 🧪 Running Tests & Linter

```bash
pytest -v
ruff check src evals tests
```

---

## 📌 Known Limitations & Custom Integrations

- **Deterministic Local Vector, Reranker & Extractive Synthesis**: Out of the box, `QdrantDenseStore` executes cosine search over in-memory 128-d hashed n-gram vectors, `CrossEncoderReranker` scores pairs via calibrated lexical/bigram interaction, and `synthesize_cited_answer()` performs extractive sentence citation so all tests and benchmarks run offline with zero API keys. Binding remote Qdrant collection reads/writes, neural Cross-Encoders (`BAAI/bge-reranker-base` / Cohere Rerank), and generative LLM synthesis is delivered during turnkey integration.
- **REST `/v1/ingest` Format**: `DocumentIngestor.parse_pdf_bytes()` and `ingest_file()` support binary `.pdf` files in Python, while the JSON `POST /v1/ingest` endpoint accepts UTF-8 text/Markdown strings (`content: str`); multipart PDF upload endpoints can be added per deployment.

---

## 🖼️ User Interface & System Preview

*Captured directly from the FastAPI OpenAPI interface, live `/v1/ingest` and `/v1/query` executions, CLI runner, and pytest suite.*

![FastAPI Swagger UI listing Enterprise Hybrid RAG Service v1.0.0 endpoints and Pydantic schemas](screenshots/03_api_docs.png)

![Swagger UI execution of POST /v1/query returning cited answer, CORRECT CRAG action, and ranked candidates](screenshots/03_api_call2_post-v1-query.png)

![Automated test suite output: 15 pytest checks passing](screenshots/01_tests.png)

All screenshots (5): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your existing infrastructure, custom business rules, and SLA monitoring within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.
