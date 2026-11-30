# LexGate Regulatory Assistant

Privacy-first, bitemporal regulatory document Q&A workbench combining **Qdrant** hybrid vector retrieval, **PostgreSQL 17** Row-Level Security semantics, **Redis** O(1) epoch-keyed caching, **Ollama** local LLM synthesis, and **word-for-word citation verification**.

## Quick Start (Local Development — 8GB RAM Slim Docker + Ollama 3B)

When cloned locally, LexGate connects automatically to **Ollama (`http://localhost:11434`)** and **Qdrant (`http://localhost:6333`)** with zero code tweaks.

### 1. Start Slim Docker (Qdrant & Ollama)

```bash
docker compose up -d
```

*(Starts only `qdrant` and `ollama` by default to keep RAM low on 8GB laptops—the Node server already includes an in-memory ledger and epoch Map cache. To also launch PostgreSQL 17 and Redis containers, run `docker compose --profile full up -d`.)*

### 2. Pull the Default 3B Local LLM & Embedding Models

```bash
docker exec -it lexgate_ollama ollama pull llama3.2:3b && docker exec -it lexgate_ollama ollama pull nomic-embed-text
```

*(If your laptop has <3 GB free RAM, use `qwen2.5:1.5b` instead; on 16GB+ machines you can switch to `llama3.1:8b`.)*

### 3. Configure `.env` and Start the App

Put these settings in `.env` (or `cp .env.example .env`):

```env
LLM_PROVIDER=auto
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2:3b
OLLAMA_EMBED_MODEL=nomic-embed-text
QDRANT_URL=http://localhost:6333
QDRANT_COLLECTION=lexgate_policies
QDRANT_API_KEY=
LOAD_STARTER_CORPUS=true
```

*(Optional Redis settings already included in `.env.example`: `REDIS_URL=redis://localhost:6379` and `REDIS_TTL_SECONDS=3600` when using `--profile full`. Set `LOAD_STARTER_CORPUS=false` if you want an empty Policy Library on boot containing only your own uploaded documents.)*

Then run:

```bash
npm install && npm run dev
```

Open `http://localhost:3000`.

- On startup, LexGate detects Qdrant at `http://localhost:6333`, creates the `lexgate_policies` 768-dim Cosine collection with payload indexes (`allowed_groups`, `effective_from_ts`, `effective_to_ts`, `doc_id`), and syncs all policy chunks automatically.
- Cache lookups remain epoch-keyed under `lexgate:ep{corpus_epoch}:grp_{group_hash}:asof_{date}:q_{query_hash}` (in-memory Map by default, or live Redis with `--profile full`) so any permission revocation invalidates stale answers in O(1).
- All uploads in **Policy Library** write directly into Qdrant + the ledger, and **Ask Questions** routes to local **Ollama (`llama3.2:3b`)** by default with `0` outbound bytes.
- In cloud preview environments where localhost containers are unavailable, `LLM_PROVIDER=auto` seamlessly uses the embedded vector index, in-memory epoch cache, and server-side Gemini (`GEMINI_API_KEY`).

### Optional: Batch Ingest Local `.pdf` Files (`PyMuPDF` / `Unstructured` / `all-MiniLM-L6-v2`)

While **Policy Library** supports drag-and-drop uploads for `.pdf`, `.docx` (Word), `.csv`/`.tsv`, `.html`, `.json`, `.rtf`, `.md`, and `.txt` directly in the browser, you can also batch-ingest folders of local `.pdf` files from the CLI using `scripts/ingest_pdfs.py`:

```bash
pip install -r scripts/requirements-ingest.txt
python scripts/ingest_pdfs.py --dir ./pdfs --parser pymupdf --sensitivity compliance_officer --effective-from 2026-01-01
```

- `--mode api` *(default)* extracts pages & tables with PyMuPDF (or `--parser unstructured`) and sends them to `POST /api/admin/upload-document`, automatically running Safety Hold table checks, Parent-Child ledger indexing, Ollama `nomic-embed-text` 768-dim embeddings, and Qdrant upsert.
- `--mode direct-qdrant` embeds locally on CPU using `all-MiniLM-L6-v2` (384 dims) into a standalone Qdrant collection (`--collection lexgate_minilm_384`).

## Key Capabilities

- **Multi-Page Regulatory Corpus & Unified Chunker:** Covers 10 policies / 12 versions (Central Bank of Kenya Act Cap. 491, CBK/PG/03, Liquidity Circular 11/2024, OAG Audit Report, Banking Amendment Act 2025, ODPC Data Protection 2025, CBK Cyber & AI Governance 2026, AML/CFT & VASP 2026, IFRS 9 2026, and Internal Audit 2026) processed through the exact same Parent-Child & table-preserving pipeline as live uploads.
- **Direct Multi-Format Upload to Qdrant:** Drop `.pdf`, `.docx`, `.csv`/`.tsv`, `.html`, `.json`, `.rtf`, `.md`, or `.txt` files directly in **Policy Library**, validate tables automatically (Safety Hold quarantine for jagged tables), generate 768-dim embeddings, and upsert into Qdrant immediately.
- **AI & ML Process Crash Course & Inspector:** Step-by-step engineer walkthrough covering parsing, parent-child chunking, 768-dim Cosine embeddings, BM25 + Dense RRF fusion, `with_payload=false` security, O(1) epoch-keyed Redis caching, RAG vs. fine-tuning, and a live interactive pipeline inspector.
- **Privacy Guard & Safety Guarantees:** 10 automated security, bitemporal boundary, drift self-healing, and indistinguishable abstention checks.

## Production Scaling Notes

The security boundaries, bitemporal range logic, outbox schema (`db/init.sql`), Qdrant `with_payload=false` pattern, Redis epoch-keyed cache, and Tier 1/2 verification are already production-shaped. Moving to multi-node enterprise scale requires swapping the in-memory ledger state in `src/server/ledger.ts` to query PostgreSQL 17 directly (`pg` pool + `db/init.sql`), moving PDF/OCR ingestion (`Docling`) to an async background worker, and wiring enterprise OIDC SSO for principal authentication—without redesigning the application architecture.
