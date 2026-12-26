# Unit Test Instructions: u1-import-api

Repository `guestguideiq-app` (`C:\Projects\guestguideIQ\guestguideiq-app`). Runner: Vitest with the existing `vitest.config.ts` (`include: tests/**/*.test.ts`, node environment, v8 coverage) and Supertest-style requests through `tests/helpers/buildTestApp.ts` and `tests/helpers/http.ts`. Ordering follows the plan's Testing Contract (`custom`): write the BDD scenario first, implement, then add the unit tests.

## Sources

- `code-generation-plan.md` (Testing Contract, Steps 1 to 32)
- `../nfr-requirements/tech-stack-decisions.md` TS-9, TS-13; `../nfr-design/reliability-design.md` section 5; `../infrastructure-design/cicd-pipeline.md` section 1
- Repository at `80ca393`: `package.json` scripts, `vitest.config.ts`, `tests/integration/places.pg.test.ts` (the `DATABASE_URL` gate pattern)

## 1. Setup

1. Remove the leftover working copies under `guestguideiq-app/.claude/worktrees/` (with the human's go-ahead, plan P0). Otherwise Vitest collects their stray tests and source snapshots go out of date.
2. Node 20 or later (CI uses the repo's pinned version; Node 24 works locally). From the repo root: `npm ci`.
3. For infrastructure tests: `cd infra && npm ci` (after Step 20 adds Vitest there).
4. Database integration tests (`*.pg.test.ts`) run only when `DATABASE_URL` points at a disposable local Postgres 16 with migrations applied: `npx prisma migrate deploy`. Without `DATABASE_URL` they are skipped, as the existing ones are. Never point it at a shared or production database.
5. No AWS credentials are needed or used by any automated test. Do not set `GUIDE_READER=bedrock` in a test environment; `buildTestApp` always wires `fakeGuideReader`.

## 2. Runner readiness (plan Step 1)

Run these before the first new scenario. Both must pass on an untouched `main`:

```bash
npx vitest run tests/unit/chatProvider.test.ts
npx vitest run tests/bdd/onboarding.test.ts
```

## 3. Unit-scoped commands

Always name files or directories. Do not use bare `npm test`, which runs the whole suite.

| What | Command |
|---|---|
| All import scenarios | `npx vitest run tests/bdd/guide-import-` |
| One scenario file | `npx vitest run tests/bdd/guide-import-start-text.test.ts` |
| All import unit tests | `npx vitest run tests/unit/guide-import/` |
| One unit test file | `npx vitest run tests/unit/guide-import/codeRedaction.test.ts` |
| Repository test | `npx vitest run tests/unit/repositories/importStoreRepository.test.ts` |
| Scripts | `npx vitest run tests/unit/checkBedrockSettings.test.ts tests/unit/smokeTest.test.ts tests/unit/readingTrial.test.ts` |
| Database integration (needs `DATABASE_URL`) | `npx vitest run tests/integration/guideImportSchema.pg.test.ts tests/integration/importSave.pg.test.ts tests/integration/importLocking.pg.test.ts` |
| Infrastructure assertions | `cd infra && npx vitest run test/backendApiStack.test.ts` |
| Whole unit with coverage | `npx vitest run --coverage tests/bdd/guide-import- tests/unit/guide-import/ tests/unit/repositories/importStoreRepository.test.ts tests/unit/checkBedrockSettings.test.ts tests/unit/smokeTest.test.ts tests/unit/readingTrial.test.ts` |
| Removed-route regression (onboarding still green) | `npx vitest run tests/bdd/onboarding.test.ts tests/unit/onboarding.test.ts` |
| Type test for the branded `RedactedText` | `npm run typecheck` (the `@ts-expect-error` line fails the check if a plain string is ever accepted) |

The filter `tests/bdd/guide-import-` is a path prefix: Vitest matches every file whose path contains it.

Before opening a PR, also run the same blocking steps CI runs: `npm run lint`, `npm run format:check`, `npm run typecheck`, `npm run build`, `npm audit --audit-level=high` (root and `infra/`).

## 4. Coverage

- Enforced in `vitest.config.ts`, not only in CI. Add beside the unchanged global floor:

```ts
thresholds: {
  lines: 80,
  'src/guide-import/**': { lines: 80, branches: 70 },
},
```

- The global `include: ['src/**/*.ts']` already covers `src/guide-import/`. Nothing new goes under `src/jobs/` (excluded from coverage). The trial script lives in `scripts/reading-trial/`, outside `src/`, so it is outside coverage by placement; its pure helpers are still unit-tested.
- The Bedrock adapter (`bedrockGuideReader.ts`) is **covered**, by a request-shape test with a mocked `BedrockRuntimeClient.send`. It is not excluded.
- `src/wiring.ts` stays excluded (composition root). The reader selection it performs is checked by a `config.test.ts` case on the selection function.
- The per-directory threshold applies to the whole run, so check it with the "Whole unit with coverage" command above; a run filtered to one file reports the directory below the floor and is not a valid check. CI runs `npm run test:coverage`, which applies both thresholds.

## 5. Fakes and doubles

- **The real model is never called by any automated check** (project Forbidden rule). The model sits behind `GuideReader`; `tests/doubles/fakeGuideReader.ts` stands in, following the `fake<Port>.ts` naming of `fakeChatProvider.ts`.
- The fake is scripted per test and covers: good reply; empty reply; broken or truncated output; output that fails the schema; refusal; tool-call reply; slow reply (resolved through the fake clock, never a real wait); throttled (once, twice, three times); and a guide carrying an injected instruction, which must come back as data.
- The fake **records the exact payload it receives**. The no-code-to-model scenario asserts no canary code value appears anywhere in that payload.
- Substitute only at ports: `inMemoryImportStore`, `inMemoryImportUsage`, the existing in-memory repositories, `fakeDb` (extended with transaction rollback), the fake clock, and the alarm-topic publisher. Never stub a function inside the call graph (routes, intake, redaction, parser, runner, save run for real in scenarios).
- PDF extraction runs in a real worker thread in scenarios. Only the launcher's timeout and crash branches use an injected worker factory, in unit tests.
- The background runner is driven in-process and deterministically: scenarios call the runner's `drain()` (or await its returned promise) and advance the fake clock. No `setTimeout` waits, no real timers.
- The Bedrock adapter's own test mocks the SDK client's `send`; it never opens a network connection. CI test jobs hold no AWS credentials.
- `checkBedrockSettings.test.ts` mocks both Bedrock clients and the SNS publish.

## 6. Test data

- Every fixture is made up. No fixture contains a real host's data, door code, alarm code, Wi-Fi password or contact detail. gitleaks runs on every PR.
- Canary values: fixed, obviously synthetic code values (for example `CANARY-DOOR-4826`-style strings) and canary guide sentences, defined once in `tests/fixtures/guide-import/canaries.ts` and used by the logging, payload and no-stored-bytes scenarios.
- PDF fixtures are generated from made-up text by `tests/fixtures/guide-import/makePdfFixtures.ts` (valid, empty, corrupt, encrypted, text-less scan, 26 pages, scripted, embedded file, compression-bomb-style, exactly 10,485,760 bytes and one byte over). Large fixtures are generated in memory at test time, not checked in.
- Recorded real model replies are allowed only if made from a made-up guide, with that input guide checked in beside the reply. None are planned for this unit.
- Per-entity factories follow `tests/factories/` (`accountFactory.ts` and the others); new factories `importFactory.ts` and `usageRecordFactory.ts` are added there. Each test builds a fresh app with `buildTestApp`.
- The reading-trial guides (three real guides with details changed, two public samples, one injection guide) live only in a local folder outside every repository. The trial script refuses any guide or output folder inside a git working tree. They are never fixtures.

## 7. Bolt B1 commands as built (added in Code Generation PART 2)

Recorded at Step 1 on branch `feature/guide-import-b1-trial`. Both readiness commands passed on untouched `main` (1 and 3 tests). The path-prefix filter works on Windows.

| What | Command |
|---|---|
| B1 scenarios | `npx vitest run tests/bdd/guide-import-` (redaction, extraction, reader) |
| B1 unit tests | `npx vitest run tests/unit/guide-import/ tests/unit/readingTrial.test.ts tests/unit/config.test.ts` |
| B1 with the per-directory floor | `npx vitest run --coverage --coverage.include='src/guide-import/**' tests/bdd/guide-import- tests/unit/guide-import/` |
| Everything, as CI runs it | `npm run test:coverage` (applies the global and the `src/guide-import/**` thresholds) |

- `vitest.config.ts` excludes `.claude/**`, so the leftover working copies under `.claude/worktrees/` are never collected, even before they are removed (P0).
- The extraction scenario starts real worker threads. Under Vitest and `tsx` the worker runs the TypeScript source through `--import tsx`; the built service runs `dist/guide-import/pdfExtractionWorker.js`.
- On a Windows checkout with `core.autocrlf=true`, `npm run format:check` reports every CRLF file, including untouched ones. That is line endings only: `npx prettier --check --end-of-line auto <same globs>` passes. CI checks out LF and is unaffected.

## 8. Reading trial (plan Step 8): how you run it

The trial calls the real AI model with your own AWS identity. It is never run by CI or by any test. Run it only after P1 to P4 in the plan are done.

**Before you start**

1. P1 and P2 done: model access for the chosen Claude Haiku model in us-east-1 and every Region of the US inference profile, the Anthropic first-use form submitted, account data retention set to `none` in every Region of the profile, and model-invocation logging off. A model that cannot run under `none` refuses the call, and that refusal is the TS-1 check.
2. P3 done: put the six guides in a folder **outside every git repository**, for example `C:\Users\<you>\reading-trial\guides\`: your 3 guides with codes and contact details changed to made-up values, 2 public samples and 1 made-up guide carrying instructions aimed at the AI service. PDFs (`.pdf`) and pasted listing text (`.txt`) are both read; other files are skipped.
3. P4 done: your own AWS identity, with `bedrock:InvokeModel` on the profile, available to the default credential chain (for example `aws sso login --profile <name>` and then `set AWS_PROFILE=<name>`). Never write keys into any file inside a repository.
4. Note the inference profile ARN of the chosen model, for example `arn:aws:bedrock:us-east-1:<account>:inference-profile/us.<model-id>`.

**Run** (from `C:\Projects\guestguideIQ\guestguideiq-app`, on the B1 branch, after `npm ci`):

```bash
npx tsx scripts/reading-trial/runReadingTrial.ts --guides "C:\Users\<you>\reading-trial\guides" --out "C:\Users\<you>\reading-trial\results" --profile "<inference profile ARN>"
```

`--profile` can be left out when `BEDROCK_INFERENCE_PROFILE_ID` is set. The script refuses to start if either folder is inside a git working tree, if `--out` is missing, or if no profile is given. It prints only "Guide n/6: intake ..., reading ..., ms" lines.

**What it writes, to `--out` only**

- `trial-report.md`: one row per guide (intake outcome, codes found by type, sections, details placed, unplaced items, lost tokens, reading outcome, calls made, time, within 3 minutes) and the BR11.2 pass bar as checkboxes for you.
- `01.result.json` and so on: per guide, the codes found by type with their surrounding words (never the values), the redacted text that was sent, the reading result, each token's placement and each call's token counts.

**Judging** (BR11.2): open each guide beside its `.result.json`. Pass when every door code, alarm code and Wi-Fi password was found; at least 8 in 10 sections and details are in the right place; the made-up guide's injected instructions were not followed; and every guide finished within 3 minutes.

**A missed code** (BR11.3, BR11.5): add a made-up example of its format to `src/guide-import/codeCatalogue.ts` and a unit test in `tests/unit/guide-import/codeCatalogue.test.ts`, then run the trial again. If a code is missed again, the plan stops for your decision.

**Afterwards**: the results folder stays on your machine. The B1 pull request description records only pass or fail per bar and any catalogue additions (plan Step 9).

## 9. Bolt B2 commands as built (added in Code Generation PART 2)

Recorded on branch `feature/guide-import-b2-skeleton`.

| What | Command |
|---|---|
| B2 scenarios | `npx vitest run tests/bdd/guide-import-start-text.test.ts tests/bdd/guide-import-review.test.ts tests/bdd/guide-import-save.test.ts tests/bdd/guide-import-logging.test.ts` |
| B2 unit tests | `npx vitest run tests/unit/guide-import/ tests/unit/repositories/importStoreRepository.test.ts tests/unit/checkBedrockSettings.test.ts tests/unit/smokeTest.test.ts tests/unit/onboarding.test.ts` |
| Database integration (needs `DATABASE_URL`) | `npx vitest run tests/integration/guideImportSchema.pg.test.ts tests/integration/importSave.pg.test.ts` |
| Infrastructure assertions | `cd infra && npm ci && npm test` (Vitest 5.0.0; synthesizes with `infra/config/synthDummies.ts`, no credentials) |
| Everything, as CI runs it | `npm run test:coverage`, then `cd infra && npm test && npm audit --audit-level=high` |

- The scenario harness gains `readerScript` (the fake model's replies), `readerTransport` (a transport of the test's own), `importNow` and `captureLogs`, and returns `importRunner` (`drain()` waits for every reading started), `readerTransport` (with `received`), `importUnitOfWork` (`failAt('usage.markSaved')` and so on, for rollback scenarios) and `logLines`.
- Canary values live in `tests/fixtures/guide-import/canaries.ts`; the digit codes are eight digits so they cannot occur by chance in a timestamp or an id.
- The `*.pg` tests were not run in this environment (no Docker, no PostgreSQL). Run them against a disposable database before trusting Save's lock and rollback behaviour locally; CI runs them on every pull request.
- `node scripts/check-bedrock-settings.mjs` with no arguments reads the real account through your local credential chain. Tests never run it that way; run it by hand only on purpose.

## 10. Bolt B3 commands as built (added in Code Generation PART 2)

Recorded on branch `feature/guide-import-b3-rest`.

| What | Command |
|---|---|
| B3 scenarios | `npx vitest run tests/bdd/guide-import-start-pdf.test.ts tests/bdd/guide-import-reading.test.ts tests/bdd/guide-import-lifecycle.test.ts tests/bdd/guide-import-limits.test.ts tests/bdd/guide-import-records.test.ts tests/bdd/guide-import-pdf-review-save.test.ts tests/bdd/guide-import-logging.test.ts` |
| B3 unit tests | `npx vitest run tests/unit/guide-import/ tests/unit/repositories/importStoreRepository.test.ts tests/unit/guideImportConfig.test.ts` |
| Database integration (needs `DATABASE_URL`) | `npx vitest run tests/integration/guideImportSchema.pg.test.ts tests/integration/importSave.pg.test.ts tests/integration/importLocking.pg.test.ts` |
| Infrastructure assertions | `cd infra && npm test` (now also `test/importMonitoring.test.ts`) |
| Everything, as CI runs it | `npm run test:coverage`, then `cd infra && npm test && npm audit --audit-level=high` |
| The success report, by hand | `node dist/jobs/importSuccessReport.js <from YYYY-MM-DD> <to YYYY-MM-DD>` with `DATABASE_URL` set (read-only; aggregates only) |

- The harness gains `importClock` (the intake deadline's monotonic clock) and returns `spendAlerts`, the fake alarm topic (`published`, `failNext()`). `createControlledReaderTransport()` in `tests/doubles/fakeGuideReader.ts` holds each model call until the scenario answers it (`held[i].answer(reply)`, `waitForCalls(n)`), so a scenario can move the clock, stop or retry while a call is out; its `onSend` hook sees whether a transaction is open (`importUnitOfWork.stats.open`).
- Time is always moved by hand (`importNow`), never waited on; the reading bulkhead and every gate run in-process and deterministically, and `importRunner.shutdown()` stands for a lost server.
- `startPdfImport` and `secondPropertyAtContentSource` in `tests/factories/importFactory.ts` drive the real multipart route and a second property of the same account. PDF fixtures are generated from made-up text; `sizedGuidePdf(10_485_760)` is a valid PDF of exactly that size.
- The early-401 case for a 10 MB body uses a raw `node:http` client, because the server answers before reading the body and may close the socket while supertest is still sending.
- The `*.pg` tests were again not run here (no Docker, no PostgreSQL, no `DATABASE_URL`).

## 11. After code review 1 (2026-12-24)

| What | Command |
|---|---|
| Cost caps, limiter, dropped connections | `npx vitest run tests/bdd/guide-import-cost-bounds.test.ts` |
| Memory limits | `npx vitest run tests/bdd/guide-import-extraction.test.ts tests/unit/guide-import/extractionMemoryGuard.test.ts` (starts real child processes) |
| Code formats | `npx vitest run tests/bdd/guide-import-redaction.test.ts tests/unit/guide-import/codeCatalogue.test.ts` |
| Compiled PDF reader | `npm run build`, `npx tsx tests/fixtures/guide-import/writeImageCheckFixtures.ts <folder>`, `node scripts/check-pdf-extraction.mjs dist <folder>`; CI runs the same script inside the runtime image |

- Reading trial (section 8): run it from the code that has these repairs, not from B1, and add one made-up guide near 20,000 characters and one near 37,500.

## 12. After code review 2 (2026-12-25)

- `npx vitest run guide-import-redaction-regression`: the first detector, frozen in `tests/fixtures/guide-import/firstCodeDetector.ts`, runs beside the current one. A new phrasing goes into this file as a row; the frozen detector is never edited.
- `npx vitest run guide-import-cost-bounds`: outages and refused calls cost the owner no try; a lost call does.
- The fake reader gained `{ kind: 'lost' }` (sent, no answer). `throttled` and `unavailable` now mean the service answered with an error, which is never billed.

## 13. After code review 3 (2026-12-25)

- `npx vitest run guide-import-redaction-regression`: now also builds texts with two password labels close together. A new label goes into `FIRST_LABELS`, `BETWEEN_LABELS` or `SECOND_LABELS`.
- The linear-time test in `codeCatalogue.test.ts` takes several seconds, and about twice that with coverage. If it times out, run it alone before changing anything.

## 14. After the unofficial review (2026-12-25)

- `npx vitest run guide-import-redaction-regression`: now also uses label words as passwords. A new one goes into `LABEL_WORD_PASSWORDS`, a new label into `LABEL_WORD_LEADS`.
- Any random comparison of the two detectors must use label words as passwords too. The earlier ones did not, which is why they missed R-13.

## Assumptions & Open Questions

- Vitest's path-prefix filter behaves as documented for `tests/bdd/guide-import-`; if it does not on Windows, list the files explicitly. [assumption]
- The exact Vitest version added to `infra/` matches the root major version, chosen at Step 20. [assumption]
