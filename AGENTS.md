# AGENTS.md

Repository-wide guidance for coding agents, including Linear, Codex, Claude Code, and WARP. Read this file before making changes and preserve the conventions of the package you edit.

## Overview

Telegram Mini App template built as a TypeScript pnpm + Turborepo monorepo. It contains a Vue client, a NestJS API, shared database and API packages, and development tooling. Read each package's `package.json` before choosing commands; not every package implements every Turbo task.

- `apps/mini-app` (`tma`) — Vue 3 + Vite Telegram Mini App with Vue Router, TanStack Vue Query, Telegram SDK, and TON Connect
- `packages/api` (`@pkg/api`) — API contracts, fetcher configuration, and Orval SDK generation
- `packages/madevs` (`@repo/madevs`) — experimental Telegram development helper using ngrok

- `apps/api` — NestJS REST API (PostgreSQL via Prisma, Redis caching, Swagger docs at `/api`)
- `packages/db` — Prisma client + auto-generated Zod schemas (via `prisma-zod-generator`)
- `packages/shared` — shared utilities (built with tsup, ESM + CJS)
- `tooling/env` — Zod-validated env loader (`@tooling/env/server`, `@tooling/env/vite`)
- `tooling/eslint` — shared ESLint flat config (`@tooling/eslint/base`)
- `tooling/typescript` — shared tsconfig bases (`base.json`, `node.json`, `browser.json`)

## Commands

All commands run from the repo root via Turbo unless working in a specific package.

```bash
pnpm install          # install all dependencies
pnpm build            # build all packages + format
pnpm lint             # lint all packages
pnpm test             # run all tests (vitest, requires build first per turbo.json)
pnpm format           # prettier --write on all ts/tsx/md/json files
```

**Database** (requires `DATABASE_URL` in env):

```bash
pnpm db:generate      # prisma generate (regenerates Prisma client + Zod schemas)
pnpm db:migrate       # prisma migrate dev (create + apply a new migration)
pnpm db:deploy        # prisma migrate deploy (apply pending migrations in prod)
```

**Run a single test file** (from `apps/api`):

```bash
pnpm --filter api exec vitest run path/to/file.test.ts --reporter=verbose
# or using vitest directly:
pnpm --filter api exec vitest run src/user/user.service.spec.ts
```

**SDK generation** (if an OpenAPI-based SDK needs regenerating):

```bash
pnpm sdk:generate
```

## Environment Variables

Each app/package loads env via `@tooling/env/server`. Required vars (see `tooling/env/src/server.ts`):

| Variable       | Required | Default                  |
| -------------- | -------- | ------------------------ |
| `DATABASE_URL` | yes      | —                        |
| `PORT`         | no       | `4000`                   |
| `NODE_ENV`     | no       | `development`            |
| `REDIS_URL`    | no       | `redis://localhost:6379` |
| `CACHE_TTL`    | no       | `60000` (ms)             |
| `CORS_ORIGINS` | no       | `*`                      |

App-only secrets must **not** go into `serverEnvSchema`: `packages/db/prisma.config.ts` imports it, so prisma CLI commands would start requiring them. Extend it from the app instead (`serverEnvSchema.extend({...})`).

### Where env files live

- **Root `.env`** — the only file `docker compose` reads. Holds the postgres credentials as parts (`POSTGRES_USER`/`POSTGRES_PASSWORD`/`POSTGRES_DB`); `docker-compose.yaml` assembles the container `DATABASE_URL` from them with the in-network hostname `postgres`. Also used by root-level prisma/orval commands (which need the `localhost` variant). Required vars use `${VAR:?message}` so `docker compose up` aborts by name when one is missing.
- **`packages/db/.env`** — prisma CLI on the host.
- **`apps/api/.env`** — `pnpm dev` on the host.
- **`packages/api/.env`** — orval / sdk generation.

The per-package files point at `localhost` and are never mounted into containers. When adding a new runtime variable, add it to `serverEnvSchema`, to the `api` service's `environment:` block in `docker-compose.yaml`, and to `.env.example`.

## Architecture

### Request / Response envelope

Every HTTP response from the API is wrapped by `ResponseInterceptor` and `HttpExceptionFilter`:

```ts
{ success: true,  data: T }      // 2xx
{ success: false, error: string } // 4xx/5xx
```

The `HttpResponseSchema` Zod helper in `apps/api/src/common/schemas/http.response.schema.ts` produces a discriminated union for client-side typing.

### DTO pattern

DTOs are created from the auto-generated Zod schemas using `createZodDto` from `nestjs-zod`. The flow is:

1. Define/update a model in `packages/db/prisma/schema.prisma`
2. Run `pnpm db:generate` — this regenerates `packages/db/generated/zod/schemas.ts` (do **not** edit this file manually)
3. Import the relevant `*ZodSchema` from `@pkg/db/schemas` in `apps/api/src/common/dto/`
4. Create DTOs with `createZodDto(SomeZodSchema)` and annotate controller responses with `@ZodResponse({ type: ResDto })`

### Cache layer

`CacheModule` (global) provides a two-layer cache via `cacheable`:

- **Primary**: in-memory LRU (5 s TTL, 5000 entries)
- **Secondary**: Redis (`REDIS_URL`)

`QueryCacheInterceptor` (registered as `APP_INTERCEPTOR`) caches responses keyed by route path + a hash of the Prisma query shape fields (`where`, `select`, `include`, `orderBy`, `take`, `skip`). Apply `@UseInterceptors(QueryCacheInterceptor)` on a controller method to opt in to per-endpoint caching.

### Global NestJS modules

`PrismaModule` and `CacheModule` are `@Global()`, so `PrismaService` and the `CACHE_CLIENT` token are available in any module without re-importing.

### Adding a new resource

1. Create `apps/api/src/<resource>/<resource>.module.ts`, `.controller.ts`, `.service.ts`
2. Add DTOs in `apps/api/src/common/dto/<resource>.dto.ts` using `createZodDto`
3. Import the module in `apps/api/src/app.module.ts`

## Commit Conventions

Commits are linted by commitlint (conventional commits). Subject must be lowercase. Allowed types:

`config` | `feat` | `fix` | `chore` | `docs` | `refactor` | `test` | `perf` | `ci` | `build` | `revert`

Pre-commit hook runs `lint-staged` (prettier on staged `*.{js,ts,vue,css,md,json}` files).

## Agent quick start and verification

- Use the package manager pinned in root `package.json`, currently `pnpm@12.15.0`. The mini-app deployment workflow uses Node.js 22; this is a verified CI choice, not a repository-wide engines declaration.
- Install with `pnpm install --frozen-lockfile`. Do not change the lockfile or switch package managers unless dependency changes are part of the request.
- Read `README.md`, `.env.example`, and the target package scripts before starting services. Use development-only credentials and never commit `.env` files or secrets. Ask for missing credentials rather than inventing them.
- The README starts PostgreSQL and the payment service with `docker compose up postgres ton-payment-api --detach`. Check service configuration and required variables before running it; do not run deployment commands just to verify a documentation change.
- Use `pnpm dev` for workspace development, `pnpm --filter api dev` for the API, or `pnpm --filter tma dev` for the mini app. The experimental Telegram helper is `pnpm start:tg-dev`.
- For API tests, use `pnpm --filter api exec vitest run` for a finite run. The package's `test` script is plain `vitest`, so select run mode explicitly in noninteractive verification.
- For frontend changes, `pnpm --filter tma type-check` checks types and `pnpm --filter tma build-only` matches the build command used by `.github/workflows/gh-page.yml`. The package's full `build` also runs type checking.
- Root `pnpm build` runs Turbo builds and then `pnpm format`, which rewrites files. API lint also uses `--fix`. Review resulting diffs and avoid unrelated formatting changes.
- Keep Prisma models as the source of truth and regenerate derived schemas and SDK outputs using their scripts. Do not hand-edit generated output.
- Run database migration commands only against an intended development database. Do not reset data, deploy migrations, or expose tunnels as an incidental verification step.
- Before opening a pull request, review the diff for unrelated changes and secrets. Report the commands actually run, their results, and any checks blocked by services or credentials. Do not claim checks passed when they were not executed.

## Keeping this guide current

Update this file when package boundaries, setup requirements, or working commands change. Prefer package manifests, source configuration, and CI workflows over stale prose when they disagree. Preserve the backend architecture guidance above unless the implementation changes.
