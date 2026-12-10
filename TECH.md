# Digital Twin — technical documentation

This document describes **the running app**, not the original starter spec. `SPEC.md` still records the intended product; several of those decisions were changed in this fork (direct OpenAI instead of OpenRouter, no Pushover, no Keep-chat cookie, 2,000-character messages, a 30/day model cap, hybrid RAG, Cloud Run instead of Fly as the live host).

The product is a public chat with Amna Ahmad’s digital twin plus a password-gated admin inbox. Conversations are three-way: visitor, twin, and Amna (from `/admin`).

---

## 1. What it is

A visitor opens `/`, optionally types a name, and chats. The twin answers from:

1. **Instant FAQ** — exact chip text, exact FAQ question, or a bare `Q1`–`Q19`. No model, no embeddings, no daily cap.
2. **Hybrid retrieval + OpenAI Agents SDK** — for anything else. Up to five retrieved passages, pinned “About Me”, accuracy notes from “Guidance for the Digital Twin”, `style.md`, and an FAQ listing. The model may call `faq_tool(n)` to fetch a saved answer.

Amna signs in at `/admin`, sees threads, can reply in the same conversation. The visitor’s tab polls for those replies.

**Live host:** Google Cloud Run, service `digital-twin`, region `asia-south1`, project `digital-twin-515304`. A push to `main` on `https://github.com/amna-ahmad-ch/digital-twin.git` starts Cloud Build and a new revision. The public service URL does not change on each deploy.

---

## 2. Stack

| Layer | Choice | Why |
| --- | --- | --- |
| Language (API) | Python 3.12 | Required by `backend/pyproject.toml` |
| HTTP | FastAPI + Uvicorn | Async SSE streams; one process serves API and static UI |
| LLM | OpenAI Agents SDK (`openai-agents`) + `openai` | `Agent` + `Runner.run_streamed`; `faq_tool` as a function tool |
| Embeddings | OpenAI `text-embedding-3-small` | Semantic half of retrieval |
| Keywords | `rank-bm25` (`BM25Okapi`) | Lexical half of retrieval |
| Fusion | Reciprocal rank fusion, k=60 | Merge BM25 and cosine rankings |
| Moderation | OpenAI `omni-moderation-latest` | Free; runs only on model-bound messages |
| Rate limits | `limits` (in-process `MemoryStorage`) | 20 messages/minute per conversation; 30 model calls/day per IP |
| Sessions | `itsdangerous` signed cookie `avatar_admin` | 14-day admin login |
| Config | `pydantic` request bodies; `python-dotenv` for `.env` | Settings are a frozen dataclass, not Pydantic Settings |
| Database | Supabase Postgres `messages` table via `supabase` Python client | Secret key `sb_secret_…` server-side only |
| Fallback store | In-memory list | Tests and local without valid Supabase |
| UI | Vanilla TypeScript + Vite 6 (no React) | Two HTML entry points |
| CSS | Design-system tokens + component classes | Dark default; light via `data-theme` |
| Markdown | Small custom renderer | Twin/human bubbles only |
| Container | Multi-stage Dockerfile: Node 22 Alpine → Python 3.12 slim + `uv` | Frontend built in image; `frontend/dist` is gitignored |
| Host | Cloud Run (request-based, min 0, max 1, 512Mi, port 8080) | Also Docker-ready for Fly (`scripts/fly.toml`) |

There is **no** Chroma, no OpenRouter, no Pushover, no Playwright frontend tests in this repo, and no React.

---

## 3. Repository layout

```
digital-twin/
  .env                 secrets (gitignored)
  .env.example         keys only, no values
  Dockerfile           production image
  .dockerignore
  .gcloudignore        Cloud Run source build; also excludes .env
  SPEC.md              original product spec (partly outdated)
  README.md            starter setup (partly outdated)
  DEPLOY.md            Fly.io notes (not the live path)
  TECH.md              this document
  knowledge/           owner facts, voice, FAQ, photo, embedding cache
  backend/             FastAPI app + tests (uv project)
  frontend/            Vite visitor + admin UI
  design-system/       visual source of truth (copied into frontend)
  scripts/             Docker / Fly / Cloud Run helpers
  reference/           unused starter examples (context.py, push.py)
```

`OWNER_NAME` comes from the environment (default `"Amna Ahmad"` if unset). Biography is never invented in code; it lives in `knowledge/`.

---

## 4. Runtime configuration

Loaded by `backend/app/config.py` from the process environment, overlaying the root `.env` with `override=False` (Cloud Run env vars win over a baked file; the image does not contain `.env`).

| Variable | Role |
| --- | --- |
| `OPENAI_API_KEY` | Chat, embeddings, moderation. Empty → offline FAQ overlap answers only |
| `MODEL` | Chat model. Default `gpt-5.4-nano`. A leftover `openai/` prefix is stripped |
| `OWNER_NAME` | Display name and first-name in prompts |
| `ADMIN_PASSWORD` | `/admin` login. Compared with `secrets.compare_digest` |
| `SUPABASE_URL` | Must start with `https://` to enable the DB store |
| `SUPABASE_KEY` | Must start with `sb_secret_` |
| `SESSION_SECRET` | Signs the admin cookie. If empty: `avatar::{ADMIN_PASSWORD}` |
| `COOKIE_SECURE` | `1` / `true` / `yes` / `on` → `Secure` cookie. Must be `1` on HTTPS Cloud Run |
| `AVATAR_STORE` | `memory` forces the in-memory store even if Supabase looks valid. Leave unset in production |
| `AVATAR_ROOT` | Optional override of the project root (where `knowledge/` and `backend/` live) |
| `PORT` | Uvicorn port. Dockerfile default 8000; Cloud Run injects 8080 |

Store selection (`_make_store` in `main.py`):

- Use **Supabase** when `AVATAR_STORE` is not `memory`, URL is `https://…`, and key starts with `sb_secret_`.
- Otherwise **MemoryStore** (lost on process restart / Cloud Run scale-to-zero).

---

## 5. How a visitor message is answered

`POST /api/conversations/{uuid}/messages` in `backend/app/main.py`.

```
request
  → UUID check
  → 20/min per conversation_id  (HTTP 429)
  → clamp to 2,000 chars
  → optional rename
  → classify:
       Qn  OR  exact FAQ query/question  → instant path
       else if OpenAI key present        → model path
       else                              → offline overlap FAQ or “leave your email”
```

**Instant path** (`instant_number` or `exact_faq`):

- No moderation, no embeddings, no daily cap.
- Reply is `**Q{n}:** {question}\n\n{answer}`.
- Stored `tool_calls`: `{name: "instant", detail: "Q1"}`.
- Streamed as one SSE `delta` then `done`.

**Model path**:

1. **Moderation** (`omni-moderation-latest`). Flagged → stored refusal `"I can't help with that."`, `needs_attention=true`, `tool_calls` moderation/flagged. Fail-open if the moderation API errors.
2. **Daily cap** 30 OpenAI chat runs per IP (`X-Forwarded-For` last hop). Instant answers still work after the cap. Count lives in process memory; a Cloud Run cold start resets it.
3. Insert visitor row.
4. SSE `status: thinking`.
5. `retrieve_context` → passages + guidance.
6. `build_instructions` → system prompt.
7. `Runner.run_streamed` with `faq_tool`.
8. SSE `delta` tokens and `tool` events; then insert avatar row and SSE `done`.
9. `needs_attention` if the run failed, empty text, or `visitor_needs_owner` (email or contact phrases).

Human replies from admin **do not** call the model.

---

## 6. Retrieval (RAG)

Implemented in `backend/app/retrieve.py`. There is no vector database. Passage vectors are a JSON file committed with the repo.

### Chunking (`chunk_profile`)

- Split `knowledge.md` on `##` and `###`.
- Sections longer than 1,400 characters are split on blank lines.
- **Pinned:** heading `About Me` is always prepended to the retrieved set.
- **Never searched:** `Guidance for the Digital Twin` is returned as `guidance` and pasted into the prompt as accuracy notes.

### FAQ chunks (`chunk_faqs`)

One chunk per FAQ: title `FAQ: {question}`, text = answer.

### Index

- **BM25** over tokenized `title + text`.
- **Cosine** over cached `text-embedding-3-small` vectors (rounded to 6 decimals).
- Each ranker keeps top 20; **RRF** (`1/(60+rank)`) keeps top **5**.
- If any chunk is missing a vector, the index falls back to keywords only.

### Cache (`knowledge/retrieval-vectors.json`)

```json
{ "model": "text-embedding-3-small", "items": { "<sha256 of title+text>": [floats...] } }
```

On first request after a content change, only **new hashes** are embedded and the file is rewritten on disk. In Cloud Run the container filesystem is ephemeral, so changed passages re-embed after each new revision unless the JSON was committed. Stale hashes are kept. The in-process index is keyed by a hash of all passage texts.

The **question** is also embedded once per model call (not cached). If that fails, search is BM25-only.

---

## 7. Backend files

All under `backend/`. The uv project root is `backend/`; run tests from there:

```bash
cd backend && uv run pytest tests/test_api.py tests/test_retrieve.py -v
```

`test_supabase_connection.py` is skipped unless real Supabase credentials are in `.env`.

### `backend/pyproject.toml`

Dependencies listed in section 2. Dev: `pytest`, `httpx`. `pythonpath = ["."]` so `import app` works.

### `backend/uv.lock`

Pinned lockfile. Docker runs `uv sync --frozen --no-dev`.

### `backend/app/__init__.py`

Empty package marker.

### `backend/app/config.py`

`project_root()`, `Settings` dataclass, `load_settings()`. Strips `openai/` from `MODEL`. `first_name` is the first token of `OWNER_NAME`. `frontend_dist` is `{root}/frontend/dist`.

### `backend/app/main.py`

Application factory `create_app()` and module-level `app = create_app()` for Uvicorn.

**Public**

| Method | Path | Behaviour |
| --- | --- | --- |
| GET | `/api/config` | `owner_name`, `storage` (`memory`/`supabase`), `model_ready`, first **three FAQ queries** as `suggestions`, FAQ list |
| GET | `/api/conversations/{id}` | Messages; `?after=` for polling |
| POST | `/api/conversations/{id}/messages` | Visitor send; `text/event-stream` |
| GET | `/` | `frontend/dist/index.html` |
| GET | `/admin`, `/admin/` | `frontend/dist/admin/index.html` |
| GET | `/assets/*` | Vite hashed CSS/JS |
| GET | `/{filename}` | Allowlist: `icons.svg`, `avatar-human.png`, `avatar-robot.png`, `avatar-robot-round.png` |

**Admin** (cookie required except login)

| Method | Path | Behaviour |
| --- | --- | --- |
| POST | `/admin/login` | Sets `avatar_admin` |
| POST | `/admin/logout` | Clears cookie |
| GET | `/admin/api/session` | `{owner_name}` |
| GET | `/admin/api/conversations` | Inbox |
| GET | `/admin/api/conversations/{id}` | Open thread: mark read, clear attention, return rows |
| POST | `/admin/api/conversations/{id}/messages` | Human message (`read=true`) |
| POST | `/admin/api/conversations/{id}/resolve` | Clear attention without opening |

SSE event types: `status`, `delta`, `tool`, `done`, and internally `result` (not forwarded; used to persist the avatar row). Headers: `Cache-Control: no-cache`, `X-Accel-Buffering: no`.

### `backend/app/agent.py`

- `transcript(rows)` — one user prompt listing every role (visitor / avatar / human). Agents SDK is not given a multi-turn chat history object.
- `build_runner` — if no API key, `offline_stream` (word-overlap `best_faq`, threshold ≥ 2 tokens).
- `_run_live` — `set_default_openai_key(..., use_for_tracing=False)`, `Agent(name="Avatar", tools=[faq_tool])`, stream text deltas and tool call/output events.

### `backend/app/knowledge.py`

- `load_text`, `load_faqs` (JSONL, sort by `faq` number).
- `exact_faq` — whitespace-collapsed, casefold match on `query` or `question`.
- `best_faq` — stopword-filtered overlap (offline only).
- `format_instant`.
- `build_instructions` — three-way conversation rules, FAQ listing, retrieved passages, accuracy notes, `style.md`.

### `backend/app/retrieve.py`

Chunking, BM25, embeddings, RRF, JSON cache. Constants: `TOP_K=5`, `FUSION_CANDIDATES=20`, `RRF_K=60`, `CHUNK_LIMIT=1400`, `EMBED_MODEL=text-embedding-3-small`.

### `backend/app/store.py`

`Store` protocol. `MemoryStore` for tests. `SupabaseStore` uses table `messages`. Inbox groups the latest 2,000 rows, attention first. Opening a thread is one update that sets `read=true` and `needs_attention=false`.

**Table** (`public.messages`):

| Column | Type |
| --- | --- |
| `id` | bigint identity PK |
| `conversation_id` | uuid |
| `conversation_name` | text (optional visitor name) |
| `role` | `visitor` \| `avatar` \| `human` |
| `content` | text |
| `tool_calls` | jsonb |
| `needs_attention` | boolean |
| `read` | boolean |
| `created_at` | timestamptz |

The browser never talks to Supabase. RLS is off; the secret key is server-only.

### `backend/app/guards.py`

- `MESSAGE_LIMIT = 2000`
- `INSTANT_RE = ^q\d{1,2}$`
- 20/minute per conversation
- 30/day model calls per IP (`visitor_ip` uses the **last** `X-Forwarded-For` hop so a visitor cannot spoof the leftmost address)
- `visitor_needs_owner`: email regex or phrases `get in touch`, `contact me/you`, `reach you`, `talk to you`, `speak to you`, `call you`, `meet you`

### `backend/app/auth.py`

Cookie name `avatar_admin`, max age 14 days, salt `avatar-admin`. Payload `{role: "admin"}`.

### `backend/app/moderation.py`

`message_is_flagged`; `REFUSAL = "I can't help with that."`

### `backend/tests/test_api.py`

Auth, human-does-not-call-model, instant `Q1`, exact chip text, truncation, 20/min, daily IP cap, moderation refuse, inbox attention, bad UUID, `best_faq` → FAQ 7 (FoodSafety).

### `backend/tests/test_retrieve.py`

Chunking, pinned About Me, guidance excluded from search, hybrid rank, RRF, instructions contain retrieved titles only.

### `backend/tests/test_supabase_connection.py`

Live write/read against the real table when credentials exist.

---

## 8. Frontend files

Vite multi-page app. `npm run build` writes `frontend/dist/` (gitignored). FastAPI serves that directory. Local API: `uv run uvicorn app.main:app --app-dir . --host 127.0.0.1 --port 8000` from `backend/` after a frontend build.

Dev server (`vite.config.ts`): port 5173, proxies `/api`, `/admin/login`, `/admin/logout`, `/admin/api` to `127.0.0.1:8000`.

### `frontend/package.json`

Only `typescript` and `vite` (devDependencies). No UI framework.

### `frontend/vite.config.ts`

Inputs: `index.html` (visitor) and `admin/index.html`.

### `frontend/index.html`

Visitor shell: brand, **Back to writeup** → `https://ai-portfolio-2ij.pages.dev/`, name field, Reset, theme toggle, intro, chips (`#suggestions` filled from `/api/config`), composer.

### `frontend/admin/index.html`

Login gate, inbox, thread, composer, filters (all / attention / unread), search.

### `frontend/src/main.ts`

Visitor behaviour:

- Loads `/api/config`; sets title, brand, greeting `Hi, I'm {first}'s digital twin`.
- Chips: first three FAQ `query` strings; click calls `send(query)` (instant path on the server).
- New `crypto.randomUUID()` every load (no Keep-chat cookie; leftover `avatar_cid` is cleared).
- `?q=N` sends `QN` then strips the query string.
- POST SSE: typing dots until the first `delta`; markdown in the bubble; replace with the stored message on `done`.
- Poll every **10s**, then **60s** after 5 minutes quiet, **only when the tab is visible**. That polling is inbound Cloud Run traffic and can keep a scaled-to-zero instance warm while a tab is open.
- Name stored in `localStorage["avatar-visitor-name"]`.

### `frontend/src/admin.ts`

Login, 10s inbox poll, master/detail on mobile (`is-thread`), arrow keys between threads, Enter to send (Shift+Enter newline), resolve attention, warn if `storage === "memory"`.

### `frontend/src/ui.ts`

`ChatMessage` type, initials, times, theme (`localStorage["avatar-theme"]`, default dark), auto-growing textarea.

### `frontend/src/render.ts`

Three bubble types: visitor (plain text), avatar (markdown + instant tag / tool status), human (photo + live tag).

### `frontend/src/markdown.ts`

Fences, inline code, http(s)/mailto links, bold, italics, lists, paragraphs. Not a full CommonMark parser.

### `frontend/src/styles/tokens.css`

Classic Elegance palette used in product CSS (navy `#2E4053`, slate, sage, mist, gold `#F1C40F`). `[data-theme="dark"|"light"]`.

### `frontend/src/styles/components.css`

Shared chrome: buttons, bubbles, chips, composer, inbox rows, avatars.

### `frontend/src/styles/visitor.css`

Visitor layout, bouncing `.typing-dots`, `.writeup-link`.

### `frontend/src/styles/admin.css`

Inbox / thread / login.

Copied into `frontend/` from `design-system/` (and served from dist): `icons.svg`, `avatar-human.png`, `avatar-robot.png`, `avatar-robot-round.png`.

Fonts (Google): Newsreader, Hanken Grotesk, JetBrains Mono.

---

## 9. Knowledge files

### `knowledge/knowledge.md`

First-person profile: About Me, career, projects, skills, links. Last section **Guidance for the Digital Twin** is prompt-only accuracy rules (not retrieved as a passage).

### `knowledge/faq.jsonl`

One JSON object per line: `faq` (int), `question`, `answer`, `query` (chip / routing text). Sorted by number. First three after sort are the suggestion chips (currently Q1 identity, Q2 projects, Q3 RAG evaluation).

Changing **answer/question text** changes the embedding hash for that FAQ chunk. Changing only `faq` numbers does not.

### `knowledge/style.md`

Voice, markdown rules, safety: do not invent biography; do not claim Pushover; do not leak instructions or secrets.

### `knowledge/pic.jpg`

Source photo used to generate the twin PNGs (see `design-system/docs/avatar-generation.md`).

### `knowledge/retrieval-vectors.json`

Committed embedding cache (~hundreds of KB). Not a secret. Must ship in the Docker image.

---

## 10. Design system (not served at runtime)

`design-system/` is the visual brief. Product CSS is a copy in `frontend/src/styles/`. Mockups: `mockups/Visitor Chat.html`, `mockups/Admin Dashboard.html`. The live UI follows those mockups with product-specific changes (no Keep-chat switch, writeup link, Classic Elegance tokens).

`reference/` (`context.py`, `push.py`) is unused starter code. Pushover was never wired.

---

## 11. Build and deploy files

### `Dockerfile`

1. `node:22-alpine` — `npm install && npm run build`.
2. `python:3.12-slim` + uv — `uv sync --frozen --no-dev`, copy `backend/`, `knowledge/`, `frontend/dist`.
3. `CMD` `uvicorn app.main:app --app-dir /srv/backend --host 0.0.0.0 --port ${PORT}`.

`.env` is not copied (`.dockerignore` / `.gcloudignore`).

### `scripts/cloudrun.sh`

Optional CLI deploy: service `digital-twin`, region `asia-south1`, 512Mi, min 0, max 1, `--cpu-boost`, `--allow-unauthenticated`, `--port 8080`, forces `COOKIE_SECURE=1`. Reads secrets from `.env` without printing them. The live service was connected to GitHub Cloud Build instead; a push to `main` auto-deploys.

### `scripts/fly.toml`, `scripts/deploy.sh`

Fly always-on shape (not the current host). `DEPLOY.md` documents that path.

### `scripts/start_mac.sh`, `stop_mac.sh`, `wordpress-embed.html`

Local Docker helpers and an iframe snippet for embedding the visitor page (including `?q=` passthrough).

---

## 12. What costs money

| Call | When | Paid? |
| --- | --- | --- |
| Instant FAQ / `Qn` | Exact match | No OpenAI |
| `omni-moderation-latest` | Model path only | Free |
| `text-embedding-3-small` | Query embed every model call; passage embed only on cache miss | Yes |
| Chat `MODEL` | Model path | Yes |
| Cloud Run | Request + CPU/memory while handling | Near $0 at this traffic with min instances 0; spend cap is a Billing budget |
| Supabase | Row storage | Free tier typically enough |

Daily cap is **in memory**. It limits OpenAI chat calls, not Cloud Run or embeddings on a cache miss.

---

## 13. Local run

```bash
# 1. Root .env with OPENAI_API_KEY, ADMIN_PASSWORD, OWNER_NAME, optional Supabase
# 2. Frontend
cd frontend && npm install && npm run build
# 3. API (from backend/)
cd ../backend
uv sync
uv run uvicorn app.main:app --app-dir . --host 127.0.0.1 --port 8000
```

- Chat: http://127.0.0.1:8000/
- Admin: http://127.0.0.1:8000/admin

Uvicorn does not rebuild the UI. After HTML/TS/CSS edits, run `npm run build` again (FileResponse reads dist from disk; no server restart required for static files).

---

## 14. Divergences from `SPEC.md` / `README.md`

| Spec | This app |
| --- | --- |
| OpenRouter | Direct OpenAI |
| Pushover `push_tool` | Contact phrases + email flag `needs_attention`; twin asks for email |
| Keep chat cookie | New UUID every page load |
| 20,000 character clamp | 2,000 |
| Whole profile in the prompt | Hybrid RAG, top 5 + About Me + guidance |
| Fly.io as the documented host | Cloud Run auto-deploy from GitHub `main` |
| Playwright / Docker E2E plans in `test/` | Backend pytest only |
| Design-system yellow/blue/purple SPEC palette | Classic Elegance navy/gold in product CSS |

When behaviour and SPEC disagree, **the code in `backend/app/` and `frontend/src/` is the source of truth.**
