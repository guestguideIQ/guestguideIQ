# Reverse Engineering Timestamp — `guestguideiq-frontend`

| Field | Value |
|---|---|
| Date | 2026-10-17 |
| Intent | `261014-guide-import-wizard` |
| Repository | `guestguideiq-frontend` (sibling of the workspace root) |
| Branch scanned | `main` |
| Commit | `c9bbbf67428bdca6991a03df94d8e3803891a3b0` "Take the guide's today from the property's time zone, not the phone's" (#42) |
| Source tree | `git:34196b130877612ee1bf0231d259ec9d811f90a2` (tree of `c9bbbf6`; working tree clean) |
| Store verdict before scan | `UNVERIFIED` |
| Requested breadth | focused scan, merged into the existing store |
| Recorded kind | `partial` |
| Test baseline | not re-run by this scan; the recorded baseline is from 2026-09-30 (see `code-quality-assessment.md`) |

## Previous scan

| Field | Value |
|---|---|
| Date | 2026-09-30 |
| Intent | `260927-places-filters` |
| Branch and commit | `brand/fraunces` at `09edbf7f489adccb7a582d3251bb93fe0234ea46` |

## Notes on scope

- **Focus of this run**: the owner surfaces the Guide Import Wizard sits in or reuses (onboarding step machine, guide editor, property details form), the API client and its error and replay boundary, the design-system barrel, `package.json` and the CI workflows.
- **Deep coverage recorded below is this run's only.** The store's verdict was `UNVERIFIED`, so the 2026-09-30 deep paths that this run did not re-read (guest Places modules, curation modules, config files, infra, tokens, app entry) are demoted to `shallow`. Their prose is preserved in the other eight files and marked *preserved*.
- **Known drift in preserved prose.** `main` gained #39 to #42 after the previous scan (shared filter rules and controls, guest and host place filters, property time zone for "today"). Preserved Places statements, especially "no time zone reaches the guest", are likely out of date.
- **Partial reads inside analyzed paths.** `src/api/contract/entities.ts` was read for its onboarding, property and guide sections; `PROVENANCE.md` and `contract.test.ts` were grepped. `GuestPreviewFrame.tsx`, `PropertyDetailsForm.test.tsx`, `PropertiesPanel.tsx` and `usePropertySelection.ts` were read to their headers. `.github/workflows/` was read for job and step structure. They are recorded under the analyzed directories because the intent-relevant parts were read in full.
- **Design-system primitives** were read through the barrel (`RadioGroup`, `StatusBanner`, `CollapsibleSection`, `LiveRegion` in full; `Dialog`, `TextInput`, `TextArea`, `Button` headers), so `src/design-system/primitives/` stays shallow.
- **Grep-only areas**: `src/guest/`, `src/places/`, `src/places-ui/`, `src/session/` were searched for polling, upload and timer patterns only.
- **Rescan triggers**: any change under `src/api/contract/` or `src/owner/guide/` from the guide-import work, or a Places-area intent that needs the preserved prose re-verified.

## Scope of Analysis

```yaml
scope_version: 1
kind: partial
intent: 261014-guide-import-wizard
fingerprint: 156170a85f2ba50bbbda91e4b8455ea0686ef8c2
analyzed:
  paths:
    - src/owner/guide/
    - src/owner/property/
    - src/api/
    - src/design-system/index.ts
    - package.json
    - .github/workflows/
  components:
    - api-contract
    - foundation
    - design-system
    - owner-guide
    - owner-property
    - ci-cd
shallow:
  paths:
    - src/guest/guide/GuestGuideView.tsx
    - src/guest/guide/GuideTabs.tsx
    - src/guest/guide/PlaceCard.tsx
    - src/guest/guide/placeGroups.ts
    - src/guest/guide/placeFormat.ts
    - src/guest/guide/stayDays.ts
    - src/guest/guide/DayRail.tsx
    - src/owner/billing/AreaPanel.tsx
    - src/owner/billing/LocalityCuration.tsx
    - src/owner/billing/curationView.ts
    - src/owner/billing/HostPlaceActions.tsx
    - src/owner/billing/PlacePicker.tsx
    - src/owner/billing/ListingControls.tsx
    - src/design-system/tokens/tokens.ts
    - src/design-system/tokens/tokens.css
    - src/App.tsx
    - src/main.tsx
    - src/foundation.ts
    - src/vite-env.d.ts
    - src/test/setup.ts
    - vite.config.ts
    - eslint.config.js
    - tsconfig.json
    - tsconfig.app.json
    - tsconfig.node.json
    - .prettierrc
    - .prettierignore
    - .gitignore
    - .env.example
    - index.html
    - infra/lib/frontend-stack.ts
    - infra/package.json
    - SECURITY.md
    - src/guest/
    - src/owner/
    - src/owner/OwnerApp.tsx
    - src/owner/shell/
    - src/owner/billing/
    - src/owner/skeleton.test.tsx
    - src/places/
    - src/places-ui/
    - src/session/
    - src/theme/
    - src/dev/
    - src/mocks/
    - src/design-system/primitives/
    - src/assets/brand/
    - infra/bin/
    - public/fonts/
    - scripts/post-deploy-check.mjs
    - README.md
```
