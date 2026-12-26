# Evidence (re-run, intent 261014-guide-import-wizard)

Workspace HEAD `40b859e`. Backend `guestguideiq-app` HEAD `80ca393` (#72); frontend `guestguideiq-frontend` HEAD `c9bbbf6` (#42). `.claude/worktrees/` content was ignored by every participant. The human confirmed the interview answers ("Accept all") and the consolidated summary ("Looks correct") on 2026-10-17.

## What each participant inspected

**Lead (draft)**
- Backend `.github/workflows/ci.yml` (jobs, triggers, `STAGING_ENABLED` gates, `deploy-production`, `smoke-test-production`); frontend `ci.yml` and `deploy.yml`.
- Git history of both repos (PR-numbered commits only; no direct pushes to `main`); `package.json` scripts in both; a search of the frontend for any `TZ` setting.
- Codekb `technology-stack.md` for the backend; this intent's feasibility constraint register and assessment.
- Not read in depth by the lead: other codekb files. Layout and naming were taken from the baseline; the developer review replaced that with verified facts (below).

**Quality agent (`contributions/aidlc-quality-agent.md`)**
- Both repos' test config (`vitest.config.ts`, `vite.config.ts`), test layout, CI workflows, the existing `ChatProvider` port and `fakeChatProvider.ts` double, and the absence of any multipart handling in the backend.

**Developer agent (`contributions/aidlc-developer-agent.md`)**
- Backend and frontend source at the HEADs above: the `routes.ts`/`service.ts`/`repository.ts` layering, `wiring.ts` as composition root, `tests/doubles/`, the frontend `eslint.config.js` boundary rules and `src/eslintConfig.test.ts`, `src/api/client.ts`, `src/lib/errors.ts`, `src/lib/logger.ts`, `onboarding/service.ts`, and the directory names in both repos.

**Devsecops agent (`contributions/aidlc-devsecops-agent.md`)**
- Both repos' workflows, `.eslintrc.cjs`, `eslint.config.js`, `SECURITY.md`, `logger.ts`, `app.ts`, both `package.json` files, and the feasibility register. Branch protection settings were not checked.

## Findings changed since the baseline (verified)
1. Backend staging jobs are gated by `vars.STAGING_ENABLED` and skip. `deploy-production` is `workflow_dispatch` only with a default-branch guard and no longer `needs` staging. `environment: production` is a label scoping OIDC, not a required reviewer (plan limitation).
2. Backend `smoke-test-production` is real (`scripts/smoke-test.mjs`). `integration-test-staging` is still a placeholder body behind a skipped gate.
3. Frontend `deploy.yml` has the same shape with `DEPLOY_ENABLED`/`STAGING_ENABLED` gates and a real `post-deploy-production`. The branch `ci/real-staging-and-approval-gate` exists unmerged. The frontend live-backend end-to-end suite is recorded in `deploy.yml` as specified and not yet wired.
4. No real staging exists in either repo. The human overrode the staging rule twice (places-filters; guide import, feasibility Q12 / C-O6).
5. Frontend `TZ=UTC` is not wired anywhere.
6. Leftover worktree directories exist in both repos.
7. The backend has no Bedrock access, no AWS SDK packages, and no multipart or PDF library. This intent adds the first live AI service and the first upload.
8. Frontend boundary rules are lint-enforced (fetch only in `src/api/`, storage only in `src/session/` plus two named files, raw-HTML sinks banned) and pinned by a test.
9. Backend layering and composition root are intact. The backend has six unseparated compound directory names (`guestaccess`, `chatmodule`, `guestcontext`, `hostnote`, `leadcapture`, `ratelimit`) against the kebab-case rule; the frontend follows kebab-case.
10. SAST: the backend runs `semgrep ci --config p/ci --config p/typescript` in `backend-api` and `admin-api`; the frontend has no SAST step. The backend installs semgrep with an unpinned `pip install semgrep`.
11. The backend linter is not type-aware (`parserOptions.project: false`, `no-explicit-any` only `warn`); the frontend is (`projectService: true`).
12. Checkov `skip_check` (CKV_AWS_107-111, 23/24/25/40, 60-63) covers IAM checks for the whole template, so a hand-written Bedrock policy would not be examined by it.
13. Coverage: backend line threshold 80 only; frontend lines/functions/statements 80, branches 70.
14. `LOG_REDACT_PATHS` is a key-path denylist; it cannot catch content logged under another key or inside an error message.

## Positions and how integration resolved them

| Reviewer | Position | Resolution |
|---|---|---|
| quality | OBJECT: recorded real responses must come only from made-up input guides, input checked in beside the response | Adopted (Testing Posture, Q3) |
| quality | OBJECT: live-backend E2E suite is specified, not wired | Adopted; stated as not wired, so the drift detector does not yet exist |
| quality | AGREE: CI never calls the real model; fake behind a port; schema validation | Adopted; stamped as a NEVER (Q3) |
| quality | AGREE: live-model check is manual or scheduled, never a PR gate | Resolved by Q3 option A: a by-hand pre-release reading check on made-up guides; no scheduled job (option B not chosen) |
| quality | AGREE with amendment: upload scenarios through the real HTTP multipart layer; payload and log assertions | Adopted |
| quality | AGREE: `TZ=UTC`; accessibility advisory; one Bedrock module; merge order; worktree removal; skeleton with one real Bedrock call; CDK assertion for logging off | Adopted. The one real call in the skeleton is a manual step, consistent with Q3 |
| quality | Gaps 1, 7, 8, 9 (golden-set ownership, Bedrock adapter coverage, backend branch floor, flake policy for polling) | Not put to the human; carried as open items for design and `nfr-requirements` |
| developer | AGREE: AI boundary, per-route upload limit, fake naming, no content in logs (extended to errors), shared presentational folder | Adopted; the redacted-text branded type is recorded as a design proposal |
| developer | OBJECT: kebab-case divergence | Resolved by Q8: new folders kebab-case, existing left as they are |
| developer | OBJECT: location of draft and read state | Resolved by Q9: database behind one repository, in-memory double |
| developer | OBJECT: replace "layout rests on baseline" with verified facts | Adopted (findings 8, 9) |
| devsecops | OBJECT: frontend has no SAST; backend uses `p/ci` + `p/typescript` | Corrected in Deployment; whether the frontend gets semgrep stays open (not asked) |
| devsecops | OBJECT: backend semgrep installed unpinned | Recorded as a gap to fix, not as compliant practice |
| devsecops | OBJECT: logging off is account-level with no check | Adopted: Q5 requires an automated check; the exact mechanism is an open design item |
| devsecops | Checkov skip covers IAM; propose a CDK assertion for the Bedrock policy | Adopted as a proposal in Deployment |
| devsecops | Backend type-aware lint is off | Recorded as a named gap; first step proposed for the new import module only |
| devsecops | AGREE: never-log as a team-wide NEVER | Resolved by Q5 |

## Interview decisions
The nine answers were selected by the orchestrator on the human's instruction, with a reason each, and are not human-chosen. The human then replied "Accept all", confirming them on 2026-10-17.
- Q1 A: keep the staging rule as the goal; record each release without staging as a costed override.
- Q2 A: walking skeleton on (pasted text, code removal, one real AI call, review page, save).
- Q3 A: the real model is never called in automated checks; one fake; a hand-run reading-quality set; tests prove a code never reaches the model, never appears in logs, and the PDF is never stored.
- Q4 A: `TZ=UTC` in the test runner's own config.
- Q5 A: team-wide no-logging of guide text, codes, files and AI-service input/output; AI-service request logging off with an automated check.
- Q6 A: remove leftover working copies before a build stage (with the human's go-ahead when one holds unmerged work); every build plan states the cross-repo merge order.
- Q7 A: the accessibility check stays advisory, not yet wired in CI.
- Q8 A: new folders kebab-case, existing left.
- Q9 A: import draft and read progress in the database behind one repository.

## Remaining uncertainty
- Branch protection on `main`, and whether semgrep and gitleaks are truly blocking, were read from workflow files only.
- Rollback runbook currency was not verified.
- Open for downstream stages: golden-set owner and trigger; Bedrock adapter coverage (SDK-mock test versus a written exclusion); backend branch-coverage floor; flake and polling policy; frontend SAST; semgrep pinning; scope of backend type-aware lint; the mechanism for the automated logging-off check and any account-level retention check; PDF library and its parse limits; frontend live-backend E2E wiring and the contract-drift mechanism (unchanged from the baseline).
