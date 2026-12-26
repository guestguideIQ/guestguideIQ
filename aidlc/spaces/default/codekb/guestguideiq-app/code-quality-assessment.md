# Code Quality Assessment — `guestguideiq-app`

**Derived from** three passes:
- The **focused scan of 2026-10-17** at `80ca393` (intent `261014-guide-import-wizard`). It covered onboarding, guide storage, property, the chat port, logging and errors, config and wiring, the scheduled job, `infra/lib/` and `ci.yml`. It read the coverage configuration by grep and listed `tests/` by name. **No tests were executed in this run.**
- The **focused scan of 2026-09-30** at `ce69629`, not re-verified at `80ca393`. It covered the places, curation and stay area and the data model, including the test inventory for that area by file name and test title. **No tests were executed in this run.**
- The **prior full scan** at `76d190d`. Sections resting on it are marked *(carried forward, not re-verified)*. The test and coverage numbers in them were measured at `40c8aed`. **They no longer describe the current source**, which has since gained several modules, 15 migrations and a real-Postgres integration tier.

---

## Verdict

**Guide-import area, at `80ca393`.**
- The onboarding, guide and property code is careful, well commented and tested at the scenario level; several comments record bugs already found and fixed (the mis-keyed `PATCH` that deleted every section, the favourites `500`, the permanent property name).
- Its weakness for this intent is **absence, not quality**: no upload path, no AI client, no background mechanism, no draft store, a dead `GuideSection` table beside the live JSON column, and an unvalidated import contract.
- Three cross-cutting gaps matter more here than they did before: log redaction does not cover the fields an import touches, rate limits are per process and keyed on the ALB address, and `src/jobs/**` is outside the coverage gate.

**Places area, at `ce69629` (not re-verified at `80ca393`).**
- The places and curation code is carefully written, and it is unusually explicit about *why*.
- Its geo core is well tested.
- It models "unknown" honestly throughout.
- Its weaknesses are **reachability and data**, not code quality: tested distance code that nothing routes to, a guest projection that drops coordinates, no production writer for coordinates, hours or price, and two stance systems running side by side.

**Whole repo, carried forward from `76d190d`.** A well-built backend with a small number of sharp gaps.

## Guide-Import Test Inventory (listed by name at `80ca393`; not executed)

- `tests/bdd/` holds 28 scenario files, including `onboarding.test.ts`, which has scenarios for the "PDF" step succeeding and failing. Scenarios wire the real app and substitute doubles only at the repository port.
- `tests/doubles/` includes in-memory repositories and `fakeChatProvider.ts`, a test double for the `ChatProvider` port.
- `tests/integration/schemaV2.pg.test.ts` exercises the v2 schema (which created `guide_sections`) against real Postgres.
- `tests/unit/`, `tests/factories/`, `tests/helpers/` and `tests/smoke.test.ts` also exist.

**Gaps for the intent:** no test covers per-section validation (there is none to test), importing over existing sections, re-import after onboarding, or log redaction of property-detail fields.

**Coverage configuration (read by grep at `80ca393`).** `vitest.config.ts` includes `src/**/*.ts`, sets `thresholds.lines: 80`, and excludes `src/server.ts`, `src/db/prismaClient.ts`, `src/wiring.ts` and `src/jobs/**`. A comment explains that `jobs/` holds entry points only, like `server.ts`, with logic meant to live in tested services. Worker code placed in `src/jobs/` would bypass the gate.

## Places Test Inventory (verified by file name and test title at `ce69629`; not executed, not re-verified at `80ca393`)

| Test file | Tests | Covers |
|---|---|---|
| `tests/unit/geo.test.ts` | 13 | Haversine, bounding box at every bearing, poles, coordinate validation |
| `tests/unit/poiPlaces.test.ts` | 27 | `nearby` nearest first, unlocated places excluded, truncation, `nearProperty` returning `located:false` |
| `tests/integration/places.pg.test.ts` | 14 | Half a coordinate refused by Postgres; `nearby` excludes far, suppressed and unlocated places |
| `tests/unit/guestContext.test.ts` | 23 | Hours by day with explicit closure (`:202`), seasonal rules (`:241`), featured before listed with hidden and offered never shown (`:399`), a favourite with no listing counted as featured (`:426`), category attachment (`:625-651`) |
| `tests/unit/poiCategories.test.ts` | 7 | Category-level and exact resolution |
| `tests/integration/guestContext.pg.test.ts` | 11 | Hours, features, fit and profile read (`:192`) |
| `tests/bdd/guest-context.test.ts` | 8 | Guest context scenarios |
| `tests/bdd/host-content.test.ts` | 13 | Host content scenarios |

**Gaps for the intent:**
- **No code and no test evaluates "open now"** or "open on a given date".
- **`closesNextDay` is only passed through.** No test exercises what it means: a span across midnight.
- **No test filters by price,** and none covers the `priceLevel = 0` case against the 1–4 documentation.
- **No endpoint-level distance test,** because no endpoint exposes distance.
- **Host-added places resolving to category "Other"** is an inference from the resolver and is untested.

Whether the current source meets the 80 % floor was **not measured** in either focused run.

## Measured Results *(carried forward from the `40c8aed` measurement; historical)*

| Suite | Result then |
|---|---|
| u1 | 39 files and 137 tests passed, 1 skipped; lines 91.15 %, branches 76.53 % |
| u2 | 15 files and 49 tests passed |

These numbers predate the `guestcontext`, `destination`, `hostnote`, `property` and `jobs` modules and every migration after the initial one. Re-run the suites before citing any coverage figure for the current code.

## CI/CD (verified at `80ca393`)

`.github/workflows/ci.yml` runs on every pull request, with no branch filter, and on push to `main`.

| Job | Gates | Blocking |
|---|---|---|
| `backend-api` | lint (`src`, `tests`, `prisma`), Prettier check, typecheck, build, `prisma migrate deploy` on real Postgres, seed smoke test twice, tests with the 80 % lines gate, `npm audit --audit-level=high`, gitleaks, Semgrep, CDK synth, Checkov | Yes, every step |
| `admin-api` | A parallel set | Yes |
| `deploy-staging`, `integration-test-staging` | None; they **skip** behind `STAGING_ENABLED` because no staging environment exists | n/a |
| `deploy-production` | Runs the migration, then deploys; manual `workflow_dispatch` on the default branch only | The dispatch is the human checkpoint |
| `smoke-test-production` | `scripts/smoke-test.mjs` against `https://api.guestguideiq.com` | Post-deploy |

**Corrections to the prior store.**
- The staging jobs no longer `echo` a pass; they skip, and the file's comments state that production is gated by manual approval alone until staging exists.
- `environment: production` is **not** a required-reviewer gate. Environment protection is unavailable on the repository's GitHub plan (the workflow quotes the `403`). The label still scopes the OIDC subject the deploy role trusts.
- `smoke-test-production` is a real script, not an `echo`. The `team.md` note that post-deploy checks are `echo` no-ops is out of date for production; staging verification is still absent.

## Linting, Formatting and Security *(carried forward from `76d190d`, not re-verified, except where marked)*

**Linting and formatting.**
- ESLint uses `eslint:recommended`, `@typescript-eslint/recommended` and `prettier`.
- **No type-aware linting** (`parserOptions.project: false`). The developer re-noted this at `ce69629` from `team.md`; the config was not re-read.
- Prettier's `format:check` is blocking.

**Security.**
- No hardcoded secrets.
- pino redaction was in place.
- Uniform failure responses on authentication and stay links.

The `ce69629` scan added that **the guest payload now carries `wifi.password`**. At `80ca393` the redaction list was read in full (`src/lib/logger.ts:13-24`): it names `password`, `passwordHash`, `*.password`, `*.passwordHash`, three authorization paths, `stayToken`, `*.stayToken` and `token`. It does **not** name `wifiPassword` or `*.wifiPassword`, and pino's `*.password` matches one level only, so `property.wifi.password` is not covered either. Fastify does not log request or response bodies by default, so these values reach the logs only through an error object or an explicit log call (TD-31).

## Documentation Quality

- **Verified at `ce69629`.** The analyzed modules carry detailed, decision-level comments that cite business rules and acceptance criteria (BR8.x, AC4.1.1, AC1.9.5). `docs/frontend-contract-delta.md` is a hand-kept contract.
- **Contract drift, verified.** The hand-kept contract already disagrees with the schema on the price scale (TD-22). This is the drift risk `team.md` names for hand-written contracts.
- **Still absent.** There is no OpenAPI document.

---

## Technical Debt Register

Prior IDs keep their numbers so references stay stable. TD-1 to TD-19 come from the `76d190d` scan and are carried forward unless marked otherwise. TD-20 onward are new from the focused scan at `ce69629`.

### New at `ce69629` (the places-filters area; verified)

| ID | Signal | Impact on intent `260927-places-filters` |
|---|---|---|
| **TD-20** | **Place coordinates exist in the schema but not in production content or the guest payload.** `POI.latitude` and `longitude` are nullable, with the paired CHECK `pois_geo_paired` (`schema.prisma:426-439`; migration `20260918000000_poi_event_location_and_host_notes`, lines 260-282). The sources are all uncoordinated: the Traumeri import adds 19 POIs without coordinates (`migrations/20260912000000_import_traumeri_guidebook/migration.sql:34-142`); the production loader's `LocalityPOI` type has no coordinate field and adds 5 Sedona places (`prisma/localityContent/sedona.ts:11-16`); host-added places cannot have coordinates (`guestcontext/repository.ts:205-210`, `:556-573`). Only dev seed data has coordinates (`prisma/seedData.ts:167-283`). `toGuestPOI` drops them anyway (`guide/service.ts:231-254`). **0 of the 24 repository-defined places are located. The live count is unknown**; CSV ingest supports coordinates (`docs/csv-ingest-format.md:47`). | **Blocking** for distance and map |
| **TD-21** | **Hours and price have a schema and a guest projection, but nothing in the product writes them.** `PlaceHours` and `PlaceProfile` are only read in `src/` (`guestcontext/repository.ts:383-407`). `admin-api` has no writer. Only `prisma/seedBlueRidge.ts` writes them, and it is dev-sample only and refuses production (`:42-57, 110-116`). `sedona.ts:100` says "NO OPENING HOURS, NO PRICES". `docs/frontend-contract-delta.md:219` says "Nothing in this section is ingested by the product yet". | **Blocking** for open-now and price in production. These filters would render all "unknown". |
| **TD-22** | **The price-level scale is documented two ways.** The schema CHECK is 0–4 with 0 meaning free (`schema.prisma:1086, 1091-1092`). The guest type and the contract doc say 1–4 (`guestcontext/service.ts:101`, `docs/frontend-contract-delta.md:208`). `PlaceFeature free_entry` and the deprecated `POI.isFree` overlap with it. | The scale must be resolved before a price filter is specified. |
| **TD-23** | **Two stance systems run side by side.** Legacy `HostNote` drives `recommended` and ordering (`guide/service.ts:189-229, 377-406`). `PropertyListing.stance` drives `GuestPlace.stance`, filtering and sorting (`guestcontext/service.ts:417-422, 531-540`). The deprecated `GuideContent.favoritedPOIIds` is still the source of the guest set (`schema.prisma:333-334`; `guide/service.ts:378`). | "Host picks" has two candidate fields. Every guest-visible place is already a host choice. |
| **TD-24** | **Category has two precisions.** `POI.categoryId` points at `poi_categories` (created outside Prisma). Production places are labelled only at category level, through legacy text (`poiCategories.ts:163-166`). Host-added places use a closed vocabulary (`hostContent.ts:28-37`) that will probably resolve to `null`, which displays as "Other" (an inference from `:243-246`, untested). The `locality_category_counts` view counts legacy text and is unmodelled (`schema.prisma:578-581`). | Category groups may show "Other"; per-property counts must be computed from the payload. |
| **TD-25** | **Filtering and distance are not exposed server-side, and no timezone reaches the guest.** No read endpoint filters or sorts by category, hours, price or stance. `nearby` and `nearProperty` are unrouted (`poi/service.ts:97-99, 178-200, 257-261`). The owner catalogue is unpaginated with six fields (`poi/service.ts:219-227`; `poi/repository.ts:166-171`). The guest payload has no zone; `/v1/localities/current` omits it on purpose (`locality/routes.ts:29-31`). `hoursOf` evaluates against the stay window, not a date (`guestcontext/service.ts:505-529`). | Distance, map and open-now need backend API work. Client-side filtering is otherwise viable over a small, fully materialized set. |
| **TD-26** | **`browseByLocality` has a latent bug.** It calls `listByLocality`, which filters `status: 'published'` (`poi/repository.ts:166-171`), while the interface doc says the owner list "stays unfiltered" so that hosts can see suppressed rows (`:116-123`). | The host places panel may hide rows the design intends hosts to see. |
| **TD-27** | **Minor.** The bounding-box antimeridian clamp is a documented limit (`geo.ts:57-59`). `PlaceHours.opens` and `closes` have no `HH:MM` format CHECK or validation. `Property.timezone` has no writer in `src/`; only an out-of-band geocode path would set it (`schema.prisma:230-233`). | Open-now logic must tolerate malformed time strings. Zone resolution will usually fall to the locality or UTC. |

### New at `80ca393` (the guide-import area; verified)

| ID | Signal | Impact on intent `261014-guide-import-wizard` |
|---|---|---|
| **TD-28** | **Two stores for guide sections, only one live.** `GuideContent.sections` (JSON) is marked "DEPRECATED [v2]: replaced by GuideSection. Dual-write until readers move." (`prisma/schema.prisma:330`), yet it is the only store read or written (`src/guide/repository.ts:51-57`; `src/guide/service.ts:291, 395`; seeds). The `GuideSection` table from `20260921000000_schema_v2_amended` has no reader or writer in `src/`; the dual-write is not implemented. A TypeScript type in `src/guide/repository.ts:6` shares the model's name. | **Blocking decision.** Writing only `GuideSection` hides imported content; writing only the JSON deepens the deprecated path. |
| **TD-29** | **The "PDF" import is a stub contract with no validation.** `importFromPdf` (`src/onboarding/service.ts:121-134`) passes client `sections` straight to `setSections`: no type, length or count checks. `updateSections` checks only `Array.isArray` (`src/guide/service.ts:413`). Both replace the whole array. | The import needs server-side validation and an explicit merge-or-replace rule. |
| **TD-30** | **The import is locked to one onboarding step, and sections have no draft copy.** `assertStep` returns `409` outside `content_source` (`src/onboarding/service.ts:76-80, 124`). `OnboardingStep` is a Postgres enum. `setSections` does not touch `publishStatus`, so writing into a published guide changes it live. | Re-import for existing hosts needs a new route and a separate draft store. |
| **TD-31** | **Log redaction does not cover this feature's sensitive fields.** `LOG_REDACT_PATHS` (`src/lib/logger.ts:13-24`) misses `wifiPassword`, `*.wifiPassword`, `*.*.password`, `sections`, `body` and any import text. The error handler logs whole error objects (`src/app.ts:280, 293`); Prisma validation errors can embed input values. Logs are kept one month. | Codes or listing text could reach CloudWatch through an error. Extend the list and avoid raw `err` logging on the import path. |
| **TD-32** | **Provider error text is echoed to clients.** `src/chatmodule/service.ts:189` (skimmed) returns `lastError.message` in the `504` `details`. | Must not be copied to an AI reader; provider errors can quote the input. |
| **TD-33** | **Chat retries but never times out.** The loop retries once after `RETRY_BACKOFF_MS = 1000`, but `provider.reply` is never raced against a timer, despite the "timeout + retry" comment (skimmed). | A reader built on the same pattern could hang until the ALB's 60-second idle timeout cuts it. |
| **TD-34** | **Rate limiting is per process and not per client behind the ALB.** `InMemoryRateLimitStore` (`src/ratelimit/memoryStore.ts`, skimmed) keeps buckets in memory across 2 to 6 tasks; `keyByClientIp` uses `request.ip`, and `src/app.ts` sets no `trustProxy`. No per-account or per-property limiter exists. | A monthly per-host import cap and the spend guardrail need a counter in Postgres. |
| **TD-35** | **`src/jobs/**` is excluded from coverage** (`vitest.config.ts:16`). | A background worker placed there would carry no coverage gate. |
| **TD-36** | **No WAF on the public ALB.** WAF (`KnownBadInputs` plus an IP allowlist) is attached only to the admin ALB (`infra/lib/backend-api-stack.ts:533-576`). | An upload endpoint on the public ALB has no edge filtering or size screening. |
| **TD-37** | **AI and long-request infrastructure is missing.** No `bedrock:InvokeModel` grant on the task role; no `bedrock-runtime` VPC endpoint (traffic would go through the one NAT gateway); the public ALB keeps the 60-second idle timeout (`:406`); deploys (`minHealthyPercent` 100 in production) and scale-in can stop a task mid-read (`:392-411`). | Synchronous reads risk timeouts; in-process background reads need persisted status to survive task loss. |
| **TD-38** | **Persisted import text outlives deletion in backups.** RDS `backupRetention` is 30 days (`:287`). | Any draft text stored in Postgres (codes excluded) stays in snapshots for 30 days after deletion; the retention promise must say so. |
| **TD-39** | **The Wi-Fi password is clear text and guest-visible by design**, and door or alarm codes have no column (`prisma/schema.prisma:187`). | A kept Wi-Fi password has a destination, but one that is shown to every guest and not redacted in logs. Codes have none. |

### Carried forward from `76d190d`, with status updates where the focused scans or architect spot-checks reached

| ID | Signal (at `76d190d`) | Status at `ce69629` |
|---|---|---|
| TD-1 | CORS merged; an `origin/HEAD` branch-hygiene issue | Not re-verified |
| TD-2 | Chat has no LLM vendor | **Still true at `80ca393`.** `NullChatProvider` only; `resolveChatProvider` throws for any other value (`src/wiring.ts:61-67`). |
| TD-3 | No machine-readable API contract | **Still true.** `docs/frontend-contract-delta.md` is hand-kept and already drifting (TD-22). |
| TD-4 | PDF import is client-side only | **Still true at `80ca393`,** and now detailed as TD-29 and TD-30. |
| TD-5 | Reset tokens are discarded | Not re-verified |
| TD-6 | `PATCH /v1/subscriptions` cancels on an unknown action; no GET | Not re-verified |
| TD-7 | `visualStyling` is an unschematized blob | Still `Record<string, unknown> \| null` in the guest payload (spot-check) |
| TD-8 | No correlation id in the error envelope | Not re-verified |
| TD-9 | The rate-limit `preHandler` is untested and uses string path matching | The path matching is still present at `src/app.ts:206` (grep); tests were not re-checked |
| TD-10 | `POST /v1/guides/:id/favorites` returns 500 on a missing body | **Resolved.** The handler now uses `request.body ?? {}` with a comment recording the fix (`guide/routes.ts:69-72`, spot-check). |
| TD-11 | Three Node majors | Not re-verified |
| TD-12 | Per-process refresh-token and rate-limit stores | **Rate-limit half still true at `80ca393`** (skimmed), and worse than recorded because `trustProxy` is unset (TD-34). The refresh-token half was not re-checked; the `jobs/` comment says refresh-token revocation once lived in an in-process `Set`. |
| TD-13 | Staging bypassed in the real deploy path | **Still true, and now explicit at `80ca393`.** Staging jobs skip behind `STAGING_ENABLED`; production deploys by manual dispatch alone. |
| TD-14 | RDS deletion protection | Resolved at `76d190d` |
| TD-15 | No Route 53 record | Not re-verified |
| TD-16 | u2 CDK stack not deployable | Not re-verified |
| TD-17 | No type-aware linting | Believed unchanged; the config was not re-read |
| TD-18 | Untracked build artifacts on disk | Cosmetic; not re-verified |
| TD-19 | No endpoint creates a `Stay` | **Resolved.** `POST`, `GET`, `PATCH` and `DELETE /v1/stays` exist (`src/guestaccess/routes.ts:53-186`, spot-check within an analyzed path). |

## What a Places-Filters Design Should Preserve

- **Honest absence.** Null means unknown. Every filter needs an "unknown" state, never a coerced default.
- **Stay-scoped guest data.** Events are per stay; places are per host. Stance hides silently.
- **Tested geo helpers.** Reuse `poi/geo.ts` or route `nearProperty`; do not reimplement distance.
- **The database-enforced coordinate pairing.** Any new writer must satisfy it.
