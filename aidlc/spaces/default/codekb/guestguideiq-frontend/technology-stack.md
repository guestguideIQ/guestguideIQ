# Technology Stack — `guestguideiq-frontend`

Versions are the `package.json` ranges read on 2026-10-17 at `c9bbbf6`. Installed versions in parentheses are from the 2026-09-30 scan and were not re-checked.

## Languages and runtime

| Item | Version | Notes |
|---|---|---|
| TypeScript | ^5.9.3 | `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`; project references (`tsconfig.app.json`, `tsconfig.node.json`) |
| Node | 22 in CI; `engines` >= 20 | |
| Package manager | npm | `package-lock.json`; no workspaces; `"private": true`, ESM |

## Application (runtime dependencies: three)

| Library | Version | Purpose |
|---|---|---|
| react, react-dom | ^19.2.0 (19.2.8) | UI |
| react-router-dom | ^7.9.4 (7.18.3) | declared; not found imported (routing is a regex in `App.tsx`) |

Not present: state-management, data-fetching or caching (no React Query or SWR), form, file-upload, PDF (no pdf.js), map, geo or date/timezone libraries. BR3.5 requires that any caching layer added above the client keep refetch-on-focus and prefetch deliberately off.

## Build

| Tool | Version | Notes |
|---|---|---|
| vite | ^7.1.12 (7.3.6) | `@vitejs/plugin-react` ^5.0.4; hashed static bundle; `modulePreload.polyfill: false` so no inline script is emitted; `sourcemap: true` |

## Test

| Tool | Version | Purpose |
|---|---|---|
| vitest | ^5.0.3 | runner (config in `vite.config.ts`); supersedes the ^3.2.4 recorded on 2026-09-30 |
| @vitest/coverage-v8 | ^5.0.3 | coverage |
| jsdom | ^27.0.0 | test DOM |
| @testing-library/react | ^16.3.0 | component and scenario tests |
| @testing-library/user-event | ^14.6.1 | interaction |
| @testing-library/jest-dom | ^6.9.1 | matchers |
| @testing-library/dom | ^10.4.1 | |
| msw | ^2.11.5 (2.15.0) | network-boundary substitution (`setupServer` from `msw/node`) |
| playwright | ^1.63.0 | post-deploy check only; no Playwright E2E suite |

## Quality

| Tool | Version | Notes |
|---|---|---|
| eslint, @eslint/js | ^9.38.0 | flat config |
| typescript-eslint | ^8.46.2 | type-aware (`strictTypeChecked` + `stylisticTypeChecked`) |
| eslint-plugin-react-hooks | ^6.1.1 | `exhaustive-deps` is an error |
| eslint-plugin-react-refresh | ^0.4.24 | |
| globals | ^16.5.0 | |
| prettier | ^3.6.2 | `format` / `format:check` |
| @types/node, @types/react, @types/react-dom | ^26.6.5, ^19.2.2, ^19.2.1 | |

## Scripts

`dev`, `build`, `preview`, `typecheck` (both tsconfigs, `--noEmit`), `lint`, `lint:fix`, `format`, `format:check`, `test`, `test:watch`, `test:coverage`, `audit` (`npm audit --audit-level=high`), and `verify`, which chains `format:check -> lint -> typecheck -> test:coverage -> build -> audit`.

## Infrastructure and delivery (preserved, not re-verified)

| Item | Version | Notes |
|---|---|---|
| aws-cdk-lib, aws-cdk | ^2.170 | `infra/` package with its own lockfile |
| constructs | ^10.3 | |
| AWS | S3 (site, media), CloudFront (SPA function, response-headers policy) | one stack per environment |
| GitHub Actions | SHA-pinned actions | OIDC deploy credentials |
| gitleaks | pinned version and sha256 | source scan and built-output scan |

## Public build-time configuration (`VITE_*`, all public by design)

- `VITE_API_BASE_URL`: the API origin.
- `VITE_LOCALITY_DOMAIN`: development only.
- `VITE_GOOGLE_CLIENT_ID`: optional Google sign-in client ID.

Any new public value must be declared in `src/vite-env.d.ts`. Nothing that authenticates may use this mechanism (team.md).
