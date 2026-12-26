# Dependencies — `guestguideiq-frontend`

Library versions are recorded once in `technology-stack.md`. This file records the relationships.

## External runtime dependencies

| Dependency | Kind | How it is reached | Notes |
|---|---|---|---|
| `guestguideiq-app` REST API | HTTP, cross-origin, JSON only | `src/api/client.ts` only | bearer auth, `X-Locality-Domain` tenancy; contract hand-transcribed (see `api-documentation.md`) |
| Google OAuth (optional) | browser redirect | `VITE_GOOGLE_CLIENT_ID` | secret stays in the backend |
| AWS S3 + CloudFront | hosting | `infra/` | static site; media bucket |
| React, React DOM | npm | bundled | the only runtime UI dependencies in use |

No third-party script, worker or upload origin is used at runtime. The CSP (`script-src 'self'`, `connect-src 'self' <api>`, no `worker-src`) forbids them; see `architecture.md` § Security posture.

## Unused dependency

- `react-router-dom` is in `dependencies` but was not found imported.

## Build and CI dependencies

- The app build (`vite`) and `infra` (`aws-cdk`) are independent packages with their own lockfiles; a dependency audit must check both.
- `npm run verify` runs format, lint, typecheck, test:coverage, build and audit, in that order.
- `deploy.yml` uploads `dist/` to the bucket resolved from the stack outputs and runs `scripts/post-deploy-check.mjs` (Playwright) against the deployed URL.

## Internal cross-module dependencies

| From | To | Rule |
|---|---|---|
| any UI module | `src/api/client.ts` | the only allowed network path (ESLint `no-restricted-globals`, asserted by `eslintConfig.test.ts`) |
| `src/api/client.ts` | `src/api/errors.ts`, `src/api/replay.ts`, `src/session/`, `src/api/contract/` | errors parsed only in `errors.ts`; replay decided only in `replay.ts` |
| `src/session/`, named files | `localStorage`, `sessionStorage` | the only modules allowed browser storage |
| `owner/OwnerApp`, `owner/shell/AppShell` | `client.getOnboarding` | onboarding state re-read on mount and property switch |
| `owner/guide/OnboardingFlow` | `owner/billing/PlacePicker` | shared picker inside `content_review`; changes affect onboarding (`OnboardingFlow.places.test.tsx`) |
| `owner/guide/GuideEditor` | `ShrinkGuardDialog`, `api/replay` (resupply handler) | full-replace save guarded against dropping sections |
| `owner/guide/GuestPreviewFrame` | `guest/guide/GuestGuideView` | preview uses the real guest renderer |
| `owner/property/PropertyDetailsForm` | `owner/property/detailsDraft` | partial update and validation live in the pure module |
| `guest/guide/*` | `placeGroups`, `placeFormat`, `stayDays`, `useMomentRefresh` | preserved; changed by #39-#42 |
| `owner/billing/LocalityCuration` | `PlacePicker`, `curationView` | preserved; changed by #41 |
| all UI | `src/design-system/` | primitives and tokens |

Full component graph: `component-inventory.md` § Component dependency graph.

## Cross-repository dependency

The frontend depends on backend contract changes it cannot make itself.

**For the guide-import intent** (`261014-guide-import-wizard`), the frontend needs from `guestguideiq-app`:

- an endpoint that accepts a PDF (multipart or an upload URL reachable under the current `connect-src`), or a redesigned `content-source/pdf` that carries more than pre-extracted sections;
- an endpoint that accepts pasted listing text (fits the existing JSON transport);
- a readable import job status, if extraction runs in the background;
- a server-held import draft that can be saved, read back and resumed, since onboarding state exposes only `{ currentStep, completed }`;
- responses that carry detected property details, detected codes (handled as secrets, never stored in a draft) and content that did not fit a section;
- if any of it needs a new onboarding step, a backend schema migration, because the step enum is a database enum.

Each addition must be transcribed into `src/api/contract/` with a `PROVENANCE.md` digest update, a client method, and an MSW handler.

**For the places-filters intent** (preserved, likely delivered by #39-#42): place coordinates, a guest-reachable time zone, and hours, price and `poiCategory` on the owner catalogue.
