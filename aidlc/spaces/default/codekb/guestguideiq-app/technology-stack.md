# Technology Stack — `guestguideiq-app`

**Derived from** three passes:
- The **focused scan of 2026-10-17** at `80ca393` (intent `261014-guide-import-wizard`). It re-read `package.json` in full, `infra/lib/` and `.github/workflows/ci.yml`; facts marked "(verified at `80ca393`)" come from it.
- The **focused scan of 2026-09-30** at `ce69629`. It re-confirmed the data-layer facts marked "(verified at `ce69629`)"; they were not re-verified at `80ca393`.
- The **prior full scan** at `76d190d` (2026-09-07), *carried forward, not re-verified* where neither focused scan reached.

Dependency relationships are in `dependencies.md`.

---

## Languages and Runtimes *(carried forward, not re-verified)*

| Item | Value at `76d190d` |
|---|---|
| Language | TypeScript (both services and both CDK apps) |
| Declared engine | `engines.node >= 18.18` |
| Container base | `node:20-slim` |
| CI runtime | Node 24 |
| Compile target | ES2022, CommonJS |

At `76d190d` three Node major versions were in play: 18.18 declared, 20 shipped and 24 tested.

## Core Libraries (verified at `80ca393` from `package.json`)

`engines.node` is still `>=18.18`.

**Runtime dependencies (12):**

| Package | Version | Purpose |
|---|---|---|
| `fastify` | ^5.12.3 | HTTP server. No `bodyLimit` override, so 1 MiB. |
| `@fastify/cors` | ^11.3.0 | CORS from config |
| `@prisma/client` | ^5.18.0 | ORM client |
| `pino` | ^9.3.2 | Structured logging with path-based redaction |
| `jsonwebtoken` | ^9.0.2 | Owner and internal JWTs |
| `bcryptjs` | ^3.0.3 | Password hashing |
| `stripe` | ^16.8.0 | Billing adapter |
| `@opentelemetry/api` | ^1.9.1 | Tracing API |
| `@opentelemetry/sdk-node` | ^0.222.0 | Tracing SDK, off unless `OTEL_ENABLED=true` |
| `@opentelemetry/instrumentation-http` | ^0.222.0 | HTTP instrumentation |
| `@opentelemetry/resources` | ^2.11.0 | Resource attributes |
| `@opentelemetry/semantic-conventions` | ^1.43.0 | Attribute names |

**Dev dependencies:** `typescript` ^5.5.4, `prisma` ^5.18.0, `vitest` ^5.0.0 with `@vitest/coverage-v8` ^5.0.0, `supertest` ^7.0.0, `eslint` ^8.57.0 with `@typescript-eslint/*` ^8.71.1 and `eslint-config-prettier` ^9.1.0, `prettier` ^3.3.3, `tsx` ^4.17.0, `pino-pretty` ^11.2.2, `@types/node` ^24.13.3. This corrects the prior store's "`@typescript-eslint` 7".

**Not present (verified at `80ca393`)**, each of which intent `261014-guide-import-wizard` would need or choose:
- any `@aws-sdk/*` package, so no Bedrock runtime client and no S3 client;
- any PDF parsing or text-extraction library;
- `@fastify/multipart` or any other upload parser;
- any queue, job or scheduler library.

u2 adds `axios` ^1.7.4 and `nock` *(carried forward)*.

## Data Layer (verified at `ce69629`)

| Concern | Technology | Relevance to `260927-places-filters` |
|---|---|---|
| Database | PostgreSQL (RDS in production) | — |
| Spatial support | **None. There is no PostGIS extension** (`schema.prisma:433-437`). | Distance and nearby are computed in TypeScript (`src/poi/geo.ts`: haversine plus a bounding box), backed by a plain `@@index([latitude, longitude])`. That is fine for a host's small pick list and for a 200 km locality search. It is not a spatial index. |
| Taxonomy table | `poi_categories`, created outside Prisma | Category filters read it through `PoiCategory`. |
| Materialized view | `locality_category_counts` (unmodelled) | Counts legacy `pois.category`. It is not usable for per-property category counts. |
| Time handling | IANA zone strings on `LocalityEntity`, `Property` and `Area`; `src/lib/dayBoundary.ts` `endOfDayInZone` | No date library dependency was reported. `PlaceHours` times are plain `HH:MM` strings with no parser. |

## Integrations Relevant to the Intent (verified or skimmed at `ce69629`)

- **Maps: none in the backend.** There is no map SDK, map key or geocoding client. `src/config.ts` has only Google OAuth keys (`:26-45`). A Google Maps JavaScript key would live only in the frontend: it is public and must be domain-restricted.
- **No CSP or helmet in `src/app.ts`.** Map script and tile origins must be allowed by the frontend host's security headers (see `team.md` Deployment).
- **Geocoding** is referenced only as an out-of-band path in schema comments (`Property.geocodeQuality`, `geocodedAt`, `schema.prisma:230-240`). No geocoder is wired in `src/`.
- **Content loading.** `.github/workflows/load-locality-content.yml` runs `prisma/seedLocalityContent.ts` as a one-off ECS task with OIDC. It is the only production content producer found, and its `LocalityPOI` type has no coordinate field.

## Integrations Relevant to Intent `261014-guide-import-wizard` (verified at `80ca393`)

- **AI: none live.** The `ChatProvider` port has only `NullChatProvider`; `CHAT_PROVIDER` defaults to `"null"` and any other value fails at startup. The product's first AI call will be whatever this intent adds.
- **AWS from application code: none.** No AWS SDK; the app talks to AWS only through what ECS injects (Secrets Manager values as environment variables).
- **Bedrock access: not granted.** The task role has no `bedrock:InvokeModel` statement, and there is no `bedrock-runtime` VPC endpoint, so calls would leave through the single NAT gateway. The stack region defaults to `us-east-1`.
- **File handling: none.** No upload parser, no object storage client, no PDF library.

## Build, CI and AWS

- npm with independent lockfiles (root, `admin-api/`, `infra/` at least), `tsc -p tsconfig.build.json` into `dist/` and no bundler *(lockfile count carried forward)*.
- Multi-stage Docker with `runtime` and `migrate` targets; `infra/` builds both as assets (verified at `80ca393` through `infra/lib/`).
- AWS CDK v2 (verified at `80ca393` for `infra/lib/backend-api-stack.ts`).
- CI: `.github/workflows/ci.yml` (verified at `80ca393`; gates in `code-quality-assessment.md`) and `load-locality-content.yml` (name only).
- AWS services in the u1 stack (verified at `80ca393`): VPC with one NAT gateway, ECS Fargate, ALB (public and admin), RDS PostgreSQL 16 with 30-day backups, Secrets Manager, CloudWatch Logs (one-month retention) and alarms, EventBridge (the hourly sweep), WAF (admin ALB only) and GitHub OIDC for deploys. ACM and SSM are carried forward from `76d190d`.
- Not seen in `infra/lib/` at `80ca393`: Bedrock permissions, SQS, S3 buckets for uploads, Redis and API Gateway. The guest `GuestMedia.url` comment mentions a "media bucket" served at `/media/<key>`; whether that bucket exists elsewhere was not checked.

## Version Risks

- ESLint 8 has reached end of life (re-confirmed at `80ca393`: `eslint` ^8.57.0).
- `@types/node` ^24 is ahead of the shipped Node 20 (re-confirmed at `80ca393` for `@types/node`; the Node 20 base image is carried forward).
- Three Node major versions are in play *(carried forward)*.

## Relevance to the Frontend

The backend stack does not constrain the frontend framework. There is still **no machine-readable contract**; the hand-kept `docs/frontend-contract-delta.md` is the nearest thing. New guest place fields added for this intent (coordinates, distance, zone or `openNow`) will have to be mirrored by hand in the frontend's API-client types. That is a contract-drift point for the team's live-backend E2E suite to guard.
