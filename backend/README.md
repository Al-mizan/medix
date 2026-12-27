# Medix API — Backend Architecture & Reference

The backend for Medix is an enterprise-grade, high-availability RESTful healthcare API built with **Node.js 22**, **Express 5**, **TypeScript**, and **Prisma 7**.

---

## 🏛️ Architecture Pattern

```text
HTTP Request ──► Route ──► Middleware (checkAuth, validateRequest) ──► Controller ──► Service ──► Prisma ORM ──► PostgreSQL / Redis
```

The system follows a **3-tier Layered Modular Monolith** pattern:
1. **Route Layer**: Registers path patterns, attaches auth guards (`checkAuth`), request validation (`validateRequest(zodSchema)`), and maps HTTP verbs.
2. **Controller Layer**: Parses HTTP parameters, calls appropriate services via `catchAsync`, and sends standardized JSON responses using `sendResponse<T>`.
3. **Service Layer**: Pure domain logic, state machines, database transactions, payment gateway integrations, and data querying with `QueryBuilder`.
4. **Data Access**: Prisma ORM with PostgreSQL adapter, optimized queries, and soft-deletion filters.

---

## 🚀 Key Modules & Endpoints

| Module | Base Path | Key Capabilities |
| :--- | :--- | :--- |
| **Auth** | `/api/v1/auth` | Login, refresh token, change password, forgot/reset password, Google OAuth 2.0 |
| **User** | `/api/v1/users` | Patient registration, guarded Doctor & Admin creation, profile status management |
| **Admin** | `/api/v1/admins` | Admin listing, detail lookup, status/role changes, updates, soft deletion |
| **Doctor** | `/api/v1/doctors` | Public doctor directory search, doctor profile details, profile updates, soft deletion |
| **Patient** | `/api/v1/patients` | Dedicated patient endpoints (`/my-profile`, `/:id`, soft delete) |
| **Appointment** | `/api/v1/appointments` | Appointment booking, state machine status transition enforcement, schedule slot freeing |
| **Schedule** | `/api/v1/schedules` | Global schedule time slot generation and deletion guards |
| **Doctor Schedule** | `/api/v1/doctor-schedules`| Doctor calendar slot booking, doctor personal schedule management |
| **Payment** | `/api/v1/payments` | Stripe Checkout session creation, webhook processing (`/webhook`), configurable currency |
| **Prescription** | `/api/v1/prescriptions`| PDF prescription generation, patient prescription archive |
| **Review** | `/api/v1/reviews` | Verified patient feedback, doctor rating aggregation |
| **Specialty** | `/api/v1/specialties` | Medical specialty taxonomy with soft delete |
| **Stats** | `/api/v1/stats` | Role-based dashboard analytics and metrics |
| **Notification** | `/api/v1/notifications` | Per-user notification feed, mark-read/mark-all-read, delete |
| **RAG** | `/api/v1/rag` | `pgvector`-backed medical/platform doc retrieval, ingestion, reindexing, stats, and grounded Q&A |
| **VideoCall** | Socket.IO (`videoCall.socket.ts`) | Authenticated WebRTC signaling rooms (`join-room`, `offer`, `answer`, `ice-candidate`, `toggle-media`, `leave-call`) mounted via `initSocketIO` |

---

## 📖 Interactive API Documentation

Medix provides Code-First OpenAPI 3.0 documentation:
- **Interactive Swagger UI**: [http://localhost:5000/api-docs](http://localhost:5000/api-docs)
- **Raw OpenAPI 3.0 Specification**: [http://localhost:5000/api/v1/openapi.json](http://localhost:5000/api/v1/openapi.json)

Both documentation endpoints are publicly accessible without authentication barriers.

---

## 🧪 Automated Testing

Backend testing runs on **Vitest** and **Supertest** with mock-heavy isolation for Prisma and external services:

```bash
# Run unit and integration tests
pnpm test

# Run tests in continuous watch mode
pnpm test:watch

# Run tests with code coverage report
pnpm test:coverage
```

### Test Strategy
- **QueryBuilder Engine**: Validates search across single and multi-level relations, range filtering (`lt`, `gt`, `gte`, `lte`), set matching (`in`), pagination, and sorting.
- **Appointment State Machine**: Verifies role-based status transitions:
  - Patients can only cancel (`CANCELED`) their own `SCHEDULED` appointments.
  - Doctors can only advance `SCHEDULED` → `INPROGRESS` and `INPROGRESS` → `COMPLETED`.
  - Terminal statuses (`COMPLETED`, `CANCELED`) cannot be transitioned.
  - Cancellation triggers database transaction releasing doctor schedule slot (`isBooked: false`).
- **HTTP Routing**: Verifies entry point, health checks, and global 404 handlers.

---

## ⚙️ Environment Variables

Configure these keys in `backend/.env`:

| Variable | Required | Description |
| :--- | :---: | :--- |
| `NODE_ENV` | Yes | `development`, `production`, or `test` |
| `PORT` | Yes | Server HTTP listen port (default `5000`) |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `REDIS_URL` | No | Redis server connection URI (optional at startup; recommended for caching/rate limiting) |
| `BETTER_AUTH_SECRET` | Yes | 32+ character secret for BetterAuth session encryption |
| `BETTER_AUTH_URL` | Yes | Canonical base URL for BetterAuth (`http://localhost:5000`) |
| `BETTER_AUTH_SESSION_TOKEN_EXPIRES_IN` | Yes | BetterAuth session token TTL (e.g. `1d`) |
| `BETTER_AUTH_SESSION_TOKEN_UPDATE_AGE` | Yes | BetterAuth session refresh interval (e.g. `1d`) |
| `ACCESS_TOKEN_SECRET` | Yes | Secret used to sign short-lived JWT access tokens |
| `REFRESH_TOKEN_SECRET` | Yes | Secret used to sign long-lived JWT refresh tokens |
| `ACCESS_TOKEN_EXPIRES_IN` | Yes | Expiry duration (e.g. `1d`, `15m`) |
| `REFRESH_TOKEN_EXPIRES_IN` | Yes | Expiry duration (e.g. `7d`) |
| `GOOGLE_CLIENT_ID` | Yes | Google OAuth 2.0 client ID |
| `GOOGLE_CLIENT_SECRET` | Yes | Google OAuth 2.0 client secret |
| `GOOGLE_CALLBACK_URL` | Yes | Google OAuth callback URL (`http://localhost:5000/api/v1/auth/google/callback`) |
| `STRIPE_SECRET_KEY` | Yes | Stripe secret API key (`sk_test_...`) |
| `STRIPE_WEBHOOK_SECRET` | Yes | Stripe webhook endpoint signing secret |
| `PAYMENT_CURRENCY` | No | Currency for Stripe checkout (default: `bdt`, e.g. `usd`, `eur`) |
| `EMAIL_SENDER_SMTP_*` | Yes | SMTP configuration (Host, Port, User, Pass, From) |
| `CLOUDINARY_*` | Yes | Cloudinary cloud name, API key, and secret for medical asset uploads |
| `FRONTEND_URL` | Yes | Frontend origin for CORS whitelist |
| `SUPER_ADMIN_EMAIL` | Yes | Initial super administrator seed account |
| `SUPER_ADMIN_PASSWORD` | Yes | Initial super administrator seed password |
| `GROQ_API_KEY` | No* | Primary LLM API key for `/api/v1/rag/query` (`llm.service.ts`) |
| `HF_API_KEY` | No* | Fallback HuggingFace Router API key for 384-d embeddings (`embedding.service.ts`) |
| `OPENROUTER_API_KEY` | No* | Primary embedding API key and fallback LLM API key for RAG |
| `RAG_GROQ_MODEL` | No | Groq model override (default: `openai/gpt-oss-120b`; mapped to `envVars.RAG.GROQ_MODEL` in `env.ts`) |
| `RAG_EMBEDDING_MODEL` | No | Embedding model override (default: `nvidia/llama-nemotron-embed-vl-1b-v2:free`) |
| `OPENROUTER_EMBEDDING_MODEL` | No | OpenRouter embedding model override (default: `nvidia/llama-nemotron-embed-vl-1b-v2:free`) |
| `OPENROUTER_LLM_MODEL` | No | OpenRouter fallback LLM override (default: `google/gemma-4-26b-a4b-it:free`) |
| `RAG_CHUNK_SIZE` | No | Character chunk size for RAG ingestion (default: `900`) |
| `RAG_CHUNK_OVERLAP` | No | Character overlap between RAG chunks (default: `120`) |
| `RAG_DOC_DIRS` | No | Comma-separated markdown directories to reindex (default: `docs`) |

*\*RAG keys are not enforced at boot (`env.ts`), but calling RAG endpoints requires at least one embedding key (`OPENROUTER_API_KEY` or `HF_API_KEY`) and at least one LLM key (`GROQ_API_KEY` or `OPENROUTER_API_KEY`).*

---

## 🗄️ Database & Schema Management

Prisma schemas are modularized under `prisma/schema/`:
- `auth.prisma`: BetterAuth models (User, Session, Account, Verification)
- `admin.prisma`, `doctor.prisma`, `patient.prisma`: User domain extensions
- `schedule.prisma`, `appointment.prisma`: Scheduling engine
- `payment.prisma`: Stripe transaction tracking
- `prescription.prisma`, `review.prisma`, `specialty.prisma`: Clinical records
- `medicalReport.prisma`, `patientHealthData.prisma`, `notification.prisma`, `enums.prisma`: Patient records, notifications, and shared enums
- `rag.prisma`: `DocumentEmbedding` (`document_embeddings`) storing 384-d `pgvector` embeddings

Prerequisite SQL scripts under `prisma/sql/`:
- `01_enable_pgvector.sql`: `CREATE EXTENSION IF NOT EXISTS vector;` (run before migrating)
- `02_rag_vector_indexes.sql`: HNSW cosine index (`idx_document_embeddings_embedding_hnsw`) on `document_embeddings.embedding`

### Commands
```bash
pnpm generate        # Generate Prisma Client
pnpm migrate         # Run Prisma migrations in development
pnpm migrate:deploy  # Apply pending migrations in production
pnpm studio          # Launch Prisma Studio web visualizer
```

---

## 📚 TypeScript API Reference (TypeDoc)

Generate complete static HTML TypeScript reference documentation:
```bash
pnpm run docs:typedoc
```
The output is emitted to `docs/typedoc/index.html`.