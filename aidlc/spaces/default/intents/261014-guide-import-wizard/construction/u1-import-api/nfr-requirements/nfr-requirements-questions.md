# NFR Requirements — u1-import-api — Questions

Context: U1's functional design (`../functional-design/`, including its review findings R-07 to R-09 left for this stage), the requirements (NFR1–NFR10, NFR2 and NFR8 deferred here), the contract summary, team practices (never call the real model in automated checks, never log content, request logging off with an automated check, 80% line coverage), and the backend's technology stack.

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. Which AI model?

A. The lowest-cost current Claude Haiku model available on Amazon Bedrock in us-east-1 through a US cross-region inference profile, confirmed at the reading trial (B1) to support retention mode `none`; if it does not, the next-cheapest Claude model that does; if none does, the release stops for your decision
B. A larger Claude model for better reading
X. Other (please specify)

[Answer]: A. The lowest-cost current Claude Haiku model on Bedrock via a US inference profile, retention confirmed at the trial (orchestrator-selected: the $20 cap favours the cheapest model; the trial measures whether its reading is good enough)

## Q2. Which PDF library?

A. Mozilla's maintained PDF.js library (`pdfjs-dist`), run on a worker thread with page, text and time limits, scripts and embedded files ignored, and added to the dependency-scan triage policy
B. A smaller wrapper library
X. Other (please specify)

[Answer]: A. Mozilla's PDF.js on a worker thread with limits (orchestrator-selected: the most widely maintained text extractor for untrusted PDFs; the security review asked for a maintained library and bounds)

## Q3. Performance targets

A. Reading a 25-page guide: 95% within 3 minutes (measured in the trial and from import records); upload plus extraction within 30 seconds on the server, extraction itself within 20; status reads under 300 ms at the 95th percentile; the guest app's 95th-percentile response time no more than 10% slower during imports (NFR2); input to the model capped at 20,000 characters of redacted text per call, output at 4,096 tokens
B. No numeric targets
X. Other (please specify)

[Answer]: A. (orchestrator-selected: the 3-minute and 10% figures come from the requirements; the 20-second extraction limit leaves room inside 30 seconds; the caps bound cost per call)

## Q4. Reliability and the review leftovers (functional design R-07 to R-09)

A. Interactive transactions wait at most 5 seconds to start and run at most 15; the guide row is locked with an explicit locking read; the stated lock-order exceptions for Save and retry are justified by disjoint statuses; the 30-second deadline covers the commit attempt, with the 2-minute abandonment as backstop; a deadlock is retried once; no graceful drain on shutdown, the 10-minute timeout is the backstop
B. Leave them to code generation
X. Other (please specify)

[Answer]: A. (orchestrator-selected: closes the three remaining review findings with the smallest rules; a drain adds little given the timeout)

## Q5. Security checks

A. Bedrock reached only through the service's task role, naming the inference profile and its underlying model ARNs, no wildcards, pinned by an infrastructure assertion test; a post-deploy check confirms model-invocation logging is off and fails the deploy otherwise; retention mode `none` confirmed by hand at release if no API reports it; type-aware lint rules (`no-unsafe-*`, `no-explicit-any` as an error) for the new import module; semgrep pinned to a version
B. Rely on code review
X. Other (please specify)

[Answer]: A. (orchestrator-selected: each is a team-practice proposal accepted on 2026-10-17 or a reviewer finding; pinning semgrep fixes the recorded supply-chain gap the import's security gate depends on)

## Q6. Testing and observability

A. Coverage: 80% lines and 70% branches on the new import module, enforced in the test runner config; the Bedrock adapter covered by a test of its request shape with a mocked SDK client, not excluded. Flaky tests: fake timers and the in-process runner only, no automatic retries, a flaky test is fixed or removed before merge. Observability: counts of imports started, saved and failed by reason, reading duration, retries, and the month's spend estimate, as metrics with no content; one notification channel (the existing alarm topic) for the $15 spend alert and repeated reading failures
B. Lines only, no metrics
X. Other (please specify)

[Answer]: A. (orchestrator-selected: the parser branches heavily, so a branch floor matters; one honest notification tier matches the team's real on-call)

## Consolidated Summary Confirmation

Here is what I understood. All six answers were selected by me on your instruction:

- **Model:** the cheapest current Claude Haiku on Bedrock via a US inference profile; retention `none` confirmed at the trial, else the next-cheapest, else release stops.
- **PDF library:** Mozilla's PDF.js on a worker thread with limits.
- **Targets:** 3 minutes for 95% of readings; 30 s upload plus extraction (20 s extraction); status reads under 300 ms; guest app no more than 10% slower; 20,000 characters in, 4,096 tokens out per call.
- **Reliability:** 5 s/15 s transaction limits, explicit locking read, documented lock-order exceptions, deadline through commit, one deadlock retry, no drain.
- **Security:** task-role access with exact ARNs pinned by a test; post-deploy check that invocation logging is off; retention confirmed at release; stricter lint on the new module; semgrep pinned.
- **Testing and monitoring:** 80% lines and 70% branches; adapter request-shape test; no flaky-test retries; content-free metrics; one alert channel.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
