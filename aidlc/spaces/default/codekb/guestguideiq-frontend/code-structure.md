# Code Structure — `guestguideiq-frontend`

> **Freshness.** `src/owner/guide/`, `src/owner/property/`, `src/api/`, the design-system barrel, `package.json` and `.github/workflows/` were re-read on 2026-10-17 at `c9bbbf6`. The rest of this file is *preserved* from the 2026-09-30 scan and was not re-verified.

## Repository layout

```
guestguideiq-frontend/
  index.html, package.json, vite.config.ts (also Vitest config),
  eslint.config.js, tsconfig*.json, .prettierrc, .env.example, SECURITY.md, README.md
  .github/workflows/ci.yml, deploy.yml
  scripts/post-deploy-check.mjs       Playwright post-deploy smoke check
  infra/                              separate CDK package (own package.json, lockfile)
    bin/frontend.ts, lib/frontend-stack.ts
  public/fonts/                       self-hosted fonts (font-src 'self')
  src/
    main.tsx, App.tsx, ErrorBoundary.tsx, foundation.ts, vite-env.d.ts, eslintConfig.test.ts
    api/            client.ts, errors.ts, replay.ts (+ tests)
      contract/     entities.ts, paths.ts, primitives.ts, errors.ts, index.ts,
                    PROVENANCE.md, contract.test.ts
    session/        sessionManager, tokenStore, refreshLock, googleAuth
    theme/          locality brand -> design tokens
    design-system/  index.ts, primitives/ (16 exported), tokens/
    owner/          OwnerApp.tsx, skeleton.test.tsx, shell/, guide/, billing/, links/, property/, *.css
      guide/        OnboardingFlow, GuideEditor, ShrinkGuardDialog, primaryAction,
                    GuestPreviewFrame (+ tests)
      property/     PropertyDetailsForm, detailsDraft, PropertiesPanel, PropertySwitcher,
                    usePropertySelection (+ tests)
    guest/          GuestSurface, ChatWidget, states, guest.css; guide/ (shared renderer)
    places/, places-ui/   added by the places-filters work (#39); grepped only
    mocks/          backend.ts (stateful double), handlers.ts (MSW routes)
    dev/            design-system showcase
    test/setup.ts
    assets/brand/
```

## Directory-to-unit map

| Directory | Unit (from `260907-frontend-app`) | Classification |
|---|---|---|
| `src/api/contract/` | u1-api-contract | types and path constants; excluded from coverage |
| `src/design-system/` | u2-design-system | primitives and tokens; excluded from coverage (ADR-007) |
| `src/api/` (client, errors, replay), `src/session/`, `src/theme/`, `src/foundation.ts` | u3-foundation | runtime boundary modules |
| `src/owner/shell/`, `src/owner/OwnerApp.tsx` | u4 | owner shell, auth screens, navigation |
| `src/owner/guide/` | u5 | onboarding, guide editor, guest preview frame |
| `src/owner/property/` | not named in the original unit map (added by later work) | property details form and selection |
| `src/owner/billing/` | u6 | plan controls and Local recommendations |
| `src/owner/links/` | u7 | guest links (stays) |
| `src/guest/` | u8 | guest surface, chat, states |
| `src/guest/guide/` | u9-guest-guide-view | shared guide renderer |
| `src/places/`, `src/places-ui/` | places-filters (`260927`) | shared filter rules and controls; not scanned in depth |
| `src/mocks/` | test doubles | MSW backend double |
| `src/dev/` | dev only | showcase |

## File classification in the guide-import area

| File | Kind | Role |
|---|---|---|
| `owner/guide/OnboardingFlow.tsx` | component | renders the server-reported step; `content_source` (lines 122-136) offers only "Start from scratch"; `content_review` embeds `PlacePicker`; `advance()` (lines 44-53) casts results to an ad-hoc union and shows field `details` only for `'name'` |
| `owner/guide/GuideEditor.tsx` | component | loads the guide as a baseline, edits sections, full-replace save; registers a replay resupply handler (lines 153-168); computes `removedSections` by title (lines 179-183) |
| `owner/guide/ShrinkGuardDialog.tsx` | component | confirms a save that would drop existing sections |
| `owner/guide/primaryAction.ts` | pure logic | action-bar emphasis (which action is primary) |
| `owner/guide/GuestPreviewFrame.tsx` | component | renders the real `GuestGuideView` as a preview |
| `owner/property/PropertyDetailsForm.tsx` | component | groups Arriving, Wifi, House rules, Your contact; native radios per house rule; no save until loaded |
| `owner/property/detailsDraft.ts` | pure logic | `draftFromDetails`, `buildUpdate` (changed keys only, `null` on clear, trimming, tri-state rules `unstated`/`yes`/`no` -> `null`/`true`/`false`, coordinates never sent), `validateDraft` (HH:MM, quiet hours both or neither, wifi password needs a network, email shape, max lengths) |
| `owner/property/PropertiesPanel.tsx`, `usePropertySelection.ts` | component, hook | property list and selection (headers read) |
| `api/client.ts` | runtime boundary | ~45 methods; outgoing guards (lines 147-208); `send()` (lines 463-514) is the only `fetch` |
| `api/errors.ts` | runtime boundary | envelope -> closed `ApiErrorCode` union |
| `api/replay.ts` | runtime boundary | `classifyReplay`: `/onboarding` -> `no-replay` (lines 87-90); `/v1/guides/` -> `replay-write-fresh` |
| `api/contract/paths.ts` | types | `ApiPaths`; `onboardingContentSourcePdf` at lines 57-58 has no caller |
| `api/contract/entities.ts` | types | `OnboardingStep`, `OnboardingState` (152-162), `PropertyDetails`/`PropertyDetailsUpdate` (199-247), `GuideSectionInput`, `OnboardingPdfImport` (250-259), `OwnerGuideView`, `GuideUpdate` |

## File classification in the Places area (preserved)

| File | Kind | Role |
|---|---|---|
| `guest/guide/GuestGuideView.tsx` | component | page composition; owns selected-day state |
| `guest/guide/GuideTabs.tsx` | component | Overview / Places / Events; the only tablist |
| `guest/guide/PlaceCard.tsx` | component | one place |
| `guest/guide/placeGroups.ts`, `placeFormat.ts`, `stayDays.ts` | pure logic | grouping, hours/price formatting, stay days |
| `guest/guide/DayRail.tsx` | component | radiogroup day selector |
| `owner/billing/LocalityCuration.tsx`, `PlacePicker.tsx`, `curationView.ts`, `HostPlaceActions.tsx`, `AreaPanel.tsx` | components and logic | host curation |

## Code patterns and conventions

- **Naming**: a file is named after its export: PascalCase for components, camelCase otherwise (project.md).
- **`exactOptionalPropertyTypes`**: optional props are passed with `{...(x === undefined ? {} : { x })}` (see `TextInput.tsx` comments).
- **Result, not exceptions**: client calls return `Result<T>`; components branch on `ok`.
- **Pure logic beside components**: `detailsDraft.ts`, `primaryAction.ts`, `placeGroups.ts` with their own unit tests.
- **New onboarding UI goes inside an existing step**, because the step enum is a server database enum (`OnboardingFlow.tsx` comment at the `content_review` step; `OnboardingFlow.places.test.tsx:9-13`).
- **Colocated tests**: `*.test.ts(x)` next to the code. Two styles coexist; see `code-quality-assessment.md`.
- **Source-reading test**: `onboardingCopy.test.ts` scans shipped source (comments stripped) for stale "cannot be changed" copy; new onboarding copy is subject to it.
- **Traceability comments**: dense comments cite AC, BR, ADR or team.md rules.
- **CSS**: plain global CSS per surface with `ggiq-` prefixed classes and design-token custom properties.
