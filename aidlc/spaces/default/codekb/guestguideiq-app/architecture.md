# Architecture — `guestguideiq-app`

**Derived from** three passes:
- The **focused scan of 2026-10-17** at `80ca393` (intent `261014-guide-import-wizard`). It deeply analyzed `src/onboarding/`, `src/guide/`, `src/property/`, `src/chat/`, `src/jobs/`, `src/lib/logger.ts`, `src/lib/errors.ts`, `src/lib/otel.ts`, `src/app.ts`, `src/config.ts`, `src/wiring.ts`, `prisma/schema.prisma` (the property, onboarding, guide-content, guide-section and media models), `package.json`, `infra/lib/` and `.github/workflows/ci.yml`. Sections marked "(verified at `80ca393`)" come from it.
- The **focused scan of 2026-09-30** at `ce69629` (intent `260927-places-filters`). It deeply analyzed `prisma/schema.prisma`, `src/poi/`, `src/guide/`, `src/guestcontext/`, `src/destination/`, `src/locality/` and `src/guestaccess/`. Its places sections are preserved but were **not re-verified at `80ca393`**.
- The **prior full scan** at `76d190d` (2026-09-07), preserved for everything else.

Sections that rest on the prior scan are marked *(carried forward from `76d190d`, not re-verified)*. Component responsibilities are in `component-inventory.md`, and wire contracts are in `api-documentation.md`.

---

## System Overview *(topology carried forward from `76d190d`; module list updated)*

The system is two independently deployed TypeScript/Fastify HTTP services over one shared PostgreSQL database, plus two separate AWS CDK apps.

- **u1 `backend-api`** (the repo root) owns the data and hosts every domain module. At `76d190d` it ran two Fastify instances in one process: a public listener (`PORT`, default 3000) and an internal listener bound to `127.0.0.1` (`INTERNAL_PORT`, default 3001).
- **u2 `admin-api`** (`admin-api/`) owns no data and delegates into u1's internal API over HTTP. At `ce69629` the developer confirmed at directory level that its `poi/routes.ts` does not write coordinates, hours or price.

**The module list has grown since the prior scan.** A directory listing of `src/` shows `destination/`, `guestcontext/`, `hostnote/`, `property/` and `jobs/` alongside the ten modules the prior store described. `destination` and `guestcontext` were analyzed at `ce69629`; `property` and `jobs` were analyzed at `80ca393`. Only `hostnote/` remains observed but not analyzed.

**Two listeners, confirmed at `80ca393`.** `src/app.ts` builds the public Fastify instance; the internal listener lives in `src/internalApp.ts` (not re-read). `src/server.ts` binds both (skimmed).

## Architectural Style

The style is a **modular monolith with a satellite ops service, built as ports and adapters**. The prior scan found every module to be a strict `repository.ts` → `service.ts` → `routes.ts` triad. At `ce69629` the analyzed modules still follow that shape, with helper files beside the triad:
- `poi/geo.ts` and `poi/propertyCoordinates.ts`
- `guestcontext/poiCategories.ts` and `guestcontext/hostContent.ts`
- `destination/themes.ts`
- `locality/tenantHost.ts`
- `guestaccess/link.ts`

`destination/` has **no `routes.ts`**. It is a service consumed by other modules, not an HTTP surface.

## Guide Content, Onboarding and the Import Seams (verified at `80ca393`)

This is the area intent `261014-guide-import-wizard` changes. The import wizard needs four things the backend does not have: file ingestion, an AI reader, background processing and a draft store. Each has a seam to build from, shown in the diagram with the gap it leaves.

```mermaid
graph TD
  OR["onboarding routes - /v1/properties/:propertyId/onboarding/*"]
  OS["onboarding service - step machine, importFromPdf"]
  PR["onboarding propertyRoutes - GET and PATCH /v1/properties/:propertyId"]
  PD["propertyDetails - parsePropertyDetails, assertPairedFields"]
  GR["guide routes - /v1/guides/:propertyId"]
  GS["guide service - updateSections, getForGuest"]
  GRP["guide repository - setSections replaces the whole array"]
  PRP["property - create, billing, ownership lookup"]
  CH["chat port - ChatProvider, NullChatProvider only"]
  RT["app-runtime - app.ts, config.ts, wiring.ts, logger, errors"]
  JOB["jobs - expireEvents, hourly Fargate RunTask"]
  GC[("GuideContent.sections JSON - live, marked deprecated")]
  GSEC[("GuideSection table - no reader or writer in src")]
  PCOL[("Property columns - wifiNetwork, clear-text wifiPassword")]
  OP[("OnboardingProgress - currentStep enum")]

  OR --> OS
  OS --> OP
  OS --> GRP
  PR --> OS
  OS --> PD
  OS --> PCOL
  GR --> GS
  GS --> GRP
  GRP --> GC
  GSEC -.->|"no code path"| GRP
  PRP --> PCOL
  RT --> OR
  RT --> GR
  RT --> PRP
  RT -.->|"resolveChatProvider throws unless null"| CH
  JOB -.->|"separate process, reuses migrate image"| GC
```

*Text fallback*:
- `onboarding` routes call the onboarding service. The service moves `OnboardingProgress.currentStep` forward and, on the "PDF" step, writes client-supplied sections through the guide repository.
- `propertyRoutes` (inside `src/onboarding/`) read and patch property details through the same onboarding service, which validates with `parsePropertyDetails` and `assertPairedFields`.
- `guide` routes call the guide service, which writes through the same `setSections`. Both writers land in `GuideContent.sections`.
- The `GuideSection` table exists but no code path reaches it.
- `property` creates properties, toggles billing and supplies the ownership lookup (`PropertyOwnershipLookup`, `assertOwnership`) behind the `requireOwnership` guard in `src/auth/middleware.ts` that every property-scoped route uses.
- `app-runtime` composes everything. Its `resolveChatProvider` throws for any provider other than `"null"`.
- `jobs` is a separate process (`expireEvents.ts`), not part of the API. It does not touch guide content; the dotted line only marks it as the one background mechanism there is.

### The two section stores

| Store | Created by | Read by | Written by | Status |
|---|---|---|---|---|
| `GuideContent.sections` (`Json`, default `[]`) | The initial schema | Owner view (`toOwnerView`), guest read (`getForGuest`, `src/guide/service.ts:395`) | `GuideRepository.setSections` (`src/guide/repository.ts:51-57`), from `PATCH /v1/guides/:propertyId` and from `importFromPdf`; the seeds | **Live.** Marked "DEPRECATED [v2]: replaced by GuideSection. Dual-write until readers move." (`prisma/schema.prisma:330`) |
| `GuideSection` rows (`slug`, `title` VarChar 200, `body` Text, `category`, `position`, `isPublished`, `media`) | `20260921000000_schema_v2_amended` | **Nothing** | **Nothing** | **Unused.** The "dual-write" in the deprecation comment is not implemented. |

A name collision adds to the confusion: `src/guide/repository.ts:6` exports a TypeScript type called `GuideSection` that is the `{ title, body }` JSON element, not the Prisma model.

**Sections have one copy, not a draft and a published copy.** `publishStatus` is a flag on `GuideContent`; `setSections` does not touch it (`src/guide/repository.ts:51-57`). The "imported content is written as draft" rule (BR3.5, `src/onboarding/service.ts:127-129`) holds only because onboarding runs before the first publish. Writing imported sections into an **already-published** guide through either writer would change what guests see at once. An import for an existing host therefore needs its own draft store, not `setSections`.

### Onboarding step machine

```mermaid
stateDiagram-v2
  [*] --> property_basics
  property_basics --> content_source: POST property-basics
  content_source --> content_review: POST content-source/scratch
  content_source --> content_review: POST content-source/pdf, success or failure
  content_review --> confirm: POST content-review/confirm
  confirm --> completed: POST finish
  completed --> [*]
```

*Text fallback*: the steps are `property_basics`, `content_source`, `content_review` and `confirm`, then completion. Each handler calls `assertStep` and returns `409 CONFLICT` when the property is at any other step (`src/onboarding/service.ts:76-80`). The "PDF" step advances whether `succeeded` is true or false; on failure the guide keeps empty sections and the host falls back to manual entry (BR3.4). There is no way back to `content_source`, so the import route is unreachable for a property that has finished onboarding. `OnboardingStep` is a Postgres enum (`prisma/schema.prisma:287-292`); adding a step needs a migration.

### AI, ingestion and background seams

- **AI.** `ChatProvider.reply(message, GroundingContext)` (`src/chat/provider.ts`) is chat-shaped, not extraction-shaped. Its only implementation, `NullChatProvider`, throws `ChatProviderNotConfiguredError`. `resolveChatProvider` (`src/wiring.ts:61-67`) throws at startup for any `CHAT_PROVIDER` other than `"null"`. There is no `@aws-sdk/*` dependency, so no Bedrock runtime client.
- **Ingestion.** `Fastify({ logger: … })` at `src/app.ts:122` sets no `bodyLimit`, so the 1 MiB default applies to every route. No `@fastify/multipart` and no PDF library are installed. A 10 MB upload needs a multipart or raw-body route with a raised limit scoped to that route only.
- **Background work.** The API has no queue, worker or job table. The only background mechanism is `src/jobs/expireEvents.ts`, a standalone script that an EventBridge rule runs hourly as a Fargate `RunTask`, reusing the migration task definition (`infra/lib/backend-api-stack.ts:643-668`). In-process background work in the API would run on one of 2 to 6 tasks and can be killed by a deploy (`minHealthyPercent` 100 in production, circuit breaker with rollback, `:392-397`) or a scale-in (`:411`). Import status and any draft must therefore live in Postgres to survive that.
- **Request time.** The public ALB sets only `routing.http.drop_invalid_header_fields.enabled` (`:406`), so the default 60-second idle timeout applies. A synchronous AI read of a long document can exceed it.

### Logging and error exposure

- `LOG_REDACT_PATHS` (`src/lib/logger.ts:13-24`) covers `password`, `passwordHash`, `*.password`, `*.passwordHash`, authorization headers, `stayToken`, `*.stayToken` and `token`. It does **not** cover `wifiPassword`, `*.wifiPassword`, `sections`, `body` or any imported text. Pino's `*.password` matches one level of nesting only, so `property.wifi.password` would not match either.
- Fastify does not log request bodies by default. The error handler does log whole error objects: `request.log.warn({ err }, 'Client error')` and `request.log.error({ err }, 'Unhandled error')` (`src/app.ts:280, 293`). An error whose message embeds input values, as Prisma validation errors do, would put that text in CloudWatch, where the log group keeps it for one month (`infra/lib/backend-api-stack.ts:300`).
- `src/chatmodule/service.ts:189` (skimmed) returns `lastError.message` to the client in the `504` `details`. Copying that pattern to an AI reader would send provider error text, which can quote the input, to the browser.

## Places and Curation Architecture (verified at `ce69629`; not re-verified at `80ca393`)

This is the area intent `260927-places-filters` changes. Four modules share it.

```mermaid
graph TD
  GA["guestaccess - stay token guard, GET /v1/stays/:token, owner stay CRUD"]
  GC["guestcontext - enrichGuestGuide, listings, host places, area view, feedback"]
  GD["guide - GuestPOIView, favourites, OwnerGuideView"]
  POI["poi - catalogue, geo helpers, nearby and nearProperty"]
  DST["destination - area containment, themes"]
  LOC["locality - tenant host, locality timezone"]
  DB[("PostgreSQL - no PostGIS")]

  GA --> GC
  GA --> GD
  GA --> LOC
  GC --> GD
  GC --> DST
  GD --> POI
  DST -.->|"haversine"| POI
  POI --> DB
  GC --> DB
  GD --> DB
  GA --> DB
```

*Text fallback*:
- `guestaccess` authenticates the guest by stay token and locality. It reads the published guide from `guide`, then asks `guestcontext` to enrich it.
- `guestcontext` turns each `GuestPOIView` into a `GuestPlace`. It adds the stance, host note, hours, features, fit, price profile, tips, media, category, advisories and the guest's own feedback, and adds the area context through `destination`.
- `guide` builds `GuestPOIView` from `poi` rows.
- `poi` owns the catalogue and the pure-TypeScript geo helpers (haversine, bounding box, coordinate validation). `destination` and `event` also call these helpers.
- All data is in plain PostgreSQL. There is no PostGIS, so every distance calculation happens in application code.

### Data model for a place

This is summarised from `prisma/schema.prisma`; line references are in `component-inventory.md` § persistence.

```mermaid
erDiagram
  POI ||--o| PlaceProfile : "profile"
  POI ||--o{ PlaceHours : "hours rules"
  POI }o--o| PoiCategory : "categoryId"
  POI ||--o{ PropertyListing : "per property stance"
  Property ||--o{ PropertyListing : "curates"
  Property ||--o{ Stay : "issues"
  POI ||--o{ HostNote : "legacy stance"
```

*Text fallback*:
- **POI**
  - Nullable `latitude` and `longitude`, with a paired-or-absent CHECK and a lat/lng index.
  - Legacy free-text `category` and a nullable `categoryId`.
  - `tier`, `placeGroup`, `address`, and a deprecated `isFree`.
- **PlaceProfile** (0..1 per POI)
  - `priceLevel` is a SmallInt with a CHECK of 0–4.
  - Also `setting`, `typicalMinutes` and `effort`.
- **PlaceHours** (0..n per POI)
  - `dayOfWeek` (0 = Sunday), `opens` and `closes` as `HH:MM` strings, `closesNextDay`, `isClosed`, and `validFrom`/`validUntil`.
  - A day can have several spans.
- **PoiCategory**
  - A taxonomy table created outside Prisma, holding `category`, `subcategory`, `slug`, `icon`, `sortOrder` and `imageKey`.
- **PropertyListing**
  - One row per property and place, holding `stance` (`offered | featured | listed | hidden`), `hostNote`, `rank` and `addedBy`.
- **HostNote**
  - The legacy `recommended | not_recommended` stance. It still drives `GuestPOIView.recommended`.
- **Property**
  - Nullable paired `latitude`/`longitude`, plus `geocodeQuality`, `geocodedAt` and a nullable IANA `timezone`.

### Key design facts for the intent

1. **Two stance systems run in parallel.** `PropertyListing.stance` drives `GuestPlace.stance`, visibility and order. The legacy `HostNote` drives `recommended`. The guest place set is still sourced from the **deprecated** `GuideContent.favoritedPOIIds`, then re-filtered and re-sorted by listing stance (`src/guide/service.ts:378`, `src/guestcontext/service.ts:417-422, 531-540`).
2. **The guest payload is fully materialized and unparameterized.** The host's picks are small and are all returned in one `GET /v1/stays/:token`, with no query parameters. Filtering and sorting on the guest side are therefore naturally **client-side** over one payload. The pieces missing for distance, map and open-now are **server-side**: place coordinates, distance and timezone.
3. **Distance machinery exists but is unreachable.**
   - `POIService.nearby` does a two-stage search: a bounding box, then haversine. It sorts before it truncates, allows a radius of up to 200 km, and returns 100 results by default and 500 at most.
   - `nearProperty` returns `located:false` for an unlocated property.
   - Both are tested (`tests/unit/poiPlaces.test.ts`, `tests/integration/places.pg.test.ts`), but **no route calls them**.
4. **Time is zone-dependent but no zone reaches a client.** Three zone fields exist: `LocalityEntity.timezone` (default `"UTC"`), `Property.timezone` (nullable, with no writer in `src/`) and `Area.timezone` (required). Stay expiry uses locality, then property, then UTC through `endOfDayInZone`. The guest payload has no zone; `/v1/localities/current` omits it on purpose; only the owner `GET /v1/properties/:id/area` exposes `area.timezone`.
5. **`hoursOf` filters by the stay window, not by a date.** A rule valid on only part of the stay is still returned, with `seasonal: true`. A per-date evaluation ("open now", "open on day X") is new logic, and today nothing implements it on either side.

## Data Architecture

- There is one PostgreSQL database; Prisma is both the ORM and the migration tool. There is **no PostGIS** (`schema.prisma:433-437`).
- At `ce69629` the architect counted **32 `model` blocks** and **16 migration directories**; the prior "11 entities, one migration" is superseded. Only the place, curation, category, stay and property-geo models were analyzed deeply.
- These migrations matter to this intent:
  - `20260912000000_import_traumeri_guidebook` inserts 19 POIs with no coordinates.
  - `20260918000000_poi_event_location_and_host_notes` adds POI and event location and the `pois_geo_paired` CHECK.
  - `20260920000000_backfill_poi_types`
  - `20260926000000_poi_categories_and_category_media`
- The prior scan found two per-process in-memory stores: refresh tokens and rate-limit buckets. That finding is carried forward but was not re-verified.

## Deployment Topology (verified at `80ca393` for `infra/lib/` and `ci.yml`)

`infra/lib/backend-api-stack.ts` defines the `GuestGuideIQ-BackendApi-<env>` stack. The region defaults to `us-east-1` (`infra/bin/backend-api.ts`, skimmed).

| Concern | What the stack does | Evidence |
|---|---|---|
| Network | A VPC with public subnets and `PRIVATE_WITH_EGRESS` private subnets behind one NAT gateway. A comment weighs VPC endpoints against NAT cost and leaves them out. No `bedrock-runtime` endpoint exists, so AI traffic would go through NAT. | `:183-195, 265` |
| Database | RDS PostgreSQL 16, `backupRetention` 30 days | `:287` |
| Logs | `BackendApiLogGroup`, retention one month | `:300` |
| Public service | ECS Fargate behind a public ALB; circuit breaker with rollback; `minHealthyPercent` 100 in production and 50 elsewhere; autoscaling 2 to 6 tasks | `:392-411` |
| ALB attributes | Only `drop_invalid_header_fields`; the idle timeout stays at the 60-second default | `:406` |
| Admin service | The u2 `admin-api` runs as a sidecar container in the public service's task, reached through its own admin ALB, which has a WAF (`KnownBadInputs` plus an IP allowlist). **The public ALB has no WAF.** | `:425-576` |
| IAM | The task role gets Secrets Manager injections only. There is no `bedrock:InvokeModel` grant and no other added policy statement. | stack-wide grep |
| Migrations | A separate `migrate` image target and task definition, run by `deploy-production` | Dockerfile targets; `ci.yml` |
| Scheduled job | An EventBridge rule runs `expireEvents` hourly as a Fargate `RunTask` on the migration task definition | `:643-668` |

The multi-stage Dockerfile (`node:20-slim`, a non-root user, `runtime` and `migrate` targets) is carried forward from `76d190d`; only its targets were re-confirmed through `infra/lib/`.

**CI and deploy gating (verified at `80ca393`).** `.github/workflows/ci.yml` runs on every pull request (no branch filter) and on push to `main`:
- Job `backend-api`, all blocking: lint, Prettier check, typecheck, build, `prisma migrate deploy` against a real Postgres, a seed smoke test run twice, tests with the coverage gate, `npm audit --audit-level=high`, gitleaks, Semgrep, CDK synth and Checkov.
- Job `admin-api`: a parallel set of gates.
- `deploy-staging` and `integration-test-staging` **skip** behind a `STAGING_ENABLED` switch; no staging environment exists.
- `deploy-production` runs only on a manual `workflow_dispatch` against the default branch. Its `environment: production` is a **label that scopes the OIDC subject, not a reviewer gate**: environment protection is unavailable on the repository's GitHub plan. The manual dispatch is the human checkpoint. This corrects the prior store's "gated on a required reviewer".
- `smoke-test-production` runs `scripts/smoke-test.mjs` against `https://api.guestguideiq.com`.
- A second workflow, `.github/workflows/load-locality-content.yml`, was observed by name only. Per the `ce69629` scan it is a manual OIDC-authenticated ECS task that runs `prisma/seedLocalityContent.ts`.

---

## Interaction Diagrams

T9, T10 and T11 were verified at `80ca393`. T2, T6, T7 and T8 were verified at `ce69629` and not re-verified since. T1, T3, T4 and T5 are carried forward from `76d190d`; T1 carries a correction from `80ca393`.

### T9: Host imports a guide during onboarding, as built today (verified at `80ca393`)

```mermaid
sequenceDiagram
  participant OFE as Owner frontend
  participant API as u1 public app
  participant ONB as onboarding service
  participant GR as guide repository
  participant DB as PostgreSQL

  Note over OFE: the client extracts sections itself, no file is sent
  OFE->>API: POST /v1/properties/:propertyId/onboarding/content-source/pdf with JSON succeeded and sections
  Note over API: body limit 1 MiB, authenticate then requireOwnership
  API->>ONB: importFromPdf
  ONB->>DB: read OnboardingProgress
  alt currentStep is not content_source
    ONB-->>OFE: 409 CONFLICT
  else at content_source
    ONB->>GR: ensureExists
    opt succeeded is true
      ONB->>GR: setSections with client sections, no per-section validation
      GR->>DB: replace GuideContent.sections JSON
    end
    ONB->>DB: advance to content_review
    ONB-->>OFE: 200 onboarding status
  end
```

*Text fallback*:
1. The client sends JSON, not a file. The 1 MiB body limit applies.
2. Ownership is checked from the path parameter.
3. Any step other than `content_source` returns `409`.
4. On success the client's sections replace the whole JSON array, with no check on title or body type, length or count. On failure nothing is written.
5. Both outcomes advance the step to `content_review`.

### T10: Hourly event-expiry sweep, the only background job (verified at `80ca393`)

```mermaid
sequenceDiagram
  participant EB as EventBridge rule, hourly
  participant ECS as ECS RunTask
  participant JOB as expireEvents.ts
  participant DB as PostgreSQL

  EB->>ECS: run the migration task definition with command node dist/jobs/expireEvents.js, 2 retries
  ECS->>JOB: start a one-off Fargate task in a private subnet
  JOB->>DB: flip expiryStatus on events whose last day has ended, BR6.2
  JOB-->>ECS: exit
```

*Text fallback*: the sweep is a scheduled one-off container, not a worker. It reuses the `migrate` image, which carries `dist/`. Nothing in the API enqueues work for it, and `src/jobs/**` is excluded from the coverage gate.

### T11: Host edits property details, including Wi-Fi (verified at `80ca393`)

```mermaid
sequenceDiagram
  participant OFE as Owner frontend
  participant API as u1 public app
  participant ONB as onboarding service
  participant DB as PostgreSQL
  participant GFE as Guest frontend

  OFE->>API: PATCH /v1/properties/:propertyId with name and detail fields
  API->>ONB: parsePropertyDetails, absent means leave, null means clear
  ONB->>DB: read current row
  ONB->>ONB: assertPairedFields against the row after the patch
  alt invalid field or broken pair
    ONB-->>OFE: 400 VALIDATION_ERROR
  else valid
    ONB->>DB: update Property columns, wifiPassword in clear text
    ONB-->>OFE: 200 property details
  end
  GFE->>API: GET /v1/stays/:token
  API-->>GFE: property.wifi with network and password
```

*Text fallback*: details are validated per field, then the paired rules (for example `latitude` with `longitude`) are checked against the row as it will be after the patch, with matching database CHECKs behind them. The Wi-Fi password is stored in clear text and is returned to every stay-link holder by design. It is not covered by log redaction.

### T2: Guest opens a stay link and reads the Places tab (verified at `ce69629`)

```mermaid
sequenceDiagram
  participant GFE as Guest frontend
  participant API as u1 public app
  participant MW as requireStayToken
  participant LOC as locality
  participant G as guide
  participant GC as guestcontext
  participant DB as PostgreSQL

  GFE->>API: GET /v1/stays/:token with Host header
  API->>MW: resolve stay for request
  MW->>LOC: resolve locality from host
  MW->>DB: load Stay by token, then Property
  alt unknown token, expired, missing property or host mismatch
    MW-->>GFE: 410 LINK_INVALID, identical in every case
  else valid
    API->>G: getForGuest with the stay window
    G->>DB: published guide, favourited POIs, events in the window
    G-->>API: GuestGuideView with GuestPOIView list, no coordinates
    API->>GC: enrichGuestGuide
    GC->>DB: listings, hours, profiles, categories, features, fit, tips, media, feedback
    Note over GC: drop hidden and offered, sort featured then rank then pick order
    Note over GC: hoursOf keeps rules touching the stay window
    GC-->>API: GuestPlace list, area, advisories, itinerary
    API-->>GFE: 200 stay, property with geo, locality, guide
  end
```

*Text fallback*:
1. The guest's request is authenticated by stay token plus the host-derived locality. All four failure modes return one `410`.
2. On success, `guide` reads the published guide and the favourited places. It projects them to `GuestPOIView`, which leaves out coordinates.
3. `guestcontext` enriches each place. It removes `hidden` and `offered` places, sorts `featured` before `listed`, and attaches hours limited to the stay window, the price profile and the category.
4. The response carries the property's own coordinates, but no place coordinates, no distance and no timezone.

### T6: Host curates a place (verified at `ce69629`)

```mermaid
sequenceDiagram
  participant OFE as Owner frontend
  participant API as u1 public app
  participant POI as poi
  participant G as guide
  participant GC as guestcontext
  participant DB as PostgreSQL

  OFE->>API: GET /v1/pois?propertyId=
  API->>POI: browse locality catalogue, published only
  POI-->>OFE: 200 items id, name, description, category, localityIds, address, hostAdded
  OFE->>API: GET /v1/properties/:id/listings
  GC-->>OFE: 200 kind, id, stance, hostNote, rank, feedback
  Note over OFE: client joins the two lists by id
  OFE->>API: POST /v1/guides/:id/favorites with a poi id
  API->>G: add favourite
  API->>GC: noteFavourited, dual write PropertyListing stance featured
  GC->>DB: upsert listing
  OFE->>API: PATCH /v1/properties/:id/listings/places/:itemId with stance and hostNote
  GC->>DB: update listing
  GC-->>OFE: 200
```

*Text fallback*:
1. The host loads the locality catalogue. It is a thin six-field projection plus `hostAdded`, with no coordinates, `categoryId`, hours, price or stance.
2. The host loads the listings separately and joins them to the catalogue by id on the client.
3. Picking a place writes the legacy favourite. The route handler then separately calls `guestcontext` through an optional port, which writes a `PropertyListing` with stance `featured`.
4. Stance and host note are then edited per place.

### T7: Host issues a guest stay link (verified at `ce69629`)

```mermaid
sequenceDiagram
  participant OFE as Owner frontend
  participant API as u1 public app
  participant GA as guestaccess
  participant DB as PostgreSQL

  OFE->>API: POST /v1/stays with propertyId, checkIn, checkOut, guestName
  API->>GA: authenticate, then assert the account owns propertyId
  alt propertyId missing, dates invalid or checkOut before checkIn
    GA-->>OFE: 400 VALIDATION_ERROR
  else owned and valid
    GA->>DB: create Stay with an opaque token
    GA-->>OFE: 201 stay view with the shareable link
  end
  OFE->>API: GET /v1/stays?propertyId=
  GA-->>OFE: 200 items, newest first
  OFE->>API: PATCH or DELETE /v1/stays/:stayId
  Note over GA: routed by stay id, never by token, and ownership is checked through the property
```

*Text fallback*:
1. The owner creates a stay for an explicitly named property they own. `propertyId` is required because an account can own several properties.
2. The server returns the link. The owner can list stays per property, and correct or revoke a stay by its id.
3. The guest's token never appears in owner URLs.

### T8: Resolving "today" for a stay (verified at `ce69629`)

```mermaid
flowchart LR
  A["LocalityEntity.timezone, default UTC"] -->|"first"| R["resolved zone"]
  B["Property.timezone, nullable, no writer in src"] -->|"then"| R
  C["UTC"] -->|"last"| R
  R --> E["endOfDayInZone: stay expiry"]
  R -.->|"not exposed"| G["guest payload has no zone"]
  AR["Area.timezone, required"] -->|"owner area view only"| O["GET /v1/properties/:id/area"]
```

*Text fallback*:
- The server resolves a zone for stay expiry: the locality's zone first, then the property's, then UTC.
- That zone is never sent to the guest.
- The only zone any client receives is `area.timezone`, on the owner's area view.
- An "open now" filter therefore needs one of three things: a zone, or a server-computed flag, added to the guest payload; or a device-clock fallback, which is wrong for a guest planning from another zone.

### T1: Owner signup through first published guide *(carried forward from `76d190d`, not re-verified)*

```mermaid
sequenceDiagram
  participant FE as Owner frontend
  participant API as u1 public app
  participant ID as identity
  participant LOC as locality
  participant ONB as onboarding
  participant G as guide

  FE->>API: POST /v1/accounts with username and password
  API->>ID: createAccount, passing request Host
  ID->>LOC: resolve locality from host
  alt host not registered
    ID-->>FE: 404 LOCALITY_NOT_RESOLVED
  else resolved
    ID-->>FE: 201 accountId, propertyId, tokens
  end
  FE->>API: onboarding steps in strict order
  ONB-->>FE: 200 completed true
  FE->>API: PATCH /v1/guides/:propertyId with sections
  FE->>API: POST /v1/guides/:propertyId/publish
  G-->>FE: 200 publishStatus published
```

*Text fallback*: at `76d190d`, signup resolved the tenant from `Host`. The owner then walked the ordered onboarding steps, replaced the guide sections wholesale and published.

**Correction from `80ca393`.** Onboarding is now per property, under `/v1/properties/:propertyId/onboarding/*` (T9 and the step machine above), not `/v1/onboarding/*`. Properties beyond the first are created with `POST /v1/properties` (`src/property/routes.ts:49-50`). The signup half of T1 was not re-verified.

### T3: Guest chat, T4: Ops creates a POI, T5: Token refresh *(carried forward from `76d190d`, not re-verified)*

```mermaid
sequenceDiagram
  participant GFE as Guest frontend
  participant API as u1 public app
  participant CM as chatmodule
  participant OPS as Ops operator
  participant ADM as u2 admin app
  participant INT as u1 internal app
  participant ID as identity

  GFE->>API: POST /v1/stays/:token/chat
  API->>CM: rate limited per stay token
  CM-->>GFE: 200 canned reply if under 3 curated items, else 504 at 76d190d
  OPS->>ADM: POST /v1/pois with ops JWT
  ADM->>INT: POST /v1/internal/pois with internal service JWT
  INT-->>OPS: 201, errors relayed verbatim
  GFE->>API: POST /v1/auth/refresh
  API->>ID: verify and rotate jti in a per-process store
  ID-->>GFE: 200 new token pair or 401
```

*Text fallback*: these are the three flows the prior scan traced. At `76d190d`:
- Chat always hit a null provider, so it succeeded only through the sparse fallback.
- Ops POI creation went u2, then u1's loopback internal API. Per the focused scan, the u2 POI route carries no coordinates, hours or price.
- Refresh-token rotation was enforced per process only.

---

## Cross-Cutting Constraints a Frontend Must Design Around

1. **Places filters need backend changes before frontend work** (verified at `ce69629`). This is a new constraint.
   - Distance, map and open-now depend on server-side additions: place `latitude`/`longitude` and/or `distanceMeters` in `GuestPlace`, and a resolved zone or a server-computed `openNow` in the stay payload.
   - Price and host-pick filters can be built client-side over the existing payload. They still need the price-scale decision and the stance-field decision (TD-22, TD-23).
   - This is one more backend follow-up. Recorded practice asks for the running total, not a single item: the frontend intent's backend follow-ups already grew three times.
2. **Production content cannot feed the new filters yet** (verified from repository sources; the live database was not queried).
   - None of the 24 repository-defined Sedona places has coordinates.
   - Nothing in the product writes hours or price.
   - Host-added places cannot carry coordinates.
   - Requirements must define the "unknown" state for each filter and decide whether a producer is in scope: ingest, geocoding or host entry.
3. **Host-header tenancy** *(carried forward from `76d190d`, not re-verified)*. Signup and the guest guard resolve the tenant from `Host`. The prior scan found a shared API origin could not serve several locality brands (BR9.2), and named a same-origin proxy as the leading fix. The developer skimmed `src/locality/tenantHost.ts` inside an analyzed path, but did not report on whether this constraint has changed.
4. **CORS and credentials** *(carried forward from `76d190d`, not re-verified)*. At `76d190d` production allowed only the marketing origin and `credentials` was off. The team's affirmed backend follow-up required fixing this before frontend construction, and it may since have landed.
5. **The guide import has no backend support yet** (verified at `80ca393`). File upload, AI reading, background processing, a draft store, section merge and a Bedrock IAM grant are all absent. See § Guide Content, Onboarding and the Import Seams. The guide-import intent's backend work is therefore larger than a route change; recorded practice asks for the running total of backend follow-ups, and this adds a new block of it.
6. **Spend and abuse controls cannot reuse the rate limiter** (skimmed at `80ca393`). `InMemoryRateLimitStore` (`src/ratelimit/memoryStore.ts`) keeps buckets per process while production runs 2 to 6 tasks. `keyByClientIp` uses `request.ip`, and `src/app.ts` does not set `trustProxy`, so behind the ALB every client shares the load balancer's address. A per-host monthly import cap needs a counter in Postgres.
7. **No map key or CSP in the backend** (skimmed at `ce69629`). `src/config.ts` has only Google OAuth keys, and `src/app.ts` sets no CSP. A Google Maps key and its CSP belong to the frontend host. Map rendering must keep the per-place `attribution` that OSM-sourced rows carry, which `GuestPOIView` already exposes.

## Key Design Decisions Worth Preserving

- **Honest absence.** Null means "not stated" throughout the guest types. Filters must add an explicit "unknown" bucket rather than coercing null to closed, free or far.
- **Guest guide as one materialized read.** It gives one round trip, one cacheable response, and client-side filtering over a small set.
- **Uniform `410` for stay-link failures,** so the failure reason never leaks.
- **Owner stay routes keyed by stay id, never by token,** so a live guest credential never enters an owner URL or a server log.
- **Stance hides silently.** The guest never sees an id for a withheld place.
- **A single composition root and ports** *(carried forward)*.

## Improvement Opportunities

- **Retire one stance system.** Choose `PropertyListing.stance`, migrate the `recommended` semantics, and stop sourcing the guest set from the deprecated `favoritedPOIIds`.
- **Route `nearProperty`,** or project coordinates and distance into `GuestPlace`, so the tested geo code is reachable.
- **Resolve and expose a single zone for a stay.** The guest payload should carry it, or the server should compute `openNow` and `openOn(date)`, so hours logic is written once.
- **Add a production write path for coordinates, hours and price:** CSV ingest already supports coordinates, then geocoding with visible quality, then host entry.
- **Fix `browseByLocality`,** whose filter disagrees with its interface comment (TD-26).
- **Settle the section store** (TD-28): either implement the promised dual-write to `GuideSection` and move readers, or drop the table. The import should not be the first writer of a store nothing reads.
- **Add a separate draft store for imports,** cascading from `Property`, so imported content never reaches guests through the single-copy sections column.
- **Extend `LOG_REDACT_PATHS`** to `wifiPassword`, `*.wifiPassword`, `*.*.password` and the import text fields, and stop logging raw error objects on paths that handle imported text (TD-31).
- **Set `trustProxy`** for the ALB hop so per-IP limits mean per client (TD-34).
- **Carried forward and not re-verified:** a shared Redis for tokens and rate limits, and Fastify JSON schemas on public routes.
