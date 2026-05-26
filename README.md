# IntelliWork — AI-Powered HRMS & Company Knowledge Platform

> A multi-tenant B2B SaaS HRMS for the **Malaysian** market — every signing-up company gets an isolated workspace with employees, leave, attendance, **MY statutory payroll (EPF / SOCSO / EIS / PCB)**, claims, performance, recruitment, onboarding, learning, assets, support tickets, announcements, and an **agentic AI assistant** (OpenAI function-calling + pgvector RAG with citations) that both *answers* from the company's own documents and *takes actions* (leave balance, payslips, claims, tickets) on the user's behalf.

---

## Table of Contents

1. [Business Problem Solved](#1-business-problem-solved)
2. [Stack](#2-stack)
3. [Architecture Overview](#3-architecture-overview)
4. [Repository Structure](#4-repository-structure)
5. [Screenshots](#5-screenshots)
6. [Deployment Approach](#6-deployment-approach)
7. [Notes & Status](#7-notes--status)

---

## 1. Business Problem Solved

HR teams at Malaysian SMEs juggle a long tail of workflows — onboarding new hires, tracking leave & attendance, running payroll with **statutory** contributions, approving claims, managing performance cycles, sourcing candidates, keeping policy documents discoverable, and answering an endless stream of "how many leaves do I have left?" / "where's my payslip?" / "what's the WFH policy?" questions.

Most teams stitch this together from a payroll tool, a leave tracker, a folder of PDFs, a help-desk inbox, and a spreadsheet of candidates. The result is fragmented, hard to audit, and the employees still end up DM'ing HR for basics that the system already knows.

**IntelliWork is one product that delivers all of it:**

- **Multi-tenant by company** — every row carries `company_id`, JWT pins the tenant, and PostgreSQL **Row-Level Security** sits underneath as a safety net.
- **Tenant self-registration + auto-provisioning** — a new company gets roles, MY leave types, holidays, and defaults seeded automatically on signup.
- **MY statutory payroll** — EPF rate tiers, SOCSO/EIS wage ceilings, the progressive PCB schedule with the RM400 rebate, unpaid-leave proration, payslip generation, bank-file CSV, finance approval. Unit-tested.
- **Encrypted PII at the field level** (AES-256-GCM) — IC, bank account, EPF / SOCSO / tax numbers — masked on read unless the caller holds `employee:salary:read`.
- **An agentic AI assistant** that does both halves of the job:
  - **RAG with citations + confidence** over the company's own knowledge base (uploads → chunked → OpenAI embeddings → pgvector HNSW search).
  - **Function-calling tools** scoped to the caller's tenant + employee: `search_knowledge_base`, `get_leave_balance`, `list_my_payslips`, `list_my_claims`, `get_my_attendance`, `list_announcements`, `create_support_ticket`.
  - **Offline fallback** — if `OPENAI_API_KEY` is blank or the call fails, the assistant degrades to deterministic local embeddings, citation-grounded extractive answers, and offline intent routing for actions.
- **AI candidate search** reuses the same embeddings for natural-language search over recruitment CVs.
- **Realtime + multi-channel notifications** — WebSocket bell (`/v1/ws`), browser push, and email through a small Node/nodemailer microservice; queued via Asynq + Redis with inline fallback.
- **Platform super-admin console** — tenants, MRR/ARR/conversion, health, feature flags, trial extend/suspend, plan-based seat limits and feature gating.

The result: one system where HR runs the operation, employees self-serve through the AI assistant, and finance/managers get a single approval surface — instead of bouncing between five tools and a Slack thread.

---

## 2. Stack

### Backend — `backend/`
| Layer | Choice |
| --- | --- |
| Language | **Go 1.26** |
| HTTP framework | **Fiber v2** |
| Database | **PostgreSQL 16** + **pgvector** (HNSW index for RAG / candidate search) |
| Cache / queue broker | **Redis 7** |
| Background jobs | **Asynq** (inline fallback when Redis is absent) |
| Driver | `jackc/pgx/v5` |
| Auth | **JWT** (`golang-jwt/jwt/v5`) — 15-min access + rotating refresh (SHA-256 stored), bcrypt cost 12, 15-min lockout after 5 failed logins |
| Field encryption | **AES-256-GCM** (32-byte key) |
| AI | **OpenAI** (`gpt-4o` default, `gpt-4o-mini` fast) + OpenAI embeddings — offline deterministic embeddings as fallback |
| PDF extraction | `ledongthuc/pdf` (CV ingest) |
| Realtime | `gofiber/contrib/websocket` |
| Cron | `robfig/cron/v3` |

### Frontend — `frontend/`
| Layer | Choice |
| --- | --- |
| Framework | **Next.js 15** (App Router) |
| UI | **React 19** + **Tailwind CSS 3** |
| Language | **TypeScript 5.7** |
| Transport | REST + JWT bearer |
| Realtime | WebSocket (`/v1/ws`) + browser desktop push |

### Mailer microservice — `mailer/`
| Layer | Choice |
| --- | --- |
| Runtime | **Node.js** |
| Library | **nodemailer 6** |
| Default mode | Ethereal test inbox (zero secrets to boot) |

### Local infra — `docker-compose.yml`
- `pgvector/pgvector:pg16` on `:5433`
- `redis:7-alpine` on `:6380` (AOF on)
- Healthchecks for both.

---

## 3. Architecture Overview

```
                    ┌────────────────────────────────────────────┐
                    │       Browser  (employees / HR / mgmt)     │
                    └──────────────┬─────────────────────────────┘
                                   │ HTTPS (REST + JWT)
                                   │ WSS  (/v1/ws — bell, live updates)
                                   ▼
                ┌────────────────────────────────────────────────┐
                │            Next.js 15 (App Router)             │
                │   React 19 · Tailwind · TypeScript             │
                │                                                │
                │   ~30 route segments — dashboard, chat, leave, │
                │   attendance, payroll, payslips, claims,       │
                │   performance, onboarding, learning, assets,   │
                │   directory, org-chart, recruitment, tickets,  │
                │   announcements, knowledge, reports, settings, │
                │   admin (platform super-admin)…                │
                └──────────────┬─────────────────────────────────┘
                               │ REST  /v1/*
                               ▼
            ┌────────────────────────────────────────────────────┐
            │             Go / Fiber API   (modular monolith)    │
            │                                                    │
            │  middleware:  tenant → JWT auth → RBAC permission  │
            │                                                    │
            │  internal/modules/* (35+ modules):                 │
            │    auth · employee · org · leave · attendance      │
            │    payroll · claims · ticket · announcement        │
            │    notification · knowledge (+ AI agent)           │
            │    performance · recruitment · onboarding · lms    │
            │    asset · timesheet · compensation · disciplinary │
            │    engagement · survey · skills · growth           │
            │    governance · automation · integration · webhook │
            │    aigen · reports · dashboard · platform          │
            │                                                    │
            │  internal/ shared:  ai · rag · rbac · crypto       │
            │    jobs(Asynq) · mailer · notify · realtime        │
            │    cache · token · plan · provision · database     │
            └──────┬──────────────────────┬──────────────────────┘
                   │                      │
        ┌──────────▼─────────┐   ┌────────▼────────────┐
        │ PostgreSQL 16      │   │ Redis 7             │
        │ + pgvector (HNSW)  │   │ • Asynq queue       │
        │ • RLS policies     │   │ • cache             │
        │ • 40+ tables       │   │ (degrades gracefully│
        │ • migrations       │   │  if absent)         │
        │   embedded         │   └─────────────────────┘
        └──────────┬─────────┘
                   │
                   │            ┌──────────────────────────┐
                   │            │ Mailer microservice      │
        ┌──────────▼──────┐     │ Node + nodemailer        │
        │ OpenAI API      │     │ :8025 (Ethereal default) │
        │ • gpt-4o        │     └──────────┬───────────────┘
        │ • embeddings    │                │
        └─────────────────┘                ▼
                                       SMTP / inbox
```

### Three-layer multi-tenancy

1. **App layer** — every query filters by `company_id` (the JWT's `cid` claim).
2. **Auth layer** — JWT pins the tenant; permission gates are RBAC-checked per route.
3. **Database layer** — PostgreSQL **Row-Level Security** policies (`migrations/0003`) using `app_company_id()`. Run the app under a non-owner DB role + `SET app.current_company_id` per transaction and the policies *enforce*; otherwise they're a safety net.

### AI agent flow

```
User question  ──▶  /v1/chat
                       │
                       ▼
              ┌────────────────────────┐
              │ Build system prompt    │
              │ (persona + company)    │
              └──────────┬─────────────┘
                         │
                         ▼
        ┌───────────────────────────────────┐
        │  OpenAI chat (function-calling)   │◀──── tools (scoped to caller):
        │  loop until final answer or cap   │       • search_knowledge_base
        └──────┬───────────────────┬────────┘       • get_leave_balance
               │ tool call         │ final          • list_my_payslips
               ▼                   ▼                • list_my_claims
   ┌────────────────────┐    ┌──────────┐           • get_my_attendance
   │ Execute server-side│    │ Stream   │           • list_announcements
   │ (tenant + employee │    │ answer + │           • create_support_ticket
   │  scoped)           │    │ citations│
   └────────┬───────────┘    │ + confid.│
            │                 └──────────┘
            ▼
   pgvector HNSW search
   (access-level filtered)

   ── no OPENAI_API_KEY?  ──▶  deterministic local embeddings
                              + extractive answers
                              + offline intent routing
```

### Field-level encryption

PII columns (IC, bank account, EPF / SOCSO / tax numbers) are stored AES-256-GCM encrypted with a 32-byte key (`FIELD_ENCRYPTION_KEY` — 64 hex chars). Reads are **masked** unless the caller carries `employee:salary:read`. Decryption happens inside the API; encrypted blobs never leave Postgres in plaintext.

---

## 4. Repository Structure

Three services in a monorepo:

```
.
├── backend/                          # Go 1.26 + Fiber API (modular monolith)
│   ├── cmd/
│   │   ├── server/                   # API entrypoint
│   │   ├── migrate/                  # embedded SQL migration runner
│   │   └── seed/                     # demo tenant + platform admin seeder
│   ├── internal/
│   │   ├── server/  config/  app/    # bootstrap
│   │   ├── database/migrations/      # full schema, embedded
│   │   ├── middleware/               # tenant · auth · permission
│   │   ├── auth/                     # register · login · refresh · /me
│   │   ├── token/  crypto/  rbac/    # JWT · AES-GCM · roles/permissions
│   │   ├── ai/  rag/                 # OpenAI client + RAG (pgvector)
│   │   ├── jobs/                     # Asynq queue + inline fallback
│   │   ├── mailer/  notify/          # email client + notification engine
│   │   ├── realtime/                 # WebSocket hub + browser push
│   │   ├── cache/  plan/  provision/ # cache · plan gating · tenant seed
│   │   ├── httpx/  util/  pdftext/   # shared helpers
│   │   └── modules/                  # 35+ business modules
│   │       (employee · org · leave · attendance · payroll · claims ·
│   │        ticket · announcement · notification · knowledge · performance ·
│   │        recruitment · onboarding · lms · asset · timesheet · compensation ·
│   │        disciplinary · engagement · survey · skills · growth · governance ·
│   │        automation · integration · webhook · aigen · audit · customfield ·
│   │        reports · dashboard · platform)
│   ├── seed/                         # demo data fixtures
│   └── go.mod
│
├── frontend/                         # Next.js 15 + React 19 + Tailwind
│   ├── app/
│   │   ├── (app)/                    # authenticated app shell
│   │   │   ├── dashboard/            chat/            leave/
│   │   │   ├── attendance/           timesheets/      payroll/
│   │   │   ├── payslips/             claims/          compensation/
│   │   │   ├── performance/          recruitment/     onboarding/
│   │   │   ├── learning/             assets/          tickets/
│   │   │   ├── announcements/        knowledge/       directory/
│   │   │   ├── org-chart/            employees/       reports/
│   │   │   ├── engagement/           surveys/         skills/
│   │   │   ├── disciplinary/         governance/      automation/
│   │   │   ├── growth/               admin/           settings/
│   │   │   └── layout.tsx
│   │   ├── login/   register/   page.tsx   layout.tsx
│   ├── components/                   # NotificationBell, shared UI kit
│   ├── lib/                          # api client, auth context, hooks
│   └── package.json
│
├── mailer/                           # Node + nodemailer email service
│   ├── index.js                      # serves on :8025
│   └── package.json
│
├── docker-compose.yml                # pgvector/pg16 + redis:7-alpine
├── Makefile                          # up · migrate · seed · run · fe-dev · …
└── .env.example
```

### Surface-area counts

- **Backend modules:** 35+
- **DB tables:** 40+ with RLS
- **Frontend route segments:** ~30 (every nav item is a working, data-backed screen)
- **AI agent tools:** 7 function-calling tools, tenant + employee scoped
- **System roles:** 10, with custom-role + permission UI on top

---

## 5. Screenshots

> Drop screenshots into `./screenshots/` as `1.jpeg`, `2.jpeg`, … — the references below resolve automatically.

### Auth & Onboarding (tenant signup)
![Login](./screenshots/1.jpeg)
![Register / company workspace creation](./screenshots/2.jpeg)

### Role-based Dashboards
![Employee dashboard](./screenshots/3.jpeg)
![HR / manager dashboard](./screenshots/4.jpeg)

### AI Assistant (chat)
RAG with citations + confidence, agentic actions via function-calling.

![AI chat — RAG answer with citations](./screenshots/5.jpeg)
![AI chat — agent action (leave balance / payslip / ticket)](./screenshots/6.jpeg)

### Knowledge Base
Upload → chunk → embed (OpenAI) → pgvector search · health dashboard.

![Knowledge base — documents](./screenshots/7.jpeg)
![Knowledge base — health / embedding status](./screenshots/8.jpeg)

### Employees & Org
Encrypted PII, directory, org chart, CSV bulk import.

![Employees directory](./screenshots/9.jpeg)
![Employee detail (doc vault)](./screenshots/10.jpeg)
![Org chart](./screenshots/11.jpeg)

### Leave & Attendance
Configurable rules engine (tenure tiers, notice, docs, gender, balances), multi-level approval, calendar; clock in/out, lateness, OT, corrections.

![Leave — request + balance](./screenshots/12.jpeg)
![Leave — approval queue](./screenshots/13.jpeg)
![Attendance — clock in/out](./screenshots/14.jpeg)
![Attendance — overtime / corrections](./screenshots/15.jpeg)

### Payroll (MY statutory)
EPF / SOCSO / EIS / PCB, runs, payslips, bank-file CSV, finance approval.

![Payroll — run](./screenshots/16.jpeg)
![Payslip detail](./screenshots/17.jpeg)
![Bank file / finance approval](./screenshots/18.jpeg)

### Claims & Tickets
Submit → manager → finance approval; ticket SLA, internal notes, CSAT, AI-transcript escalation.

![Claims](./screenshots/19.jpeg)
![Support tickets](./screenshots/20.jpeg)

### Performance & Growth
Review cycles, OKR/KPI goals, 360 routing, PIP, promotions, calibration.

![Performance — goals](./screenshots/21.jpeg)
![Performance — reviews / 360](./screenshots/22.jpeg)

### Recruitment
Job requisitions, candidate Kanban pipeline, interviews + scorecards, **AI natural-language candidate search**.

![Recruitment — pipeline (Kanban)](./screenshots/23.jpeg)
![Recruitment — AI candidate search](./screenshots/24.jpeg)

### Onboarding & Learning
Checklist templates + per-employee instances; LMS courses, lessons, enrollment, quiz engine, certificates.

![Onboarding checklist](./screenshots/25.jpeg)
![Learning — course detail](./screenshots/26.jpeg)

### Assets, Engagement & Surveys
Asset registry & assignment, kudos leaderboard, polls / pulse surveys, eNPS.

![Assets](./screenshots/27.jpeg)
![Engagement — kudos](./screenshots/28.jpeg)

### Reports & Analytics
Headcount, leave, payroll, claims, recruitment, attendance; custom report builder; predictive attrition risk.

![Reports — overview](./screenshots/29.jpeg)
![Custom report builder](./screenshots/30.jpeg)

### Settings, Integrations & Notifications
Company profile, leave/claim types, departments, custom fields, custom roles, webhooks (in/out, signing secret, delivery log), notification bell.

![Settings — company](./screenshots/31.jpeg)
![Integrations / webhooks](./screenshots/32.jpeg)
![Notification bell + preferences](./screenshots/33.jpeg)

### Platform Super-Admin
Tenants, MRR/ARR/conversion, health, feature flags, trial extend/suspend.

![Platform admin — tenants](./screenshots/34.jpeg)
![Platform admin — revenue / health](./screenshots/35.jpeg)

---

## 6. Deployment Approach

### Local — zero-secret boot

```bash
make up          # docker compose: pgvector/pg16 + redis:7-alpine
make migrate     # embedded migration runner + plan catalogue
make seed        # demo tenant (Acme Corp) + platform admin
make run         # API on :8080
make fe-install && make fe-dev   # web on :3000
make mailer-install && make mailer   # email service on :8025 (Ethereal inbox)
```

The whole stack boots without setting any secrets — sane defaults are baked in. Drop `OPENAI_API_KEY` in `backend/.env` to enable real GPT-4o + OpenAI embeddings; otherwise the assistant runs **fully offline** with deterministic local embeddings.

### Backend — `backend/`

Single Go binary with embedded SQL migrations. Compiles to a static binary.

```bash
go build -o intelliwork-api ./cmd/server
./intelliwork-api
```

Required env (`backend/.env`):
```
DATABASE_URL            # postgres://… (pgvector enabled)
REDIS_URL               # optional — degrades gracefully if absent
JWT_SECRET
FIELD_ENCRYPTION_KEY    # 64 hex chars / 32 bytes (AES-256-GCM)
OPENAI_API_KEY          # optional — enables GPT-4o + OpenAI embeddings
OPENAI_MODEL            # default gpt-4o
OPENAI_FAST_MODEL       # default gpt-4o-mini
EMBEDDING_MODEL
CORS_ORIGINS
PLATFORM_ADMIN_EMAIL / PASSWORD
```

**Deploy targets:**
- Docker container (`FROM golang:1.26 AS build … FROM gcr.io/distroless/static`).
- Fly.io / Railway / Render / any container host.
- Bare VM + systemd.

### Frontend — `frontend/`

Standard Next.js 15 build. Static-friendly for the most part; the realtime bell needs a WSS-capable reverse proxy.

```bash
cd frontend && npm ci && npm run build && npm run start
```

**Deploy targets:** Vercel, Cloudflare Pages, Netlify, or self-hosted Node behind nginx/Caddy. Set `NEXT_PUBLIC_API_BASE` to point at the Go API.

### Mailer — `mailer/`

Tiny Node service that boots against an Ethereal test inbox by default; in production, set SMTP env vars to point at SES / Postmark / Mailgun / SendGrid.

```bash
cd mailer && npm ci && node index.js   # :8025
```

### Production topology

```
                    Internet
                       │
                       ▼
              ┌─────────────────┐
              │ TLS LB / nginx  │
              └───┬─────────┬───┘
                  │         │
        /         │         │ /v1/*  +  WSS /v1/ws
                  ▼         ▼
        ┌────────────┐  ┌────────────────┐
        │ Next.js 15 │  │ Go / Fiber API │
        │ (static +  │  │ (multi-replica)│
        │  edge SSR) │  │                │
        └────────────┘  └────┬───────┬───┘
                             │       │
                  ┌──────────▼──┐  ┌─▼────────────┐
                  │ Postgres 16 │  │ Redis 7      │
                  │ + pgvector  │  │ Asynq + cache│
                  │ + RLS       │  └──────────────┘
                  └─────────────┘
                       ▲
                       │
                  ┌────┴──────────┐
                  │ Mailer (Node) │   ── nodemailer ──▶ SMTP
                  └───────────────┘
                       ▲
                       │
                  ┌────┴────────┐
                  │ OpenAI API  │   gpt-4o + embeddings
                  └─────────────┘
```

### CI/CD ideas

- **Backend:** `go vet ./... && go test ./... && go build ./cmd/server` → container build → roll out.
- **Frontend:** `npm ci && npm run lint && npm run build` → upload `.next` artifact / push container.
- **Mailer:** `npm ci && npm test` (smoke) → container build.
- **Migrations:** `cmd/migrate` runs at deploy-time before traffic flips; SQL files are embedded in the binary so the same artifact is the source of truth.
- **Plan catalogue:** ensured at deploy-time (`make migrate` includes a catalogue upsert step).

---

## 7. Notes & Status

- **Frontend coverage:** every navigation route is a working, data-backed screen — leave, attendance, payroll, payslips, claims, performance, onboarding, learning, assets, directory, org chart, announcements, tickets, employees, recruitment, knowledge, settings, admin, and more.
- **Payroll engine** ships with unit tests covering EPF rate tiers, SOCSO/EIS wage ceilings, the progressive PCB schedule with the RM400 rebate, and full payslip calculation including unpaid-leave proration.
- **AI offline parity:** the assistant works *without* OpenAI — deterministic local embeddings, citation-grounded extractive answers, and offline intent routing for the same set of agent tools. Any OpenAI call that fails falls back to local automatically.
- **Realtime delivery** uses Asynq + Redis when available, drops to inline execution otherwise; live updates stream over `/v1/ws` with browser desktop-push as a secondary channel.
- **Security posture:** JWT-bearer with rotating refresh (SHA-256 stored), bcrypt cost 12, 15-min lockout after 5 failed logins, AES-256-GCM field-level encryption for PII, three-layer tenant isolation (app filter + JWT pin + PostgreSQL RLS), signed outgoing webhooks.
- **Plan enforcement:** seat limits + feature gating per plan; platform super-admin can flip flags, extend trials, or suspend tenants from the console.
- **Roadmap:** Stripe billing, SSO/SAML, real Slack/Notion OAuth sync, and e-signature are intentionally left as roadmap items.

---

*Portfolio doc — last updated 2026-05-27.*
