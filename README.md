# Investigator OSINT Assistant

A digital investigation platform that collects, organizes, correlates, and reports **lawfully accessible, publicly available information** across phone numbers, email addresses, usernames, domains, IP addresses, and Android APK files.

---

## Core Architecture

- **Backend:** Python 3.11+, FastAPI, Async SQLAlchemy 2.0, PostgreSQL (`docker-compose.yml`)
- **Collectors:** Modular plugin architecture (`Collector.collect(selector) -> list[Finding]`) with one plugin file per public source, per-source async rate limiting, and `robots.txt` enforcement
- **Correlation & Graph:** NetworkX in-memory graph synchronized with PostgreSQL (`Entity` & `Relation`), cross-selector linking, confidence scoring, cluster detection, and automated pivot suggestions
- **Grounded LLM Reporting:** Anthropic API (`temperature=0.0`) restricted strictly to stored `Finding` records with mandatory `[Finding #<id>]` citations, `"not found"` for missing evidence, and Markdown/PDF export
- **Compliance & Auditability:** Every action (`case.*`, `selector.*`, `collector.*`, `correlation.run`, `pivot.accept`, `report.*`) is logged to `AuditLog` with `case_id` and `user`; API keys live strictly in `.env`
- **Frontend:** React + Vite + Tailwind CSS + Cytoscape.js interactive entity graph

---

## Collectors (Public & Lawful Sources Only)

| Selector | Plugins | Optional `.env` Key |
| :--- | :--- | :--- |
| **Domain** | `domain_dns` (`dnspython`), `domain_rdap` (`rdap.org`), `domain_crtsh` (`crt.sh`), `domain_wayback` (Wayback CDX) | — |
| **IP** | `ip_ipinfo` (`ipinfo.io`), `ip_rdns` (PTR), `ip_shodan`, `ip_abuseipdb` | `IPINFO_TOKEN`, `SHODAN_API_KEY`, `ABUSEIPDB_API_KEY` |
| **Phone** | `phone_libphonenumber` (`phonenumbers`: country, carrier, line type) | — |
| **Email** | `email_mx` (syntax + MX), `email_gravatar`, `email_hibp` (HIBP v3) | `HIBP_API_KEY` |
| **Username** | `username_profiles` (rate-limited, `robots.txt`-compliant public profile checks; low confidence) | — |
| **APK** | `apk_androguard` (hashes, package, permissions, cert fingerprint, extracted domains/IPs/URLs), `apk_virustotal` (hash-only lookup) | `VIRUSTOTAL_API_KEY` |

---

## Setup Instructions

### 1. Environment Configuration
Copy `.env.example` to `.env` at the project root (or inside `backend/.env`):

```bash
cp .env.example .env
```

Fill in `ANTHROPIC_API_KEY` (for LLM summaries) and any optional OSINT keys (`HIBP_API_KEY`, `IPINFO_TOKEN`, `SHODAN_API_KEY`, `ABUSEIPDB_API_KEY`, `VIRUSTOTAL_API_KEY`). Never hardcode keys in source files.

### 2. Start PostgreSQL
```bash
docker compose up -d postgres
```

### 3. Run the Backend
```bash
cd backend
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

pip install -e ".[dev]"
uvicorn app.main:app --reload --port 8000
```

API docs are available at `http://localhost:8000/docs`.

### 4. Run the Frontend
```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api` and `/health` requests to `http://127.0.0.1:8000`.

---

## Running Tests

Backend tests use in-memory SQLite (`aiosqlite`) and mocked HTTP/DNS/LLM transports so they run completely offline:

```bash
cd backend
pytest -v
```

Frontend production build check:

```bash
cd frontend
npm run build
```

---

## Compliance Rules

1. **Public data only:** No login bypass, private-account scraping, CAPTCHA solving, or terms-of-service circumvention.
2. **Respect `robots.txt` & rate limits:** Enforced centrally in `RobotsGuard` and `AsyncRateLimiter`.
3. **Immutable audit trail:** All case actions, selector additions, collector runs, skipped sources, pivot acceptances, and report exports are persisted to `audit_logs`.
4. **Evidence integrity:** Every `Finding` stores `source_name`, `source_url`, UTC `timestamp`, `raw_data`, `sha256_hash`, and `confidence_score`.
