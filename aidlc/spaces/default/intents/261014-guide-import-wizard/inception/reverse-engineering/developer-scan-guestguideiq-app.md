# Developer Code Scan: guestguideiq-app (backend)

**Intent:** `261014-guide-import-wizard` (Guide Import Wizard)
**Repo:** `guestguideiq-app` at HEAD `80ca393c25b01896b09d3dda4b761b2cab069538` ("Show a place's imported price to guests when nobody wrote one (#72)")
**Scan type:** focused scan, run because the existing CodeKB store is stale. It covers the code this feature touches: onboarding, guide storage, property details, the AI/chat provider seam, logging and redaction, config and secrets, rate limiting, background jobs, infra and CI.
**Scan date:** 2026-10-17

## Developer Code Scan Results

### Scan Coverage
- **Analyzed deeply**:
  - src/onboarding/routes.ts
  - src/onboarding/service.ts
  - src/onboarding/repository.ts
  - src/onboarding/propertyDetails.ts
  - src/onboarding/propertyRoutes.ts
  - src/guide/routes.ts
  - src/guide/service.ts
  - src/guide/repository.ts
  - src/guide/propertyLookup.ts
  - src/guide/importedPrice.ts
  - src/property/routes.ts
  - src/property/service.ts
  - src/property/ownership.ts
  - src/chat/provider.ts
  - src/lib/logger.ts
  - src/lib/errors.ts
  - src/lib/otel.ts
  - src/jobs/expireEvents.ts
  - src/app.ts
  - src/config.ts
  - src/wiring.ts
  - prisma/schema.prisma (Property, OnboardingProgress, GuideContent, GuideSection and Media models; the list of models and enums)
  - package.json
  - infra/lib/backend-api-stack.ts (RDS, log group, public Fargate service, autoscaling, migration task, EventBridge sweep, alarms, WAF)
  - .github/workflows/ci.yml (job graph, gates, deploy gating)
- **Skimmed only**:
  - src/ratelimit/ (memoryStore.ts, plugin.ts). This is outside the snapshot set. I read it only to answer the rate-limiting question and do not count it as analyzed.
  - src/chatmodule/service.ts (the retry loop and error-detail shape only)
  - src/server.ts (listener setup only)
  - src/lib/corsOrigin.ts, src/lib/dayBoundary.ts, src/lib/ids.ts, src/lib/propertyZone.ts, src/lib/publicMediaUrl.ts (listed by size only; not relevant to this feature)
  - prisma/migrations/20260921000000_schema_v2_amended/migration.sql (guide_sections DDL and the backfill comment, found by grep)
  - prisma/seed.ts and prisma/seedData.ts (grep only: seeds write `GuideContent.sections`)
  - tests/ (directory listing; the `onboarding.test.ts` scenario names)
  - vitest.config.ts (coverage include, exclude and thresholds, by grep)
  - infra/bin/backend-api.ts (region default, by grep)
  - admin-api/ (not read)
  - `.claude/worktrees/` was ignored entirely

### Packages Found
- `guestguideiq-app` — Node service (Fastify API: a public listener plus an internal 127.0.0.1 listener) — TypeScript — the GuestGuideIQ backend API (u1-backend-api)
- `admin-api/` — separate package with its own lockfile — TypeScript — ops console, deployed as a sidecar container (not scanned)
- `infra/` — AWS CDK app with its own package.json — TypeScript — `GuestGuideIQ-BackendApi-<env>` stack

### Build System
- **Type**: npm + `tsc` (`tsc -p tsconfig.build.json` builds into `dist/`), with Prisma 5 for the schema and migrations, and a multi-stage Dockerfile (targets `runtime` and `migrate`)
- **Config Files**: package.json, package-lock.json, tsconfig.json, tsconfig.build.json, vitest.config.ts, prisma/schema.prisma, Dockerfile, docker-entrypoint.sh, infra/cdk.json, infra/package.json
- **Build Dependencies**: `infra` builds the root Dockerfile as an asset (`fromAsset('..', { target: 'runtime' | 'migrate' })`). The `migrate` image carries `dist/`, and the EventBridge sweep reuses that image. `admin-api` is built and tested in its own CI job.

### APIs Discovered
- REST (Fastify): onboarding — `src/onboarding/routes.ts` — 6 endpoints, all under `/v1/properties/:propertyId/onboarding`:
  - `GET /v1/properties/:propertyId/onboarding` (status)
  - `POST .../property-basics`
  - `POST .../content-source/scratch`
  - `POST .../content-source/pdf`. **The body is already-extracted JSON `{ succeeded: boolean, sections?: [{title, body}] }`, not a file.** No PDF is uploaded, parsed or read anywhere in the backend.
  - `POST .../content-review/confirm`
  - `POST .../finish`
- REST: property details — `src/onboarding/propertyRoutes.ts` — 2 endpoints: `GET /v1/properties/:propertyId` returns the arrival facts, including `wifiPassword`. `PATCH /v1/properties/:propertyId` takes `name` plus partial detail fields; an absent key means "leave alone" and `null` means "clear".
- REST: property creation and billing — `src/property/routes.ts` — 2 endpoints: `POST /v1/properties` and `PATCH /v1/properties/:propertyId/billing`
- REST: guide — `src/guide/routes.ts` — 6 endpoints: `GET /v1/guides/:propertyId`, `PATCH /v1/guides/:propertyId` (replaces the whole `sections` array), `POST .../publish`, `POST .../unpublish`, `POST .../favorites` and `DELETE .../favorites/:itemType/:itemId`
- Internal port: `ChatProvider.reply(message, GroundingContext)` — `src/chat/provider.ts` — 1 method. The only implementation is `NullChatProvider`, which always throws `ChatProviderNotConfiguredError`.
- All property-scoped routes use `preHandler: [authenticate(jwtSecret), requireOwnership(properties, 'propertyId')]`. Ownership is read from the path param.

### Frameworks & Libraries
- fastify — ^5.12.3 — HTTP server. **No `bodyLimit` override, so the default is 1 MiB.** No multipart plugin is installed.
- @fastify/cors — ^11.3.0 — CORS driven by config (`ALLOWED_ORIGINS`, `ALLOWED_ORIGIN_SUFFIXES`); allowed methods are GET, POST, PATCH, DELETE and OPTIONS
- @prisma/client / prisma — ^5.18.0 — PostgreSQL 16 ORM and migrations
- pino — ^9.3.2 — structured logging with path-based redaction
- jsonwebtoken ^9.0.2 and bcryptjs ^3.0.3 — auth
- stripe — ^16.8.0 — billing adapter
- @opentelemetry/* — sdk-node ^0.222.0, instrumentation-http — tracing, off by default (`OTEL_ENABLED=false`)
- vitest ^5 with @vitest/coverage-v8, supertest — tests
- eslint ^8 (@typescript-eslint ^8), prettier ^3 — lint and format
- **Not present:** any `@aws-sdk/*` package (no Bedrock runtime client), any PDF parsing library, `@fastify/multipart`, and any job or queue library.

### Test Coverage
- **Test Directories**: tests/bdd (28 scenario files, including `onboarding.test.ts` with PDF success and failure scenarios), tests/unit, tests/integration (includes `schemaV2.pg.test.ts`), tests/doubles (in-memory repositories and a `fakeChatProvider.ts`), tests/factories, tests/helpers, tests/smoke.test.ts
- **Test Frameworks**: vitest and supertest. BDD scenarios wire the real app and substitute doubles only at the repository port.
- **Coverage Config**: present. `vitest.config.ts` sets the 80% lines threshold over `src/**/*.ts` and excludes `src/server.ts`, `src/db/prismaClient.ts`, `src/wiring.ts` and **`src/jobs/**`**.

### Code Quality Indicators
- **Linting**: ESLint (`npm run lint` over `src`, `tests` and `prisma`) and a Prettier check. Both are blocking in CI.
- **CI/CD**: `.github/workflows/ci.yml`. Job `backend-api` runs lint, format check, typecheck, build, `prisma migrate deploy` against a real Postgres, a seed smoke test (run twice), tests with the coverage gate, `npm audit --audit-level=high`, gitleaks, Semgrep, CDK synth and Checkov. Job `admin-api` runs a parallel set of gates.
  - `deploy-staging` and `integration-test-staging` are placeholders that say "Not yet implemented".
  - `deploy-production` runs only on `workflow_dispatch` against the default branch. Its `environment: production` is a label for the OIDC subject, not a reviewer gate (GitHub plan limit).
  - `smoke-test-production` runs `scripts/smoke-test.mjs` against `https://api.guestguideiq.com`.
  - A second workflow, `load-locality-content.yml`, also exists.
- **Documentation**: README.md and docs/ are present. Inline doc comments are dense and explain why decisions were made, citing BR and NFR IDs throughout. They are high quality.

### Technical Debt Signals
- **Two stores for guide sections, and only one of them is live.** `GuideContent.sections` is a JSON array (`prisma/schema.prisma`, `model GuideContent`), marked "DEPRECATED [v2]: replaced by GuideSection. Dual-write until readers move." The `GuideSection` table (`model GuideSection`: slug, category, position, isPublished, media) exists, created in `20260921000000_schema_v2_amended`. However, **no code in `src/` reads or writes `guide_sections`**. `GuideRepository.setSections` writes only the JSON column (`src/guide/repository.ts`, `setSections`). The guest read path returns `record.sections` from the JSON column (`src/guide/service.ts`, `getForGuest`). The seeds also write only the JSON. The "dual-write" in the comment is not implemented.
- **The PDF onboarding route is a stub contract.** `importFromPdf` (`src/onboarding/service.ts`) accepts client-supplied `sections` and passes them straight to `guide.setSections` with no per-section validation: no title or body type check, no length limit and no section count limit. `GuideService.updateSections` has the same gap; it only checks `Array.isArray`. Both overwrite every existing section; neither merges.
- **Onboarding is a strict step machine.** `assertStep` returns 409 CONFLICT unless the step is `content_source`, so the import route is unreachable once a property has moved past that step (for example, an existing host re-importing a guide). The steps are `property_basics → content_source → content_review → confirm → completedAt`. `OnboardingStep` is a Postgres enum, so adding a step needs a migration.
- **Logger redaction does not cover this feature's sensitive fields.** `LOG_REDACT_PATHS` (`src/lib/logger.ts`) lists `password`, `passwordHash`, `*.password`, `*.passwordHash`, authorization headers, `stayToken` and `token`. It does **not** cover `wifiPassword`, `*.wifiPassword`, `sections`, `body`, or any guide or listing text. Fastify does not log request bodies by default. However, `request.log.error({ err })` and `request.log.warn({ err })` in `src/app.ts` (`registerErrorHandler`) serialize whole error objects. An error whose message embeds input values (Prisma validation errors do this) would put that text in CloudWatch.
- **Provider error text is echoed to the client.** `src/chatmodule/service.ts` (around line 183) returns `lastError.message` in the 504 `details`. If that pattern is copied to a Bedrock call, provider error text, which can quote input, would reach the client.
- **Chat has a retry but no actual timeout.** The loop retries once after `RETRY_BACKOFF_MS = 1000`, but `provider.reply` is never raced against a timer, despite the "timeout + retry" comment.
- **Rate limiting is per process and effectively not per client behind the ALB.** `InMemoryRateLimitStore` (`src/ratelimit/memoryStore.ts`) keeps buckets in memory, while production runs 2 to 6 tasks. `keyByClientIp` uses `request.ip`, and `Fastify({ ... })` in `src/app.ts` does not set `trustProxy`, so behind the ALB `request.ip` is the load balancer's address. No per-account or per-property limiter exists. A cross-task limit (a per-host monthly import cap) cannot be built on the existing store.
- **Coverage excludes `src/jobs/**`,** so a new background worker placed there would carry no coverage gate.
- **No WAF on the public ALB.** WAF (KnownBadInputs plus an IP allowlist) is attached only to the admin ALB (`infra/lib/backend-api-stack.ts`, around lines 527 to 574).

## Handoff Summary
- **Intent-relevant finding**: The backend has none of the three moving parts this feature needs. It has only a seam for each.
  1. **No file ingestion.** `POST /v1/properties/:propertyId/onboarding/content-source/pdf` (`src/onboarding/routes.ts`, lines 61 to 70) takes pre-extracted `{succeeded, sections}` JSON and writes it as draft through `guide.setSections` (`src/onboarding/service.ts`, `importFromPdf`). There is no multipart plugin, no PDF library, and the default Fastify body limit of 1 MiB applies (`src/app.ts`, line 122). A 10 MB upload needs `@fastify/multipart` (or a raw-body route) with a raised limit scoped to that route.
  2. **No AI client.** `ChatProvider` and `NullChatProvider` (`src/chat/provider.ts`) are the only AI abstraction. They are chat-shaped (`reply(message, GroundingContext)`), not extraction-shaped. `resolveChatProvider` (`src/wiring.ts`, lines 61 to 67) throws on any value other than `"null"`. There is no `@aws-sdk/*` dependency at all (`package.json`).
  3. **No in-API background mechanism.** The only job is `src/jobs/expireEvents.ts`: a standalone script run hourly by an EventBridge rule as a Fargate RunTask that reuses the migration task definition (`infra/lib/backend-api-stack.ts`, around lines 618 to 668). It has no queue, no worker and no job table.

  Storage targets for the results:
  - Guide sections land today only in `GuideContent.sections` (JSON, deprecated). The `GuideSection` table exists, but no code reads or writes it.
  - Property details are columns on `Property`, including `wifiNetwork` and a clear-text `wifiPassword` (VarChar 120, served to stay-link holders by design; `prisma/schema.prisma`, `model Property`). These are validated through `parsePropertyDetails` and `assertPairedFields` (`src/onboarding/propertyDetails.ts`), with matching CHECK constraints.
  - No draft or import-job table exists.
- **Risks / follow-up**:
  - **Section store decision.** Which store does the import write: `GuideContent.sections` (the one every reader uses today) or the `GuideSection` rows (the intended future store, unused)? Writing only `GuideSection` would make imported content invisible to the guest and owner views. Writing only the JSON deepens the deprecated path.
  - **No codes in the draft versus the Wi-Fi field.** The intent removes Wi-Fi passwords before Bedrock and keeps codes out of the draft. But `Property.wifiPassword` is a first-class field the host is expected to fill, and the "Keep" path for a detected Wi-Fi password has an obvious destination there. Door and alarm codes have no column. A design decision is needed on whether a kept Wi-Fi password is written straight to `Property.wifiPassword` at save time, never to the draft.
  - **Overwrite semantics.** Both `setSections` paths replace the whole array. "Importing over existing content" needs an explicit merge or replace rule. The onboarding route is also 409-locked outside `content_source`.
  - **Background reading versus the ALB.** No `idle_timeout` attribute is set, so the ALB default of 60 seconds applies (`infra/lib/backend-api-stack.ts` sets only `drop_invalid_header_fields`). A synchronous Bedrock call on a 25-page document risks exceeding it. In-process background work (holding the PDF in memory, per the feasibility learning) runs on one of 2 to 6 tasks. A deploy (`minHealthyPercent` 100 in prod, circuit breaker on) or a scale-in can kill a job mid-read, so the draft and status must be persisted in Postgres for resumability and status polling.
  - **IAM.** The public service's task role has no policy statements added; the only `addToPolicy`-style grants in the stack are Secrets Manager injections. Calling Bedrock needs an explicit `bedrock:InvokeModel` grant, scoped to the chosen model and inference-profile ARNs in US regions. The stack region defaults to `us-east-1` (`infra/bin/backend-api.ts`).
  - **Egress.** Tasks run in `PRIVATE_WITH_EGRESS` subnets. A comment around line 187 discusses interface endpoints versus NAT cost. Bedrock traffic will go through NAT unless a `bedrock-runtime` VPC endpoint is added.
  - **Spend guardrails.** There is nothing to build on: no per-account or per-property limiter, no shared store, and the IP key is the ALB's address. A monthly per-host import limit needs a persisted counter in Postgres. The roughly $20 per month cap needs its own control; a Budget and Cost Anomaly email exists per the infra comments but does not stop spend.
  - **Logging.** Add `wifiPassword`, `*.wifiPassword` and any import-text field paths to `LOG_REDACT_PATHS`. Do not log raw `err` objects from the Bedrock or PDF path, and do not echo `lastError.message` to clients the way the chat service does (`src/chatmodule/service.ts`, around line 183). Log retention is one month (`BackendApiLogGroup`).
  - **Backups.** RDS `backupRetention` is 30 days. Any draft or import text persisted in Postgres (codes excluded) will live in snapshots for 30 days after deletion. Note this for the "secrets kept out" and retention promises.
  - **Data deletion.** `Property` cascades to `GuideContent`, `GuideSection` and `OnboardingProgress`. A new draft table should cascade from `Property` as well.
  - **CI gates.** CI gates are real and blocking: lint, format, typecheck, build, tests with 80% lines, npm audit (high), gitleaks, Semgrep and Checkov. A new runtime dependency (AWS SDK, PDF parser, multipart) must pass `npm audit --audit-level=high`. New worker code under `src/jobs/` would fall outside coverage. Staging is a placeholder and production is deployed only by manual `workflow_dispatch`, which matches the staging override already recorded in feasibility.
