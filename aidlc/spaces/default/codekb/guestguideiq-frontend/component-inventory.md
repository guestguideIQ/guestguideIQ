# Component Inventory — `guestguideiq-frontend`

Components follow the unit decomposition of intent `260907-frontend-app`. Headings are the canonical component names used by the Scope of Analysis block in `reverse-engineering-timestamp.md`. Each entry states its depth and which scan it comes from.

- **Re-verified 2026-10-17** (`c9bbbf6`, intent `261014-guide-import-wizard`): api-contract, foundation (the `src/api/` part), design-system (barrel), owner-guide, owner-property, ci-cd (workflows).
- **Preserved from 2026-09-30** (`09edbf7`, intent `260927-places-filters`), not re-verified: everything else.

## Boundary and foundation components

### api-contract

- **Unit**: u1-api-contract. **Path**: `src/api/contract/`.
- **Responsibility**: hand-transcribed backend types (`entities.ts`, `primitives.ts`, `errors.ts`), path constants (`paths.ts`), provenance digests (`PROVENANCE.md`) and compile-time contract assertions (`contract.test.ts`).
- **Intent-relevant facts**: `OnboardingState` is only `{ currentStep, completed }`; `ApiPaths.onboardingContentSourcePdf` and `OnboardingPdfImport { succeeded, sections? }` exist with no caller; no upload, job, draft or detected-details types exist.
- **Depends on**: nothing at runtime.
- **Depth**: deep for `paths.ts`, `primitives.ts`, `errors.ts`, `index.ts` and the onboarding, property and guide sections of `entities.ts`; `PROVENANCE.md` and `contract.test.ts` grepped (2026-10-17).

### foundation

- **Unit**: u3-foundation. **Paths**: `src/api/client.ts`, `src/api/errors.ts`, `src/api/replay.ts`, `src/session/`, `src/theme/`, `src/foundation.ts`.
- **Responsibility**: the only `fetch` site; outgoing body guards; read retry and write no-retry; single-flight refresh; replay classification; error-envelope parsing; session and token store; locality brand to design tokens.
- **Intent-relevant facts**: JSON-only `send()`, no multipart, no `AbortController` or timeout; `/onboarding` writes are `no-replay`; unclassified writes are `no-replay`.
- **Depends on**: api-contract.
- **Depth**: `client.ts`, `errors.ts`, `replay.ts` deep (2026-10-17); `session/` and `theme/` skimmed; `foundation.ts` deep (2026-09-30, preserved).

### design-system

- **Unit**: u2-design-system. **Path**: `src/design-system/`.
- **Responsibility**: generic primitives and the token contract. The barrel (`index.ts`) exports 16 primitives: `Button` (`busy`, `disabledReason`, `destructive` variant), `CheckboxGroup`, `Chip`, `ChipRow`, `CollapsibleSection` (button-in-heading), `CopyableValue`, `DateField`, `Dialog` (focus trap, inert background, rendered in place), `FilterSheet`, `LiveRegion` (polite only), `NavRail`, `RadioGroup`, `StatusBanner` (`role=status`, no auto-dismiss), `TabBar`, `TextArea`, `TextInput`, plus the `OptionDefinition` type and `OVERRIDABLE_TOKENS`.
- **Gaps for the guide-import intent**: **no file-input primitive and no progress or spinner primitive.** `Button`'s `busy` state is the only in-progress affordance.
- **Supersedes**: the 2026-09-30 entry (10 primitives, `Dialog` not background-inert, no chip, sheet, checkbox-group or radio-group primitive); the places-filters work added them.
- **Depends on**: nothing internal.
- **Depth**: barrel deep; `RadioGroup`, `StatusBanner`, `CollapsibleSection`, `LiveRegion` read in full; `Dialog`, `TextInput`, `TextArea`, `Button` headers; others by export only (2026-10-17).

## Application components

### app-entry

- **Paths**: `src/main.tsx`, `src/App.tsx`, `index.html`, `src/vite-env.d.ts`.
- **Responsibility**: bootstrap and pathname-regex routing between owner and guest surfaces.
- **Depends on**: owner-shell, guest-surface, foundation.
- **Depth**: deep (2026-09-30, preserved).

### owner-shell

- **Unit**: u4. **Paths**: `src/owner/OwnerApp.tsx`, `src/owner/shell/`.
- **Responsibility**: owner shell, auth screens and navigation; mounts `OnboardingFlow` and `GuideEditor`; reads `getOnboarding` on mount and on property switch (`OwnerApp.tsx:155-174`, `AppShell.tsx`).
- **Depends on**: owner-guide, owner-property, owner-billing, owner-links, foundation, design-system.
- **Depth**: skimmed (both scans).

### owner-guide

- **Unit**: u5. **Path**: `src/owner/guide/`.
- **Responsibility**:
  - `OnboardingFlow`: renders the server-reported step. `content_source` offers only "Start from scratch" (lines 122-136). `content_review` embeds `PlacePicker` inside the step rather than as a new step, because the step enum is a server database enum. `advance()` (lines 44-53) casts results to an ad-hoc union and surfaces field `details` only for `'name'`.
  - `GuideEditor`: loads the guide as a baseline, edits sections, full-replace save, publish and unpublish; registers a replay resupply handler (lines 153-168); computes `removedSections` by title (lines 179-183).
  - `ShrinkGuardDialog`: confirms a save that would remove existing sections.
  - `primaryAction`: action-bar emphasis.
  - `GuestPreviewFrame`: renders the real `GuestGuideView`.
- **Intent role**: the import wizard plugs into the `content_source` step; imported sections land through the full-replace guide save, where the shrink guard applies.
- **Tests**: `OnboardingFlow.places.test.tsx` (stubs `ApiClient` with `vi.fn()` cast `as unknown as ApiClient`), `onboardingCopy.test.ts` (source-reading copy check), `guideMode.test.tsx`, `actionBar.test.tsx`, `primaryAction.test.ts`.
- **Depends on**: guest-guide-view, owner-billing (`PlacePicker`), foundation, design-system.
- **Depth**: deep (2026-10-17); `GuestPreviewFrame.tsx` header.

### owner-property

- **Path**: `src/owner/property/`.
- **Responsibility**: property details and property selection.
  - `PropertyDetailsForm`: groups Arriving, Wifi, House rules and Your contact; native radios per house rule; offers no save until the saved values have loaded.
  - `detailsDraft`: `draftFromDetails`, `buildUpdate` (changed keys only, `null` on clear, trimming, rules tri-state, coordinates never sent), `validateDraft` (mirrors server limits).
  - `PropertiesPanel`, `PropertySwitcher`, `usePropertySelection`: property list and switching.
- **Intent role**: the import review page's property-details part should reuse `detailsDraft` (partial save, validation) rather than fork it.
- **Depends on**: foundation, design-system.
- **Depth**: `PropertyDetailsForm.tsx`, `detailsDraft.ts`, `detailsDraft.test.ts` deep; `PropertyDetailsForm.test.tsx`, `PropertiesPanel.tsx`, `usePropertySelection.ts` headers (2026-10-17).

### owner-billing

- **Unit**: u6. **Path**: `src/owner/billing/`.
- **Responsibility**: plan controls and Local recommendations: `LocalityCuration`, `PlacePicker` (also embedded in onboarding), `curationView`, `HostPlaceActions`, `AreaPanel`, `ListingControls`, host places and tips, `CancelConfirmDialog`, `ServerEmptyState`.
- **Depends on**: foundation, design-system.
- **Depth**: curation modules deep (2026-09-30, preserved); `PlacePicker` skimmed on 2026-10-17. #41 changed this panel since.

### owner-links

- **Unit**: u7. **Path**: `src/owner/links/`.
- **Responsibility**: guest links (stays).
- **Depends on**: foundation, design-system.
- **Depth**: skimmed (preserved).

### guest-surface

- **Unit**: u8. **Paths**: `src/guest/GuestSurface.tsx`, `ChatWidget.tsx`, `AskPrompt.tsx`, `states.tsx`, `guest.css`.
- **Responsibility**: loads the stay with `getStay(token)`, renders loading, error and invalid-link states, hosts the chat widget.
- **Depends on**: guest-guide-view, foundation, design-system.
- **Depth**: skimmed (preserved); grepped on 2026-10-17 for timers and uploads.

### guest-guide-view

- **Unit**: u9-guest-guide-view. **Path**: `src/guest/guide/`.
- **Responsibility**: the one guide renderer, shared by guest and owner preview: `GuestGuideView`, `GuideTabs` (the only tablist), `PlaceCard`, `placeGroups`, `placeFormat`, `stayDays`, `DayRail`, `Essentials`, `EventRow`, `DuskHeader` and others. `useMomentRefresh.ts` is the only timer-driven refresh pattern in the app UI.
- **Depends on**: foundation, design-system.
- **Depth**: Places modules deep (2026-09-30, preserved); #40 and #42 changed this area since.

## Test and tooling components

### mocks

- **Path**: `src/mocks/` (`backend.ts`, `handlers.ts`).
- **Responsibility**: stateful MSW backend double used by scenario tests. Models forward-only onboarding (409 out of order), full-replace guide saves and tenancy. Onboarding handlers at `handlers.ts:903-980`; **no `content-source/pdf` handler**.
- **Depth**: route list and header (2026-10-17); state types and `guestPlace` (2026-09-30).

### dev-showcase

- **Path**: `src/dev/`. **Responsibility**: design-system showcase, dev only. **Depth**: skimmed.

## Delivery components

### infra

- **Path**: `infra/` (separate CDK package).
- **Responsibility**: per environment, one S3 site bucket, one S3 media bucket, one CloudFront distribution with an SPA function and a response-headers policy (CSP with `script-src 'self'`, `connect-src 'self' <api>`, `object-src 'none'`, no `worker-src`; `no-referrer`; frame DENY; `Permissions-Policy: geolocation=()`).
- **Depth**: `frontend-stack.ts` deep (2026-09-30, preserved); CSP directives re-checked 2026-10-17.

### ci-cd

- **Paths**: `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`, `scripts/post-deploy-check.mjs`.
- **Responsibility**: `verify`, infrastructure, scan and scan-built-output jobs; OIDC deploy with a rollback snapshot and a Playwright post-deploy check. No accessibility job exists (commented placeholder only).
- **Depth**: both workflows' job and step structure deep (2026-10-17); post-deploy script existence only.

## Component dependency graph

```mermaid
flowchart LR
  appentry[app-entry] --> ownershell[owner-shell]
  appentry --> guestsurface[guest-surface]
  ownershell --> ownerguide[owner-guide]
  ownershell --> ownerproperty[owner-property]
  ownershell --> ownerbilling[owner-billing]
  ownershell --> ownerlinks[owner-links]
  ownerguide --> guestguideview[guest-guide-view]
  ownerguide --> ownerbilling
  guestsurface --> guestguideview
  ownershell --> foundation
  ownerguide --> foundation
  ownerproperty --> foundation
  ownerbilling --> foundation
  ownerlinks --> foundation
  guestsurface --> foundation
  guestguideview --> foundation
  foundation --> apicontract[api-contract]
  ownerguide --> designsystem[design-system]
  ownerproperty --> designsystem
  guestguideview --> designsystem
  ownerbilling --> designsystem
```

Text fallback: `app-entry` routes to `owner-shell` or `guest-surface`. The owner shell hosts `owner-guide`, `owner-property`, `owner-billing` and `owner-links`. Both `owner-guide` (preview) and `guest-surface` render `guest-guide-view`. `owner-guide` reuses `PlacePicker` from `owner-billing`. Every application component reaches the backend only through `foundation`, which depends on `api-contract`. UI components use `design-system`.
