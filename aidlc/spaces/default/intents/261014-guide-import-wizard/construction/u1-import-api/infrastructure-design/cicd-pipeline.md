# CI/CD Pipeline: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). The import ships through the existing workflow `.github/workflows/ci.yml` (jobs `backend-api`, `admin-api`, `deploy-staging`, `integration-test-staging`, `deploy-production`, `smoke-test-production`) plus one new scheduled workflow. Q3 fixes what changes: assertion tests, stricter lint and pinned semgrep on pull requests; a blocking Bedrock settings check before and after rollout; the same check daily; rollback unchanged. Nothing in this file calls the real model: the stamped rule "NEVER call the real AI model in automated checks" holds in every job below.

## Sources

- `infrastructure-design-questions.md` Q2, Q3, Q4, Q5 [Q2] [Q3] [Q4] [Q5]
- `../nfr-design/security-design.md` SD-6, SD-11, SD-12 (roles and the pre-release checklist), SD-13 (assertion tests and dummy synthesis context), SD-14 (pinned semgrep, type-aware lint), `## Review` R-07 to R-10
- `../nfr-design/reliability-design.md` RL-13 (additive migration, circuit breaker, runbook) and RL-14 (coverage, flake policy, real-lock tests)
- `guestguideiq-app` at `80ca393`: `.github/workflows/ci.yml` (backend-api steps lines 95 to 221; deploy-production lines 348 to 592; smoke-test-production lines 594 to 630), `infra/package.json`, `infra/bin/backend-api.ts`, `infra/cdk.context.json`, `infra/scripts/run-migration-task.sh`, `infra/scripts/migration-image.mjs`
- Rollback runbook: `aidlc/spaces/default/intents/260905-backend-services-spec/operation/deployment-pipeline/rollback-runbook.md`
- `aidlc/spaces/default/memory/team.md` Deployment (staging override, supply chain, Checkov and bespoke IAM) and `project.md` (stamped rules; override C-O6)

## 1. Pull-request checks (job `backend-api`, blocking)

Every step below is blocking; a green run is required before merge (stamped rule). New or changed steps are marked.

| # | Step | Gate | Change for this unit |
|---|---|---|---|
| 1 | Lint (`npm run lint`) | Fails the job | **Changed:** directory-scoped, type-checked ESLint override on the import module with `no-unsafe-assignment`, `no-unsafe-member-access`, `no-unsafe-call`, `no-unsafe-return`, `no-unsafe-argument`, `no-explicit-any` as errors, plus the `eslint-plugin-regexp` rules (SD-14, TS-14, NFR12.12); `no-restricted-imports` keeps the trial script out of `src/` (SD-6) |
| 2 | Format check | Fails the job | Unchanged |
| 3 | Typecheck (distinct from build) | Fails the job | Unchanged; covers the branded `RedactedText` `ts-expect-error` type test (SD-5) |
| 4 | Build | Fails the job | Unchanged |
| 5 | `npx prisma migrate deploy` against the `postgres:16` service | Fails the job | Applies the new additive migration on every run (Q2) |
| 6 | Seed smoke test (twice) | Fails the job | Unchanged |
| 7 | Unit + BDD + integration tests with coverage (`RUN_DB_SMOKE_TEST=1`) | Fails the job, including the coverage thresholds | **Changed:** adds the import scenarios (upload set through the real multipart layer, canary-log scenario, no-code-to-model scenario, no-stored-bytes scenario, unparsed-refusal scenario (c)), the `fakeGuideReader` double, the Bedrock adapter request-shape test with a mocked SDK client, `importLocking.pg.test.ts` against the real database, and a per-directory threshold of 80% lines and 70% branches for the import module (RL-14, NFR8.1 to NFR8.6). No AWS credentials are available to this job, so no test can reach Bedrock (SD-6, NFR9.1) |
| 8 | `npm audit --audit-level=high` (repo root) | Fails the job | New runtime dependencies (`pdfjs-dist`, `@fastify/multipart`, `@aws-sdk/client-bedrock-runtime`, the settings script's client) pass it; `pdfjs-dist` enters the triage policy with an owner (SD-14) |
| 9 | gitleaks | Fails the job | Unchanged; recorded replies are made-up guides only (SD-6) |
| 10 | Semgrep (`semgrep ci --config p/ci --config p/typescript`) | Fails the job on Critical/High | **Changed:** `pip install semgrep==<exact version>` (or the `semgrep/semgrep` image pinned by digest) instead of the unpinned install, here and in the `admin-api` job (SD-14, NFR12.11) |
| 11 | CDK synth (`infra/`: `npm ci`, `npm run build`, `npm run synth`) | Fails the job | Unchanged command. Synth stays environment-agnostic (no account in CI) |
| 12 | **New:** infrastructure assertion tests (`infra/`: `npm test`, Vitest with `aws-cdk-lib/assertions`) | Fails the job | Constructs `BackendApiStack` directly for production with an explicit `env` (account `111111111111`, us-east-1) and the dummy context of `infra/config/synthDummies.ts`, including `availability-zones:account=111111111111:region=us-east-1` so `ec2.Vpc` with `maxAzs: 2` makes no lookup (R-09). A test asserts synthesis performed no context lookup (no missing-context entries), and a test calls the app entry-point guard with each dummy value and expects a throw. Pins everything listed in SD-13: the task-role `bedrock:InvokeModel` statement exactly (no `*`, no streaming, no Bedrock `Put*`), the check role's actions, Region condition, topic and trust `sub`, both roles' key-scoped KMS statements, the key policy, the topic's `KmsMasterKeyId` and Budgets publish statement, the budget, the HTTPS listener and redirect, and no new bucket, queue, table or database (NFR12.10, NFR12.13, NFR12.14, NFR5.4) |
| 13 | Checkov on `infra/cdk.out` | Fails the job | Skip list unchanged; step 12 is the examination of the bespoke IAM that the skip list does not cover (`team.md` Checkov proposal) |

The `admin-api` job is unchanged except for the semgrep pin (step 10).

## 2. Deploy sequence (job `deploy-production`)

Trigger and gate are unchanged: `workflow_dispatch` only, and only on the default branch (`github.ref_name == github.event.repository.default_branch`); `environment: production` is a label scoping the OIDC subject, not a reviewer. **There is no staging step**: `deploy-staging` and `integration-test-staging` stay gated off by `vars.STAGING_ENABLED`, and this release goes to production by the human's recorded override C-O6 of the stamped rule "NEVER deploy the backend to production without first passing through staging and receiving manual approval". The remaining approval is a person choosing to dispatch the workflow on `main`. Cross-repo order: this backend release merges and deploys before the owner-app unit U3 that calls it (`team.md` Way of Working).

Ordered steps (new steps in bold):

1. Checkout, set up Node, `npm ci` (repo root).
2. Configure AWS credentials by OIDC (`role-to-assume: secrets.AWS_DEPLOY_ROLE_ARN`, us-east-1).
3. `npm ci` in `infra/`.
4. **Bedrock settings check, pre-rollout (blocking).** `node scripts/check-bedrock-settings.mjs` (name fixed at code generation) with the deploy role's credentials. For us-east-1 and every Region in `infra/config/bedrock.ts`: model-invocation logging must have no delivery destination, and the account data-retention mode must be exactly `none`; any other value, any unreadable response or a missing Region fails the job before anything is published, migrated or rolled out (SD-11, NFR4.1, NFR4.2). Output is setting, Region and pass/fail or mode name only (NFR3.12). Fails closed until checklist items 1 to 3 are done.
5. Publish images (`npx cdk publish-assets GuestGuideIQ-BackendApi-production`), nothing deployed.
6. Run database migrations before rollout, on the new `migrate` image, through the existing migration task (`infra/scripts/run-migration-task.sh`). The new migration is additive, so the running version keeps serving (Q2, RL-13).
7. `npx cdk deploy GuestGuideIQ-BackendApi-production --require-approval never --no-rollback --force --outputs-file cdk-outputs.json`. This creates the key, re-keys the topic in place, adds the budget, the check role, the task-role statements, the alarms, the dashboard rows and the new task-definition settings, and rolls `PublicService` with `minHealthyPercent` 100 and the ECS circuit breaker (rollback on). On the first deploy of this release, review the change set for the topic: `KmsMasterKeyId` must update in place, not replace (Assumption 3 of `infrastructure-specification.md`).
8. Run database migrations after rollout (existing safety net, normally a no-op) and the existing check that both runs used the deployed image.
9. **Bedrock settings check, post-rollout (blocking).** The same script again. A failure here fails the job and points to the rollback runbook: the new code is live but a setting it depends on has drifted during the deploy.
10. Smoke test (job `smoke-test-production`, existing): `node scripts/smoke-test.mjs https://api.guestguideiq.com sedona.guestguideiq.com`. **Changed:** adds one unauthenticated request to an import route expecting `401` with the generic error body (authentication runs in `onRequest` before any body is read, SD-1), and one check that the response carries `Cache-Control: no-store`. It never starts an import and never calls the model.
11. After the first deploy only, by hand: checklist items 6 to 9 (`infrastructure-specification.md` section 6), including a look at namespace `GuestGuideIQ/Import` to confirm EMF extraction (`monitoring-design.md` Assumption 1).

| Stage | Gate | Fails how |
|---|---|---|
| Pull request | Steps 1 to 13 of section 1 | Merge blocked |
| Dispatch | Person dispatches on `main` | Any other ref refused by `if:` |
| Pre-rollout settings check | Logging off, retention `none`, every Region readable | Job fails before publish, migration or rollout |
| Migration (before) | `prisma migrate deploy` exit code | Job fails before rollout; old code keeps serving on an additively changed schema |
| `cdk deploy` | CloudFormation and ECS deployment | ECS circuit breaker rolls the service back; stack left in place (`--no-rollback`), next deploy resumes |
| Post-rollout settings check | Same as pre-rollout | Job fails; runbook decides rollback |
| Smoke test | Health, guest route, import `401`, `no-store` | Job fails; runbook decides rollback |

## 3. Scheduled daily check (new workflow `.github/workflows/bedrock-settings-check.yml`)

| Item | Design |
|---|---|
| Triggers | `on: schedule` once a day, plus `workflow_dispatch` for checklist item 6 and drift re-runs |
| Branch guard | Job `if: github.ref_name == github.event.repository.default_branch` (a scheduled run is always on the default branch) |
| Permissions | `permissions: { id-token: write, contents: read }`; no `environment`, so the OIDC `sub` is `repo:sripradeep/guestguideiq-app:ref:refs/heads/main`, which is exactly the trust condition of `BedrockSettingsCheckRole` |
| Credentials | `aws-actions/configure-aws-credentials` pinned by SHA (same pin as `ci.yml`), `role-to-assume: secrets.AWS_SETTINGS_CHECK_ROLE_ARN` (copied from stack output `BedrockSettingsCheckRoleArn`, checklist item 6), us-east-1. The role ARN is kept as a secret by the SD-12 checklist; it is not itself a credential |
| Check | The same script as deploy steps 4 and 9, same Region list from `infra/config/bedrock.ts`; the role can only read the two settings and publish to the topic (SD-12) |
| Alert | On failure, publishes one message `Bedrock settings check failed: <setting> in <region>` to the topic whose ARN is read from repository variable `vars.ALARM_TOPIC_ARN`, copied from stack output `AlarmTopicArn` at checklist item 6 (R-10), then fails the run. If the variable is empty the run fails with an error naming the missing variable, so drift is still visible as a failed run |
| Actions | All `uses:` pinned by full commit SHA; no other step |

## 4. Rollback

Unchanged mechanism (Q3, RL-13): the ECS deployment circuit breaker rolls a failing rollout back to the previous task definition automatically, and the manual procedure in `rollback-runbook.md` covers a release that passed health checks but failed the post-rollout settings check or the smoke test (redeploy the previous task definition revision by hand). The additive migration needs no rollback; the previous version simply does not read the new tables, which are never dropped in the same release. Infrastructure changes roll back by reverting the commit and dispatching `deploy-production` again; the KMS key and the topic are retained on removal, so reverting cannot lose the topic or its subscriptions. A failing Bedrock reading with healthy code needs no rollback: setting `GUIDE_READER=null` through a reverted config commit turns readings into `NOT_CONFIGURED` while every other route keeps serving (SD-6).

## 5. Secrets in CI/CD

| Item | Handling |
|---|---|
| AWS access | OIDC only (`id-token: write`), no long-lived keys. Deploy: secret `AWS_DEPLOY_ROLE_ARN`. Daily check: secret `AWS_SETTINGS_CHECK_ROLE_ARN` |
| Bedrock | Reached only by the ECS task role at runtime; no Bedrock API key exists anywhere; CI test jobs hold no AWS credentials (NFR9.1) |
| New configuration | Model profile, prices, thresholds, limits and slot counts are non-secret task-definition settings written by CDK (Q4) |
| Repository variable | `ALARM_TOPIC_ARN` (not secret; an ARN) |
| Dummy synthesis context | Checked in, names no real account or resource; the app entry point refuses it (SD-13) |
| Scanning | gitleaks blocking on every pull request; no fixture holds a real host's data, code or contact |

## 6. Review findings carried as code-generation requirements

These are fixed requirements for the U1 build plan (Q5); the build plan cites them and the reviewer checks them.

| Finding | Requirement in the build plan |
|---|---|
| R-07 (Major) | No route-level `bodyLimit` on `POST /import`. The upload is bounded by the multipart limits (one file, 10,485,760 bytes) and the raw stream counter; JSON bodies on every import route stay under the JSON parser's own 65,536-byte limit. Correct SD-3's wording in the build plan's resolution table. Unparsed-refusal scenario (c), a large pasted-text JSON body refused without being parsed, stays and must pass |
| R-08 (Minor) | `removeAllContentTypeParsers` in the import plugin, then JSON with the 64 KB limit; multipart registered only in a nested scope holding the start route; an import-specific `setErrorHandler` mapping `FST_ERR_CTP_*` and JSON parse failures to the generic import error bodies, never logging the error object or its message (SD-8 canary covers it) |
| R-09 (Minor) | The test path supplies `availability-zones:account=111111111111:region=us-east-1` (or explicit `availabilityZones`); a test proves synthesis makes no lookup (section 1 step 12) |
| R-10 (Minor) | The OIDC provider ARN is derived from the stack account inside the stack, never passed as context; the daily workflow reads the topic ARN from `vars.ALARM_TOPIC_ARN` (section 3) |

## Assumptions & Open Questions

1. The settings-check script name and the semgrep version are fixed at code generation; the design binds behaviour, not names. [assumption]
2. `infra/` has its own lockfile but no `npm audit` step runs there today, although `team.md` records every lockfile as audited. Adding the Vitest and assertion dependencies makes this worth closing: proposed for the gate as one more blocking step, `npm audit --audit-level=high` in `infra/` beside step 12. It is not decided here because Q3 did not include it. [observation, for the gate]
3. `cdk deploy` runs with `--no-rollback`, kept from the stack's provisioning history; a failed CloudFormation update therefore stays paused rather than rolling back, and the service-level rollback is the ECS circuit breaker. Unchanged by this unit. [observation]
4. A delayed or skipped scheduled run is not itself alerted (`security-design.md` Assumption 5); accepted at this scale.
5. The extra smoke-test requests (import `401`, `no-store`) are a small addition in this stage so the post-deploy check touches the new routes without calling the model. [orchestrator assumption, for the gate]
6. Release goes to production without staging under override C-O6; the stamped staging rule stays the goal for future releases.

## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Iteration:** 1

The deploy ordering is sound and matches `ci.yml`: the settings check runs before publish, migration and rollout; the additive migration runs on the new `migrate` image before `cdk deploy`; the deploy role's Bedrock read actions are covered by checklist items 2 and 3; the task-role ARNs and the check role's OIDC `sub` are exact; the daily workflow's trust and branch guard work. No finding would make code generation build the wrong thing, but two Majors and several Minors should be fixed or recorded at the gate.

### Findings

**R-01 (Major).** Location: Assumptions item 2; section 1 step 12.
Issue: `infra/` has its own lockfile with no audit step and no `test` script; step 12 adds Vitest there; the stamped ALWAYS dependency-scanning rule and `team.md` require a blocking audit of every lockfile.
Required action: Make `npm audit --audit-level=high` in `infra/` a blocking step beside step 12, add it to the build-plan requirements in section 6, and name the `infra/package.json` `test` script and Vitest dependency.
Status: New

**R-02 (Major).** Location: section 3 ("no other step"); section 2 step 4.
Issue: Where `scripts/check-bedrock-settings.mjs` lives and which package supplies its AWS SDK client is unstated, and the daily workflow forbids the checkout, setup-node and install steps it needs.
Required action: State the script's path and SDK dependency location, list the daily workflow's steps explicitly (SHA-pinned checkout, setup-node, install, configure-credentials, run), and reword "no other step".
Status: New

**R-03 (Minor).** Location: section 4; Assumption 3.
Issue: With `--no-rollback`, a failed update (likely the KMS re-key or the Budgets resource) leaves the stack `UPDATE_FAILED`, which may need `continue-update-rollback` before a new update; the by-hand runbook rollback leaves CloudFormation drift.
Required action: Add a first-deploy note on `UPDATE_FAILED` recovery, prefer a pre-deploy change-set review, and confirm the runbook covers it.
Status: New

**R-04 (Minor).** Location: section 2 steps 4 and 9; stage table.
Issue: A post-rollout settings-check failure only fails the job, with no alert, while the new code is live.
Required action: Publish the same drift message from the deploy script on failure, or state the job failure plus the next daily run is the accepted signal.
Status: New

**R-05 (Minor).** Location: section 3 (Permissions, Branch guard).
Issue: A `workflow_dispatch` from another ref is refused by the guard, but whether that is a visible skip or a silent pass is not described.
Required action: Note the guard gives a visible skip and that checklist item 6 must be dispatched on `main`.
Status: New

**R-06 (Minor).** Location: section 1 step 10.
Issue: The semgrep pin is "exact version or image digest" with no owner or refresh route.
Required action: Pick one mechanism for both jobs and name who bumps it.
Status: New

**R-07 (Minor).** Location: section 2 step 10.
Issue: `scripts/smoke-test.mjs` gains new assertions but is outside the unit's file list.
Required action: Add it to the files the build plan claims, with a unit test for the new assertions.
Status: New
