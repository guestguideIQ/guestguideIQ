# API Documentation — `guestguideiq-frontend`

This repo exposes no API. It consumes one external contract: the `guestguideiq-app` REST API. This document records how the frontend consumes it and what data it receives.

> **Freshness.** The client boundary, error envelope, replay rules, and the onboarding, property and guide sections were re-read on 2026-10-17 at `c9bbbf6`. The Places sections are *preserved* from 2026-09-30 and were not re-verified; #39 to #42 changed that area (including a property time zone reaching the guide).

## Consumed API: the client boundary

- **Module**: `src/api/client.ts`, the only `fetch` call site (`send()`, lines 463-514). ESLint `no-restricted-globals` bans `fetch` elsewhere; `src/eslintConfig.test.ts` asserts the ban.
- **Surface**: about 45 typed methods on the `ApiClient` interface. Each returns `Result<T>` and never throws.
- **Paths**: `src/api/contract/paths.ts` (`ApiPaths`).
- **Base URL**: `VITE_API_BASE_URL` (public by design).
- **Tenancy**: the `X-Locality-Domain` header on tenant-scoped calls; absent rather than empty when there is no domain.
- **Auth**: bearer token from `SessionManager`; a 401 triggers a single-flight refresh and one retry.
- **Google sign-in (optional)**: `VITE_GOOGLE_CLIENT_ID`; when unset no Google button renders.

### Request encoding

- `send()` sets `Accept: application/json`, and `Content-Type: application/json` whenever a body is present, then sends `JSON.stringify(body)`.
- **There is no multipart or file path.** Nothing in `src/` uses `FormData`, `Blob` or `File`. The body type is `unknown`, so a `FormData` would type-check but serialise to `{}`. `contract.test.ts:151` records "No upload endpoint or object storage exists".
- **No cancellation or timeout** in `src/api/` (no `AbortController`). A request that never answers waits until the browser gives up, and then becomes `TRANSPORT_FAILURE`.
- A 204 returns `{ ok: true, data: undefined }`. A non-JSON body parses to `undefined` and is handled by `errors.ts`.

### Outgoing guards (`client.ts:147-208`)

- BR3.1: any request other than GET or DELETE must carry an object body.
- BR3.2: a guide save must carry an array `sections`.
- BR3.3: the subscription `action` must be one of a closed set.
- The guards re-run on the retry after a token refresh.

### Retry and replay

- **Reads** retry up to 3 times with jittered backoff on indeterminate failures.
- **Writes never auto-retry** (BR3.4).
- When the session has ended, `api/replay.ts` `classifyReplay` decides what happens after sign-in:

| Path | Kind | Effect |
|---|---|---|
| contains `/onboarding` (`replay.ts:87-90`) | `no-replay` | dropped: "The onboarding step machine is forward-only." |
| starts with `/v1/guides/` (`replay.ts:96-102`) | `replay-write-fresh` | replayed with fresh bytes from a caller-registered handler; the guide editor registers one (`GuideEditor.tsx:153-168`) |
| `PATCH /v1/subscriptions` | `no-replay` | never retried (AC1.14.5) |
| `/v1/stays` POST or PATCH | `replay-write-fresh` | stale dates would be wrong (`replay.ts:122-128`) |
| `/v1/stays` DELETE | `no-replay` | revoking a link is destructive |
| any other write | `no-replay` | "Unclassified write; not replayed" |

Consequence for new endpoints: an upload under `/onboarding/` is never resent after session expiry. A draft-save endpoint outside `/onboarding/` is not replayed unless a rule is added on purpose.

## Error envelope

`src/api/errors.ts` is the only module that reads an HTTP status. It parses `{ error: { code, message, details?: [{ field, reason }] } }` into a closed `ApiErrorCode` union: the backend's 11 codes, plus

- `TRANSPORT_FAILURE`: network failure, a non-envelope response, or 502/504.
- `UNRECOGNISED`: an envelope with an unknown code.

Field `details` stay attached per field (BR4.3).

## Contract provenance

`src/api/contract/PROVENANCE.md` records that the types are hand-transcribed from `guestguideiq-app` documentation and source, each pinned by an LF-normalised sha256. There is no OpenAPI document and no generated client (ADR-006 open). **Any contract addition must update `entities.ts`, `paths.ts`, the client method and the `PROVENANCE.md` digest together.** `contract.test.ts` holds compile-time `@ts-expect-error` assertions.

## Onboarding (per property, forward-only)

| Client method | Endpoint | Body | Returns |
|---|---|---|---|
| `getOnboarding(propertyId)` | `GET /v1/properties/:id/onboarding` | none | `OnboardingState` |
| `submitPropertyBasics(propertyId, body)` | `POST .../onboarding/property-basics` | `{ name }` | `OnboardingState` |
| `startFromScratch(propertyId)` | `POST .../onboarding/content-source/scratch` | `{}` | `OnboardingState` |
| *(none)* | `POST .../onboarding/content-source/pdf` (`paths.ts:57-58`) | `OnboardingPdfImport` | **no caller** |
| `confirmContentReview(propertyId)` | `POST .../onboarding/content-review/confirm` | `{}` | `OnboardingState` |
| `finishOnboarding(propertyId)` | `POST .../onboarding/finish` | `{}` | `OnboardingState` |

- `OnboardingStep = 'property_basics' | 'content_source' | 'content_review' | 'confirm'` (`entities.ts:152-153`).
- `OnboardingState = { currentStep, completed }` is **the entire readable state** (`entities.ts:155-162`). No submitted value can be read back. Any non-current step returns 409 `CONFLICT`.
- `OnboardingPdfImport = { succeeded: boolean; sections?: GuideSectionInput[] }` (`entities.ts:255-259`), commented "Typed but unused this release". `GuideSectionInput = { title, body }`.
- `renameProperty` exists separately so the name can change after onboarding.

## Property details

| Client method | Endpoint | Notes |
|---|---|---|
| `getPropertyDetails(propertyId)` | `GET /v1/properties/:id` | flat `PropertyDetails`; carries the wifi password; "must never be logged" |
| `updatePropertyDetails(propertyId, update)` | `PATCH /v1/properties/:id` | **partial**: absent key = leave, `null` = clear |

`PropertyDetailsUpdate` rules (`entities.ts:199-247`): house rules are `boolean | null`; latitude and longitude are set together; quiet hours start and end are set together; a `wifiPassword` needs a `wifiNetwork`. A violation returns `VALIDATION_FAILED` with field `details`.

## Guide

| Client method | Endpoint | Notes |
|---|---|---|
| `getGuide(propertyId)` | `GET /v1/guides/:propertyId` | `OwnerGuideView`; **creates an empty draft row on first read** (`entities.ts:291-296`) |
| `saveGuide(propertyId, update)` | `PATCH /v1/guides/:propertyId` | `GuideUpdate { sections }`: **full replace**; `sections` required; `[]` clears the guide |
| `publishGuide` / `unpublishGuide` | `POST .../publish`, `.../unpublish` | `{}` body |
| `addFavorite` / `removeFavorite` | `.../favorites[...]` | place and event picks |

## Guide import: what the contract lacks

Nothing in the current contract supports the guide import wizard beyond the dormant `content-source/pdf` endpoint, and that endpoint only accepts sections that were already extracted. Not present today:

- a file-carrying request (multipart or an upload URL) and a client transport for it;
- an extraction or import job with a readable status to poll, and any polling helper;
- a server-held import draft that can be saved, read back and resumed;
- detected property details, detected door or alarm codes, or a bucket for content that did not fit a section, in any response;
- a pasted-listing-text request (this would fit the existing JSON transport unchanged);
- MSW handlers for any of the above, including `content-source/pdf`.

Each needs a backend endpoint first, then the contract type, path, client method, `PROVENANCE.md` digest and MSW handler in this repo.

## Places-relevant calls (preserved, not re-verified)

### Guest

| Method | Returns | Notes |
|---|---|---|
| `getStay(token)` | `GuestStayView = { stay?, property, locality, guide }` | places arrive as `guide.favoritedPOIs`, in server order |
| `sendFeedback` | Result | per-place thumbs feedback |

### Owner

| Method | Returns | Notes |
|---|---|---|
| `listPois(propertyId)` | `LocalityPOIList` | the whole locality catalogue; no query parameters |
| `listListings(propertyId)` | stance, note, rank, feedback counts | |
| `updateListing` | Result | feature, list or hide |
| `getPropertyArea(propertyId)` | `OwnerAreaView` | carries `area.timezone`; `area` may be null |
| host places, host tips | create, update, delete | |

`GuestPOI` carried identity, `poiCategory`, hours (local `HH:mm`, a missing day means unknown), price level, `isFree`, host stance and notes, and no coordinates, as of 2026-09-30. `LocalityPOI` catalogue rows carried no hours, price, `poiCategory` or coordinates. The 2026-09-30 scan found no guest-reachable time zone; commit #42 ("Take the guide's today from the property's time zone") indicates this has since changed. Re-verify before relying on any of it.

## Mock contract (tests)

`src/mocks/handlers.ts` plus `backend.ts` model the routes above for MSW. For onboarding they implement `GET onboarding`, `property-basics`, `content-source/scratch`, `content-review/confirm` and `finish` (`handlers.ts:903-980`), with 409 for an out-of-order step. **There is no `content-source/pdf` handler.** Guide saves are modelled as full replace, and tenancy is resolved from the header.
