# Contributing to Medix

Thank you for contributing to Medix!

## Development Workflow

1. **Fork & branch** from `development` (or the target branch noted in an issue).
2. **Install dependencies**:
   ```bash
   pnpm install
   ```
3. **Configure local environment variables**:
   - Copy `backend/.env.example` to `backend/.env`.
   - Copy `frontend/.env.example` to `frontend/.env.local` (or `frontend/.env` when using `docker-compose.dev.yaml`).
   - Make sure `frontend` `JWT_ACCESS_SECRET` matches `backend` `ACCESS_TOKEN_SECRET`.
4. **Database setup** (if modifying Prisma schemas or testing RAG):
   - Enable `pgvector` before migrating: `psql "$DATABASE_URL" -f backend/prisma/sql/01_enable_pgvector.sql`
   - Run `pnpm db:generate && pnpm db:migrate`
   - Create HNSW index: `psql "$DATABASE_URL" -f backend/prisma/sql/02_rag_vector_indexes.sql`

## Required Checks Before Opening a PR

Run these from the repository root:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

If you change `backend/package.json` or `frontend/package.json`, run `pnpm sync:lockfiles` so container builds stay in sync with the workspace lockfile.

For UI changes affecting Admin, Doctor, or Patient flows, consider running the multi-agent visual/UX critic gate (`pnpm critic:seed && pnpm critic:run` or `pnpm build:verify`) and attaching any relevant notes from `docs/critic-reports/`. See [`docs/adr/0003-multi-agent-critic-quality-gate.md`](docs/adr/0003-multi-agent-critic-quality-gate.md) for thresholds.

## Pull Request Guidelines

- Keep PRs focused and use conventional commit prefixes (`feat:`, `fix:`, `docs:`, `ci:`, `refactor:`).
- Do not commit `.env` files, secrets, or personal credentials.
- Update relevant docs (`README.md`, `backend/README.md`, `docs/`) when adding modules, routes, or environment variables.
