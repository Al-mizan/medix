# Medix — Full-Stack Digital Healthcare Platform Monorepo

Medix is a full-stack digital healthcare management and telemedicine platform. It bridges patients, doctors, and healthcare administrators with end-to-end appointment scheduling, Stripe payments, automated invoicing, real-time doctor availability, role-based dashboards, WebRTC peer-to-peer telemedicine consultations via Socket.IO signaling (`backend/src/app/module/videoCall/videoCall.socket.ts`), a `pgvector`-backed RAG AI assistant, and an automated multi-agent visual/UX critic quality gate.

---

## 🏛️ Monorepo Architecture

The repository is organized as a **pnpm monorepo**:

```text
medix/
├── backend/                       # Node.js 22 + Express 5 + Prisma 7 + PostgreSQL (pgvector) + Redis
│   ├── prisma/                    # Modular schemas (schema/*.prisma), migrations, and pgvector SQL scripts
│   ├── src/                       # Layered Modular Monolith (Routes, Controllers, Services, Socket.IO)
│   ├── tests/                     # Vitest + Supertest integration test suite
│   ├── Dockerfile.dev             # Local container runtime
│   ├── Dockerfile.prod            # Multi-stage production container
│   ├── .env.example               # Local backend environment template (incl. OAuth & RAG)
│   └── typedoc.json               # TypeScript API reference generator configuration
├── frontend/                      # Next.js 16 + React 19 + Tailwind v4 + Shadcn UI
│   ├── src/                       # App Router, Layouts, TanStack Query/Form/Table, WebRTC client
│   ├── tests/                     # Vitest + React Testing Library + jsdom suite
│   ├── Dockerfile.dev             # Frontend dev container
│   ├── Dockerfile.prod            # Standalone Next.js production container
│   └── .env.example               # Local frontend environment template
├── docs/                          # Platform Engineering Documentation
│   ├── srs.md                     # Software Requirements Specification (IEEE 830-aligned)
│   ├── backend_design.md          # Backend Technical Architecture, Data Model & Socket.IO Signaling
│   ├── frontend_architecture.md   # Next.js 16 App Router & Telemedicine Client Architecture
│   ├── specs/                     # Engineering specifications
│   ├── tickets/                   # Tracer-bullet execution tickets (TICK-001 - TICK-036)
│   ├── critic-reports/            # Multi-agent visual/UX critic reports & screenshots
│   ├── wiki/                      # Reference guides and engineering notes
│   ├── typedoc/                   # Generated TypeScript API reference HTML docs
│   └── adr/                       # Architectural Decision Records (incl. ADR 0003 Critic Gate)
├── scripts/                       # Automation, deployment prep & critic harness
│   ├── critic-harness/            # Multi-agent CDP browser harness & 4-pillar scoring engine
│   ├── seed-critic.ts             # Wrapper script for deterministic critic DB seeding
│   ├── prepare-render-env.sh      # Render environment preparation helper
│   ├── publish_tickets_to_github.sh
│   ├── set-github-secrets.ps1
│   └── verify-ci-readiness.mjs
├── .github/workflows/             # GitHub Actions pipelines (cicd.yml, lighthouse.yml)
├── nginx/                         # Production reverse-proxy configuration
├── CONTEXT.md                     # Project context & conventions
├── DESIGN.md                      # Visual design system & tokens
├── GLOSSARY.md                    # Domain & QA terminology
├── PRODUCT.md                     # Product vision & scope
├── CONTRIBUTING.md                # Contributor workflow & quality checks
├── LICENSE                        # MIT License
├── render.yaml                    # Render blueprint (medix-api + medix-app)
├── .lighthouserc.json             # Lighthouse CI configuration
├── docker-compose.dev.yaml        # Local full-stack orchestration (Postgres, Apps)
├── docker-compose.prod.yaml       # Production compose definition
├── pnpm-workspace.yaml            # pnpm workspace definition
└── package.json                   # Root workspace lifecycle scripts
```

> **Note:** Workspace package names inside `backend/package.json` and `frontend/package.json` remain `backend-ph-healthcare` and `frontend-ph-healthcare` so existing `pnpm --filter` commands and CI scripts continue to work unchanged.

---

## 🚀 Quick Start (Local Development)

### Prerequisites
- **Node.js**: `>= 22.0.0`
- **pnpm**: `>= 10.33.0`
- **PostgreSQL 16** with the **`pgvector`** extension enabled (required for RAG embeddings; note that `docker-compose.dev.yaml` uses stock `postgres:16-alpine`, so use a `pgvector`-enabled Postgres image/instance when exercising `/api/v1/rag`)
- **Redis**: Optional for local boot, recommended for caching and rate limiting
- **Docker & Docker Compose**: Optional, for containerized local development

### Option 1: Full-Stack Docker Compose
Spins up PostgreSQL, backend, and frontend with hot reloading (create `backend/.env` and `frontend/.env` from their `.env.example` templates first):
```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
docker compose -f docker-compose.dev.yaml up
```
- **Frontend Client**: [http://localhost:3000](http://localhost:3000)
- **Backend API**: [http://localhost:5000](http://localhost:5000)
- **Interactive Swagger UI**: [http://localhost:5000/api-docs](http://localhost:5000/api-docs)
- **OpenAPI 3.0 Spec**: [http://localhost:5000/api/v1/openapi.json](http://localhost:5000/api/v1/openapi.json)

### Option 2: Native pnpm Setup
1. **Install Dependencies**:
   ```bash
   pnpm install
   ```

2. **Environment Configuration**:
   - Backend: `cp backend/.env.example backend/.env` and fill in database, auth, SMTP, Google OAuth, Cloudinary, Stripe, and optional RAG keys.
   - Frontend: `cp frontend/.env.example frontend/.env.local` (or `frontend/.env` for Docker Compose) and ensure `JWT_ACCESS_SECRET` matches `ACCESS_TOKEN_SECRET` in `backend/.env`.

3. **Database Setup & Migration**:
   - Before running RAG indexing, enable `pgvector` and create the HNSW cosine index on your database:
     ```bash
     psql "$DATABASE_URL" -f backend/prisma/sql/01_enable_pgvector.sql
     pnpm db:generate
     pnpm db:migrate
     psql "$DATABASE_URL" -f backend/prisma/sql/02_rag_vector_indexes.sql
     ```

4. **Launch Development Servers**:
   ```bash
   pnpm dev:backend   # Express + Socket.IO on port 5000
   pnpm dev:frontend  # Next.js 16 on port 3000
   ```

---

## 🤖 RAG / `pgvector` AI Assistant

Medix includes a grounded retrieval-augmented generation module at `backend/src/app/module/rag/` backed by PostgreSQL **`pgvector`** (`DocumentEmbedding` / `document_embeddings` in `backend/prisma/schema/rag.prisma` with `vector(384)` embeddings).

- **Endpoints (`/api/v1/rag`)**:
  - `POST /api/v1/rag/query` — Grounded Q&A over indexed context (all authenticated roles)
  - `POST /api/v1/rag/ingest` — Ingest document chunks (`ADMIN`, `SUPER_ADMIN`)
  - `POST /api/v1/rag/reindex` — Reindex markdown docs, doctors, and specialties (`ADMIN`, `SUPER_ADMIN`)
  - `GET /api/v1/rag/stats` — Corpus & embedding counts (`ADMIN`, `SUPER_ADMIN`)
- **Source types**: `DOC_MARKDOWN`, `DOCTOR`, `SPECIALTY`
- **`pgvector` prerequisite**: Run `backend/prisma/sql/01_enable_pgvector.sql` (`CREATE EXTENSION IF NOT EXISTS vector;`) before migrating and `backend/prisma/sql/02_rag_vector_indexes.sql` (HNSW `vector_cosine_ops` index `idx_document_embeddings_embedding_hnsw`) after creating the table.
- **Embedding provider chain** (`embedding.service.ts`):
  1. **OpenRouter** (`OPENROUTER_API_KEY`) — `dimensions: 384`, model `OPENROUTER_EMBEDDING_MODEL` / `RAG_EMBEDDING_MODEL` (default `nvidia/llama-nemotron-embed-vl-1b-v2:free`)
  2. **HuggingFace Inference Router** fallback (`HF_API_KEY`) — uses `RAG_DEFAULTS.EMBEDDING_MODEL`
- **Generation provider chain** (`llm.service.ts`):
  1. **Groq** (`GROQ_API_KEY`) — model `RAG_GROQ_MODEL` (default `openai/gpt-oss-120b`), falling back across `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, and `qwen/qwen3.8-27b`
  2. **OpenRouter** fallback (`OPENROUTER_API_KEY`) — model `OPENROUTER_LLM_MODEL` (default `google/gemma-4-26b-a4b-it:free`)
- **Chunking & corpus config**: `RAG_CHUNK_SIZE` (default `900`), `RAG_CHUNK_OVERLAP` (default `120`), `RAG_DOC_DIRS` (default `docs`). All RAG variables are optional at server startup (commented out in `requireEnvVariable` inside `backend/src/app/config/env.ts`); `POST /api/v1/rag/query` and ingestion require at least one embedding key and one LLM key.

---

## 📞 Telemedicine (WebRTC + Socket.IO Signaling)

Peer-to-peer video consultations are implemented across both tiers:
- **Backend signaling**: `backend/src/app/lib/socket.ts` (`initSocketIO`) mounts Socket.IO onto the Express HTTP server with cookie/token handshake authentication, and `backend/src/app/module/videoCall/videoCall.socket.ts` enforces participant authorization (`doctor`, `patient`, or `admin`), appointment status `INPROGRESS`, `paymentStatus === PAID`, and a 2-participant room cap (`videoCallingId`). Relayed events include `join-room`, `room-created`, `room-joined`, `peer-ready`, `offer`, `answer`, `ice-candidate`, `toggle-media` / `peer-media-toggle`, `leave-call`, `peer-left`, and `call-error`.
- **Frontend client**: `frontend/src/components/modules/Consultation/useVideoCallWebRTC.ts` uses `socket.io-client` and browser-native `RTCPeerConnection` with public Google STUN servers (`stun.l.google.com:19302`, `stun1.l.google.com:19302`) and audio-only fallback. Self-hosted TURN (`coturn`) relay configuration for symmetric-NAT fallback remains a planned hardening item.

---

## 🧪 Automated Testing & Multi-Agent Critic Quality Gate

### Unit & Integration Tests (Vitest)
```bash
# Run tests across entire monorepo (backend + frontend)
pnpm test

# Run backend tests only (Vitest + Supertest + Prisma Mocks)
pnpm test:backend

# Run frontend tests only (Vitest + React Testing Library + jsdom)
pnpm test:frontend

# Run tests in watch mode (uses current workspace package names)
pnpm --filter backend-ph-healthcare test:watch
pnpm --filter frontend-ph-healthcare test:watch
```

### Multi-Agent Visual & UX Critic Gate
Accepted in [`docs/adr/0003-multi-agent-critic-quality-gate.md`](docs/adr/0003-multi-agent-critic-quality-gate.md), Medix pairs a deterministic CDP browser automation harness (`scripts/critic-harness/`) with three persona Critic Agents (**Admin**, **Doctor**, **Patient**) scoring desktop and mobile captures across four pillars (Visual Craft, UX Ergonomics, Responsiveness, Functionality — `2.5` points each, pass threshold `>= 8.5 / 10` with zero console/network errors):

```bash
pnpm critic:seed    # Reset and seed deterministic critic test accounts & data
pnpm critic:run     # Execute Admin, Doctor, and Patient critic agents & write reports
pnpm build:verify   # Run pnpm build followed by pnpm critic:run
```

Reports and screenshots are written to [`docs/critic-reports/`](docs/critic-reports/). Latest checked-in run ([`docs/critic-reports/latest.md`](docs/critic-reports/latest.md), 2026-11-19): **PASS — 9.43 / 10** across 35 screenshots (Admin `9.3`, Doctor `9.4`, Patient `9.6`, circuit breaker clean).

---

## 🛠️ Monorepo Command Reference

| Command | Action |
| :--- | :--- |
| `pnpm dev:backend` | Launch Express + Socket.IO backend in tsx watch mode |
| `pnpm dev:frontend` | Launch Next.js 16 frontend development server |
| `pnpm test` | Execute full-stack automated test suite |
| `pnpm test:backend` | Execute backend Vitest + Supertest tests |
| `pnpm test:frontend` | Execute frontend Vitest + RTL tests |
| `pnpm typecheck` | Run TypeScript type checks across all workspaces |
| `pnpm lint` | Run ESLint across all workspaces |
| `pnpm build` | Compile backend (`tsc`) and frontend (`next build`) |
| `pnpm build:verify` | Run `pnpm build` followed by `pnpm critic:run` |
| `pnpm critic:seed` | Reset and seed deterministic critic database fixtures |
| `pnpm critic:run` | Run the multi-agent visual/UX critic suite |
| `pnpm db:migrate` | Apply Prisma database migrations |
| `pnpm db:generate` | Regenerate Prisma client from modular schemas |
| `pnpm db:studio` | Launch Prisma Studio GUI browser |
| `pnpm docs:typedoc` | Generate static HTML TypeDoc documentation into `docs/typedoc/` |
| `pnpm sync:lockfiles` | Sync standalone container lockfiles for backend and frontend |

---

## 📚 Documentation Index

| Resource | Description | Path / URL |
| :--- | :--- | :--- |
| **Interactive API Docs** | OpenAPI 3.0 interactive Swagger UI | [http://localhost:5000/api-docs](http://localhost:5000/api-docs) |
| **Raw OpenAPI Spec** | Machine-readable OpenAPI 3.0 JSON specification | [http://localhost:5000/api/v1/openapi.json](http://localhost:5000/api/v1/openapi.json) |
| **SRS Document** | IEEE 830-aligned Software Requirements Specification | [`docs/srs.md`](docs/srs.md) |
| **Backend Technical Design** | Layered modular architecture, QueryBuilder, Socket.IO & data model | [`docs/backend_design.md`](docs/backend_design.md) |
| **Frontend Architecture** | Next.js 16 App Router, TanStack Query, WebRTC calling | [`docs/frontend_architecture.md`](docs/frontend_architecture.md) |
| **Critic Gate Report** | Latest multi-agent visual/UX quality gate scorecard | [`docs/critic-reports/latest.md`](docs/critic-reports/latest.md) |
| **TypeScript API Reference** | TypeDoc-generated HTML code documentation | [`docs/typedoc/index.html`](docs/typedoc/index.html) |
| **Architecture Decisions** | Context, options, and consequences for key decisions | [`docs/adr/`](docs/adr/) |
| **Design & Domain Docs** | Visual tokens, context, glossary, and product brief | [`DESIGN.md`](DESIGN.md), [`CONTEXT.md`](CONTEXT.md), [`GLOSSARY.md`](GLOSSARY.md), [`PRODUCT.md`](PRODUCT.md) |
| **Contributing Guide** | Branching, local checks, and PR guidelines | [`CONTRIBUTING.md`](CONTRIBUTING.md) |

---

## 🚢 CI/CD & Production Deployment

Continuous Integration and Deployment are orchestrated via GitHub Actions:
- **[`.github/workflows/cicd.yml`](.github/workflows/cicd.yml)**: Lockfile verification, lint, typecheck, Vitest suites, builds, multi-stage Docker Hub image publishing (`medix-backend`, `medix-frontend`), and Render deploy webhook triggers on `main`.
- **[`.github/workflows/lighthouse.yml`](.github/workflows/lighthouse.yml)**: Frontend build + Lighthouse CI audit using [`.lighthouserc.json`](.lighthouserc.json).
- **[`render.yaml`](render.yaml)**: Blueprint defining the `medix-api` and `medix-app` Docker web services on Render.

---

## 🔒 Security & Compliance

- **Authentication**: BetterAuth session cookies coupled with stateless, role-based JWT bearer tokens and Google OAuth 2.0.
- **Authorization**: Granular RBAC (`SUPER_ADMIN`, `ADMIN`, `DOCTOR`, `PATIENT`) enforced at HTTP middleware and Socket.IO handshake/room seams.
- **Data Integrity**: Enforced state machines for appointment lifecycles and transactions freeing schedule slots on cancellation.
- **Payment Compliance**: Stripe Checkout with HMAC signature verification on webhook events.
