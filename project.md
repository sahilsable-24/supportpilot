# PROJECT — SupportPilot v2 (Rebuild for Learning)

## 1. What we're building
An AI support copilot. Users upload company docs (PDF / MD / TXT), then ask questions. The app answers **only from those docs**, cites sources, and says **"I don't know"** when the knowledge base doesn't have the answer.

**Learning goals:** RAG pipeline, Postgres + pgvector, Docker Compose, Redis (cache / rate limit / memory), guardrails, testing + evaluation, CI/CD, deploying to AWS for $0.

## 2. Final stack (⚡ chosen for speed, simplicity, $0)

| Layer | Choice | Why (fast path) |
|---|---|---|
| Backend | Python 3.12, **FastAPI**, SQLAlchemy 2, **Alembic**, `uv`, `ruff`, `pytest` | Same as v1; industry standard |
| Database | **PostgreSQL + pgvector** (Docker image `pgvector/pgvector`) | One DB for relational + vector + keyword search. Replaces v1's FAISS + in-memory BM25 |
| Keyword search | Postgres **full-text search** (`tsvector` + GIN) | Replaces `rank-bm25`; no in-memory index to rebuild |
| Hybrid ranking | **Reciprocal Rank Fusion (RRF)** | No score normalization headaches |
| Embeddings | **fastembed** (ONNX, `BAAI/bge-small-en-v1.5`, 384 dims) running locally | Free, no API key/rate limits, light enough for a small EC2. Fallback: Gemini embedding API |
| LLM | **Groq free tier** (e.g. a Llama 3.x model) behind a small `LLMClient` interface | Free, fast, no GPU. Ollama optional for offline dev |
| Cache / limits | **Redis** | Rate limiting, answer cache, short-term chat memory |
| Frontend | **Next.js + TypeScript + Tailwind**, built as a **static export** | Static files = tiny memory on server, trivial to host |
| Local infra | **Docker Compose** (postgres, redis, backend) | Industry standard dev environment |
| CI/CD | **GitHub Actions** → build images → **GHCR** (free registry) → SSH deploy | Free; avoids building on a tiny server |
| Hosting | **AWS EC2** (free-tier-eligible type) running Docker Compose + **Caddy** (auto-HTTPS) + free **DuckDNS** subdomain | One box, one bill ($0), real-world Linux/Docker/networking skills |

> Models, versions and free-tier limits change. **Verify with web search before depending on them.**

## 3. Architecture

```
Browser (Next.js static)
   │ HTTPS
Caddy ──► FastAPI ──► Guardrails(in) ──► Redis (rate limit / cache / memory)
                          │
                          ├─► Retrieval: pgvector (semantic) + Postgres FTS (keyword) → RRF
                          ├─► Evidence gate  ── not enough evidence ──► "I don't know" (no LLM call)
                          ├─► LLM (Groq) with grounded prompt
                          └─► Guardrails(out): citation check, PII/leak check ──► response (SSE stream)
Postgres (documents, chunks+embeddings, conversations, messages, feedback)
```

## 4. Target repo layout

```
supportpilot/
├─ docker-compose.yml            # dev: postgres(pgvector), redis, backend
├─ .env.example
├─ .github/workflows/ci.yml
├─ backend/
│  ├─ app/
│  │  ├─ api/routes/             # thin routers only
│  │  ├─ core/                   # config.py (pydantic-settings), logging
│  │  ├─ db/                     # models.py, session.py
│  │  ├─ ingestion/              # loaders.py, chunking.py
│  │  ├─ embeddings/             # embedder.py
│  │  ├─ retrieval/              # vector.py, keyword.py, hybrid.py (ONE implementation)
│  │  ├─ generation/             # prompts.py, llm_client.py, citations.py
│  │  ├─ guardrails/             # input.py, output.py, pii.py
│  │  ├─ cache/                  # redis_client.py, rate_limit.py, memory.py
│  │  └─ services/               # rag_service.py (orchestrates; no duplicated logic)
│  ├─ migrations/
│  ├─ tests/
│  └─ Dockerfile
├─ evaluation/                   # dataset.json (answerable + UNANSWERABLE), run_eval.py
├─ frontend/
└─ deploy/                       # compose.prod.yml, Caddyfile, deploy notes
```

## 5. Data model (Postgres)

- `documents(id uuid, title, filename, content_hash, status, created_at)` — `content_hash` prevents duplicate uploads
- `chunks(id uuid, document_id FK, page, chunk_index, content, embedding vector(384), tsv tsvector GENERATED, created_at)` — HNSW index on `embedding`, GIN index on `tsv`
- `conversations(id, created_at)`
- `messages(id, conversation_id FK, role, content, citations JSONB, created_at)`
- `feedback(id, message_id FK, rating, reason, created_at)`

Note: embedding dimension is tied to the model — changing the embedding model means a migration + re-embedding.

## 6. API surface

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | liveness (+ db/redis check) |
| POST | `/documents` | upload + ingest (admin key required) |
| GET | `/documents` | list with status |
| DELETE | `/documents/{id}` | remove doc + chunks (admin key) |
| POST | `/search` | debug retrieval (shows scores) |
| POST | `/chat` | streaming answer (SSE) with citations |
| GET | `/conversations/{id}` | history |
| POST | `/feedback` | 👍/👎 on a message |

## 7. "I don't know" — personalization spec

Three layers, all must exist:

1. **Retrieval gate (before the LLM):** if the best semantic similarity is below a tuned threshold → return the fallback immediately (saves tokens, can't hallucinate).
2. **Prompt contract:** model must answer only from `<context>` and output a fixed structure (`found: true/false`, answer, citation ids). If `found=false` → fallback.
3. **Post-check:** every claim needs a valid citation id that exists in the retrieved context; otherwise → fallback.

**Fallback voice (configurable via env, edit freely):**
> "I don't know that one — it isn't covered in the documents I have. I can try rephrasing, or flag this for a human teammate. Want me to do that?"

Also handle: greetings/small talk (short friendly reply, no retrieval), and out-of-scope questions (polite refusal, same tone).
The threshold is **tuned using the eval set** (Day 7), never a magic number.

## 8. Guardrails spec

| Stage | Checks |
|---|---|
| **Input** | max length, empty/gibberish, per-IP/user rate limit (Redis), prompt-injection heuristics ("ignore previous instructions", system-prompt extraction), out-of-scope detection |
| **Upload** | file type + size limits, content-hash dedupe, admin API key |
| **Context** | retrieved text wrapped in delimiters and labeled as *data, not instructions* |
| **Output** | citation validation (ids must exist), no URLs/emails/numbers not present in context, PII leak check, length cap, safe fallback if LLM errors/times out |
| **Logging** | redact PII before logging; never log secrets |

Hand-rolled, small, testable functions first (⚡). Mention Guardrails AI / NeMo / Llama Guard only as "what bigger teams use".

## 9. Redis usage

- **Rate limiting:** fixed-window counter (`INCR` + `EXPIRE`) per client.
- **Answer cache:** key = hash(normalized question + `kb_version`); `kb_version` bumps whenever a document is added/removed (teaches cache invalidation).
- **Chat memory:** last N messages per conversation with TTL (Postgres stays the source of truth).
- App must **still work if Redis is down** (graceful degradation).

## 10. Free-tier & AWS rules

- AWS free-tier rules changed in 2025 (newer accounts get a credit-based Free Plan; older accounts have a 12-month tier). **Before Day 13, web-search the current rules and tell me which applies to my account.**
- Day 13 safety checklist: no root-user daily use, MFA, **billing alarm/budget first**, pick the region closest to me, free-tier-eligible instance only, check public-IPv4 charges, no NAT Gateway / load balancer / RDS / unattached Elastic IPs / oversized EBS, add swap on small instances, SSH only from my IP.
- Always keep a **teardown guide** so I can delete everything and verify the bill is $0.

## 11. Lessons from v1 (compare while teaching, fix in v2)

| v1 | Problem | v2 |
|---|---|---|
| FAISS + BM25 built in memory | Rebuild cost, RAM, not persistent | pgvector + Postgres FTS |
| Embeddings in a `JSON` column | Not queryable by vector ops | `vector(384)` + HNSW index |
| `answer_question` and `answer_question_stream` duplicate retrieval logic | Bugs fix in one place only | One pipeline, streaming wraps it |
| Magic thresholds (`-9.5`, `0.3`) | Unexplained | Tuned with eval set, documented |
| Hardcoded CORS origins (incl. a LAN IP) | Brittle | Config via env |
| Defaults disagree (`config.py` vs `.env.example`) | Confusing | One source of truth |
| Reranker disabled in prod (RAM) | Quality gap | Dropped from core; optional stretch |
| Uploaded files lost on restart | Ephemeral disk | Store content in DB (stretch: S3) |
| No auth, almost no tests | Unsafe/untrusted | Admin key, guardrails, pytest, CI |
| Typos in prompts ("Qusetion") | Small but sloppy | Linting + code review habit |

## 12. Definition of done

- [ ] `docker compose up` starts postgres, redis, backend; migrations apply cleanly
- [ ] Upload PDF/MD/TXT → chunks + embeddings stored
- [ ] Hybrid search works and is evaluated (recall@k)
- [ ] Grounded answers with verified citations, streamed
- [ ] Unanswerable questions return the "I don't know" fallback ≥ target rate on the eval set
- [ ] Guardrails + Redis rate limit/cache working, with tests
- [ ] Frontend: chat + documents page + feedback
- [ ] CI passes (lint + tests); images built and pushed to GHCR
- [ ] Live on AWS over HTTPS at $0, with README + teardown guide
