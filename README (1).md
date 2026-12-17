# OpsMind AI — The AI Incident Response Engineer That Never Forgets

OpsMind AI is an SRE/DevOps incident command and diagnostic triage console built with **Python**, **FastAPI**, and **HTML/CSS/JavaScript**, integrated with **Hindsight** (`hindsight-client`) for persistent operational memory and **Groq LLM** (`groq`) for ultra-fast structured incident root-cause synthesis.

## Features

- **FastAPI Backend**:
  - `GET /api/health` — Live backend health check and non-sensitive connectivity status for both Groq LLM and Hindsight Memory.
  - `GET /api/incidents` — Lists synthetic and persisted incidents with portfolio metrics (`active`, `sev1_active`, `resolved`, `avg_resolution_minutes`) and filtering by `status`, `lifecycle_stage`, `severity`, and `search`.
  - `POST /api/incidents` — Validates and persists newly submitted incidents to SQLite.
  - `GET /api/incidents/{incident_id}` — Fetches a single incident record.
  - `PATCH /api/incidents/{incident_id}/lifecycle` — Updates incident lifecycle stage (`submitted`, `analyzed`, `under_investigation`, `resolved`, `verified`).
  - `POST /api/incidents/{incident_id}/analyze` — Extracts multi-domain observed facts, recalls relevant Hindsight incident memory (when enabled), synthesizes ranked Phase 4 Groq triage analysis (`?use_memory=true|false`, `?bank_id=...`), and saves an immutable AI investigation snapshot.
  - `GET /api/incidents/{incident_id}/investigations` — Lists preserved original AI investigation snapshots separately from engineer corrections.
  - `POST /api/incidents/{incident_id}/feedback` — Records engineer verification feedback and idempotently retains only explicitly verified, successful resolutions in Hindsight.
  - `GET /api/incidents/{incident_id}/feedback` — Lists engineer feedback records and retention statuses for an incident.
  - `POST /api/incidents/{incident_id}/feedback/{feedback_id}/retry-retention` — Safely retries failed Hindsight retention without duplicating feedback.
  - `GET /api/memory/status` — Verifies Hindsight connectivity and distinguishes `missing_configuration`, `connection_failed`, and `connected` states.
  - `POST /api/memory/retain` — Persists verified incident root causes and resolutions into Hindsight (`Hindsight.retain()`).
  - `POST /api/memory/recall` — Retrieves relevant historical incident memories (`Hindsight.recall()`).
  - `POST /api/memory/reflect` — Synthesizes patterns across retained incident memories (`Hindsight.reflect()`).
- **Local SQLite Persistence (`SQLITE_DB_PATH`)**:
  - Persists incidents, investigation history snapshots, engineer feedback, and an idempotency retention ledger across server restarts (`data/opsmind.db` by default).
- **Responsive SRE/DevOps Dashboard**:
  - **Overview** — KPI metrics, active/recent incident feed, platform readiness, and intake pipeline status.
  - **Incident Analyzer** — Telemetry metrics, raw log viewer, deterministic signal extraction, Hindsight recall status, and structured Groq LLM hypothesis summary.
  - **Investigation History** — Searchable, filterable incident table across severity and status.
  - **Memory Explorer** — Live connectivity state, memory bank record count, and Retain/Recall/Reflect operational status.
  - **Incident Submission Modal** — Submit new incidents with symptoms and logs directly into the analyzer workflow.

## Project Structure

```text
.
├── app/
│   ├── __init__.py
│   ├── main.py                     # FastAPI entrypoint & static dashboard serving
│   ├── core/
│   │   └── config.py               # Environment-based configuration (no hardcoded secrets)
│   ├── api/
│   │   ├── dependencies.py         # Service dependency wiring
│   │   └── routes/
│   │       ├── health.py           # /api/health
│   │       ├── incidents.py        # /api/incidents*
│   │       └── memory.py           # /api/memory/*
│   ├── models/
│   │   └── incident.py             # Pydantic schemas
│   ├── db/
│   │   └── sqlite_store.py         # Local SQLite persistence & idempotency ledger
│   ├── services/
│   │   ├── evidence_extractor.py   # Multi-domain observed evidence & gap extraction
│   │   ├── incident_service.py     # Incident lifecycle, feedback, and analysis orchestration
│   │   ├── groq_service.py         # Official groq SDK structured triage service
│   │   └── hindsight_service.py    # Official hindsight-client SDK service
│   └── data/
│       └── synthetic_incidents.py  # Realistic synthetic SRE incident seed data
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── styles.css
│   └── js/
│       └── app.js
├── tests/
│   ├── test_hindsight_integration.py  # Isolated Hindsight retain/recall/reflect & persistence tests
│   ├── test_groq_integration.py       # Groq error-handling, cold-start, and memory-enabled tests
│   ├── test_phase4_engine.py          # Phase 4 6-category, Reflect & misleading-memory tests
│   └── test_phase5_learning.py        # Phase 5 feedback, SQLite restart & end-to-end learning tests
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Quick Start

1. **Create and activate a virtual environment**:
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables**:
   ```bash
   cp .env.example .env
   ```

## Setting Up Groq LLM (Phase 3)

Never hardcode API keys or commit `.env` to Git.

1. Sign in to [https://console.groq.com/keys](https://console.groq.com/keys) and create a free-tier API key.
2. Add these variables to your local `.env` file:
   ```ini
   GROQ_API_KEY=gsk_your_api_key_here
   GROQ_MODEL=openai/gpt-oss-20b
   GROQ_TIMEOUT_SECONDS=30
   ```
   - `GROQ_MODEL` is configurable; `openai/gpt-oss-20b` is the default free-tier-compatible model. If a configured model is unavailable on your account, [`GroqService`](app/services/groq_service.py) safely resolves an available free-tier chat model from your account's model list.
   - AI-generated hypotheses are strictly labeled `ai_hypothesis_unverified` and never overwrite `engineer_verified_root_cause` or auto-execute remediations.

## Setting Up Hindsight Persistent Memory (Phase 2)

Choose one of the two deployment options below:

### Option A: Hindsight Cloud (Free Starter Tier / No Docker Required)
1. Sign up or sign in at [https://ui.hindsight.ai](https://ui.hindsight.ai).
2. Generate an API key (`hs_...`) and add to `.env`:
   ```ini
   HINDSIGHT_BASE_URL=https://api.hindsight.ai
   HINDSIGHT_API_KEY=hs_your_api_key_here
   HINDSIGHT_BANK_ID=opsmind-incidents
   ```

### Option B: Self-Hosted Local Hindsight (Docker)
```bash
docker run --rm -it -p 8888:8888 -p 9999:9999 \
  -e HINDSIGHT_API_LLM_API_KEY=your_llm_key \
  -v hindsight-data:/home/hindsight/.pg0 \
  ghcr.io/vectorize-io/hindsight:latest
```
Then set in `.env`:
```ini
HINDSIGHT_BASE_URL=http://localhost:8888
HINDSIGHT_API_KEY=
HINDSIGHT_BANK_ID=opsmind-incidents
```

## Running the Application

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

- Dashboard: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- Swagger API Docs: [http://127.0.0.1:8000/api/docs](http://127.0.0.1:8000/api/docs)

## Running Integration Tests

- **Hindsight persistent memory suite** (uses an isolated `opsmind-incidents-test-*` bank):
  ```bash
  python tests/test_hindsight_integration.py
  ```
- **Groq LLM + memory-grounded analysis suite** (error handling, cold-start vs memory-enabled):
  ```bash
  python tests/test_groq_integration.py
  ```
- **Phase 4 advanced analysis suite** (all 6 synthetic categories, Reflect `based_on_count`, misleading-memory safety):
  ```bash
  python tests/test_phase4_engine.py
  ```
- **Phase 5 feedback & persistent learning suite** (isolated temp SQLite + isolated Hindsight bank):
  ```bash
  python tests/test_phase5_learning.py
  ```
- **Phase 7 security, RBAC, Analytics & Runbooks suite** (isolated temp SQLite, auth/RBAC, rate-limits, secret scan):
  ```bash
  python tests/test_phase7_security_and_apis.py
  ```

## Authentication, Security & Rate Limiting (Phase 7)

- **Role-Based Access Control (RBAC)**:
  - `POST /api/auth/login` issues HMAC-SHA256 signed Bearer tokens for roles `viewer`, `sre`, and `admin` using `OPSMIND_VIEWER_PASSCODE`, `OPSMIND_SRE_PASSCODE`, and `OPSMIND_ADMIN_PASSCODE` (non-production fallback dev passcodes: `viewer-dev`, `sre-dev`, `admin-dev`; production mode `APP_ENV=production` fails closed unless passcodes and `OPSMIND_AUTH_SECRET` are explicitly configured).
  - Protected write operations requiring `sre` or `admin` Bearer authentication:
    - `PATCH /api/incidents/{incident_id}/lifecycle`
    - `POST /api/incidents/{incident_id}/feedback`
    - `POST /api/incidents/{incident_id}/feedback/{feedback_id}/retry-retention`
    - `POST /api/memory/retain` (additionally enforces that the target incident exists in SQLite with `lifecycle_stage="verified"` and verified successful feedback, preventing unverified memory bypasses)
    - `POST /api/runbooks` (only permits creation from engineer-verified successful incident resolutions; runbooks are strictly `advisory_only=true`)
- **CORS & HTTP Hardening**:
  - Wildcard `*` CORS is replaced with allowlisted origins via `CORS_ALLOWED_ORIGINS`.
  - Security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy`) and sliding-window rate limits (`RATE_LIMIT_REQUESTS_PER_MINUTE=120`, `RATE_LIMIT_ANALYZE_PER_MINUTE=15`) are applied across `/api/*` (`/api/health` is exempt for container probes).

## Docker & Free-Tier Deployment Preparation (Phase 7)

Build and run locally with persistent SQLite storage mounted to `/app/data`:

```bash
docker build -t opsmind-ai .
docker run --rm -p 8000:8000 \
  --env-file .env \
  -v opsmind-sqlite-data:/app/data \
  opsmind-ai
```

### Free-Tier Hosting Assessment

- **Render (Free Web Service)**: Supports Dockerfile builds and `/api/health` checks, but free instances sleep on inactivity and **do not include persistent disk** (free tier ephemeral filesystem resets SQLite on redeploy unless paired with an external database or paid disk).
- **Fly.io (Free Trial / Low-Usage Micro-VMs + Volumes)**: Supports Dockerfile deployment plus small persistent volumes (needed for `/app/data/opsmind.db`), though credit card verification may be required and free allowances depend on current trial/hobby limits.
- **Hugging Face Spaces (Docker Space — 16GB RAM CPU Basic Free Tier)**: Supports custom `Dockerfile` (set `APP_PORT=7860` / `PORT=7860`), zero sleep billing surprises on CPU Basic, and integrates directly with external Hindsight Cloud + Groq APIs; note that persistent storage on free Spaces resets on rebuild unless Space Persistent Storage (paid) or external DB is added.
- **Recommended MVP Setup**: Host the Docker container on **Render or Hugging Face Docker Space** with **Hindsight Cloud** (free starter tier) and **Groq Free Tier**, mounting persistent storage when moving beyond demo/ephemeral SQLite.
