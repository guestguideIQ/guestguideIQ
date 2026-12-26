# Business Overview — `guestguideiq-frontend`

> **Freshness.** This store merges two scans. The guide-import sections below come from the 2026-10-17 focused scan of `main` at `c9bbbf6` (intent `261014-guide-import-wizard`). Sections marked *preserved* come from the 2026-09-30 scan at `09edbf7` (intent `260927-places-filters`) and were not re-verified. Since then `main` gained #39 to #42 (places filters on both surfaces and "take the guide's today from the property's time zone"), so preserved Places statements may be out of date.

## Purpose

`guestguideiq-frontend` is the browser application for GuestGuideIQ. One React SPA serves two audiences:

- **Property owners (hosts)** use the Owner app to sign up, set up a property through onboarding, describe the property, build and publish a guest guide, curate local recommendations, manage guest links (stays) and manage their plan.
- **Guests** open a stay link at `/s/<token>` and read the host's guide on their phone: Overview, Places and Events tabs, essentials such as arrival facts, and an AI chat widget.

The backend is `guestguideiq-app`, a separate repository. This repo owns no data. Every business fact it shows comes from the backend REST API through one client module (see `api-documentation.md`).

## Business domains visible in the code

| Domain | Owner surface | Guest surface |
|---|---|---|
| Identity and session | signup, login, optional Google sign-in, token refresh | opaque stay token in the URL; no login |
| Onboarding | four-step, server-driven setup: property basics, content source, content review (with places picker), confirm | none |
| Property details | `PropertyDetailsForm`: Arriving, Wifi, House rules, Your contact | arrival facts and essentials |
| Guide | `GuideEditor` (sections, publish, shrink guard), guest preview | guide rendering (`GuestGuideView`) |
| Local places (POIs) | curation panel and `PlacePicker` (preserved) | Places tab (preserved) |
| Billing | plan controls, cancel confirmation | none |
| Guest links | stay/link management (`owner/links/`) | the link itself |
| Feedback and chat | feedback counts per listing | thumbs feedback, chat widget |

## Current intent context (`261014-guide-import-wizard`)

The intent adds a wizard that lets a host start a guide from an existing PDF or from pasted listing text, review what was found (guide sections, property details, codes), and save it into the property and guide. What the code offers today:

- **Where it plugs in.** The onboarding `content_source` step (`OnboardingFlow.tsx:122-136`) shows one paragraph ("How would you like to start your guide?") and one button, "Start from scratch". That is the only content source the UI offers.
- **A dormant PDF path.** The contract names `POST /v1/properties/:id/onboarding/content-source/pdf` (`paths.ts`) with body `OnboardingPdfImport { succeeded, sections? }` (`entities.ts:255-259`), commented "Typed but unused this release". It accepts sections that were **already extracted**; it cannot carry a file, detected property details, codes, or content that did not fit a section. No client method, MSW handler or test uses it.
- **No upload, no progress, no resume.** The API client is JSON-only. Nothing in `src/` sends a file. No owner screen polls. The readable onboarding state is only `{ currentStep, completed }`, so a host who leaves mid-import can only resume from something the server holds.
- **Reuse is available for the review page.** `detailsDraft.ts` already does partial, changed-fields-only saves of property details with validation that mirrors the server. `GuideEditor` already guards against a save that drops existing sections (the shrink guard), which is exactly the "import over existing content" case.
- **Consequence.** Uploading, extracting, polling a background job, saving a draft and returning detected details or codes all need new backend endpoints and new `ApiClient` methods and contract types. See `api-documentation.md` § Guide import: what the contract lacks.

## Key business rules encoded in the frontend

- **Onboarding is forward-only and server-driven.** The server reports `currentStep`; any non-current step returns 409. The step enum lives in a database enum on the server, so a new step needs a backend migration. The precedent is to add UI **inside** an existing step (the places picker inside `content_review`).
- **Onboarding writes are never replayed** after a session expires (`replay.ts`: any path containing `/onboarding` is `no-replay`).
- **Writes never auto-retry**; reads retry up to three times (BR3.4).
- **A guide save is a full replace.** `PATCH /v1/guides/:propertyId` requires `sections`; `[]` clears the guide.
- **Property-detail saves are partial.** An absent key leaves the field alone; `null` clears it.
- **Secrets are not logged.** The wifi password is documented "never log". Door and alarm codes found by an import need the same handling and are never stored in a draft (project.md, 2026-10-17).
- Preserved from the earlier scan: guest Places show only host-chosen places in server order; unknown hours display as unknown; the owner's preview renders the real guest component; `GuideTabs` is the only tablist; server-supplied empty-state copy renders as-is.

Cross-references: component detail in `component-inventory.md`, data shapes in `api-documentation.md`.
