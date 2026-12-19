# Siftrole | Intelligent Tech Career Platform & ATS Pipeline

### 🌐 Live Production Deployments
- 🚀 **Candidate Web App**: [https://siftrole-user.vercel.app](https://siftrole-user.vercel.app)
- 🛡️ **Admin Operations Console**: [https://siftrole-admin.vercel.app](https://siftrole-admin.vercel.app)

Siftrole connects university students, early-career engineers, and builders directly with verified tech roles extracted from official ATS feeds (Greenhouse, Lever, Ashby, SmartRecruiters) and verified recruiter contacts.

---

## 🏛️ Architecture Overview

This monorepo contains three independent services backed by a unified **Neon PostgreSQL** database (with `pgvector` extension) managed via **Prisma**:

| Component | Tech Stack | Port (Local) | Hosting | Primary Responsibility |
| :--- | :--- | :---: | :---: | :--- |
| **`client/`** | Next.js 16 (App Router), React 19, Tailwind CSS v4, Prisma 6 | `:3000` | Vercel | Public job board, PDF resume parser & role matcher, Sift AI Career Copilot, HR cold-email outreach, student dashboard, newsletter & payments. |
| **`admin/`** | Next.js 16 (App Router), React 19, Tailwind CSS v4, Prisma 6 | `:3001` | Vercel | Protected operations console, Admin AI Copilot, ATS sync & 1-by-1 AI extraction queue, company discovery & verification, analytics, newsletter broadcasts. |
| **`server/`** | Node.js, Express 4, JWT, Nodemailer / Resend | `:4000` | Render | Microservice APIs, JWT authentication, candidate profiles, automated scraper cron scheduler, custom rate limiting, email delivery. |

---

## ✨ Key Features

### 1. Candidate Web App (`client/`)
- **Verified Job Board (`/jobs`, `/jobs/[id]`)**: Browse and filter active tech roles with structured job detail modals, company logos, and direct apply links.
- **Resume Parser & Job Matcher (`/api/resume/parse`, `/api/match`)**: Upload PDF resumes (`pdf-parse` / `unpdf`) to extract skills and match against active listings.
- **Sift AI Career Copilot (`SiftAiChat` / `/api/ai/chat`)**: Sandboxed career assistant providing verified role recommendations and resume-aware guidance with prompt-injection defenses.
- **Direct Recruiter Outreach (`/cold-email`, `/api/hr-contacts`, `/api/ai/cold-email`)**: Browse verified HR/recruiter contacts, generate tailored AI cold emails, and track mailed outreach.
- **Student Dashboard (`/dashboard`, `/api/applications`, `/api/profile`)**: Track application statuses (`SAVED`, `APPLIED`, `INTERVIEWING`, `OFFER`, `REJECTED`) and manage candidate profile details.
- **Newsletter & Alerts (`/verify-newsletter`, `/api/alerts/dispatch`, `/api/contact`)**: OTP-verified newsletter subscriptions and feedback/contact notifications via Resend.

### 2. Admin Operations Console (`admin/`)
- **Protected Access (`/login`, `middleware.ts`)**: Guarded by `ADMIN_SECRET` session authentication.
- **Admin AI Copilot (`AdminAiAgentView` / `/api/ai/chat`)**: Operations assistant grounded with live database metrics (`listings`, `companies`, `users`, extraction logs).
- **ATS Sync & Throttled AI Extraction (`/api/sync`, `/api/extract`, `/api/ai/refine-listing`)**: Pulls roles from official ATS boards and processes descriptions 1-by-1 to respect AI rate limits while routing listings through a strict review/approval queue.
- **Company Discovery & Verification (`/api/companies`, `/api/companies/discover`, `/api/ai/verify-company`)**: Discover career pages and verify ATS identifiers with AI assistance.
- **Analytics, Users & Broadcasts (`/api/analytics`, `/api/users`, `/api/newsletter`)**: Monitor platform metrics, manage users, and send newsletter broadcasts.

### 3. Express API Backend (`server/`)
- **Core Routes**: `/api/auth`, `/api/listings`, `/api/admin` (JWT + admin role protected), `/api/newsletter`, `/api/profile` (`/api/user/profile`, `/api/student-profile`), `/api/notifications`, and `/api/roles`.
- **Automated Scraper Cron (`src/scraperCron.js`)**: Scheduled background ingestion initialized on server startup.
- **Zero-Downtime Reliability (`src/index.js`)**:
  - `uncaughtException` and `unhandledRejection` process-level shielding.
  - Custom rate limiters (`generalApiLimiter`, `authLimiter`) with `/health` and `/api/health` exempted.
  - Graceful `SIGTERM` / `SIGINT` connection draining.

---

## 🤖 ATS Pipeline & Multi-Key AI Failover

### Supported ATS Integrations
- **Greenhouse** (`greenhouse.ts`)
- **Lever** (`lever.ts`)
- **Ashby** (`ashby.ts`)
- **SmartRecruiters** (`smartrecruiters.ts`)
- *(Database schema also supports `WORKDAY` and `MANUAL` sources with hash-based deduplication via `dedup.ts`.)*

### Multi-Provider LLM Cascade
Both AI systems use automatic failover across multiple API keys and providers on timeouts, HTTP `429` rate limits, or `5xx` errors:
- **Client Cascade (`client/src/lib/ai/llmCascade.ts`)**:
  1. **Google Gemini**: `gemini-1.5-flash`, `gemini-2.0-flash` (`GEMINI_API_KEY_1..4`, `GEMINI_API_KEY`, `GOOGLE_API_KEY`)
  2. **Groq**: `openai/gpt-oss-120b`, `qwen/qwen3.8-27b` (`GROQ_API_KEY_1..5`, `GROQ_API_KEYS`, `GROQ_API_KEY`, `AI_API_KEY`)
  3. **OpenAI**: `gpt-4o-mini` (`OPENAI_API_KEY_1..2`, `OPENAI_API_KEY`)
  4. **OpenRouter**: `meta-llama/llama-3.3-70b-instruct` (`OPENROUTER_API_KEY`)
- **Admin AI (`admin/src/app/api/ai/chat/route.ts`)**: Cycles through Groq (`qwen/qwen3.8-27b`, `openai/gpt-oss-120b`) and Gemini keys.

---

## 🗄️ Database Schema (Prisma + PostgreSQL)

Defined in [`client/prisma/schema.prisma`](client/prisma/schema.prisma) with `pgvector` enabled:
- **`User`**: Student/Admin accounts, skills, resume metadata, preferences, and role (`STUDENT`, `ADMIN`).
- **`Company`**: Tracked companies with `career_page_url`, `ats_type`, `ats_identifier`, and verification flag.
- **`Listing`**: Normalized job postings with `skills_required`, `stipend_or_salary`, `deadline`, `raw_jd_hash`, and `normalized_key`.
- **`Application`**: Candidate job tracking with `ApplicationStatus` (`SAVED`, `APPLIED`, `INTERVIEWING`, `OFFER`, `REJECTED`).
- **`HrContact`**: Verified recruiter directory for cold-email outreach.
- **`ChatSession` & `ChatMessage`**: Persistent AI conversation history.
- **`ExtractionLog`**: Audit trail of AI JD extractions, models used, and token usage.
- **`AnalyticsEvent` & `DailyMetric`**: Platform interaction telemetry and daily aggregated metrics.

---

## 📁 Repository Structure

```text
Siftrole/
├── .github/workflows/
│   ├── ci.yml              # TypeScript, Next.js build & server syntax CI
│   └── keep-alive.yml      # 14-minute scheduled health check pings
├── admin/                  # Next.js 16 Admin Operations Console (:3001)
├── client/                 # Next.js 16 Candidate Web App (:3000) & Prisma schema
├── server/                 # Node.js / Express Backend API (:4000)
├── DEPLOYMENT.md           # Detailed production deployment & uptime guide
├── render.yaml             # Render blueprint for siftrole-server
└── package.json            # Root monorepo convenience scripts
```

---

## 🚀 Quick Start (Local Development)

### 1. Install Dependencies
```bash
# Root
npm install

# Sub-services
cd client && npm install
cd ../admin && npm install
cd ../server && npm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env` in each service directory:
```bash
cp client/.env.example client/.env
cp admin/.env.example admin/.env
cp server/.env.example server/.env
```
Fill in your `DATABASE_URL` / `DATABASE_URL_POOLED` (Neon PostgreSQL), `ADMIN_SECRET`, Groq/Gemini API keys, and Resend credentials.

### 3. Generate Prisma Client & Seed Database
```bash
cd client && npx prisma generate && npm run db:seed
cd ../admin && npx prisma generate
```

### 4. Run Development Servers
From the root directory:
```bash
# Terminal 1: Client (:3000)
npm run dev:client

# Terminal 2: Admin Dashboard (:3001)
npm run dev:admin

# Terminal 3: Express Backend (:4000)
npm run dev:server
```

### 5. Run Tests & Checks
```bash
# Client unit tests (dedup, schema, adapters)
cd client && npm test

# Type-check & production build
npm run build:client
npm run build:admin
```

---

## 🚢 Deployment & CI/CD

See [`DEPLOYMENT.md`](DEPLOYMENT.md) for the complete step-by-step production setup.

- **Vercel (`client/` & `admin/`)**: Set Root Directory to `client` or `admin` respectively, Build Command `next build` (`prisma generate` runs automatically via `postinstall`), and configure environment variables from each `.env.example`.
- **Render (`server/`)**: Uses [`render.yaml`](render.yaml) (`rootDir: server`, `npm install`, `npm start`, health check `/health`).
- **Continuous Integration ([`.github/workflows/ci.yml`](.github/workflows/ci.yml))**: Runs `node --check src/index.js` on `server/`, plus `npx tsc --noEmit` and `npm run build` on both `client/` and `admin/` on every push/PR to `main`.
- **Keep-Alive Automation ([`.github/workflows/keep-alive.yml`](.github/workflows/keep-alive.yml))**: Pings `/api/health` across all three services every 14 minutes to prevent free-tier cold starts. Configure `CLIENT_URL`, `ADMIN_URL`, and `SERVER_URL` in **GitHub Settings ➔ Secrets and variables ➔ Actions**.

---

## 🔒 Security Best Practices

- Never commit `.env` or `.env.local` files to Git; all secret files are excluded in `.gitignore`.
- Admin routes are protected by `ADMIN_SECRET` session middleware (`admin/src/middleware.ts`) and JWT + role checks (`server/src/index.js`).
- Custom rate limiting (`server/src/middleware/rateLimiter.js`) protects API and auth endpoints while keeping health-check routes accessible for uptime monitors.
