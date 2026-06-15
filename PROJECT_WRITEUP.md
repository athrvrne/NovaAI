# NovaAI — Project Writeup

## The Problem

AI news moves fast and is scattered across 30+ sources (lab blogs, research feeds, tech press, newsletters). Staying current requires either:
- Manually checking dozens of sites/feeds daily, or
- Subscribing to many newsletters and wading through noise/duplication/clickbait to find what actually matters.

There's no single feed that automatically surfaces the *most relevant* AI developments, summarizes them concisely, and lets you ask follow-up questions grounded in the actual source articles.

## How NovaAI Solves It

NovaAI is an autonomous pipeline that:
1. Continuously crawls 32+ AI-related RSS/news sources
2. Scores articles for relevance (filtering out clickbait/noise) and recency
3. Uses Claude to write concise summaries and full article bodies
4. Assembles a daily newsletter "edition" with a featured story, intro, and subject line — all written by Claude
5. Emails it to subscribers automatically on weekday mornings
6. Indexes every summarized article into a vector store so users can ask natural-language questions ("What happened with open-source models this week?") and get answers grounded in — and cited from — the actual articles

End result: a self-running AI news desk that requires no manual curation, plus a Q&A interface over its own archive.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        SCHEDULER                              │
│  APScheduler — pipeline every 30 min, send 08:00 UTC Mon-Fri  │
└──────────────────────────┬───────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     AGENT PIPELINE                            │
│  Crawler → Filter → Summarizer → RAG Index → Editor → Sender  │
└──────────────────────────┬───────────────────────────────────┘
                            ▼
        ┌───────────────────┼───────────────────┐
        ▼                    ▼                    ▼
   SQLite/Postgres       ChromaDB             SendGrid
 (articles, editions,  (embeddings,         (email delivery)
  subscribers)          semantic search)

              ┌──────────────────────────┐
User query ──▶│  POST /api/search/ask     │
              │  ChromaDB retrieve top-k  │
              │  → Claude (cite sources)  │──▶ answer + sources
              └──────────────────────────┘

Frontend: single-file HTML/CSS/JS (feed, admin dashboard, Ask AI)
Backend:  FastAPI + SQLAlchemy async + Claude API
```

**6-stage pipeline:**
1. **Crawler** — aiohttp + feedparser, 32+ RSS feeds, dedupes by URL, classifies tags (model/research/industry/policy/tools/other)
2. **Filter** — scores 0–1 (40% keyword relevance, 30% recency decay, 30% tag weight); top 12 above 0.6 threshold advance
3. **Summarizer** — Claude generates 2-sentence summary + 400–550 word HTML body, capped at 3 concurrent calls via semaphore
4. **RAG Index** — upserts summarized articles into ChromaDB (local embeddings via `all-MiniLM-L6-v2`/ONNX, cosine similarity)
5. **Editor** — picks featured article, Claude writes intro + subject line, creates Edition record
6. **Sender** — renders dark-themed HTML email, sends via SendGrid, tracks stats per edition

Full details in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Key Decisions

- **Agent-per-file pipeline pattern** — each stage is a standalone module (`agents/*.py`) with one entrypoint function, orchestrated by `pipeline.py`. Keeps each stage independently testable/debuggable and mirrors a real "multi-agent" architecture for portfolio purposes.
- **ChromaDB with local embeddings (`all-MiniLM-L6-v2` via ONNX)** instead of calling an embeddings API — zero extra API cost/key, runs fully offline, "good enough" semantic quality for article-level retrieval.
- **Claude for summarization, editorial writing, AND RAG answers** — one model handles all generative tasks, keeping prompt patterns/config consistent and avoiding a second LLM provider.
- **SQLite for dev, Postgres-ready via asyncpg** — frictionless local development, with a clear, documented upgrade path (alembic) for production without rearchitecting.
- **Single-file vanilla HTML/CSS/JS frontend** — no build step, trivially deployable to GitHub Pages/Vercel/Netlify, and fast to iterate on for a side project.
- **Rule-based filter scoring (keyword + recency + tag weights) rather than an LLM call** — filtering 50-100 articles per run via Claude would be slow and costly; a deterministic scorer is fast, free, and "good enough" to cut the field down before the expensive Claude calls happen on only ~12 articles.
- **JWT-based admin auth with a hidden route (`/?admin=unlock`)** — keeps the public site simple while still allowing pipeline control/monitoring.

---

## Alternatives Rejected

| Alternative | Why rejected |
|---|---|
| LLM-based relevance scoring for all crawled articles | Too slow/expensive at 50-100 articles/run; deterministic scoring achieves similar funnel-narrowing for near-zero cost |
| OpenAI embeddings / API-based vector embeddings | Adds a second API dependency and per-call cost for marginal quality gain over local ONNX embeddings at this corpus size |
| Pinecone/Weaviate (hosted vector DB) | Overkill for a single-tenant, modest-sized article corpus; ChromaDB's local persistence is sufficient and removes a hosting cost/dependency |
| React/Next.js frontend | Adds build tooling and deployment complexity for what is essentially a feed + form + chat UI; single HTML file deploys anywhere instantly |
| Cron-based scheduling (system cron) | APScheduler keeps scheduling logic in-process and portable across hosts (Railway/Render) without relying on host-level cron access |
| Running the pipeline on every page load / on-demand only | Wouldn't deliver the "autonomous newsletter" value prop — needed a background scheduler for true autonomy |

---

## Tradeoffs

- **SQLite default** is simple but not safe for concurrent writes at scale — acceptable for a side project/demo, documented migration path to Postgres exists but isn't automatic.
- **Local ONNX embeddings** are weaker than top-tier hosted embedding models — retrieval quality is "good enough" for a moderate article corpus but may degrade with very large or nuanced corpora.
- **Rule-based filter** can miss genuinely important articles that don't match keyword patterns, or admit borderline articles that happen to score well on recency/tag — precision is approximate, not learned.
- **In-memory pipeline log** (`pipeline_log` list) means run history is lost on restart — fine for a dashboard, not an audit trail.
- **Single-file frontend** trades maintainability (no component reuse, no type safety) for zero build-step deploy simplicity — fine at current scope, would need a rewrite if the UI grows significantly.
- **Default admin credentials in `.env.example`** (`admin`/`novaai2026`) are a real security risk if not changed before deployment — convenience for local dev vs. production safety.
- **Claude concurrency capped at 3** trades pipeline speed for reliability (avoiding rate-limit errors) — a run with 12 articles to summarize takes noticeably longer than it would uncapped.

---

## Measurable Impact

*(Fill in with your actual numbers — suggested framing below)*

- **Source coverage:** Aggregates 32+ AI news sources into a single feed — equivalent to manually checking 30+ separate sites/feeds
- **Time saved:** Reduces "staying current on AI news" from ~30-60 min/day of manual browsing to a 5-10 min daily digest read
- **Signal-to-noise:** Filter stage reduces ~50-100 raw articles per cycle down to ~12 high-relevance picks (≈85-90% reduction)
- **Automation cadence:** Crawls every 30 minutes, fully autonomous edition assembly + send on weekday mornings — zero manual curation per edition
- **RAG grounding:** "Ask AI" answers are cited to specific source articles (top-5 retrieved via cosine similarity), reducing hallucination risk vs. an ungrounded chatbot

---

## What I'd Do Differently / Future Features

**Would do differently:**
- Move the pipeline run log to the database from the start (in-memory log loses history on restart)
- Add automated tests for the filter scoring function early — it's the highest-leverage piece of business logic and currently has no test coverage
- Containerize from day one (Dockerfile) rather than documenting separate Railway/Render setup steps

**Future features:**
- **Personalization** — per-subscriber topic preferences (e.g., only "research" + "policy" tags), adjustable send frequency beyond daily/weekly
- **Click/open tracking** — wire up SendGrid webhooks to populate the `opens`/`clicks` fields already present on `Edition`
- **Feedback loop on filter scoring** — let subscribers thumbs-up/down articles, use that signal to retrain/tune the relevance weights
- **Multi-newsletter support** — generalize beyond AI news to other verticals using the same pipeline, with source lists and prompts as config
- **Better dedup** — semantic dedup (via the existing ChromaDB index) to catch the same story covered by multiple sources, not just exact URL matches
- **Streaming RAG answers** — stream Claude's "Ask AI" response token-by-token instead of waiting for the full response
- **A/B testing of subject lines/intros** — generate 2-3 Claude variants and track open rates
- **Admin-configurable sources** — move the `SOURCES` list from hardcoded Python into a DB table editable from the admin dashboard
