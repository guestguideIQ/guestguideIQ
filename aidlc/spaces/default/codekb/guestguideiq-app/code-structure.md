# Code Structure — `guestguideiq-app`

**Derived from** three passes:
- The **focused scan of 2026-10-17** at `80ca393` (intent `261014-guide-import-wizard`), which covered `src/onboarding/`, `src/guide/`, `src/property/`, `src/chat/`, `src/jobs/`, `src/lib/logger.ts`, `src/lib/errors.ts`, `src/lib/otel.ts`, `src/app.ts`, `src/config.ts`, `src/wiring.ts`, `prisma/schema.prisma`, `package.json`, `infra/lib/` and `.github/workflows/ci.yml`.
- The **focused scan of 2026-09-30** at `ce69629`, which covered `prisma/schema.prisma`, `src/poi/`, `src/guide/`, `src/guestcontext/`, `src/destination/`, `src/locality/` and `src/guestaccess/`. Its places material is preserved but was not re-verified at `80ca393`.
- The **prior full scan** at `76d190d`, preserved elsewhere and marked *(carried forward, not re-verified)*.

Component responsibilities are in `component-inventory.md`, and dependency relationships are in `dependencies.md`.

---

## Repository Layout

What changed since `76d190d` is marked **[new]**. Entries marked (80ca393) are verified at `80ca393`; other entries in the places area are verified at `ce69629`; everything else is a directory listing or is carried forward.

```
guestguideiq-app/
├── package.json                       (80ca393) 12 runtime deps; no @aws-sdk/*, no multipart, no PDF library, no queue
├── tsconfig*.json  vitest.config.ts  .eslintrc.cjs  .prettierrc  Dockerfile   (carried forward; vitest.config.ts grep at 80ca393)
├── .github/workflows/
│   ├── ci.yml                         (80ca393) backend-api + admin-api gates; staging jobs skip; prod on workflow_dispatch
│   └── load-locality-content.yml      [new] manual OIDC ECS task running prisma/seedLocalityContent.ts (name only)
├── docs/                              [new, skimmed]
│   ├── frontend-contract-delta.md     hand-kept API contract (no OpenAPI)
│   └── csv-ingest-format.md           CSV ingest supports POI coordinates (:47)
├── prisma/
│   ├── schema.prisma                  32 models at ce69629 (count only; place/curation models analyzed)
│   ├── migrations/                    16 directories at ce69629 (was 1)
│   ├── seed.ts  seedData.ts           dev sample; the only source of POI coordinates; refuses production
│   ├── seedBlueRidge.ts               dev sample; the only writer of PlaceHours/PlaceProfile; refuses production
│   ├── seedLocalityContent.ts         production content loader
│   └── localityContent/sedona.ts      5 Sedona places, LocalityPOI type has no coordinates; "NO OPENING HOURS, NO PRICES" (:100)
├── src/
│   ├── app.ts  config.ts  wiring.ts   (80ca393) public Fastify app, config, composition root
│   ├── server.ts  internalApp.ts      (server.ts skimmed at 80ca393; internalApp.ts carried forward)
│   ├── poi/          repository.ts service.ts routes.ts geo.ts propertyCoordinates.ts
│   ├── guide/        (80ca393) repository.ts service.ts routes.ts propertyLookup.ts importedPrice.ts[new]
│   ├── onboarding/   (80ca393) routes.ts service.ts repository.ts propertyDetails.ts propertyRoutes.ts
│   ├── chat/         (80ca393) provider.ts   ChatProvider port + NullChatProvider
│   ├── guestcontext/ [new] repository.ts service.ts routes.ts poiCategories.ts hostContent.ts
│   ├── destination/  [new] repository.ts service.ts themes.ts   (no routes.ts)
│   ├── locality/     repository.ts service.ts routes.ts domainCache.ts tenantHost.ts
│   ├── guestaccess/  repository.ts service.ts routes.ts link.ts
│   ├── hostnote/     [new, not analyzed] repository.ts
│   ├── property/     [new] (80ca393) ownership.ts routes.ts service.ts
│   ├── jobs/         [new] (80ca393) expireEvents.ts   standalone script, run hourly by EventBridge
│   ├── lib/          logger.ts errors.ts otel.ts (80ca393); corsOrigin.ts dayBoundary.ts ids.ts propertyZone.ts publicMediaUrl.ts (listed only)
│   └── identity/ event/ subscription/ chatmodule/ leadcapture/ auth/ ratelimit/ db/ internal/   (carried forward; ratelimit/ and chatmodule/service.ts skimmed at 80ca393)
├── tests/            unit/ bdd/ integration/ (*.pg.test.ts against real Postgres) doubles/ factories/ helpers/
├── infra/            u1 CDK app; lib/backend-api-stack.ts verified at 80ca393, bin/ skimmed
└── admin-api/        independent sibling project (carried forward; poi/routes.ts skimmed)
```

## The Module Pattern

The prior scan's **triad** still holds for the analyzed modules: `repository.ts` holds the port plus the Prisma adapter, `service.ts` holds the rules, and `routes.ts` holds the HTTP layer. `wiring.ts` is still the composition root; it was skimmed at `ce69629`. Three refinements were observed:

- **Pure helpers sit beside the triad.**
  - `poi/geo.ts`: `haversineMeters` (`:38-47`), `boundingBox` (`:61-82`) and `isValidLatLng` (`:85-94`). These are pure functions with their own unit tests, and `destination/service.ts` and `event/service.ts` reuse them.
  - `guestcontext/poiCategories.ts`: category resolution (`:194-247`).
  - `guestcontext/hostContent.ts`: the host-place vocabulary (`:28-37`).
- **Service-only modules.** `destination/` has no routes. It supplies area containment and themes to `guestcontext`.
- **Cross-module routes.** `guestcontext/routes.ts` serves routes under `/v1/properties/:id/...` (listings, host places, area) and `/v1/stays/:token/feedback`. Its URL space overlaps the `property/` module and the `guestaccess/` module. Ownership lives by capability, not by URL prefix.

## Where Guide Content and Property Details Are Written and Read (verified at `80ca393`)

Every new import path has to land at one of these points, so the chain is listed in full.

| Step | Code | Behaviour |
|---|---|---|
| Onboarding "PDF" import | `importFromPdf`, `src/onboarding/service.ts:121-134`, from `src/onboarding/routes.ts:61-70` | Accepts `{ succeeded, sections? }` JSON. On success passes `sections ?? []` straight to `guide.setSections`. No per-section validation. Advances to `content_review` either way. |
| Owner section edit | `updateSections`, `src/guide/service.ts:412-420`, from `PATCH /v1/guides/:propertyId` | Checks only `Array.isArray`, then `setSections`. |
| Section persistence | `setSections`, `src/guide/repository.ts:51-57` | Replaces the whole `GuideContent.sections` JSON array. Does not touch `publishStatus`. |
| Owner read | `toOwnerView`, `src/guide/service.ts:291` | Returns `record.sections`. |
| Guest read | `getForGuest`, `src/guide/service.ts:350-410` | Returns `record.sections` from the same JSON column. |
| `GuideSection` table | — | No reader or writer anywhere in `src/`. Seeds write only the JSON column (grep of `prisma/seed*.ts`). |
| Property details | `parsePropertyDetails` and `assertPairedFields`, `src/onboarding/propertyDetails.ts:83, 181`; `updatePropertyDetails`, `src/onboarding/service.ts` | Text fields `address`, `wifiNetwork`, `wifiPassword`, `hostName`, `hostEmail`; time fields `checkInTime`, `checkOutTime`, `quietHoursStart`, `quietHoursEnd`; booleans `petsAllowed`, `smokingAllowed`, `partiesAllowed`; plus paired `latitude`/`longitude`. Absent means leave alone, `null` means clear. Pairs are checked against the row after the patch. |
| Ownership | `requireOwnership(properties, 'propertyId')`, `src/auth/middleware.ts:48` (located by grep), over the `PropertyOwnershipLookup` port in `src/property/ownership.ts` | Every property-scoped route uses `preHandler: [authenticate(jwtSecret), requireOwnership(...)]`, with the property id taken from the path. `assertOwnership` (`src/property/ownership.ts:89`) is the service-level form. |

**Naming hazard.** `src/guide/repository.ts:6` exports a TypeScript type named `GuideSection` for the `{ title, body }` JSON element. The Prisma model of the same name is the unused table. Code for the import should not assume one means the other.

## Composition and Cross-Cutting Code (verified at `80ca393`)

- **`src/wiring.ts`** is the single composition root. It builds every repository and service, the in-memory rate-limit store (`InMemoryRateLimitStore`, `RATE_LIMIT_PRESETS`) and the chat provider through `resolveChatProvider` (`:61-67`), which accepts only `"null"`.
- **`src/app.ts`** builds the public Fastify instance with the shared redaction list (`:122`), registers CORS from config, the rate-limit `preHandler`, every route module and the error handler (`registerErrorHandler`, which logs `{ err }` at `:280` and `:293`). It sets neither `bodyLimit` nor `trustProxy`.
- **`src/lib/errors.ts`** defines `AppError` and `ValidationError`, which the error handler renders into the `{ error: { code, message, details? } }` envelope.
- **`src/lib/logger.ts`** defines `LOG_REDACT_PATHS` and `createLogger`.
- **`src/lib/otel.ts`** sets up OpenTelemetry tracing, off unless `OTEL_ENABLED` is true.
- **`src/jobs/`** holds standalone entry points, the scheduled-task equivalent of `server.ts`. `vitest.config.ts` excludes `src/jobs/**` from coverage for that reason; logic is meant to live in a service and be tested there.

## Where Place Data Is Projected (verified at `ce69629`; not re-verified at `80ca393`)

The chain matters because every new guest-facing field has to be added at the right step.

| Step | Code | What it adds or drops |
|---|---|---|
| Row → `GuestPOIView` | `toGuestPOI`, `src/guide/service.ts:231-254` | **Drops `latitude` and `longitude`.** Adds `categoryId`, `tier`, `placeGroup`, `address`, `attribution`, `hostAdded` and `recommended` (legacy HostNote). |
| Guest set selection | `src/guide/service.ts:378` | Sourced from the deprecated `GuideContent.favoritedPOIIds`. |
| `GuestPOIView` → `GuestPlace` | `enrichGuestGuide`, `src/guestcontext/service.ts:408`, with the spread at `:543-544` | Adds `stance`, `hostNote`, `hours` (through `hoursOf`, `:505-529`), `features`, `fit`, `profile`, `tips`, `media`, `poiCategory`, `advisoryIds` and `myFeedback`. Filters stance and re-sorts (`:417-422, 531-540`). |
| Response assembly | `src/guestaccess/routes.ts:188-298` | Wraps the result with `stay`, `property` (including `geo`) and `locality`. Adds no timezone. |
| Owner catalogue | `src/poi/service.ts:219-227`, `src/poi/routes.ts:158-192` | Six fields plus `hostAdded`. |

## Naming Conventions *(carried forward; consistent with the analyzed modules)*

- Files are `camelCase.ts`, named after what they export.
- Directories are single lowercase words. The new `guestcontext` continues the unseparated compound style (`guestaccess`, `chatmodule`) that `team.md` calls a wart not to repeat in the frontend.
- Types are `PascalCase`, for example `GuestPOIView`, `GuestPlace`, `GuestHours`, `OwnerListing` and `OwnerAreaView`.

## Code Patterns Observed

- **Explaining comments at every non-obvious decision** (verified at `ce69629`). The analyzed modules state *why* at length. Examples:
  - why `expiresAt` is withheld from the guest;
  - why owner stay routes key on the stay id, not the token;
  - why `propertyId` became required on `POST /v1/stays`;
  - why events are per stay but places are per host.
  This discipline is the strongest carried-forward trait.
- **Null means "not stated", never a default.** This is encoded in the type comments of `GuestPOIView`, `GuestHours` (days with no rule are omitted, which means unknown) and the arrival facts in the stay payload.
- **Paired-or-absent coordinates are enforced by the database.** `pois_geo_paired` and the paired CHECK on `Property` mean half a coordinate is refused by Postgres (tested in `tests/integration/places.pg.test.ts`). `PATCH /v1/properties/:id` mirrors the rule at the API.
- **Empty requests are refused on PATCH.** A PATCH that names no known field returns `400` (`src/guestaccess/routes.ts:152-163`), so a mis-keyed update never looks like a success.
- **Unvalidated `HH:MM` strings.** `PlaceHours.opens` and `closes` have no format CHECK or parser (TD-27).
- *(Carried forward, not re-verified.)* The prior scan found no Fastify JSON schemas on public routes, zero TODO/FIXME markers and zero `@ts-ignore` comments.

## Test Code Organisation

- **Verified by name at `ce69629`:** `tests/unit/`, `tests/bdd/`, `tests/integration/` (`*.pg.test.ts` against real Postgres, which is new since the prior scan's fake-DB-only integration tier), `tests/doubles/`, `tests/factories/` and `tests/helpers/`.
- **Tests for the intent's area:** see `code-quality-assessment.md` § Focused Test Inventory.
