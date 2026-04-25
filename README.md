# HireBlind — Backend

> **Bias-free AI resume screening.** Node.js/Express REST API backed by PostgreSQL (Neon), with a hybrid PII-stripping engine and a three-tier AI scoring pipeline.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database Schema](#database-schema)
- [API Reference](#api-reference)
- [Services](#services)
- [Authentication](#authentication)
- [AI Backends](#ai-backends)
- [Deployment](#deployment)

---

## Overview

The HireBlind backend implements a three-step screening pipeline:

1. **Parse** — Accepts bulk PDF/DOCX resume uploads and extracts raw text.
2. **Anonymise** — Strips all PII (names, emails, phones, addresses, DOBs, URLs, gender, nationality) using a hybrid regex + optional LLM pass, so no identity signals reach the scorer.
3. **Score** — Sends the anonymised text to an AI backend (Gemini Flash → Ollama → keyword mock) and returns candidates ranked 1–N with a score, reasoning, strengths, gaps, and confidence.

Every action is written to an immutable audit log that powers EU AI Act Article 13 compliance reports.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js ≥ 16 |
| Framework | Express 4 |
| Database | PostgreSQL via `pg` (hosted on Neon) |
| Auth | JWT (`jsonwebtoken`) + bcrypt (`bcryptjs`) |
| File Parsing | `pdf-parse`, `docx` |
| AI — Cloud | Google Gemini 2.0 Flash (via OpenAI-compat API) |
| AI — Local | Ollama (`llama3`) via `openai` SDK pointed at `localhost:11434` |
| Email | Nodemailer (SMTP) |
| File Upload | Multer (memory storage) |
| Dev | Nodemon, Jest |
| Deploy | Render (`render.yaml` included) |

---

## Project Structure

```
backend/
├── server.js               # Entry point — Express app, middleware, route mounting
├── config/
│   ├── db.js               # PostgreSQL pool + query helper with slow-query logging
│   └── seed.js             # One-time script: creates tables + seeds demo users
├── middleware/
│   └── auth.js             # JWT auth: authenticateToken, requireAdmin, signToken
├── routes/
│   ├── auth.js             # /api/auth  — register, login, verify, set-job-description
│   ├── resumes.js          # /api/resumes — bulk upload (PDF/DOCX), parse, store
│   ├── screening.js        # /api/screening — anonymise, score, override, get results
│   └── audit.js            # /api/audit — logs, compliance report, override flags
├── services/
│   ├── piiService.js       # Hybrid PII stripper (regex-first + optional Ollama)
│   ├── scoringService.js   # AI scorer (Gemini → Ollama → keyword mock fallback)
│   └── resumeParser.js     # PDF + DOCX text extraction
└── utils/
    └── emailService.js     # Nodemailer — sends session ID to recruiter
```

---

## Getting Started

### Prerequisites

- Node.js ≥ 16
- A [Neon](https://neon.tech) PostgreSQL database (free tier works)
- A Google Gemini API key (free at [aistudio.google.com](https://aistudio.google.com)) — or skip for local Ollama

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
# then fill in the values — see Environment Variables below
```

### 3. Create tables and seed demo users

```bash
node config/seed.js
```

This creates the `users`, `screening_sessions`, and `audit_log` tables and inserts three demo accounts:

| Email | Password | Role |
|---|---|---|
| `admin@hireblind.com` | `admin123` | admin |
| `recruiter@hireblind.com` | `recruiter123` | recruiter |

### 4. Start the server

```bash
# Development (auto-reload)
npm run dev

# Production
npm start
```

Server runs on `http://localhost:5000` by default.

### 5. Health check

```
GET /health
```

Returns database connectivity status and server timestamp.

---

## Environment Variables

Create a `.env` file in the `backend/` directory:

```env
# ── Required ─────────────────────────────────────────────
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
JWT_SECRET=your-long-random-secret-here

# ── AI Scoring ───────────────────────────────────────────
GEMINI_API_KEY=your-gemini-api-key          # Primary scorer (fast, cloud)
SCORING_BACKEND=gemini                       # gemini | ollama | mock

# ── PII (optional Ollama enhancement) ────────────────────
OLLAMA_PII=false                             # Set to "true" to enable LLM PII pass
OLLAMA_MODEL=llama3                          # Model name for Ollama

# ── Email (optional) ─────────────────────────────────────
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@gmail.com
SMTP_PASS=your-app-password
EMAIL_FROM=HireBlind <noreply@hireblind.com>

# ── Server ───────────────────────────────────────────────
PORT=5000
NODE_ENV=development
```

---

## Database Schema

Three tables, created by `config/seed.js`:

```sql
-- User accounts (Admin + Recruiter)
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role          VARCHAR(20)  NOT NULL CHECK (role IN ('admin', 'recruiter')),
  created_at    TIMESTAMPTZ  DEFAULT NOW()
);

-- One row per hiring session
CREATE TABLE screening_sessions (
  id                   VARCHAR(64)  PRIMARY KEY,
  admin_id             UUID         REFERENCES users(id) ON DELETE SET NULL,
  job_title            VARCHAR(500),
  job_description      TEXT,
  resumes              JSONB        DEFAULT '[]',   -- raw parsed resumes
  anonymised_resumes   JSONB        DEFAULT '[]',   -- PII-stripped resumes
  scored_candidates    JSONB        DEFAULT '[]',   -- ranked + scored results
  status               VARCHAR(50)  DEFAULT 'active',
  created_at           TIMESTAMPTZ  DEFAULT NOW(),
  updated_at           TIMESTAMPTZ  DEFAULT NOW()
);

-- Immutable audit trail
CREATE TABLE audit_log (
  id         SERIAL       PRIMARY KEY,
  action     VARCHAR(100) NOT NULL,  -- resumes_uploaded | pii_anonymisation | candidates_scored | ranking_override
  user_id    UUID         REFERENCES users(id) ON DELETE SET NULL,
  session_id VARCHAR(64),
  details    JSONB        DEFAULT '{}',
  timestamp  TIMESTAMPTZ  DEFAULT NOW()
);
```

> **Why JSONB for resumes?** Each resume's anonymised output varies in shape — some have 2 PII fields removed, some 12. JSONB avoids over-engineering a separate normalised table per field type while keeping the data queryable.

---

## API Reference

All protected routes require: `Authorization: Bearer <token>`

### Auth — `/api/auth`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/register` | None | Create a new user account |
| `POST` | `/login` | None | Authenticate, receive JWT |
| `GET` | `/verify` | Required | Validate token, return user info |
| `POST` | `/set-job-description` | Admin only | Create/update a screening session with job details; optionally emails recruiter |

#### POST `/api/auth/login`
```json
// Request
{ "email": "admin@hireblind.com", "password": "admin123" }

// Response
{
  "uid": "uuid",
  "email": "admin@hireblind.com",
  "role": "admin",
  "token": "eyJ...",
  "message": "Login successful"
}
```

#### POST `/api/auth/set-job-description`
```json
// Request
{
  "jobTitle": "Senior Software Engineer",
  "jobDescription": "We are looking for...",
  "recruiterEmail": "recruiter@company.com"   // optional, triggers email
}

// Response
{ "sessionId": "1745123456789", "message": "Job description saved" }
```

---

### Resumes — `/api/resumes`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/upload` | Required | Upload 5+ PDF/DOCX resumes (multipart/form-data). Min 5 files enforced. Max 10 MB per file. |
| `GET` | `/:sessionId` | Required | Retrieve parsed resumes for a session (text preview only) |

#### POST `/api/resumes/upload`
- Form field: `files` (multiple) + `sessionId`
- Accepted types: `application/pdf`, `.docx`
- Returns parse status per file, text character count

---

### Screening — `/api/screening`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/anonymise` | Required | Strip PII from all resumes in a session |
| `POST` | `/score` | Required | AI-score anonymised candidates against job description |
| `POST` | `/override` | Required | Log a manual ranking override (bias-audited) |
| `GET` | `/:sessionId` | Required | Get full screening results for a session |

#### POST `/api/screening/anonymise`
```json
// Request
{ "sessionId": "1745123456789" }

// Response
{
  "sessionId": "1745123456789",
  "totalProcessed": 10,
  "successCount": 10,
  "anonymisedResumes": [
    { "originalId": "resume_0", "status": "success", "fieldsRemoved": 7 }
  ]
}
```

#### POST `/api/screening/score`
```json
// Request
{ "sessionId": "1745123456789" }

// Response
{
  "sessionId": "1745123456789",
  "totalScored": 10,
  "topFive": [
    {
      "rank": 1,
      "candidateId": "resume_0",
      "score": 8,
      "reasoning": "Strong match on Python and system design...",
      "strengths": ["5 years backend experience", "Kubernetes certified"],
      "gaps": ["No ML experience"],
      "explainabilityTags": ["senior-level", "backend", "cloud"],
      "confidence": 0.91
    }
  ]
}
```

---

### Audit — `/api/audit`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/log` | Required | All audit events for a session |
| `GET` | `/compliance-report` | Required | EU AI Act Article 13 compliance report |
| `POST` | `/override-flag` | Required | Flag a ranking override for bias review |
| `GET` | `/flags` | Required | Get all flagged overrides for a session |

---

## Services

### `piiService.js` — Hybrid PII Stripper

Runs in two passes:

**Pass 1 — Regex (always on, instant):**
Strips 10 categories deterministically:

| Category | Example Match |
|---|---|
| Email | `john.doe@gmail.com` |
| Phone | `+44 7911 123456` |
| LinkedIn URL | `linkedin.com/in/johndoe` |
| GitHub URL | `github.com/johndoe` |
| Twitter/X URL | `twitter.com/johndoe` |
| Generic URL | Any `https://` link |
| Date of Birth | `DOB: 12/05/1990` |
| Address | `42 Main Street, London` |
| Postcode | `SW1A 1AA`, `90210` |
| Gender/Nationality | `Pronouns: he/him` |

**Pass 2 — Ollama (optional, semantic):**
Set `OLLAMA_PII=true` to enable. Feeds the regex-cleaned text to `llama3` for deeper detection of names and contextual PII. Falls back gracefully to regex-only result on timeout or model error.

Also includes a `safeParseJSON` utility with four fallback strategies to handle malformed LLM JSON output.

---

### `scoringService.js` — Three-tier AI Scorer

| Priority | Backend | Latency | Trigger |
|---|---|---|---|
| 1 | **Gemini 2.0 Flash** | ~1–2s | `GEMINI_API_KEY` set |
| 2 | **Ollama (llama3)** | ~45–90s on CPU | Gemini fails or `SCORING_BACKEND=ollama` |
| 3 | **Keyword mock** | Instant | Both AI backends fail |

- Batch concurrency: 5 parallel for Gemini, 3 for Ollama
- Retry logic: 2 retries with exponential backoff per candidate
- Results sorted by score descending

---

### `resumeParser.js` — File Text Extraction

Accepts `Buffer` from Multer memory storage. Supports PDF (`pdf-parse`) and DOCX (`docx`). Normalises whitespace, returns `{ filename, text, textLength, timestamp }` per file.

---

## Authentication

JWT-based, stateless.

```
POST /api/auth/login  →  returns { token }
All protected requests  →  Authorization: Bearer <token>
Token expiry: 24 hours
```

Two composable middleware functions:
- `authenticateToken` — verifies JWT, attaches `req.user = { id, email, role }`
- `requireAdmin` — guards admin-only routes; returns 403 if `role !== 'admin'`

The server exits at startup if `JWT_SECRET` is missing from the environment.

---

## AI Backends

### Using Gemini (recommended for production)

1. Get a free API key at [aistudio.google.com](https://aistudio.google.com)
2. Set `GEMINI_API_KEY=your-key` in `.env`
3. Set `SCORING_BACKEND=gemini`

### Using Ollama (local / offline)

1. Install [Ollama](https://ollama.com)
2. Pull the model: `ollama pull llama3`
3. Set `SCORING_BACKEND=ollama` in `.env`

### Using mock (no AI, for testing)

```env
SCORING_BACKEND=mock
```

Returns keyword-based scores instantly.

---

## Deployment

A `render.yaml` is included for one-click deploy to [Render](https://render.com):

```yaml
services:
  - type: web
    name: hireblind-backend
    env: node
    rootDir: backend
    buildCommand: npm install
    startCommand: node server.js
```

Required environment variables to set in Render dashboard:
- `DATABASE_URL`
- `JWT_SECRET`
- `GEMINI_API_KEY`

After deploying, run the seed script once against your Neon database to create tables and demo users.
