<div align="center">

# VanyaAI

**Evidence-Grounded AI Wildlife Companion & Bilingual Voice Guide for Curious Kids and Parents**

[![Python](https://img.shields.io/badge/Python-3.12%2B-064E3B?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.1%2B-047857?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-StateGraph-064E3B?style=for-the-badge)](https://langchain-ai.github.io/langgraph/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-Vision%20%26%20Chat-047857?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-064E3B?style=for-the-badge&logo=postgresql&logoColor=white)](https://neon.tech/)
[![Razorpay](https://img.shields.io/badge/Razorpay-Test%20Mode-F4B740?style=for-the-badge&logo=razorpay&logoColor=172B25)](https://razorpay.com/)
[![Tests](https://img.shields.io/badge/Tests-186%20Passing-047857?style=for-the-badge)](#automated-test-suite)

<h3>
  <a href="https://vanyaai.onrender.com">Live Demo: https://vanyaai.onrender.com</a>
</h3>

</div>

---

## Quick Demo Access & Razorpay Test Mode

Recruiters and evaluators can explore the complete workflow live at **[https://vanyaai.onrender.com](https://vanyaai.onrender.com)**:

1. **Instant Signup Bonus:** Register any account at `/transactions/register/` to receive **5 Free Discovery Credits** immediately.
2. **Identify & Ask Out Loud:** Upload a zoo or wildlife photograph at `/predict/`, inspect the verified GBIF + MediaWiki dossier, and converse via text or **English (`en-IN`) / Hindi (`hi-IN`)** voice in the floating assistant.
3. **Test Wallet Top-Up (Razorpay Test Mode):** No real money is ever charged (`RAZORPAY_MODE=test`). Use official sandbox credentials inside the Razorpay checkout modal on `/transactions/recharge/`:
   - **Test Card:** `4111 1111 1111 1111` (any future expiry, CVV `123`)
   - **Test UPI ID:** `success@razorpay`
   - **Test OTP:** `123456`

---

## Why VanyaAI?

When children visit a zoo, safari, botanical park, or spot wildlife outdoors, they ask nonstop questions — *"Why does a tiger have stripes?"*, *"What does this bird eat?"*, *"Is it dangerous?"* — and parents rarely have accurate, kid-friendly scientific answers on the spot. Generic chatbots often hallucinate taxonomy or conservation status without checking real biological records.

**VanyaAI turns every zoo trip into an evidence-grounded discovery adventure.** Parents or kids snap a photo on their phone, verify the species against **GBIF** and **MediaWiki**, and ask follow-up questions out loud in **English or Hindi** using a hands-free voice guide backed by verifiable sources and an atomic credit wallet.

---

## Architecture & Agentic Pipeline

VanyaAI executes a deterministic safety, vision, and tool-grounded reasoning pipeline inside a single cohesive Django monolith:

```mermaid
flowchart LR
    U["Photo Upload"] --> P["Pillow Safety Check"]
    P --> G["Gemini Vision Structured Output"]
    G --> L["LangGraph StateGraph"]
    L --> T1["GBIF Taxonomy API"]
    L --> T2["MediaWiki Summary API"]
    T1 --> L
    T2 --> L
    L --> D["Grounded Species Dossier"]
    D --> A["Bilingual EN/HI Floating Assistant"]
    D --> W["Atomic F() Credit Wallet & Audit Ledger"]
```

---

## Engineering & Security Highlights

- **Zero-Hallucination Grounding:** Cyclic LangGraph `StateGraph` (`agent_node` -> `ControlledToolNode`) backed by live read-only **GBIF Species API** and **MediaWiki** tools with strict `httpx` timeouts (`10s` per tool call, `30s` per Gemini request), duplicate-call prevention, and hard execution caps (max `3` tool calls, max `5` iterations, `recursion_limit=10`).
- **Cryptographic Payment & Concurrency Safety:** Server-side Razorpay **HMAC-SHA256** signature verification (`verify_payment_signature`) paired with remote REST payment capture checks (`client.payment.fetch()`), `transaction.atomic()` locking, conditional Django ORM `F()` updates to eliminate race conditions and negative balances, plus checkout and webhook (`event_id`) replay idempotency.
- **Interactive UX Without Heavy JS Frameworks:** Built with server-rendered Django Templates, Bootstrap 5.3.3, and custom **interact.js** (`1.10.27`) window management — enabling desktop users to dock, undock, drag, resize, minimize, or maximize the assistant panel with `localStorage` persistence (`vanyaai_assistant_prefs`) and automatic offcanvas fallback on mobile (`< 992px`).
- **Zero-Cost Bilingual Voice Interface:** Native Web Speech API (`SpeechRecognition` / `SpeechSynthesis`) supporting **English (`en-IN`)** and **Hindi (`hi-IN`)** voice input, automatic Devanagari voice detection, adjustable playback rates (`0.75x`–`1.5x`), auto-read toggle, and mic/TTS collision guards.
- **Observability & Admin Analytics:** **Django Unfold** management portal powered by PostgreSQL ORM aggregations (`Count`, `Sum`, `TruncDate`), live date-horizon filters (`7d`, `30d`, `all`), batch credit grant actions, and **5 Chart.js visualizations** with separated Razorpay sandbox totals.
- **Quality Assurance:** **186 automated tests** across `animal` (`129` tests) and `transactions` (`57` tests) covering Vision/LangGraph pipelines, Pillow image bomb validation, Razorpay HMAC verification, replay attacks, cross-user 404 isolation, and analytics zero-division edge cases.

---

## Technology Stack

| Layer | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Backend Framework** | Django | `>=5.1.0` | MVT web application, ORM, Auth, CSRF, Admin |
| **Database** | PostgreSQL (Neon) | `psycopg[binary]>=3.2.0` | ACID relational persistence & ORM analytics (`dj-database-url`) |
| **Admin Dashboard** | Django Unfold + Chart.js | `>=0.110.0` | Modern analytics portal, KPIs, and credit audit controls |
| **Multimodal Vision** | Google Gemini Vision | `langchain-google-genai>=2.0.0` | Species classification & Pydantic structured field extraction |
| **Agentic Orchestration** | LangGraph | `langgraph>=0.2.0` | Cyclic `StateGraph` with controlled GBIF & MediaWiki tool calls |
| **Payment Gateway** | Razorpay SDK & `checkout.js` | `razorpay>=1.4.0` | Order creation, HMAC verification, webhooks & Test Mode checkout |
| **Window Management** | interact.js | `1.10.27` | Draggable, resizable, dockable desktop AI assistant window |
| **Image Validation** | Pillow (PIL) | `>=10.0.0` | Format verification, MIME checks & decompression-bomb defense |
| **HTTP & Markdown** | HTTPX & markdown-it-py | `>=0.28.0` / `>=3.0.0` | Resilient external API timeouts & XSS-safe dossier rendering |
| **Frontend UI** | Bootstrap & Bootstrap Icons | `5.3.3` / `1.13.2` | Responsive layout, unified nature palette & zero-emoji iconography |
| **Production Serving** | Gunicorn & WhiteNoise | Latest | WSGI application server & compressed static asset delivery |

---

## Screenshots

> Add captured screenshots inside `docs/screenshots/` and link them below:

| Home & Discovery Showcase | Grounded Wildlife Dossier & Floating Voice Guide |
| :---: | :---: |
| *Placeholder: `![VanyaAI Home](docs/screenshots/home.png)`* | *Placeholder: `![Wildlife Dossier](docs/screenshots/dossier.png)`* |

| Bilingual Hindi/English Assistant (Mobile / Floating) | Razorpay Test Mode Wallet Checkout |
| :---: | :---: |
| *Placeholder: `![Bilingual Voice Assistant](docs/screenshots/voice-assistant.png)`* | *Placeholder: `![Razorpay Checkout](docs/screenshots/wallet-checkout.png)`* |

| Django Unfold Admin Analytics Dashboard | Signup & Onboarding |
| :---: | :---: |
| *Placeholder: `![Unfold Analytics](docs/screenshots/admin-analytics.png)`* | *Placeholder: `![Signup Page](docs/screenshots/register.png)`* |

---

## Local Setup & Installation

### 1. Create Virtual Environment & Install Dependencies
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configure Environment Variables
```powershell
Copy-Item .env.example .env
```

Update `.env` with your Neon PostgreSQL `DATABASE_URL`, Google AI Studio key, and Razorpay Test Mode credentials:

```ini
DJANGO_ENV=development
SECRET_KEY=django-insecure-local-development-only
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
CSRF_TRUSTED_ORIGINS=

# Required in development & production (Neon PostgreSQL)
DATABASE_URL=postgresql://USER:PASSWORD@ep-xxxx.region.aws.neon.tech/neondb?sslmode=require

# Google Gemini Vision & LangGraph Chat
GOOGLE_API_KEY=your_google_api_key_here
GEMINI_MODEL=gemini-2.5-flash
GEMINI_TIMEOUT_SECONDS=30

# Razorpay Sandbox Test Mode
RAZORPAY_KEY_ID=rzp_test_your_test_key_here
RAZORPAY_KEY_SECRET=your_test_secret_here
RAZORPAY_WEBHOOK_SECRET=your_webhook_secret_here
RAZORPAY_MODE=test
```

### 3. Migrate & Launch Locally
```powershell
python manage.py makemigrations --check --dry-run
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Default credit packages (`Starter ₹49 / 50 credits`, `Explorer ₹99 / 120 credits`, `Wildlife Pro ₹199 / 300 credits`) are automatically seeded by database migration.

> **Mobile Voice Testing (LAN / HTTPS):** Modern mobile browsers require HTTPS (or `localhost`) for Web Speech API microphone access. Use `ngrok http 8000` and add the generated `https://your-vanyaai-demo.ngrok-free.app` domain to `ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS` in `.env`.

---

## Render Deployment Guide

VanyaAI is deployed at **[https://vanyaai.onrender.com](https://vanyaai.onrender.com)** using **Render Web Service + Neon PostgreSQL + WhiteNoise**.

### Service Commands
```text
Build Command:     bash build.sh
Start Command:     bash start.sh
Health Check Path: /health/
```

- `build.sh` installs `requirements.txt` and runs `DJANGO_ENV=build DEBUG=False python manage.py collectstatic --noinput` cleanly before disks mount.
- `start.sh` validates `DATABASE_URL` and writable `DATA_DIR` (`STORAGE_MODE=ephemeral` at `/tmp/vanyaai` or `STORAGE_MODE=persistent` at `/var/data`), applies `python manage.py migrate --noinput`, and starts the Gunicorn WSGI server.

### Required Render Environment Variables
```text
DJANGO_ENV=production
DEBUG=False
SECRET_KEY=<strong random secret, 50+ characters>
DATABASE_URL=postgresql://USER:PASSWORD@ep-xxxx.region.aws.neon.tech/neondb?sslmode=require
STORAGE_MODE=ephemeral
DATA_DIR=/tmp/vanyaai
MEDIA_ROOT=/tmp/vanyaai/media
ALLOWED_HOSTS=vanyaai.onrender.com
CSRF_TRUSTED_ORIGINS=https://vanyaai.onrender.com
GOOGLE_API_KEY=<Google Gemini API key>
RAZORPAY_KEY_ID=<Razorpay test key ID>
RAZORPAY_KEY_SECRET=<Razorpay test key secret>
RAZORPAY_WEBHOOK_SECRET=<Razorpay webhook secret>
RAZORPAY_MODE=test
```

> Switch `STORAGE_MODE=persistent`, `DATA_DIR=/var/data`, and `MEDIA_ROOT=/var/data/media` when attaching a paid Render Persistent Disk for uploaded species images.

---

## Automated Test Suite

Run Django system verification and the full test suite (`186` tests total):

```powershell
# Run Django deployment & migration integrity checks
python manage.py check
python manage.py makemigrations --check --dry-run

# Run full test suite (186 tests across animal & transactions)
python manage.py test --verbosity=1

# Run per-app suites
python manage.py test animal       # 129 tests: Vision, LangGraph, Pillow safety, History, Voice UI
python manage.py test transactions # 57 tests: Auth, Atomic Wallet, Razorpay HMAC, Webhooks, Analytics
```

> **Offline SQLite Build Mode (Optional):** When running tests without network access to Neon PostgreSQL, set `$env:DJANGO_ENV='build'; $env:DATABASE_URL=' '` (PowerShell) and run `python manage.py collectstatic --noinput` before `python manage.py test`.

---

## Additional Engineering Docs

- [`docs/PROJECT_ARCHITECTURE.md`](docs/PROJECT_ARCHITECTURE.md) — System architecture & internal module layout
- [`docs/LANGGRAPH_ARCHITECTURE.md`](docs/LANGGRAPH_ARCHITECTURE.md) — Cyclic `StateGraph` nodes, tool limits & memory bounds
- [`docs/DATABASE_DESIGN.md`](docs/DATABASE_DESIGN.md) — Schema & atomic `F()` concurrency guarantees
- [`docs/API_DOCUMENTATION.md`](docs/API_DOCUMENTATION.md) — Endpoints, payloads & webhook contracts
- [`docs/TESTING.md`](docs/TESTING.md) — Automated verification matrix
