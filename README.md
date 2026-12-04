# FinSight Financial Report Assistant

**Local-first financial report assistant using hybrid RAG search, FAISS, BM25,
and Ollama to provide evidence-grounded answers with validated citations.**

Local-first web UI and API for asking evidence-grounded questions about indexed
financial reports. The backend follows the reference project's retrieval
approach: normalized Sentence Transformers embeddings, FAISS vector search,
BM25 keyword search, Reciprocal Rank Fusion, local Ollama generation, and
citation-label validation.

## Requirements

- Python 3.13+
- `uv`
- Ollama with a model installed, such as `qwen2:7b`
- A FAISS report index with `index.faiss`, `metadata.jsonl`, and `manifest.json`

## Setup and run

From the project directory:

```powershell
uv sync --extra rag
ollama pull qwen2:7b
uv run uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000>. The API serves the UI and exposes:

- `GET /api/health?index_dir=./output/<index-name>` — API, RAG dependency, and index status.
- `POST /api/ask` — hybrid retrieval and a citation-checked Ollama answer.

Example request:

```powershell
Invoke-RestMethod `
  -Uri http://127.0.0.1:8000/api/ask `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"question":"What were the main sources of revenue?","index_dir":"./output/alphabet_2025_index","model":"qwen2:7b","ollama_url":"http://localhost:11434","top_k":5,"candidate_k":20}'
```

The API only accepts index paths inside this project's `output` directory and
Ollama URLs on loopback interfaces. This keeps report-index file access and
model requests local to the machine.

## Build a report index

This backend queries existing indexes; it does not convert PDFs or build
indexes. Use the ingestion, chunking, and index-building pipeline in the
[reference repository](https://github.com/gautamikh/financial-report-assistant)
to create an index, then place/copy its three index files under this project's
`output/<index-name>/` directory. The embedding model in `manifest.json` must
be `sentence-transformers/all-MiniLM-L6-v2`.

The API starts without the ML dependencies, but `/api/ask` requires the `rag`
extra. RAG packages download large model/runtime dependencies; Ollama and its
language model are installed separately.

## Tests

```powershell
uv run python -m unittest discover -v
```

Answers are informational. Verify financial statements against the cited
source report; this project is not financial, investment, tax, or legal advice.
