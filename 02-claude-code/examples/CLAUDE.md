# Project: shop-api

Node/TypeScript API (Express + Prisma + PostgreSQL).

## Commands
- `npm run dev` — local server (port 3000)
- `npm test` — tests (Vitest). Run a single test: `npx vitest run path/to/test`
- `npm run lint` — ESLint + Prettier
- `npm run typecheck` — tsc --noEmit

## Conventions
- Strict TypeScript, no `any`.
- ES module imports (`import`), never `require`.
- One endpoint = one file in `src/routes/`, business logic in `src/services/`.
- Errors go through `AppError` (`src/lib/errors.ts`).

## Workflow
- Always run `npm run typecheck` and `npm test` after a change.
- Prefer running a targeted test over the whole suite.
- Never modify existing migration files in `prisma/migrations/`.

## Known pitfalls
- Amounts are in **cents** (int), never floats.
- `src/legacy/` is frozen: don't touch it without asking.
