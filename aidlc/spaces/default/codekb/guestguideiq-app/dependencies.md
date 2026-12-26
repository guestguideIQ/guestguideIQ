# Dependencies — `guestguideiq-app`

**Derived from** three passes:
- The **focused scan of 2026-10-17** at `80ca393`, for `package.json`, the guide-import module relationships, and the AWS dependencies declared in `infra/lib/`.
- The **focused scan of 2026-09-30** at `ce69629`, for the internal module relationships inside the places area (not re-verified at `80ca393`).
- The **prior full scan** at `76d190d`, for the rest. That material is marked *(carried forward, not re-verified)*.

Versions are in `technology-stack.md`.

---

## Internal Package Dependencies *(carried forward, not re-verified)*

| From | To | Kind |
|---|---|---|
| `admin-api` | u1 internal API | Runtime only, over HTTP (`BACKEND_API_INTERNAL_URL`); no shared code or types |
| `infra/` | root `Dockerfile` | Build asset |
| `admin-api/infra/` | `infra/` | SSM parameters, which `infra/` did not publish at `76d190d` |

The developer confirmed at `ce69629` that the root package does not import `admin-api`.

## Internal Module Dependencies in the Guide-Import Area (verified at `80ca393`)

| From | To | Why |
|---|---|---|
| `onboarding` service | `guide` repository port | `ensureExists` and `setSections` on the "PDF" step (`src/onboarding/service.ts:4, 126-129`) |
| `onboarding` service | `onboarding/propertyDetails.ts` | `parsePropertyDetails`, `assertPairedFields` |
| `onboarding` routes and `propertyRoutes` | `auth/middleware` | `authenticate`, `requireOwnership` |
| `onboarding`, `guide` and `property` routes | `property/ownership.ts` | The `PropertyOwnershipLookup` behind `requireOwnership` |
| `property` service | `locality` | `LocalityService` and `resolveTenantHost` for new properties |
| `chatmodule` (skimmed) | `chat` | `ChatProvider.reply` |
| `wiring.ts` | `chat`, `ratelimit/memoryStore`, every module | Composition root; `resolveChatProvider` |
| `jobs/expireEvents.ts` | `event` repository and service, `db/prismaClient` | The hourly sweep |
| every module | `lib/errors.ts`, `lib/logger.ts` | Error envelope, redaction |

No cycle: `onboarding` depends on `guide`'s port, never the other way.

## Internal Module Dependencies in the Places Area (verified at `ce69629`; not re-verified at `80ca393`)

| From | To | Why |
|---|---|---|
| `guestaccess` | `guestcontext` | `enrichGuestGuide` on the guest read |
| `guestaccess` | `guide` | `getForGuest(propertyId, stayWindow)` |
| `guestaccess` | `locality` | Tenant resolution; the locality timezone for stay expiry |
| `guestaccess` | `property/ownership` | The ownership check on owner stay routes. The target module was not analyzed. |
| `guestcontext` | `guide` | Starts from `GuestPOIView` and spreads it into `GuestPlace` |
| `guestcontext` | `destination` | The area, themes and audiences for the area view and fit |
| `guide` routes | `guestcontext` (optional `listings` port) | Favourite to `PropertyListing` dual-write (`guide/routes.ts:65-96`) |
| `guide` | `poi` | POI rows for `GuestPOIView` |
| `guide` | `hostnote` | The legacy `recommended` stance (`toStances`). The target was not analyzed. |
| `destination` | `poi/geo.ts` | Haversine for area containment (`destination/service.ts:303-319`) |
| `event` | `poi/geo.ts` | The same helpers for events (`event/service.ts:322-330`) |
| `poi` | `poi/propertyCoordinates.ts` | Property coordinates for `nearProperty` |
| `guestaccess` | `src/lib/dayBoundary.ts` | `endOfDayInZone` (skimmed) |

**No cycle at service level.** The one bidirectional coupling, between `guide` and `guestcontext`, sits at the route layer through an optional port. The whole component graph is in `component-inventory.md`.

## External Runtime Dependencies *(carried forward from `76d190d`, not re-verified)*

| System | Consumed by |
|---|---|
| PostgreSQL | All domain modules through Prisma ports. It has **no PostGIS**, verified at `ce69629`. |
| Stripe | `subscription` |
| Chat provider | `chatmodule`. **Still the null provider at `80ca393`**: no vendor, no SDK. |
| OTLP collector | `app-runtime` (opt-in) |
| AWS Secrets Manager | Container startup |

**Not depended on (verified at `ce69629` for this intent's needs):** no map or tile provider, no geocoding service, no timezone database service beyond runtime IANA support, and no search or spatial index.

## Dependencies for Intent `261014-guide-import-wizard` (verified at `80ca393`)

What the import wizard depends on, and what exists for each:

| Need | Depends on | Status at `80ca393` | What it would add |
|---|---|---|---|
| Receive a file of about 10 MB | An upload parser and a route-scoped body limit | **Absent.** 1 MiB default, no multipart. | `@fastify/multipart` (or a raw-body route), a new runtime dependency that must pass `npm audit --audit-level=high` |
| Extract text from a PDF | A PDF library, or the AI service reading the document directly | **Absent** | Either a parser dependency or a document-capable model call |
| Read the content with AI | Bedrock (or another provider) | **Absent.** No SDK, no IAM grant, no VPC endpoint. | `@aws-sdk/client-bedrock-runtime`; `bedrock:InvokeModel` on the chosen model and inference-profile ARNs; traffic through NAT unless an endpoint is added |
| Run the read off the request path | A worker or job mechanism | **Absent in the API.** Only the scheduled `expireEvents` task. | In-process work (killed by deploys and scale-in) or a new task type; either way, status persisted in Postgres |
| Persist the draft and job status | A table | **Absent** | A new model and migration, cascading from `Property` |
| Write approved sections | `GuideContent.sections` (live) or `GuideSection` (unused) | **Decision needed** | See `architecture.md` § The two section stores |
| Write approved property details | `Property` columns through `parsePropertyDetails` | **Available** | Reuse; no column for door or alarm codes |
| Cap spend per host per month | A cross-task counter | **Absent.** The rate-limit store is per process and keyed on the ALB address. | A persisted counter in Postgres |
| Keep secrets out of logs | `LOG_REDACT_PATHS` | **Incomplete** | New redaction paths, no raw `err` logging on the import path |

This is a new block of backend work for the frontend-and-backend effort, on top of the follow-ups earlier intents already recorded. Recorded practice asks for the running total rather than this block alone.

## Dependencies for Intent `260927-places-filters` (from `ce69629`; not re-verified at `80ca393`)

These are the prerequisites the Places filters depend on, in the order a plan would need them:

| Filter or feature | Depends on | Owner | Status at `ce69629` |
|---|---|---|---|
| Category grouping and filter | `poiCategory` in `GuestPlace` | — | **Available** in the guest payload. Host-added places probably resolve to "Other". |
| Host picks filter | `stance` (and/or the legacy `recommended`) | — | **Available.** A field choice must be made (TD-23). |
| Price filter | `profile.priceLevel` | Backend data | **Field available; data absent.** No production writer exists, and the scale conflict (TD-22) is unresolved. |
| Open now or open on a day | `hours`, plus **a zone**, plus per-date evaluation | Backend API and data | **Zone absent** from the guest payload. **Data absent**: no writer. The evaluation logic does not exist on either side. |
| Distance sort or filter | Place coordinates or `distanceMeters` in `GuestPlace`, plus `property.geo` | Backend API and data | **API absent**: `toGuestPOI` drops the coordinates. **Data absent**: 0 of the 24 repository places are located. |
| Map view | Place coordinates, a frontend Maps key, frontend CSP, `attribution` rendering | Backend API and data, and the frontend | **Absent**, as for distance. `property.geo` can centre the map. |
| Host panel showing price, hours and category | A richer `GET /v1/pois` projection | Backend API | **Absent.** The projection has six fields plus `hostAdded`. |

This adds to the backend follow-up total. The frontend intent's backend follow-up had already grown three times (the `project.md` Corrections note on accumulation). This intent adds, at minimum:
- place coordinates or distance in the guest place view;
- a zone or `openNow` in the stay payload;
- a richer owner catalogue projection;
- a production write path for coordinates, hours and price.

## Dependency Hygiene

- `npm audit --audit-level=high` is blocking in the `backend-api` CI job (verified at `80ca393`).
- u1 still has **12 direct runtime packages** (verified at `80ca393`); u2 had 4 at `76d190d`.
- *(Carried forward from `76d190d`, not re-verified:)* four independent lockfiles; every action SHA-pinned; no Dependabot or Renovate.
