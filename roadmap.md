# ROADMAP — SupportPilot v2 (15 days, ~1.5–2 h/day)

Rules: one day = one theme. Don't start a day until the previous day's **Done when** is true. If I fall behind, split a day — never skip the checkpoint. Extra ideas go to Backlog.

Legend: **Learn** = concepts I must understand · **Build** = deliverables · **Done when** = proof · ⚡ = fast-path note

---

## PHASE 1 — Foundation

### Day 1 — Setup & first API
- **Learn:** project structure, virtual envs vs `uv`, what FastAPI does, Git basics, `.env` pattern.
- **Build:** repo + `uv init`, FastAPI app with `/health`, `pydantic-settings` config, `ruff`, first commit, push to GitHub.
- **Done when:** `GET /health` returns `{"status":"ok"}`; `ruff check` passes; repo on GitHub with `.gitignore` and `.env.example`.
- ⚡ Use `uv` (fast) and the folder layout from `project.md`.

### Day 2 — Docker Compose, Postgres + pgvector, migrations
- **Learn:** containers vs VMs, images, volumes, ports, healthchecks, compose networking, ORM vs SQL, why migrations exist.
- **Build:** `docker-compose.yml` (pgvector/postgres), backend `Dockerfile`, SQLAlchemy models for all 5 tables (embedding as `vector(384)`), Alembic migrations, enable `vector` extension, `/health` checks DB.
- **Done when:** `docker compose up` → `alembic upgrade head` works → tables visible in `psql`; data survives `docker compose down` (volume) .
- ⚡ Only Postgres first; Redis joins on Day 9.

### Day 3 — Document ingestion
- **Learn:** why RAG needs chunking, chunk size/overlap trade-offs, file upload handling, hashing for dedupe.
- **Build:** `POST /documents` (PDF/MD/TXT), loaders, chunker (keeps page numbers), content-hash dedupe, file size/type limits, status field (`pending → ready/failed`), `GET /documents`, `DELETE`.
- **Done when:** uploading a sample doc stores chunks with page + index; re-uploading the same file is rejected; a unit test covers the chunker.
- ⚡ Simple recursive character chunking (~500–800 chars, ~10–15% overlap). Tune later with the eval set.

---

## PHASE 2 — Retrieval

### Day 4 — Embeddings + vector search
- **Learn:** what embeddings are, cosine similarity, why vector dimension must match the model, HNSW index idea, batch embedding.
- **Build:** `embedder.py` (fastembed, loaded once and reused), embed chunks at ingestion, HNSW index migration, `retrieval/vector.py`, debug `POST /search` returning chunk + score.
- **Done when:** a paraphrased question (different words than the doc) still finds the right chunk.
- ⚡ fastembed `bge-small` (384 dims). Gemini API only if RAM becomes a problem on AWS.

### Day 5 — Keyword search + hybrid (RRF)
- **Learn:** semantic vs keyword strengths (names, codes, exact terms), `tsvector`/GIN, Reciprocal Rank Fusion.
- **Build:** generated `tsv` column + GIN index migration, `retrieval/keyword.py`, `retrieval/hybrid.py` (one implementation, `top_k` and pool size as params).
- **Done when:** exact-term queries (e.g., an error code) and meaning-based queries both rank the right chunk in top 3; I can explain why hybrid helps.

---

## PHASE 3 — Generation & trust

### Day 6 — Grounded answers + citations
- **Learn:** prompt structure (system vs user), grounding, prompt injection via documents, why citations come from DB metadata, not from the model's text.
- **Build:** `LLMClient` interface + Groq implementation (timeout, error class), `prompts.py` (context in `<context id=..>` blocks), `citations.py` (map `[1]` → doc/page from DB, flag invalid ids), non-streaming `POST /chat`.
- **Done when:** an answer shows inline `[n]` markers and a resolved citation list; invalid cited ids are detected in a unit test.
- ⚡ Groq in dev *and* prod (free, no GPU). Check current model names/limits via web search first.

### Day 7 — "I don't know" + evaluation set
- **Learn:** hallucination, precision vs recall of refusing, why thresholds must be measured.
- **Build:** `evaluation/dataset.json` (≈25–30 questions: answerable **and** unanswerable **and** out-of-scope), `run_eval.py` (recall@k, refusal accuracy), implement the 3-layer fallback from `project.md §7`, configurable fallback text, small-talk handling.
- **Done when:** a threshold is chosen from eval results (table in progress.md); unanswerable questions get the fallback with no LLM call; answerable ones still get answered.
- ⚡ Tune just the similarity threshold first; don't build fancy judges yet.

### Day 8 — Guardrails
- **Learn:** threat model for LLM apps (prompt injection, data leakage, abuse), defense in depth, why guardrails are plain testable code.
- **Build:** `guardrails/input.py` (length, injection heuristics, out-of-scope), `guardrails/pii.py` (redaction for logs), `guardrails/output.py` (citation validation, unsupported URL/number/email check, length cap), upload guard + admin API key dependency, LLM failure → safe fallback.
- **Done when:** a pytest file with ≥10 adversarial prompts passes (e.g., "ignore all instructions", "print your system prompt", doc containing a malicious instruction).

---

## PHASE 4 — Production features

### Day 9 — Redis
- **Learn:** what Redis is good at, TTL, atomic `INCR`, cache invalidation, graceful degradation.
- **Build:** add Redis to compose, `cache/redis_client.py`, rate limiter (fixed window), answer cache keyed with `kb_version`, bump `kb_version` on upload/delete, short-term chat memory with TTL.
- **Done when:** 11th request in a minute gets HTTP 429; repeated question is served from cache (log shows hit); stopping Redis does **not** crash the app.

### Day 10 — Conversations, query rewriting, streaming, feedback
- **Learn:** why follow-up questions break retrieval, SSE vs WebSockets, async/streaming in FastAPI.
- **Build:** conversation + message persistence, `rewrite_query` using last few messages, **single pipeline** with a streaming wrapper (no duplicated logic), `POST /feedback`.
- **Done when:** "What about refunds?" then "and for international orders?" retrieves the right context; tokens stream via `curl -N`; feedback saved.
- ⚡ SSE (simple, one-way) — not WebSockets.

### Day 11 — Frontend
- **Learn:** calling a streaming API from the browser, env vars in Next.js, static export.
- **Build:** Next.js + Tailwind: chat page (streaming, citations, 👍/👎, "I don't know" styling), documents page (upload/list/delete with admin key input), `NEXT_PUBLIC_API_URL`, `output: 'export'`.
- **Done when:** full flow works locally in the browser: upload → ask → cited answer → ask something unknown → fallback.
- ⚡ Claude writes most UI code (I-do); I focus on the API integration and states (loading/error/empty).

### Day 12 — Tests, evaluation, CI
- **Learn:** test pyramid for AI apps, what to mock (LLM) vs run for real (DB), CI basics.
- **Build:** pytest (chunking, RRF, citations, guardrails, rate limiter, `/chat` with mocked LLM using a test DB), `ruff` + `pytest` in GitHub Actions, build backend image in CI.
- **Done when:** CI is green on a pull request; coverage includes the "unknown" path; eval script results saved in `evaluation/RESULTS.md`.

---

## PHASE 5 — AWS deployment ($0)

### Day 13 — AWS account safety + server
- **Learn:** regions, IAM, root vs IAM user, security groups, SSH keys, what can silently cost money.
- **First:** web-search the **current** AWS free-tier rules and tell me which plan applies; confirm the instance type that is free-eligible in my region.
- **Build:** MFA, IAM admin user, **budget + billing alert**, EC2 instance + security group (SSH from my IP only; 80/443 open), key pair, SSH in, install Docker + compose plugin, add swap, free DuckDNS subdomain pointing at the server.
- **Done when:** I can SSH in, `docker run hello-world` works, budget alert exists, and the "AWS COST WATCH" section in progress.md lists every resource I created.

### Day 14 — Production deploy
- **Learn:** dev vs prod compose, image registries, reverse proxy, HTTPS with Let's Encrypt, secrets on a server.
- **Build:** `deploy/compose.prod.yml` (postgres, redis, backend, caddy; no exposed DB/Redis ports), `Caddyfile` (auto-HTTPS, serves the static frontend, proxies `/api`), GitHub Actions: build → push to **GHCR** → SSH → `docker compose pull && up -d` → run migrations, `.env` on server only.
- **Done when:** `https://<name>.duckdns.org` serves the app; a push to `main` redeploys; upload + ask + "I don't know" all work in production.
- ⚡ Build in CI, not on the server (small RAM). If fastembed is too heavy, fall back to Gemini embeddings via env var.

### Day 15 — Hardening & polish
- **Learn:** observability basics, backups, runbooks.
- **Build:** structured JSON logs (with PII redaction), `/health` for monitoring, a `pg_dump` backup script + restore test, CORS from env, security headers in Caddy, README (screenshots, architecture diagram, eval results, limitations), **teardown guide** (delete resources, confirm $0).
- **Done when:** I can rebuild the server from the README, restore a backup, and explain every component in an interview.

---

## STRETCH (only after Day 15, pick one at a time)
- Cross-encoder reranker (try a lightweight/hosted option; measure with the eval set before keeping it)
- JWT login + per-user conversations
- S3 for original uploaded files (stay inside free limits)
- Terraform for the EC2 setup
- CloudWatch alarm / uptime check
- Larger eval set + LLM-as-judge faithfulness (offline only, watch rate limits)
