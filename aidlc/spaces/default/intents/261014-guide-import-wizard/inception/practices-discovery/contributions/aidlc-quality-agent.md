**Collaborator:** aidlc-quality-agent

## Contribution

What I checked: both repos' test config, test layout and CI workflows (worktrees ignored).

### Observed and confirmed
- **Backend** `vitest.config.ts`: v8 coverage over `src/**/*.ts`, with entrypoints and wiring excluded (`server.ts`, `prismaClient.ts`, `wiring.ts`, `jobs/**`). It sets a **line threshold only (80)**. CI job `backend-api` runs lint, format, typecheck, build and `prisma migrate deploy` against real Postgres. It then runs `test:coverage` (unit + BDD + `*.pg.test.ts` integration), `npm audit`, gitleaks, Semgrep and Checkov. Tests live in `tests/{bdd,unit,integration,doubles,factories,helpers}`, with one in-memory double per port.
- **Frontend** `vite.config.ts`: thresholds for lines, functions and statements are 80 and branches is 70. The include/exclude set is declared in the runner config, as `team.md` requires. Uses `msw` for network interception. CI `verify` runs format, lint, typecheck, test:coverage and build. Separate jobs scan the source tree and the built `dist/`.
- **AI precedent already exists**: `src/chat/provider.ts` defines a `ChatProvider` port with a `NullChatProvider`. `tests/doubles/fakeChatProvider.ts` is a deterministic fake that never calls a model. It only models two outcomes, a canned reply and a generic throw. The guide-import extractor should follow the same port pattern, with a richer fake (see below).
- **No multipart handling exists in the backend.** There is no `@fastify/multipart` or similar, and no `bodyLimit` override. Upload is new ground, so so are its tests.
- **The frontend live-backend E2E suite is not wired.** `deploy.yml` says "SPECIFIED AND NOT YET WIRED, deliberately". So the Q5 "drift detector" does not exist yet. Every MSW fixture in the frontend has never been checked against the deployed API. This intent adds new response shapes (import job status and draft sections), which widens that unverified surface.

### Gaps the interview or downstream stages must settle
1. **What counts as a correct extraction.** CI can prove that we handle model output safely. It cannot prove extraction quality. Inception rules require each requirement to have a pass/fail criterion, so "it extracts the guide well" needs either an accuracy target or an explicit statement that there is none. The cheapest workable mechanism: a small **golden set of synthetic guides**, each with its expected sections. It would be scored by a manual or scheduled script against the real model, and the result recorded per model or prompt change. It is not a PR gate, and it stays under the feasibility spend cap. Interview question: is a golden-set eval wanted, who runs it, and what triggers it (a prompt change, a model-ID change)?
2. **The redaction promise needs a test that can fail.** The promise is that door codes and similar values never leave the product. The fake Bedrock port should **record the exact payload it receives**. Scenario tests then feed a document containing a code and assert that the code is absent from that payload. This is the one property here where the test is the evidence, so I recommend making it a stamped ALWAYS.
3. **The no-content-in-logs promise needs a test too.** Capture logger output during the import scenarios and assert that no fixture text or code appears in it. Otherwise C-T13 and the logging practice are unenforced: the "installed but not enforced" pattern the team already names.
4. **The "discarded after reading" promise.** Test it structurally: the upload path has no storage port at all, so the scenario harness has nothing to substitute. Add an assertion that nothing reaches any repository double with file bytes. Whether the upload is ever written to a temporary file depends on the multipart library's default, so design must choose a library and setting that buffers in memory.
5. **Upload boundary tests go through the real HTTP layer** (Fastify `inject` with a real multipart body), not a service-level call. This matches the team's "substitute only at the outermost port" rule. Cases to cover: valid file, oversize (at the configured limit and one byte over), wrong MIME type, extension and content that disagree, empty, corrupt, encrypted or password-protected, and a scanned PDF with no text layer. Plus pasted listing text that is empty or over the limit.
6. **Fixtures must be synthetic, including "recorded real responses".** The draft proposes keeping a small set of recorded real model responses. If those responses come from a real host's PDF they carry host data into the repo. They must be recorded only from synthetic input documents, and both the source document and the response are checked in.
7. **Coverage of the Bedrock adapter.** CI never calls the model, so the adapter will be uncovered unless something is decided. Two options: (a) keep it trivially thin and exclude it with a written reason, like `wiring.ts`; or (b) test its request shape with an AWS SDK client mock, asserting the model ID, the token limit, and that no logging config is passed. Option (b) costs little and catches a wrong model ID before production. I recommend (b), decided in design.
8. **Backend branch floor.** The parser that turns model output into typed draft sections branches heavily: malformed JSON, missing fields, unknown section types, oversized values. The backend's line-only threshold allows thin branch coverage there. The question is whether to add the frontend's `branches: 70` to the backend config, scoped to the whole repo. Asking costs little; raising a floor later is harder.
9. **Async or background reading.** If extraction runs as a job that the frontend polls:
   - frontend scenarios need fake timers and polling outcomes for success, failure, still-running and timeout;
   - backend tests need a deterministic in-process runner, not real timers.
   This is the flake risk for this intent. The team still has no flake policy (open since the baseline), so it is worth a line in the interview or in `nfr-requirements`.
10. **The richer fake for the extractor port** should model:
    - a valid result
    - an empty result
    - malformed or truncated output
    - output that fails the schema
    - a refusal
    - a throttling error (`ThrottlingException`)
    - a timeout
    - an injected instruction inside the document text, which must come back as data and never as a change in behaviour.

    Each case maps to one scenario. The scenario asserts what the host sees, not the internals.

## Positions
AGREE: CI and PR gates never call the real Bedrock model; the model sits behind one port with a deterministic fake, and model output is schema-validated before it reaches a draft.
AGREE: a live-model check, if wanted, is manual or scheduled and never a PR gate, and stays within the feasibility spend cap.
OBJECT: "a small set of recorded real responses is kept as fixtures" must specify that they are recorded only from synthetic input documents, with the input checked in beside the response; otherwise it conflicts with the draft's own "no fixture contains a real host's data" rule.
AGREE: upload scenario tests use in-memory fixtures with no real host data. Amendment: drive them through the real HTTP/multipart layer, and add assertions that the payload sent to the model and the logs contain no code or document content (gaps 2–5).
OBJECT: Testing Posture restates "plus a thin live-backend end-to-end suite as the drift detector" as current practice; `deploy.yml` records it as specified and not yet wired, and the draft should say so, per the 2026-10-11 correction on reading the workflow before stating a check runs.
AGREE: `TZ=UTC` set in the frontend test runner config (not only CI), confirmed absent today.
AGREE: the accessibility check stays described as advisory and not wired in CI until a workflow runs it.
AGREE: one module calls Bedrock and one module parses model output; one place owns upload limits and in-memory handling.
AGREE: cross-repo merge order (backend first, stated in the build plan) and removal of leftover `.claude/worktrees/` before build or review stages.
AGREE: asking whether this intent needs a walking skeleton; if yes, the slice should include one real Bedrock call run manually, since that integration is the one CI cannot prove.
AGREE: Bedrock invocation logging off as a confirmed constraint; recommend it is also verified by a CDK synth assertion rather than by the rule alone.
