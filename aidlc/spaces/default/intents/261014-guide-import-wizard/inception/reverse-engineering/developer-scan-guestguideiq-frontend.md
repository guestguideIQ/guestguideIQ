# Developer Code Scan: guestguideiq-frontend

**Intent:** `261014-guide-import-wizard`. **Repo:** `guestguideiq-frontend`, branch `main`, HEAD `c9bbbf6`. **Scan type:** focused, against an UNVERIFIED existing store. **Date:** 2026-10-17.

This scan reads the owner-app surfaces that the Guide Import Wizard sits in or reuses: the onboarding step machine, the guide editor, the property details form, the API client and error boundary, the design-system inventory, the test setup and the CI gates.

## Developer Code Scan Results

### Scan Coverage
- **Analyzed deeply**:
  - `src/owner/guide/` (`OnboardingFlow.tsx`, `GuideEditor.tsx`, `ShrinkGuardDialog.tsx`, `primaryAction.ts`, `GuestPreviewFrame.tsx` header, and the tests `OnboardingFlow.places.test.tsx`, `onboardingCopy.test.ts`, `guideMode.test.tsx`, `actionBar.test.tsx`)
  - `src/owner/property/` (`PropertyDetailsForm.tsx`, `detailsDraft.ts`, `detailsDraft.test.ts`, `PropertyDetailsForm.test.tsx` header, `PropertiesPanel.tsx` header, `usePropertySelection.ts` header)
  - `src/api/` (`client.ts`, `errors.ts`, `replay.ts`, `contract/paths.ts`, `contract/errors.ts`, `contract/primitives.ts`, `contract/index.ts`, the onboarding, property and guide sections of `contract/entities.ts`, and a grep of `contract/PROVENANCE.md` and `contract/contract.test.ts`)
  - `src/design-system/index.ts` (barrel). The primitives it exports were read through the barrel: `RadioGroup`, `StatusBanner`, `CollapsibleSection`, `LiveRegion` in full, and the `Dialog`, `TextInput`, `TextArea` and `Button` headers.
  - `package.json`
  - `.github/workflows/` (`ci.yml` and `deploy.yml`, job and step structure)
- **Skimmed only**:
  - `src/owner/OwnerApp.tsx` (how `OnboardingFlow` and `GuideEditor` are mounted, and `getOnboarding` on property switch)
  - `src/owner/shell/` (`AppShell.tsx` calls to `getOnboarding`)
  - `src/owner/billing/` (`PlacePicker.tsx`, which is embedded in the onboarding review step)
  - `src/mocks/` (`handlers.ts` route list, `backend.ts` header)
  - `src/test/setup.ts`, `src/owner/skeleton.test.tsx` (MSW server wiring)
  - `vite.config.ts` (test and coverage config), `eslint.config.js` (grep for restricted globals and syntax)
  - `infra/lib/frontend-stack.ts` (CSP directives only)
  - `scripts/post-deploy-check.mjs` (existence and Playwright usage)
  - `src/guest/`, `src/places/`, `src/places-ui/`, `src/session/` (grep only, for polling, upload and timer patterns)

### Packages Found
- `guestguideiq-frontend` — single-page web app (owner and guest surfaces) — TypeScript / React 19 — the only package in scope. Root `package.json`, `"private": true`, ESM.
- `infra/` — separate AWS CDK package with its own `package.json` and lockfile — TypeScript — S3 + CloudFront static hosting with a response-headers policy (CSP). Skimmed only.

### Build System
- **Type**: npm + Vite 7. TypeScript 5.9 project references (`tsconfig.app.json`, `tsconfig.node.json`).
- **Config Files**: `package.json`, `package-lock.json`, `vite.config.ts` (build and Vitest config together), `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`, `eslint.config.js`, Prettier (`format`/`format:check` scripts), `infra/cdk.json`.
- **Build Dependencies**: `npm run verify` chains `format:check → lint → typecheck → test:coverage → build → audit`. `build` sets `modulePreload.polyfill: false` so that no inline script is emitted, because the deployed CSP is `script-src 'self'` with no hashes or nonces. `sourcemap: true`.
- **Layering (imports flow downward)**: `owner/*` screens → `design-system` (primitives) and `api/client` → `api/errors`, `api/replay`, `session/*` → `api/contract` (types plus `ApiPaths`). ESLint bans the `fetch` global outside `src/api` (`eslint.config.js` `no-restricted-globals`), and `src/eslintConfig.test.ts` asserts that the ban is in place.

### APIs Discovered
This repo **consumes** a REST API and exposes none. The surface relevant to this intent:

- REST client, `src/api/client.ts`. There is one `ApiClient` with about 45 typed methods and a single `fetch` call site (`send`, client.ts:463-514).
  - **Onboarding**, per property and forward-only (`paths.ts`):
    - `GET /v1/properties/:id/onboarding` returns `OnboardingState { currentStep, completed }` (entities.ts:161). Nothing else is readable back.
    - `POST .../onboarding/property-basics` takes `{ name }`.
    - `POST .../onboarding/content-source/scratch` takes `{}` (client.ts:796-803).
    - `POST .../onboarding/content-review/confirm` takes `{}`.
    - `POST .../onboarding/finish` takes `{}`.
    - `ApiPaths.onboardingContentSourcePdf` → `POST .../onboarding/content-source/pdf` is **defined in paths.ts:62-63 but no client method calls it**. Its body type `OnboardingPdfImport { succeeded: boolean; sections?: GuideSectionInput[] }` (entities.ts:255-259) is commented "Typed but unused this release". It takes sections that have **already been extracted**. It does not take a file.
    - The step enum is `OnboardingStep = 'property_basics' | 'content_source' | 'content_review' | 'confirm'` (entities.ts:152-153).
  - **Property details**: `GET /v1/properties/:id` returns a flat `PropertyDetails`, and `PATCH /v1/properties/:id` takes a partial `PropertyDetailsUpdate` (entities.ts:199-247). In the PATCH, an absent key means leave the field alone and `null` means clear it. The rules are `boolean | null`. Coordinates must be set together, quiet hours must be set together, and a `wifiPassword` needs a `wifiNetwork`.
  - **Guide**: `GET /v1/guides/:id` returns `OwnerGuideView` and **creates an empty draft row on first read** (entities.ts:291-296). `PATCH /v1/guides/:id` takes `GuideUpdate { sections }`, which is a **full replace**: `sections` is required and `[]` clears the guide. Publish, unpublish and favourites take `{}` or a selection.
  - **Errors**: the envelope is `{ error: { code, message, details?: [{field, reason}] } }`. `errors.ts` is the only module that reads an HTTP status. It maps the response to a closed `ApiErrorCode` union: 11 known codes plus `TRANSPORT_FAILURE` (non-envelope responses, network failure, 502/504) and `UNRECOGNISED` (an unknown future code). `details` stay attached per field (BR4.3).
- **Upload or multipart support: none.** `send()` always sets `Content-Type: application/json` when a body is present and `JSON.stringify`s it (client.ts:468-492). Nothing in `src/` uses `FormData`, `Blob` or `File`, and `src/api/` has no `AbortController` or timeout. `contract.test.ts:151` records "No upload endpoint or object storage exists". The Body type is `unknown`, so a `FormData` would type-check but would be serialised to `{}` at run time.
- **Outgoing guards** (client.ts:147-208): any non-GET/DELETE request must carry an object body (BR3.1). A guide PATCH must carry an array `sections` (BR3.2). The subscription action must be one of a closed set (BR3.3). The guards re-run on the post-refresh retry.
- **Retry and replay**: reads retry up to 3 times with jittered backoff on indeterminate failures. Writes **never** auto-retry (BR3.4). A 401 triggers a single-flight refresh followed by one retry. When the session ends, `replay.ts` `classifyReplay` records intents: any path containing `/onboarding` is `no-replay`, `/v1/guides/` is `replay-write-fresh` (the editor registers a resupply handler, GuideEditor.tsx:153-168), and unclassified writes default to `no-replay`.

### Frameworks & Libraries
- `react` / `react-dom` — ^19.2.0 — UI
- `react-router-dom` — ^7.9.4 — routing
- `vite` — ^7.1.12 — dev server and bundler. `@vitejs/plugin-react` ^5.0.4
- `typescript` — ^5.9.3, with `exactOptionalPropertyTypes` on (see the TextInput.tsx comments)
- `vitest` — ^5.0.3, with `@vitest/coverage-v8` ^5.0.3 and `jsdom` ^27
- `@testing-library/react` ^16.3, `/user-event` ^14.6, `/jest-dom` ^6.9, `/dom` ^10.4
- `msw` — ^2.11.5 — network-boundary test double (`setupServer` from `msw/node`)
- `playwright` — ^1.63.0 — used only by `scripts/post-deploy-check.mjs` in `deploy.yml`. There is no Playwright E2E suite in the repo.
- `eslint` ^9.38 with `typescript-eslint` ^8.46 (type-aware), `eslint-plugin-react-hooks` ^6.1, `eslint-plugin-react-refresh`. `prettier` ^3.6.
- **No** PDF library, data-fetching or caching library (no React Query or SWR), form library or file-upload component. There are only three runtime dependencies.

### Test Coverage
- **Test Directories**: colocated `*.test.ts(x)` beside the source. Whole-app scenario tests run on MSW, for example `src/owner/skeleton.test.tsx` and `src/owner/billing/hostPlaces.scenarios.test.tsx`. The stateful backend double is `src/mocks/handlers.ts` plus `src/mocks/backend.ts`. It models forward-only onboarding (409 out of order), full-replace guide saves and tenancy resolution. Setup is in `src/test/setup.ts`.
- **Two test styles exist side by side**:
  1. Scenario tests that mount `OwnerApp` with a real `createApiClient` against MSW, using `onUnhandledRequest: 'error'`. This follows the team's rule that "substitution at the network boundary".
  2. Unit-level component tests that pass a hand-built `ApiClient` object of `vi.fn()` stubs cast `as unknown as ApiClient`. Examples are `OnboardingFlow.places.test.tsx:54-66` and `PropertyDetailsForm.test.tsx`. These substitute at the client interface, not at the network.
- **MSW handlers for onboarding** exist for `onboarding` (GET), `property-basics`, `content-source/scratch`, `content-review/confirm` and `finish` (handlers.ts:903-980). **There is no handler for `content-source/pdf`.**
- **Logic-unit tests**: `detailsDraft.test.ts` covers `draftFromDetails`, `buildUpdate` (only what changed, null on clear, trimming, tri-state mapping, coordinates never sent) and `validateDraft`. `primaryAction.test.ts` covers action-bar emphasis. `errors.test.ts`, `client.test.ts` and `replay.test.ts` cover the API boundary. `contract.test.ts` uses `@ts-expect-error` compile-time contract assertions.
- **Source-reading test**: `onboardingCopy.test.ts` scans shipped source, with comments stripped, for stale "cannot be changed" copy. Any new onboarding copy is subject to it.
- **Coverage Config**: present, in `vite.config.ts`. v8 thresholds are lines 80, functions 80, statements 80 and branches 70, enforced in the runner. The include is `src/**/*.{ts,tsx}`. The exclude list is `src/design-system/**`, `src/api/contract/**`, `src/test/**`, `src/mocks/**`, `src/dev/**`, `main.tsx` and the `*.d.ts` and test files. `testTimeout` is 15 s.

### Code Quality Indicators
- **Linting**: `eslint.config.js` (flat config, type-aware). It bans `fetch` outside `src/api`, bans `dangerouslySetInnerHTML` through `no-restricted-syntax`, and restricts `localStorage`/`sessionStorage` except in named files. The config is itself tested (`src/eslintConfig.test.ts`). Only one `eslint-disable` was found in the scanned paths (`client.test.ts:274`), and no unmarked TODO/FIXME.
- **CI/CD**:
  - `.github/workflows/ci.yml` runs on push to `main` and on PRs. The jobs are:
    - `verify`: format check, lint, type check (separate from build), test with coverage, build, then upload `dist`.
    - `Infrastructure`: CDK type-check and synth of three stacks, plus a certificate guard.
    - `Scan`: blocking `npm audit --audit-level=high` and a gitleaks source scan.
    - `Scan built output`: gitleaks over `dist/`, refusing to pass on an empty `dist`.
    - Accessibility: a commented placeholder only. It is advisory and **no job exists**.
    - Actions are SHA-pinned, and permissions are least-privilege (`contents: read`, `pull-requests: read`).
  - `.github/workflows/deploy.yml` builds, then deploys to staging. Its jobs are labelled "(no staging stack yet)", and staging has a post-deploy check. `deploy-production` runs only on `workflow_dispatch` with `vars.DEPLOY_ENABLED == 'true'`, snapshots the shell for rollback, uploads to S3, invalidates CloudFront and runs a Playwright post-deploy check.
- **Documentation**: the code comments are long and explain rationale, with business-rule and acceptance-criteria IDs (BR, AC) cited throughout. `README.md` and `SECURITY.md` are present, and `src/api/contract/PROVENANCE.md` records the contract's lineage with source hashes. The design-system barrel documents why each primitive exists and what it must not learn.

### Technical Debt Signals
- **The PDF content-source path is dead.** `ApiPaths.onboardingContentSourcePdf` and `OnboardingPdfImport` exist with no caller, no MSW handler and no test. The contract only accepts pre-extracted `sections` plus a `succeeded` flag. It cannot carry a file, detected property details, codes, or a "didn't fit" bucket (paths.ts:62-63, entities.ts:255-259).
- **The client is JSON-only.** It has no multipart path, no request cancellation and no timeout. A slow upload or a long extraction call would hang until the browser gives up, and that becomes a `TRANSPORT_FAILURE` treated as indeterminate. Because writes never auto-retry, that is the correct behaviour, but the UI needs to say so (client.ts:463-514).
- **The two test styles diverge.** Component tests stub `ApiClient` with `as unknown as` casts. This bypasses the network-boundary substitution the team practice names and skips the client's guards. New wizard tests should prefer the MSW scenario style for the flow.
- **There is no polling pattern anywhere in the owner app.** The only timer patterns are guest-side (`src/guest/guide/useMomentRefresh.ts`, `src/session/refreshLock.ts`). A progress screen that polls a background job would introduce the first one, with no existing hook to reuse. BR3.5 also says that "refetch-on-focus/prefetch must be deliberately off" for any caching layer added above the client.
- **The step machine cannot gain a step cheaply.** `OnboardingFlow.places.test.tsx:9-13` and the `OnboardingFlow.tsx:146-151` comment state that the step enum lives in a database enum on the server, so a new step needs a backend schema migration. The precedent is to put new UI **inside an existing step**, as was done for the places picker in `content_review`.
- **`OnboardingFlow` casts results to an ad-hoc union** (`advance()`, OnboardingFlow.tsx:44-53) instead of using `Result<OnboardingState>`. It shows field `details` only by matching on the field name `'name'`, and anything else goes to a banner.
- **Leftover working copies**: `guestguideiq-frontend/.claude/worktrees/` holds 6 directories (`ce`, `gcb`, `gl2`, `interesting-easley-f33cc7`, `lc`, `staging-gate`). A project learning records that these break source-snapshot limits and make the test runner pick up stray tests. They should be cleaned up before Construction.
- **No accessibility CI job exists** even though accessibility is advisory. This matches a recorded learning.

## Handoff Summary
- **Intent-relevant finding**: the import wizard plugs into `OnboardingFlow.tsx`'s `content_source` step (lines 123-136). That step today renders one paragraph ("How would you like to start your guide?") and one button (`startFromScratch`). The client already names `POST /v1/properties/:id/onboarding/content-source/pdf` (paths.ts:62-63), but its body `OnboardingPdfImport { succeeded, sections? }` (entities.ts:255-259) carries only pre-extracted guide sections. It has no caller, no MSW handler and no file transport. The API client is JSON-only, with no `FormData`, multipart, abort or timeout (client.ts:463-514). Uploading a PDF, polling an extraction job, saving and resuming a draft, and returning detected property details or codes therefore all require **new backend endpoints plus new `ApiClient` methods and contract types**. None of this exists today. The flow is driven by the server's reported step: `OwnerApp.tsx:155-174` reads `getOnboarding` on mount and on property switch, and `advance()` follows `result.data.currentStep`. So "leave and resume" at the progress screen can only be resumed from a server-held draft, because nothing readable comes back from onboarding state.
- **Reuse surfaces for the review page**:
  - **Property details**: `detailsDraft.ts` `buildUpdate` sends only the fields that changed (absent = leave, `null` = clear) and maps the rules tri-state (`unstated`/`yes`/`no` to `null`/`true`/`false`). `validateDraft` mirrors the server limits: time as HH:MM, quiet hours both or neither, a wifi password needs a network, an email shape, and maximum lengths. `PropertyDetailsForm` groups its fields as Arriving, Wifi, House rules and Your contact, uses native radios per rule, and offers no save until the saved values have loaded. The review page's grouping and partial-save semantics should reuse `detailsDraft`, not fork it.
  - **Guide sections**: `GuideEditor` saves through a full-replace `PATCH /v1/guides/:id`. The shrink guard compares section titles against a loaded baseline (`removedSections`, GuideEditor.tsx:179-183), and `GET` creates a draft as a side effect. Writing imported sections over existing content is exactly the case the shrink guard exists for.
  - **Design-system primitives available**: `Button` (with `busy`, `disabledReason`, and a `destructive` variant), `Dialog` (focus trap, inert background, rendered in place), `RadioGroup`, `CheckboxGroup`, `StatusBanner` (`role=status`, no auto-dismiss), `LiveRegion` (polite only), `CollapsibleSection` (button-in-heading, suitable for the collapsible Original text panel), `TextInput`, `TextArea`, `CopyableValue`, `DateField`, `Chip`, `ChipRow`, `FilterSheet`, `TabBar` and `NavRail`. There is **no file-input primitive and no progress or spinner primitive**.
- **Risks / follow-up**:
  1. **Replay and session expiry.** A new import endpoint under `/onboarding/` is automatically classified `no-replay` (replay.ts, `path.includes('/onboarding')`). An upload interrupted by session expiry is dropped, not resent. A draft-save endpoint outside `/onboarding/` falls to "Unclassified write; not replayed" unless a rule is added deliberately.
  2. **The JSON body guard blocks multipart.** `assertCompleteBody` and the forced JSON `Content-Type` mean multipart needs a deliberate new branch in `send()`. Any `FormData` would otherwise be silently serialised. Pasted listing text fits the existing JSON path unchanged.
  3. **CSP limits client-side PDF reading.** `connect-src 'self' <apiOrigin>`, `script-src 'self'` and `object-src 'none'` are set, with no `worker-src`. If PDF text extraction ever moves client-side (for example with pdf.js), its worker must be bundled from `'self'`, because a blob or CDN worker would be blocked in production but not in local dev, where no CSP applies.
  4. **Codes and secrets.** `PropertyDetails` already carries the wifi password and is documented "never log". Any detected door or alarm codes on the code-check step need the same handling, and the recorded learning says codes are never stored in a draft.
  5. **Tests.** The forward-only MSW double will need `content-source/pdf` (or its successor) and any job, draft or status routes added, with their hazards modelled. `onboardingCopy.test.ts` will scan any new onboarding copy.
  6. **Clean-up.** The leftover `.claude/worktrees/` copies should be removed before Construction.
  7. **Unverified CI targets.** "Tests run in CI before merge" is real in `ci.yml`. The accessibility job is absent, and the staging deploy is labelled as having no stack yet. Both should be reported as Unverified or Not Met rather than assumed.
