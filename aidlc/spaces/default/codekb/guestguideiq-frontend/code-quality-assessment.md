# Code Quality Assessment — `guestguideiq-frontend`

> **Freshness.** Test config, linting, CI and the guide-import findings were re-read on 2026-10-17 at `c9bbbf6`. The 2026-10-17 scan did **not** run the test suite, so the baseline numbers below are from 2026-09-30 at `09edbf7` and predate #39 to #42. Re-run the baseline (with the clock zone set to UTC, per project.md) before Code Generation.

## Test baseline (2026-09-30, HEAD `09edbf7`, preserved)

`npx vitest run --coverage --exclude ".claude/**"`:

| Measure | Value | Floor (`vite.config.ts`) |
|---|---|---|
| Test files | 57 | |
| Tests | 643, all passing | |
| Lines | 92.4% | 80 |
| Branches | 88.53% | 70 |
| Functions | 88.56% | 80 |
| Statements | 92.4% | 80 |

- Floors are enforced in the runner's own config, so they fire locally and in CI (confirmed 2026-10-17).
- **Included**: `src/**/*.{ts,tsx}`. **Excluded**: `src/design-system/**`, `src/api/contract/**`, `src/test/**`, `src/mocks/**`, `src/dev/**`, `src/main.tsx`, `*.d.ts`, test files. `testTimeout` is 15 s.

## Test styles

Two styles coexist:

1. **Scenario tests** mount `OwnerApp` with a real `createApiClient` against MSW, with `onUnhandledRequest: 'error'` (for example `src/owner/skeleton.test.tsx`, `owner/billing/hostPlaces.scenarios.test.tsx`). This matches the team rule that substitution happens at the network boundary.
2. **Component tests with a stubbed client** pass a hand-built object of `vi.fn()` stubs cast `as unknown as ApiClient` (for example `OnboardingFlow.places.test.tsx:54-66`, `PropertyDetailsForm.test.tsx`). These substitute at the client interface and skip the client's outgoing guards.

New import-wizard flow tests should use style 1.

### Guide-import-relevant existing tests

- `owner/property/detailsDraft.test.ts`: `draftFromDetails`, `buildUpdate` (changed keys only, `null` on clear, trimming, tri-state rules, coordinates never sent), `validateDraft`.
- `owner/guide/primaryAction.test.ts`, `actionBar.test.tsx`, `guideMode.test.tsx`.
- `owner/guide/onboardingCopy.test.ts`: reads shipped source (comments stripped) for stale "cannot be changed" copy. New onboarding copy is checked by it.
- `owner/guide/OnboardingFlow.places.test.tsx`: the step-machine precedent (lines 9-13).
- `api/client.test.ts`, `errors.test.ts`, `replay.test.ts`, `contract/contract.test.ts` (`@ts-expect-error` contract assertions).
- `src/eslintConfig.test.ts`: asserts the `fetch` ban.

### Test gaps

- **No test, handler or caller for `content-source/pdf`.** The MSW onboarding handlers (`handlers.ts:903-980`) cover the other four writes only.
- **No live-backend E2E suite.** Team practice (Q5) requires a thin one; Playwright runs only the post-deploy check.
- Preserved: mock POI fixtures were too thin for filters on 2026-09-30 (may have changed with #39-#41).

## Linting and formatting

- ESLint flat config, type-aware, blocking. Custom bans: raw-HTML sinks via `no-restricted-syntax`; `fetch` outside `src/api`; `localStorage`/`sessionStorage` outside named files; `no-warning-comments` for TODO, FIXME, HACK; `react-hooks/exhaustive-deps` as an error. The config is itself tested.
- Prettier enforced with `format:check`.
- Marker hygiene: in the 2026-10-17 paths, one `eslint-disable` (`api/client.test.ts:274`) and no unmarked TODO or FIXME.

## CI/CD

### `ci.yml` (push to `main` and pull requests)

| Job | What it runs | Blocking |
|---|---|---|
| verify | format:check, lint, typecheck (separate from build), test:coverage, build; uploads `dist` | yes |
| Infrastructure | CDK type-check and synth of three stacks; certificate guard | yes |
| Scan | `npm audit --audit-level=high`; gitleaks source scan | yes |
| Scan built output | gitleaks over `dist/`; refuses an empty `dist` | yes |
| Accessibility | **absent**: a commented placeholder only | n/a |

Actions are SHA-pinned; permissions are least-privilege (`contents: read`, `pull-requests: read`).

### `deploy.yml`

- Builds, then a staging deploy whose jobs are labelled "(no staging stack yet)", with a staging post-deploy check.
- `deploy-production` runs only on `workflow_dispatch` with `vars.DEPLOY_ENABLED == 'true'`. It snapshots the shell for rollback, uploads to S3, invalidates CloudFront and runs the Playwright post-deploy check.
- This deviates from the affirmed practice "never deploy without first passing through staging and receiving manual approval". The guide-import feasibility stage recorded a human override with its cost (project.md, 2026-10-14).

Report "tests run in CI before merge" as **Met** (`ci.yml` `verify`). Report the accessibility check and the staging tier as **Not Met** rather than assuming them (project.md, 2026-10-11).

## Documentation

- `README.md` and `SECURITY.md` present; `SECURITY.md` sets a suppression policy (owner, reason, expiry).
- `src/api/contract/PROVENANCE.md` records contract lineage with source hashes.
- Source comments are long and traceable (BR, AC, ADR, team.md). The design-system barrel documents why each primitive exists.

## Technical debt

| Item | Location | Impact | Suggested action |
|---|---|---|---|
| Dead PDF content-source path | `paths.ts:57-58`, `entities.ts:255-259` | typed, no caller, handler or test; cannot carry a file, details, codes or leftovers | replace or extend with the new import contract; do not build on it as is |
| JSON-only client, no timeout or cancellation | `client.ts:463-514` | a slow upload or extraction hangs, then becomes an indeterminate `TRANSPORT_FAILURE`; writes are never retried, which is correct but must be explained in the UI | add a deliberate multipart branch and a timeout/abort before long calls |
| No polling pattern in the owner app | owner screens; only `guest/guide/useMomentRefresh.ts`, `session/refreshLock.ts` use timers | a progress screen would introduce the first one | build one small, tested polling hook; keep refetch-on-focus off (BR3.5) |
| Step machine cannot gain a step cheaply | `OnboardingFlow.tsx` comment, `OnboardingFlow.places.test.tsx:9-13` | a new step needs a backend migration | put import UI inside `content_source` |
| Ad-hoc result cast in `advance()` | `OnboardingFlow.tsx:44-53` | field `details` shown only for `'name'` | use `Result<OnboardingState>`; map details for every field |
| Divergent test styles | `OnboardingFlow.places.test.tsx`, `PropertyDetailsForm.test.tsx` | stub tests skip client guards | prefer MSW scenarios for flows |
| No file-input or progress primitive | `design-system/index.ts` | the wizard needs both | add to the design system, not inline |
| Leftover agent working copies | `guestguideiq-frontend/.claude/worktrees/` (six: `ce`, `gcb`, `gl2`, `interesting-easley-f33cc7`, `lc`, `staging-gate`) | breaks source-snapshot limits and makes the runner collect stray tests | remove before Construction; add `.claude/**` to the Vitest exclude |
| Unused dependency | `react-router-dom` | bundle and audit surface | remove |
| No staging stack, no enforced prod reviewer | `deploy.yml` | deviates from affirmed practice; override recorded | restore per documented steps |
| Preserved, not re-verified | `placeGroups.ts` vs `curationView.ts`; large files (`mocks/handlers.ts`, `guest.css`, `entities.ts`, `client.ts`); `PlacePicker` toggle race | see the 2026-09-30 scan | re-check when touched |

## Security notes for the guide-import intent

1. **Codes and secrets.** `PropertyDetails` carries the wifi password and is documented "never log". Detected door or alarm codes need the same handling and are never stored in a draft (project.md, 2026-10-17).
2. **Session expiry.** An import request under `/onboarding/` is never replayed after session expiry; a draft endpoint outside it is not replayed unless a rule is added deliberately.
3. **CSP.** Client-side PDF reading would need a worker bundled from `'self'`; a blob or CDN worker is blocked in production but not in local development. Uploads can only go to `'self'` or the API origin.
4. **Built-output scan.** Any new public key compiled into `dist/` must pass the blocking gitleaks scan; weakening the gate is forbidden (project.md).
