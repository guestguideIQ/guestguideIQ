# Component Inventory — `guestguideiq-app`

**Derived from** three passes:
- The **focused scan of 2026-10-17** at `80ca393` (intent `261014-guide-import-wizard`). It verified `onboarding`, `guide`, `property`, `chat`, `jobs`, `app-runtime`, `persistence` (the property, onboarding, guide-content, guide-section and media models), `infra-u1` (`infra/lib/` only) and `ci-pipeline` (`ci.yml` only).
- The **focused scan of 2026-09-30** at `ce69629`. It verified `poi`, `guestcontext`, `destination`, `locality` and `guestaccess`, which were **not re-verified at `80ca393`**, plus the places parts of `guide` and `persistence`.
- The **prior full scan** at `76d190d`, preserved for the rest and marked *(carried forward, not re-verified)*.

The `###` headings below are the canonical component names that the scope block in `reverse-engineering-timestamp.md` uses. Endpoint contracts are in `api-documentation.md`.

**Health ratings:**
- **healthy**: sound and well tested for its purpose.
- **at-risk**: sound code, with a gap that blocks or complicates the current intent.
- **degraded**: known defects.

Components carried forward keep the prior scan's assessment, which may be stale.

---

## Components verified at `80ca393`

### onboarding

**Health**: at-risk for intent `261014-guide-import-wizard`. The step machine is sound and tested; the import step is a stub contract and is locked after onboarding.

**Responsibility**:
- The per-property onboarding step machine (`src/onboarding/service.ts`): `property_basics`, `content_source`, `content_review`, `confirm`, then completion. `assertStep` returns `409 CONFLICT` out of order (`:76-80`).
- The "PDF" import (`importFromPdf`, `:121-134`): accepts already-extracted `{ succeeded, sections? }`, writes sections through `guide.setSections` on success, and advances either way.
- Property details (`propertyRoutes.ts`, `propertyDetails.ts`): `GET` and `PATCH /v1/properties/:propertyId`, rename, `parsePropertyDetails` (`:83`) and `assertPairedFields` (`:181`).
- Its repository (`repository.ts`) reads and advances `OnboardingProgress` and reads and updates `Property` detail columns.

**Depends on**: `guide` (the `GuideRepository` port: `ensureExists`, `setSections`), `persistence`, `auth` (`authenticate`, `requireOwnership`), `property` (the ownership lookup).

**Depended on by**: `app-runtime` (route registration and wiring).

**Notes**:
- No per-section validation on import: no type, length or count checks.
- The import overwrites every existing section.
- No route returns a property to `content_source`, so a host who has finished onboarding cannot use the import.
- `wifiPassword` is stored and returned in clear text; there is no field for door or alarm codes.
- `OnboardingStep` is a Postgres enum; a new step needs a migration.

### property

**Health**: healthy.

**Responsibility**:
- Property creation (`POST /v1/properties`), with the locality resolved from the request's own host, never the body (BR1.2).
- Per-property billing (`PATCH /v1/properties/:propertyId/billing`, through `PropertyBillingService` in `service.ts`).
- The ownership directory (`ownership.ts`): `PropertyOwnershipLookup`, `PropertyDirectory` (`createPrismaPropertyDirectory`, `:46`) and `assertOwnership` (`:89`), which back the `requireOwnership` guard in `src/auth/middleware.ts:48`.

**Depends on**: `persistence`, `locality` (`resolveTenantHost` and `LocalityService`), `auth` (`authenticate`, `requireOwnership`).

**Depended on by**: every property-scoped route module through `requireOwnership`, including `onboarding`, `guide` and `guestaccess`.

**Notes**: deleting a `Property` cascades to `GuideContent`, `GuideSection` and `OnboardingProgress`. A new draft or import table should cascade the same way.

### chat

**Health**: degraded for any AI use. The port exists; no implementation does anything.

**Responsibility**: the `ChatProvider` port (`src/chat/provider.ts`): `reply(message, GroundingContext)` returning `{ text }`, plus `NullChatProvider`, which always throws `ChatProviderNotConfiguredError`.

**Depends on**: nothing external. No AI SDK is installed.

**Depended on by**: `chatmodule` (the guest chat service, skimmed) and `app-runtime` (`resolveChatProvider`, `src/wiring.ts:61-67`).

**Notes**:
- `resolveChatProvider` throws at startup for any value other than `"null"`.
- The port is chat-shaped, not extraction-shaped; a document reader needs its own port.
- The consuming `chatmodule` echoes `lastError.message` to the client and has no real timeout (TD-32, TD-33).

### jobs

**Health**: healthy for what it does; it is not a general background mechanism.

**Responsibility**: `src/jobs/expireEvents.ts`, a standalone entry point that flips `expiryStatus` on events whose last day has ended (BR6.2). EventBridge runs it hourly as a Fargate `RunTask` on the migration task definition, with the command `node dist/jobs/expireEvents.js` and two retries.

**Depends on**: `event` (`sweepExpired`), `persistence`.

**Depended on by**: `infra-u1` (the schedule).

**Notes**:
- It is one scheduled runner by design, because an in-process timer would run on every one of 2 to 6 tasks (the file's own comment).
- There is no queue, worker or job table.
- `vitest.config.ts` excludes `src/jobs/**` from coverage, so worker code placed here would carry no coverage gate (TD-35).

### app-runtime

**Health**: at-risk for the import intent: body size, redaction and client-address gaps.

**Responsibility**:
- `src/app.ts`: the public Fastify instance (`:122`), CORS from config (methods `GET`, `POST`, `PATCH`, `DELETE`, `OPTIONS`), the rate-limit `preHandler`, route registration and the error handler, which renders the `{ error: { code, message, details? } }` envelope and logs `{ err }` (`:280, 293`).
- `src/config.ts`: environment parsing, including `CHAT_PROVIDER` (default `"null"`, `:122`), `ALLOWED_ORIGINS` and `ALLOWED_ORIGIN_SUFFIXES` (`:129-130`) and `OTEL_ENABLED` (default false, `:133`).
- `src/wiring.ts`: the single composition root, including the in-memory rate-limit store and `resolveChatProvider`.
- `src/lib/logger.ts`: `LOG_REDACT_PATHS` (`:13-24`) and `createLogger`.
- `src/lib/errors.ts`: `AppError` and its subclasses, and `toErrorEnvelope`.
- `src/lib/otel.ts`: `startTracing`, opt-in.

**Depends on**: every domain component (construction), `ratelimit` (skimmed), `auth` *(carried forward)*.

**Depended on by**: `src/server.ts` (skimmed), which binds the public and internal listeners.

**Notes**:
- No `bodyLimit` (1 MiB default) and no multipart parser.
- No `trustProxy`, so `request.ip` is the ALB's address.
- Redaction misses `wifiPassword`, `*.wifiPassword`, nested `*.*.password`, and any guide or import text.
- No CSP or helmet (from `ce69629`, unchanged as far as `src/app.ts` shows).

### infra-u1

**Health**: at-risk for the import intent: no Bedrock grant, no WAF on the public ALB, a 60-second ALB idle timeout.

**Scope of this verification**: `infra/lib/backend-api-stack.ts` only. `infra/bin/backend-api.ts` was skimmed for the region default (`us-east-1`).

**Responsibility**: the `GuestGuideIQ-BackendApi-<env>` stack: VPC with one NAT gateway, RDS PostgreSQL 16 (30-day backups), the one-month log group, the public Fargate service and ALB (2 to 6 tasks, circuit breaker), the `admin-api` sidecar and its WAF-protected ALB, the migration task definition, the hourly EventBridge sweep and alarms.

**Depends on**: the root `Dockerfile` (`runtime` and `migrate` targets).

**Depended on by**: `ci-pipeline` (CDK synth, Checkov, `deploy-production`).

**Notes**: line references are in `architecture.md` § Deployment Topology.

### ci-pipeline

**Health**: healthy as a merge gate; deploy gating is deliberately reduced.

**Scope of this verification**: `.github/workflows/ci.yml` only. `load-locality-content.yml` was observed by name.

**Responsibility**:
- Job `backend-api`: lint, format check, typecheck, build, `prisma migrate deploy` on a real Postgres, seed smoke test twice, tests with the 80 % lines gate, `npm audit --audit-level=high`, gitleaks, Semgrep, CDK synth, Checkov. All blocking.
- Job `admin-api`: a parallel gate set.
- `deploy-staging` and `integration-test-staging`: skip behind `STAGING_ENABLED`.
- `deploy-production`: manual `workflow_dispatch` only; `environment: production` scopes the OIDC subject and is not a reviewer gate.
- `smoke-test-production`: `scripts/smoke-test.mjs` against `https://api.guestguideiq.com`.

**Depends on**: `infra-u1`, the root package scripts.

**Depended on by**: nothing in code; it gates every merge and deploy.

**Notes**: any new runtime dependency for the import (an AWS SDK client, a PDF parser, a multipart plugin) must pass `npm audit --audit-level=high` and the scanners.

---

## Domain components verified at `ce69629` (not re-verified at `80ca393`, except where a component notes it)

### poi

**Health**: at-risk. The code is sound and the geo logic is well tested; the problem is its reachability and its data.

**Responsibility**:
- The locality place catalogue.
- The owner-facing catalogue read (`GET /v1/pois?propertyId=`).
- The pure geo helpers in `geo.ts`: `haversineMeters`, `boundingBox` and `isValidLatLng`.
- A two-stage nearby search (`POIService.nearby`) and `nearProperty`, which reads property coordinates through `propertyCoordinates.ts`.

**Depends on**: `persistence`.

**Depended on by**:
- `guide`, which builds `GuestPOIView` from POI rows.
- `destination` and `event`, which use the haversine helpers.
- `chatmodule`, which counts curated items *(carried forward)*.

**Notes**:
- `nearby` and `nearProperty` are **unrouted** (`service.ts:97-99, 178-200, 257-261`).
- The owner projection has six fields plus `hostAdded` (`service.ts:219-227`).
- `browseByLocality` filters by published status, contradicting its interface comment (TD-26).
- The bounding-box antimeridian clamp is a documented limit (`geo.ts:57-59`).
- The catalogue is unpaginated (`repository.ts:166-171`).

### guide

**Health**: at-risk, because it projects without coordinates, still reads the deprecated favourite list, and stores sections in a deprecated single-copy JSON column.

**Re-verified at `80ca393`** for sections, publish state and routes (`src/guide/` was analyzed in full). The places projection details below are from `ce69629`.

**Section handling (verified at `80ca393`)**:
- `setSections` (`repository.ts:51-57`) replaces the whole `GuideContent.sections` JSON array and leaves `publishStatus` alone, so sections have one copy shared by the owner and guest views.
- `updateSections` (`service.ts:412-420`) checks only `Array.isArray`.
- Owner and guest reads both return `record.sections` (`service.ts:291, 395`).
- Nothing in `src/` reads or writes the `GuideSection` table. `repository.ts:6` exports a TypeScript type of the same name for the JSON element.
- `importedPrice.ts` is new since `ce69629` (the imported-price fallback shown to guests, HEAD commit #72); it is outside this intent.

**Responsibility**:
- The guide aggregate: sections, publish state and favourites.
- The guest projection `GuestPOIView`, through `toGuestPOI` (`service.ts:231-254`), and the owner view.
- The legacy `HostNote`-driven `recommended` and ordering (`service.ts:189-229, 377-406`).
- `stayEvents`: the events during the guest's stay window.

**Depends on**: `poi`, `event` *(carried forward)*, `persistence` and `hostnote` (the legacy stance; not analyzed). The service does not import `guestcontext`. It is the **route layer** (`guide/routes.ts:65-96`) that calls an optional `listings` port (`noteFavourited` and `noteUnfavourited`) to dual-write the `PropertyListing` row.

**Depended on by**: `guestaccess` (the guest read) and `onboarding` (seeding; carried forward).

**Notes**:
- **`toGuestPOI` drops `latitude` and `longitude`.**
- The guest set is sourced from the deprecated `GuideContent.favoritedPOIIds` (`service.ts:378`).
- The guest id arrays list only what resolved; the owner view keeps the full set.

### guestcontext

**Health**: at-risk. It is rich and well tested, but it runs two stance systems side by side, and its hours logic is scoped to the stay window rather than to a date.

**Responsibility**:
- Enriching the guest guide (`enrichGuestGuide`, `service.ts:408`) into `GuestPlace`, `GuestEvent`, area, advisories and itinerary.
- Owner curation: `PropertyListing` stance, host note and rank; host-added places; per-place feedback counts; the owner area view (the only client-visible timezone).
- Guest feedback.
- Category resolution (`poiCategories.ts:194-247`).
- The host-place vocabulary (`hostContent.ts:28-37`).

**Depends on**: `guide`, `destination` (area and themes), `persistence`.

**Depended on by**: `guestaccess` (enrichment on the guest read) and the `guide` **routes** (the favourite dual-write through an optional `listings` port).

**Notes**:
- `hoursOf` (`service.ts:505-529`) filters rules by the stay window.
- Stance filtering and sorting are at `:417-422, 531-540`.
- Host-added places probably resolve to the "Other" category (an untested inference).
- The `locality_category_counts` materialized view counts legacy text and is unmodelled, so it is not usable for per-property counts.

### destination

**Health**: healthy (service only).

**Responsibility**:
- Area resolution, meaning which `Area` a property falls in, by haversine containment (`service.ts:303-319`).
- Themes and audiences (`themes.ts`).
- It supplies `guestcontext`'s area view, which carries the Area's required `timezone`.

**Depends on**: `poi` (the geo helpers), `persistence`.

**Depended on by**: `guestcontext`.

**Notes**: it has **no `routes.ts`**. It is reached only through `guestcontext`.

### locality

**Health**: healthy for this intent.

**Responsibility**:
- Locality brands.
- Host-to-tenant resolution (`tenantHost.ts`, `domainCache.ts`).
- The public `GET /v1/localities/current`, which **deliberately omits `timezone`** (`routes.ts:29-31`).
- The `visualStyling` branding blob.
- `LocalityEntity.timezone`, which defaults to `"UTC"`.

**Depends on**: `persistence`.

**Depended on by**: `guestaccess` (the stay guard, and the first step of timezone resolution) and `identity` *(carried forward)*.

**Notes**: the prior scan named locality as the origin of the Host-header tenancy constraint. The focused scan did not report on whether that has changed.

### guestaccess

**Health**: healthy. The prior scan's blocking gap is closed.

**Responsibility**:
- The stay-token guard (`requireStayToken`, BR8.1–BR8.3), with a uniform `410`.
- The guest read `GET /v1/stays/:token`.
- **The owner stay supply side**: `POST`, `GET`, `PATCH` and `DELETE /v1/stays`, keyed by stay id and ownership-checked through the property.
- Link building (`link.ts`).
- Stay expiry in the resolved zone: locality, then property, then UTC (`repository.ts:130`, through `endOfDayInZone`).

**Depends on**: `locality`, `guide`, `guestcontext`, `property/ownership` (not analyzed), `auth` *(carried forward)*, `persistence`.

**Depended on by**: `chatmodule` *(carried forward)*.

**Notes**: **this supersedes the prior scan's dead-code finding.** `createStay` is now wired to `POST /v1/stays` (`routes.ts:53`). The guest payload carries no timezone and no `expiresAt`; the latter is deliberate.

### persistence

**Health**: at-risk for this intent. The schema supports the filters, but the production content does not populate them.

**Scope of this verification**: `prisma/schema.prisma` was analyzed deeply at `ce69629` for the places models, and again at `80ca393` for the `Property`, `OnboardingProgress`, `GuideContent`, `GuideSection` and `Media` models and the model and enum list. Migrations were skimmed. Adapter bodies were covered only within the analyzed modules.

**Guide-import models (verified at `80ca393`)**:

| Model | Key fields | Lines |
|---|---|---|
| `Property` | `wifiNetwork`, `wifiPassword` (`VarChar(120)`, clear text, guest-visible), arrival times, house rules, host contact, paired `latitude`/`longitude`; no field for door or alarm codes | `:146-200` |
| `OnboardingProgress` | per property; `currentStep` (enum `OnboardingStep`), `completedAt`; cascades from `Property` and `Account` | `:287-292` (enum), `:306-318` |
| `GuideContent` | `sections Json @default("[]")`, **live** and marked "DEPRECATED [v2]: replaced by GuideSection. Dual-write until readers move."; `publishStatus`; deprecated `favoritedPOIIds`; cascades from `Property` | `:327-342` |
| `GuideSection` | `slug` (unique per property), `title` VarChar 200, `body` Text, `category`, `position`, `isPublished`, `media`; cascades from `Property`; **no reader or writer** | `:1250-1268` |
| `Media` | media rows, including those attached to `GuideSection` | `:1207` |

No draft, import-job or usage-counter table exists. There are 32 `model` blocks and 16 migration directories at `80ca393`.

**Responsibility**: the relational model in PostgreSQL, which has **no PostGIS** (`schema.prisma:433-437`). There were 32 models at `ce69629` (a count only). These are the models relevant to the intent:

| Model | Key fields | Lines |
|---|---|---|
| `POI` | `latitude`/`longitude Float?`, WGS84, `pois_geo_paired` CHECK plus range CHECKs, `@@index([latitude, longitude])`; legacy `category`; `categoryId`; `tier`; `placeGroup`; deprecated `isFree` | `:426-439, 524-529, 557` |
| `PoiCategory` | `category`, `subcategory`, `slug`, `icon`, `sortOrder`, `imageKey`. The table was created outside Prisma. | `:546-551, 566-600` |
| `PlaceHours` | `dayOfWeek` (0 = Sunday), `opens`/`closes` `HH:MM` (no format CHECK), `closesNextDay`, `isClosed`, `validFrom`/`validUntil`; several spans per day. No row means unknown. | `:971-990` |
| `PlaceProfile` | One per POI. `priceLevel SmallInt?`, CHECK 0–4 (0 = free). No row or NULL means unknown. | `:1086-1101` |
| `PropertyListing` | `stance` (`offered \| featured \| listed \| hidden`), `hostNote`, `rank`, `addedBy` | `:787-792, 939-963` |
| `Property` | `latitude`/`longitude Float?` (paired), `geocodeQuality`, `geocodedAt`, `timezone` (nullable IANA, with no writer in `src/`) | `:163-166, 230-240` |
| `Area` | `timezone` (required) | `:1118` |
| `LocalityEntity` | `timezone`, default `"UTC"` | `:1505` |
| `GuideContent` | `favoritedPOIIds`, **deprecated** but still the guest place source | `:333-334` |

**Depends on**: `@prisma/client`.

**Depended on by**: every domain component, through ports.

**Notes**:
- No production path writes `POI` coordinates, `PlaceHours` or `PlaceProfile`. See TD-20 and TD-21.
- The `locality_category_counts` materialized view is unmodelled (`:578-581`).

---

## Modules observed at `ce69629` but not analyzed

`hostnote/` (the legacy `HostNote` repository) was seen in a directory listing and has not been analyzed, so it has no heading here. `property/` and `jobs/` were promoted to components at `80ca393` (above).

---

## Components carried forward from `76d190d` (not re-verified)

### identity

Account lifecycle and owner authentication: signup, login, password reset and token rotation. At `76d190d`, reset tokens were discarded.

### event

Curated local events. At `ce69629` it is known to use the `poi/geo.ts` helpers (`event/service.ts:322-330`).

### subscription

The single-tier Stripe-backed subscription. At `76d190d`, PATCH cancelled on any unrecognised action.

### chatmodule

Guest itinerary chat. At `76d190d` it used a null provider and succeeded only through the sparse fallback.

### leadcapture

Three unauthenticated marketing intake endpoints.

### admin-api

The u2 ops back office, a pure HTTP delegation into u1's internal API. At `ce69629` it was skimmed only: its POI route does not write coordinates, hours or price.

### auth

JWT signing and verification, `authenticate`, `requireStayToken`, and the per-process refresh-token store (at `76d190d`).

### ratelimit

Token-bucket limits, per process. Skimmed at `80ca393`: `InMemoryRateLimitStore` (`src/ratelimit/memoryStore.ts`) still keeps buckets in process memory, and `keyByClientIp` keys on `request.ip`, which is the ALB's address because `trustProxy` is unset. No per-account or per-property limiter exists.

### infra-u2

The u2 CDK app. At `76d190d` it was not deployable because of missing SSM parameters.

---

## Dependency graph for the guide-import area (verified at `80ca393`)

```mermaid
graph TD
  RT["app-runtime"] --> ONB["onboarding"]
  RT --> GD["guide"]
  RT --> PRP["property"]
  RT --> CH["chat"]
  ONB --> GD
  ONB --> PRP
  GD --> PRP
  CM["chatmodule - skimmed"] --> CH
  JOB["jobs"] --> EV["event - carried forward"]
  ONB --> P["persistence"]
  GD --> P
  PRP --> P
  JOB --> P
  INF["infra-u1"] -.->|"schedules"| JOB
  CI["ci-pipeline"] -.->|"synth and deploy"| INF
```

*Text fallback*:
- `app-runtime` constructs and registers `onboarding`, `guide`, `property` and the `chat` provider.
- `onboarding` writes sections through `guide`'s repository port and checks ownership through `property`.
- `guide` routes check ownership through `property`.
- `chatmodule` is the only consumer of `chat`.
- `jobs` calls the `event` service's sweep and is scheduled by `infra-u1`, which `ci-pipeline` synthesizes and deploys.

## Dependency graph for the places area (verified at `ce69629`)

```mermaid
graph TD
  GA["guestaccess"] --> GC["guestcontext"]
  GA --> GD["guide"]
  GA --> LOC["locality"]
  GC --> GD
  GC --> DST["destination"]
  GD --> POI["poi"]
  GDR["guide routes"] -.->|"favourite dual write, optional port"| GC
  GDR --> GD
  DST --> POI
  EV["event - carried forward"] --> POI
  GA --> P["persistence"]
  GC --> P
  GD --> P
  POI --> P
  DST --> P
  LOC --> P
```

*Text fallback*:
- `guestaccess` depends on `guestcontext`, `guide` and `locality`.
- `guestcontext` depends on `guide` and `destination`.
- `guide` depends on `poi`.
- `guide`'s route layer, not its service, also calls `guestcontext` through an optional port for the favourite-to-listing dual write. The service graph therefore stays acyclic, and the coupling lives at the HTTP edge.
- `destination` and `event` reuse `poi`'s geo helpers.
- Every module reaches `persistence` through its own port.

The whole-system graph from the prior scan (`app-runtime` constructing every component, and `admin-api` coupled only over HTTP) is carried forward and was not re-verified.
