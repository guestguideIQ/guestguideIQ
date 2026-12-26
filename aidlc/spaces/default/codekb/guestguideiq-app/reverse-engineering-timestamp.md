# Reverse Engineering Timestamp — `guestguideiq-app`

## Run Record (current — focused merge)

| Field | Value |
|---|---|
| **Repo analyzed** | `guestguideiq-app`, the sibling of `aidlc/` at the workspace root (`C:\Projects\guestguideIQ\guestguideiq-app`) |
| **Reverse engineering performed** | 2026-10-17 |
| **Analysis commit** | `80ca393c25b01896b09d3dda4b761b2cab069538` ("Show a place's imported price to guests when nobody wrote one (#72)", committed 2026-10-11). The working tree was clean. |
| **Minted fingerprint** | `5551065db5e215a011ad75a025c416b451cf42cd`, over the fifteen analyzed paths below |
| **Scan breadth** | **Focused scan.** The pre-scan snapshot paths were `src/onboarding`, `src/guide`, `src/property`, `src/chat`, `src/lib`, `src/jobs`, `src/app.ts`, `src/config.ts`, `src/wiring.ts`, `prisma/schema.prisma`, `package.json`, `infra/lib` and `.github/workflows`. Every analyzed path below lies inside that set. |
| **Prior store verdict** | **STALE.** The previous store was a focused scan at `ce69629` for intent `260927-places-filters`, and its analyzed paths have changed since. The orchestrator chose **Focused scan**, merging into the existing store. |
| **Intent** | `261014-guide-import-wizard`: a host imports an existing house guide (a PDF or pasted listing text), has it read into guide sections and property details, reviews a draft, and keeps codes out of it |
| **Pipeline** | Link 1 is the developer focused scan (`intents/261014-guide-import-wizard/inception/reverse-engineering/developer-scan-guestguideiq-app.md`). Link 2 is the architect synthesis (this run), merged into the existing store. |

## How This Store Was Merged

This is a **focused merge into a STALE store**. Per the stage rules:

- **Updated or extended from this run, verified at `80ca393`:** onboarding (routes, step machine, the "PDF" import, property details), guide section storage and routes, property creation, billing and ownership, the `ChatProvider` port, logging, redaction and the error envelope, config and the composition root, the scheduled job, the u1 CDK stack, the CI workflow, `package.json`, and the property, onboarding, guide-content, guide-section and media models in `prisma/schema.prisma`. New components `property`, `chat`, `jobs` and `ci-pipeline` were added to `component-inventory.md`; `onboarding`, `app-runtime` and `infra-u1` moved from "carried forward" to verified.
- **Preserved from the prior store.** The places material verified at `ce69629` (`poi`, `guestcontext`, `destination`, `locality`, `guestaccess`, and the places parts of `guide` and `persistence`) is kept with banners saying it was **not re-verified at `80ca393`**. Material carried forward from `76d190d` keeps its existing banners. The Scope of Analysis block below demotes the prior deep coverage to `shallow`.
- **Known-superseded prior claims are corrected in place, not silently kept.** The main ones:
  - "Onboarding under `/v1/onboarding/*`". **Superseded:** onboarding is per property under `/v1/properties/:propertyId/onboarding/*` (`api-documentation.md` A.3).
  - "Production deploy gated on a required reviewer". **Superseded:** `environment: production` is a label scoping the OIDC subject; the manual `workflow_dispatch` is the checkpoint (`code-quality-assessment.md` § CI/CD).
  - "Staging and post-deploy jobs are `echo` placeholders". **Superseded:** the staging jobs skip behind `STAGING_ENABLED`, and `smoke-test-production` runs a real script.
  - "`@typescript-eslint` 7". **Superseded:** ^8.71.1.
  - "`property/` and `jobs/` observed but not analyzed". **Superseded:** both are analyzed components now.
  - "Whether redaction covers `property.wifi.password` was not verified". **Now verified:** it does not (TD-31).

## Verification Depth

**1. Analyzed deeply by the developer at `80ca393`:** every file in `src/onboarding/`, `src/guide/`, `src/property/`, `src/chat/` and `src/jobs/`; `src/lib/logger.ts`, `src/lib/errors.ts` and `src/lib/otel.ts`; `src/app.ts`, `src/config.ts` and `src/wiring.ts`; `prisma/schema.prisma` (the `Property`, `OnboardingProgress`, `GuideContent`, `GuideSection` and `Media` models, and the list of models and enums); `package.json`; `infra/lib/backend-api-stack.ts` (the only file in `infra/lib/`); and `.github/workflows/ci.yml`.

**2. Architect spot-checks at `80ca393`,** inside the analyzed paths: `src/app.ts:122, 138, 280, 293`; `src/onboarding/routes.ts:61-70`; `src/onboarding/service.ts:76-215`; `src/onboarding/propertyRoutes.ts`; `src/onboarding/propertyDetails.ts:56-62, 83, 181`; `src/guide/routes.ts:20-96`; `src/guide/service.ts:405-430`; `src/guide/repository.ts:45-70`; `src/property/routes.ts:30-80`; `src/chat/provider.ts:40-67`; `src/wiring.ts:55-72`; `src/config.ts:122-133`; `src/lib/logger.ts`; `src/jobs/expireEvents.ts` header; `prisma/schema.prisma:146-200, 287-342, 1250-1268`; `package.json`; `infra/lib/backend-api-stack.ts:183-195, 287, 300, 392-411, 425-576, 640-668`; `.github/workflows/ci.yml:28-50, 297-400`.

The architect also made observations **outside** the analyzed paths. These are greps or listings, not analysis: `src/auth/middleware.ts:48` (where `requireOwnership` is defined); `src/chatmodule/service.ts:169-189` (the `lastError` echo); `vitest.config.ts:14-18`; and the `src/`, `src/lib/`, `src/ratelimit/`, `infra/bin/` and `prisma/migrations/` listings.

**3. Skimmed by the developer,** as integration points only: `src/ratelimit/` (`memoryStore.ts`, `plugin.ts`), `src/chatmodule/service.ts` (the retry loop and error-detail shape), `src/server.ts`, the other `src/lib/` files (by size), the `20260921000000_schema_v2_amended` migration, `prisma/seed.ts` and `prisma/seedData.ts` (grep), `tests/` (listing and `onboarding.test.ts` scenario names), `vitest.config.ts` (grep) and `infra/bin/backend-api.ts` (region default). `admin-api/` was not read. `.claude/worktrees/` was ignored.

**4. Not executed in this run:** the test suites and coverage. The numbers in `code-quality-assessment.md` measured at `40c8aed` remain historical.

**5. Preserved without re-verification:** the places material verified at `ce69629`, and everything carried forward from `76d190d` (authentication and tokens, CORS beyond the config keys, subscription, lead capture, the internal API, `admin-api`, the u2 CDK app, the Dockerfile beyond its targets).

## Freshness Caveat

- The backend is under active development. A merge that touches the fifteen analyzed paths invalidates this store's deep coverage; the rerun guard will then report STALE.
- **No AWS account state was queried.** Statements about IAM, endpoints, WAF and the ALB come from the CDK source, not from the deployed stack.
- **Production data was not queried.** Whether any production guide has content in `guide_sections` is inferred from the absence of any writer in `src/` and the seeds; rows added by hand or by `admin-api` (not read) would not show here.

## Scope of Analysis

```yaml
scope_version: 1
kind: partial
intent: 261014-guide-import-wizard
fingerprint: 5551065db5e215a011ad75a025c416b451cf42cd
analyzed:
  paths:
    - src/onboarding/
    - src/guide/
    - src/property/
    - src/chat/
    - src/jobs/
    - src/lib/logger.ts
    - src/lib/errors.ts
    - src/lib/otel.ts
    - src/app.ts
    - src/config.ts
    - src/wiring.ts
    - prisma/schema.prisma
    - package.json
    - infra/lib/
    - .github/workflows/ci.yml
  components:
    - onboarding
    - guide
    - property
    - chat
    - jobs
    - app-runtime
    - persistence
    - infra-u1
    - ci-pipeline
shallow:
  paths:
    - src/poi/
    - src/guestcontext/
    - src/destination/
    - src/locality/
    - src/guestaccess/
    - ./
    - README.md
    - tsconfig.json
    - tsconfig.build.json
    - vitest.config.ts
    - .eslintrc.cjs
    - .prettierrc
    - .env.example
    - Dockerfile
    - docker-entrypoint.sh
    - .github/workflows/
    - .github/workflows/load-locality-content.yml
    - src/
    - src/server.ts
    - src/auth/
    - src/auth/middleware.ts
    - src/ratelimit/
    - src/ratelimit/memoryStore.ts
    - src/ratelimit/plugin.ts
    - src/lib/
    - src/lib/dayBoundary.ts
    - src/lib/corsOrigin.ts
    - src/lib/propertyZone.ts
    - src/lib/publicMediaUrl.ts
    - src/internal/
    - src/internal/routes.ts
    - src/identity/
    - src/event/
    - src/subscription/
    - src/chatmodule/
    - src/chatmodule/service.ts
    - src/leadcapture/
    - tests/
    - tests/integration/
    - tests/bdd/
    - tests/bdd/onboarding.test.ts
    - tests/unit/
    - tests/doubles/
    - tests/factories/
    - tests/helpers/
    - infra/
    - infra/bin/backend-api.ts
    - docs/frontend-contract-delta.md
    - docs/csv-ingest-format.md
    - prisma/migrations/
    - prisma/migrations/20260921000000_schema_v2_amended/migration.sql
    - prisma/seed.ts
    - prisma/seedData.ts
    - prisma/seedBlueRidge.ts
    - prisma/seedLocalityContent.ts
    - prisma/localityContent/sedona.ts
    - admin-api/
    - admin-api/README.md
    - admin-api/package.json
    - admin-api/.env.example
    - admin-api/vitest.config.ts
    - admin-api/src/
    - admin-api/src/app.ts
    - admin-api/src/auth/middleware.ts
    - admin-api/src/internal/
    - admin-api/src/poi/
    - admin-api/src/events/
    - admin-api/src/accounts/
    - admin-api/src/localities/
    - admin-api/tests/
    - admin-api/src/config.ts
    - admin-api/src/server.ts
    - admin-api/src/wiring.ts
    - admin-api/src/lib/
    - admin-api/src/auth/jwt.ts
    - admin-api/infra/
    - src/db/
    - src/auth/password.ts
    - src/auth/refreshTokenStore.ts
    - src/lib/ids.ts
```

The first five `shallow.paths` entries are the prior store's deep coverage from `ce69629`, demoted because it could not be re-verified at `80ca393`. The prior store's other two analyzed paths, `prisma/schema.prisma` and `src/guide/`, were re-analyzed in this run and appear under `analyzed.paths` instead. Prior shallow entries that this run analyzed deeply (`package.json`, `.github/workflows/ci.yml`, `src/app.ts`, `src/config.ts`, `src/wiring.ts`, `src/chat/`, `src/onboarding/` and two files in it) moved to `analyzed.paths`. `./` appears under `shallow.paths` only as the carried demotion of the original full-repo scan at `76d190d`; it does **not** claim that the whole repository was skimmed in this run.
