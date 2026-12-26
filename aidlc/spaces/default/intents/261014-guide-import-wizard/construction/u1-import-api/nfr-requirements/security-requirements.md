# Security Requirements: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). This file adopts the devsecops and compliance perspectives inline (no contribution files). Requirement IDs inherit the inception NFR they refine. Controls that no inception NFR covers (authorisation, the AI permission, transport, injected instructions and supply chain) use **NFR12**, the next free top-level number, because the inception list (NFR1–NFR10) has no general security NFR: those controls come from FR4.2, FR4.8, FR7.x, the team's Deployment and Code Style practices, and the security review, and they need IDs here so later stages can trace them.

## Sources

- `nfr-requirements-questions.md` Q1, Q2, Q5, Q6 [Q5]
- Inception NFR3, NFR4, NFR5, NFR9, NFR10; constraints C-T5, C-T6, C-T7, C-T12, C-T13, C-R1, C-R2, C-R4, C-R5, C-F1 (`../../../ideation/feasibility/constraint-register.md`)
- Functional design BR1.1–BR1.9, BR2.1–BR2.15, BR3.1–BR3.12, BR6.7, BR8.2–BR8.12, BR9.1–BR9.7
- Team practices in `aidlc/spaces/default/memory/team.md`: AI service credentials and logging, upload boundary, Checkov and bespoke IAM, security scanning, supply-chain controls, type-aware linting
- Repository facts at `80ca393`: `.github/workflows/ci.yml` (Checkov `skip_check` includes CKV_AWS_107–111 and 60–63; `pip install semgrep` unpinned at lines 164 and 263; deploy by OIDC role); `infra/lib/backend-api-stack.ts` (no Bedrock statement yet; alarm topic production-only; RDS encrypted, private, 30-day backups; HTTPS only when a certificate ARN is supplied); `infra/` has no test runner; codekb TD-31 (log redaction gaps) and TD-34 (per-process rate limiter keyed on the load balancer address)
- AWS documentation, read 2026-10-18 for review finding R-02: Amazon Bedrock User Guide, "Data retention" (https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html): account-level, per-Region retention modes `none`, `default`, `aws_review`, legacy `provider_data_share` and `inherit` (the default for new accounts, which falls back to each model's default); the account mode is read through the Bedrock control plane `GET /data-retention` (IAM action `bedrock:GetAccountDataRetention`) and set through `PUT /data-retention` (`bedrock:PutAccountDataRetention`); under `none` a request to a model that requires retention fails with `ValidationException`; the control plane exposes no per-model retention signal. "Amazon Bedrock abuse detection" (https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html): which models retain traffic for up to 30 days. "Data protection" (https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html)
- Feasibility decision D-F8 and constraint C-T6 (`../../../ideation/approval-handoff/decision-log.md`, `../../../ideation/feasibility/constraint-register.md`); requirement FR8.2; stories US9.1, US11.1

## 1. Threat list

| Threat | What could happen | Primary controls (requirement IDs) | Residual risk |
|---|---|---|---|
| T1 Malicious PDF | Parser exploit (for example the 2024 PDF.js font-matrix code-execution flaw), embedded script, embedded file, compression bomb, page or text explosion that exhausts memory or stalls the server | NFR10.1–NFR10.10 | A future parser flaw before a patch lands; bounded by the worker sandbox limits and dependency scanning |
| T2 Prompt injection inside a guide | Instructions hidden in the guide try to make the model leak, call tools, change format, invent content, or plant a hostile link or a look-alike phone number or email address that guests would see after Save | NFR12.4, NFR12.5, NFR12.18, NFR3.2; trial guide with injected instructions (NFR9.5) | The model may still mis-place content or emit a hostile link or contact string. URLs, phone numbers and email addresses in model output are flagged for the host (NFR12.18), but the host's review before Save remains the final control; nothing is published by Save |
| T3 Code leakage to the model | A door code, alarm code or Wi-Fi password is sent to the AI service | NFR12.6, NFR12.7 (redact before sending, branded type, fake records the payload) | A code in a format the catalogue does not know reaches the model; mitigated by the account retention mode `none`, checked at every deploy and daily (NFR4.2, NFR4.7), and by never claiming every code was found (BR2.7) |
| T4 Code or guide text in logs | Values reach CloudWatch logs (kept 30 days) | NFR3.1–NFR3.6, NFR12.17 | A new log line added later without the canary scenario catching it; the scenario covers every path listed in BR9.4 |
| T5 Code or text in error bodies | A parser, upload or AI-client message is echoed to the client | NFR3.3, NFR10.8 | Low |
| T6 Code in a stored draft or a cache | A code value is persisted in the import, the guide before Save, a backup, or a browser or intermediary cache of the start response | NFR12.7, NFR12.8, NFR12.17 | None by design: values exist only in the start response (marked `no-store`) and the save request (BR2.12, BR7.15) |
| T7 Cross-owner access | One owner reads, edits, saves or deletes another owner's import | NFR12.1, NFR12.2 | Low; the guard is the existing `requireOwnership`, applied to every route |
| T8 Spend abuse and global pause | A user or attacker drives model calls past the budget. Because account creation is not bounded, an attacker can open many accounts, use 5 counted imports on each (BR8.2) and drive the product-wide estimate to 20 USD; the pause (BR8.9) then stops imports for every host until the 1st of the next UTC month, which is a denial of service for the feature | NFR5.1–NFR5.7, NFR5.11, NFR12.3; imports-per-new-account metric (observability NFR11.12) | **Accepted risk at the current scale** (orchestrator assumption, see Assumptions & Open Questions, item 8): at about 400 imports a month a determined attacker can trigger the pause; the spend itself stays bounded at about 20 USD. No per-IP or signup-age limit is added now. The pause is detected through the 15 USD alert and the `IMPORTS_PAUSED` outcome, and lifted only by the manual procedure in NFR5.11. The short-term limiter is weak (TD-34) |
| T9 AI permission over-grant | The task role can call any model or region, stream, switch invocation logging on, or change the retention mode | NFR4.3, NFR12.9, NFR12.10 | Low once the assertion test exists |
| T10 Retention or logging drift | Model-invocation logging is switched on, or the account retention mode changes, in the console or by API with no pull request | NFR4.1, NFR4.2, NFR4.6, NFR4.7 | Detected within 24 hours by the daily read-only check (NFR4.7), and at every deploy. Content sent between the change and its detection is exposed to the changed setting; a skipped scheduled run is not itself alerted (item 3) |
| T11 Supply chain | A compromised or vulnerable dependency or scanner | NFR10.9, NFR12.11, NFR12.12 | Standard |
| T12 Detection stalls the server | A crafted text makes a code-detection pattern backtrack catastrophically, holding a thread for seconds or minutes | NFR10.11, NFR10.12 | Low: patterns are linear-time by rule and test, and PDF detection runs inside the time-limited extraction worker |

## 2. Authentication and authorisation

| ID | Requirement | Verification | Source |
|---|---|---|---|
| NFR12.1 | Every import route requires an authenticated owner session (the existing JWT bearer authentication); there is no anonymous or guest access to any `/import` route | Scenario test per route without a token answers 401 | FR1, BR6.7 |
| NFR12.2 | Every import route runs the existing ownership guard on the property before any read; another owner's property answers 403 and reveals nothing about the import (contract R-01 kept as decided) | Scenario test per route with a second owner | BR6.7, AC7.1.4 |
| NFR12.3 | Abuse bounds: one import per property (BR1.13); 5 counted imports per account per UTC month, checked and reserved atomically in the database (BR8.2, BR8.3); the spend pause (NFR5.3). The existing per-process limiter still answers `RATE_LIMITED` on import routes (BR6.11) but is not relied on, because it is per task and keyed on the load-balancer address (TD-34) | Scenario tests for the limit race (two starts at 4 of 5) | NFR5, BR8.3, codekb TD-34 |

## 3. Injected instructions and model output

| ID | Requirement | Verification | Source |
|---|---|---|---|
| NFR12.4 | The model request carries fixed instructions in the system field and the redacted guide only as user content; no tools are configured; temperature 0 | Bedrock adapter request-shape test with a mocked SDK client (NFR8.2) | BR3.1, BR3.2, contract C3 |
| NFR12.5 | Model output is untrusted input: one parser validates it against the ReadingResult schema; a tool request, refusal, truncation or off-schema reply fails the attempt and nothing from it is stored; unknown fields are ignored; section text is stored as plain text and is rendered by the owner app only through the no-raw-HTML rule | Fake replies: off-schema, tool call, refusal, and the guide carrying hidden instructions (comes back as data) | BR3.3–BR3.8, team Code Style |
| NFR12.18 | Links and contact strings in model output are flagged for the host. Every URL (including bare domains such as `example.com/x`), phone number and email address in model output (section bodies, unplaced items and extracted detail fields such as the contact email) is shown as flagged for the host's review on the review page, so a link or contact detail the model planted or altered is visible before Save. Presentation belongs to U3 (owner app), which applies the pattern list fixed at NFR design to the text it renders; no contract change is made. U1 counts the same strings after parsing and emits only content-free counts: `ModelOutputContactsFlagged` by `Kind` (`url`, `phone`, `email`) and `InSource` (`yes` when the same string occurs in the redacted text sent to the model, `no` when it does not). The patterns are linear-time (NFR10.11). Residual reliance: the host's review remains the control; flagging does not block Save | U1: parser unit tests and a scenario with a fake reply carrying a URL, a phone number and an email absent from the guide, asserting the counts and that no string reaches a log; U3: scenario asserting each string is shown flagged | T2, review R-07, AC4.2.9 |

## 4. Data protection

| ID | Requirement | Verification | Source |
|---|---|---|---|
| NFR12.6 | Codes are detected and replaced by tokens before anything is stored or sent (BR2.1); the reader port accepts only the branded redacted-text type, so passing unredacted text does not compile | Type-level test (a plain string fails to compile); fake reader records the exact payload and the scenario asserts each canary code is absent | C-T7, BR2.1, team Code Style |
| NFR12.7 | Code values appear only in the `201` start response and in the save request; they are never in the import row, a log, an error, the guide before Save, or browser storage. No response other than the `201` start response contains a code value: the status, allowance, contents, edit, retry, stop, delete and save responses never echo one | Canary scenario (NFR3.4) extended to assert that no import-route response body except the `201` start response contains any canary code; repository doubles never receive a code value | BR2.12, BR7.15, AC3.1.2, review R-04 |
| NFR12.17 | Responses that could carry a code are not cached and bodies are not logged in transit. The `201` start response, and every other `/import` route response as a uniform safe default, carries `Cache-Control: no-store` and `Pragma: no-cache`. No component on the path logs request or response bodies: the load balancer's access logs (which record no bodies) are the only proxy logging, no WAF full-request logging, API gateway body logging or CDN body logging is added for import routes, and the Fastify request serialisers log no body (NFR3.1) | Scenario asserting both headers on the `201` start response and on each other import route; infrastructure assertion (NFR12.10) that no WAF logging configuration or body-logging resource is added; review of the request serialisers | review R-04, BR2.12 |
| NFR12.8 | The uploaded file is handled in memory only and never written to disk, the database, object storage or a log | Scenario: no repository double ever receives file bytes | C-T5, BR1.7 |
| NFR12.13 | Data at rest stays on the existing encrypted RDS instance in a private subnet; the import adds no new data store | Infrastructure assertion that no new bucket, queue or table store is added | `infra/lib/backend-api-stack.ts` |
| NFR12.14 | In production, import routes are reachable only over HTTPS; a production deploy without the certificate ARN must fail rather than serve imports over plain HTTP | Infrastructure assertion test on the production stack | `infra/lib/backend-api-stack.ts` (HTTPS is conditional today) |
| NFR12.15 | Disclosure (compliance): before launch, the privacy policy and upload screen state that content is processed by an AI service on AWS in US regions, what is detected and removed, that the file is not kept, that a draft is kept with no time limit until the host saves, starts again or deletes it, or deletes the property or account (decision D-F8, FR8.2), and that database backups keep a deleted draft for up to 30 days | Release checklist, by hand; wording owned by U3/U4 (privacy policy, US9.1) | C-R4, C-T6, D-F8; RDS `backupRetention` 30 days; review R-08 |
| NFR12.16 | US-only release: the start request requires the host's `inUnitedStates` confirmation (BR1.11); reading stays in US regions through the US inference profile, never the global profile | Scenario test; request-shape test asserts the profile ARN | C-R1, C-T12 |
| NFR12.19 | Draft retention is indefinite by decision, not by omission. An import draft (redacted guide text, structured results and the host's edits; never a code or file bytes) is kept with no expiry until the host saves it, deletes it or starts again, or the property or account is deleted (cascade). This is the human's feasibility decision D-F8, carried as constraint C-T6 and requirement FR8.2; this stage adds no stale-draft expiry. A deleted draft persists in automated database backups for up to 30 days, which the privacy policy (US9.1) discloses under NFR12.15 | Scenario: a draft untouched for a simulated year is still returned; deletion and cascade scenarios (BR5.5); release checklist for the disclosure | D-F8, C-T6, FR8.2, BR5.5, review R-08 |

## 5. AI service access (NFR4) and logging (NFR3)

| ID | Requirement | Verification | Source |
|---|---|---|---|
| NFR4.1 | Model-invocation logging is off. A check in the production deploy workflow reads the account's logging configuration in us-east-1 before rollout (BR9.5) and again after rollout (Q5); either run fails the workflow if logging is on or the setting cannot be read | The check script's own unit tests with a stubbed client; workflow step is blocking | NFR4, BR9.5, Q5, team Deployment |
| NFR4.2 | The account's Bedrock data-retention mode is `none`, read and enforced automatically. Amazon Bedrock exposes an account-level, per-Region retention mode that the control plane reports through `GET /data-retention` (IAM `bedrock:GetAccountDataRetention`) (Sources: AWS "Data retention"). The same deploy check as NFR4.1 reads the account mode in us-east-1 and in every Region the US inference profile routes to (the Region list NFR12.9 names), before and after rollout, and fails the workflow if any Region reports anything other than exactly `none` (including `inherit`, which falls back to the model's own default, and `default`), or if the mode cannot be read. This is BR9.5 as written: no manual confirmation replaces it. The call is signed with the deploy role's OIDC credentials (SigV4), never a Bedrock API key (team Deployment, secrets handling). Setting the mode to `none` in each Region is a one-time action by the account owner before the first release; neither the task role nor the deploy role may set it (NFR4.3) | The check script's unit tests with a stubbed client covering `none`, `inherit`, `default`, `aws_review`, `provider_data_share`, an unreadable response and a missing Region; workflow step is blocking | NFR4, C-T13, Q5, BR9.5, review R-02 |
| NFR4.3 | The service's task role and the deploy role never hold `bedrock:PutModelInvocationLoggingConfiguration`, `bedrock:PutAccountDataRetention`, `bedrock-mantle:PutAccountDataRetention` or any other Bedrock control-plane write | Infrastructure assertion test (NFR12.9); review of the deploy-role policy | team Deployment, BR9.5, BR9.7 |
| NFR4.4 | Only the US cross-region inference profile is invoked; its ARN is configuration, not code | Request-shape test | C-T12 |
| NFR4.5 | A change of model or inference profile re-runs, in the same pull request or release: the IAM statement and its assertion, the budget filter (NFR5.4), the retention check's Region list (NFR4.2) and the reading trial (NFR9.5) | Release checklist | contract ownership rule 7 |
| NFR4.6 | The deploy role gains read-only permission to the logging configuration (`bedrock:GetModelInvocationLoggingConfiguration`) and the account retention mode (`bedrock:GetAccountDataRetention`), and nothing else on Bedrock | Review of the deploy-role policy | NFR4.1, NFR4.2 |
| NFR4.7 | A scheduled read-only check runs the same script as NFR4.1 and NFR4.2 at least once every 24 hours, independent of deploys, so logging or retention drift between deploys is detected within 24 hours. It runs as a scheduled workflow on the default branch under its own OIDC role holding only the two read permissions of NFR4.6 plus `sns:Publish` on the existing alarm topic. On any failure (logging on, a Region not `none`, or a setting unreadable) it publishes one content-free alert to that topic naming the setting and the Region only, never a configuration value beyond on/off or the mode name (NFR3.12), and fails the run | The check script's unit tests (shared with NFR4.1/NFR4.2) including the alert path with a fake publisher; workflow file review (schedule, role, permissions) | review R-03, T10, NFR4, Q5 |
| NFR3.1 | Logs carry only the allowed items of BR9.1 (ids, sizes, page and character counts, durations, token counts, attempt numbers, call indexes, stop reasons, outcome and error codes); never guide or redacted text, a code, a Wi-Fi password, file bytes or name, a request body, model input or output, a parser or SDK message, or a raw error object | Canary scenario (NFR3.4) | NFR3, BR9.1, C-R5 |
| NFR3.2 | Raw AWS SDK and parser errors are caught inside their adapters and mapped to content-free codes; they never reach the global error handler | Fake and mocked-SDK tests that throw with canary messages | BR3.11, BR9.2, team Code Style |
| NFR3.3 | Error bodies on import routes contain only a stable code, a generic message and content-free details naming a field, never a submitted value; upload-layer errors (body too large, malformed multipart) are mapped to import codes | Scenario per error path | BR9.2, FR11.4 |
| NFR3.4 | The canary scenario (BR9.4) runs on every pull request as a blocking test: success and every failure path, asserting no captured log line and no error body contains any canary | CI | NFR3, BR9.4 |
| NFR3.5 | `LOG_REDACT_PATHS` is extended to `wifiPassword`, `*.wifiPassword`, `*.*.password` and the import body paths, as a second layer only (codekb TD-31) | Unit test of the redaction list | BR9.3, TD-31 |
| NFR3.6 | Metrics and alerts carry no content and no account, property or import id as a dimension (see observability NFR11.12) | Review; EMF emitter unit test | NFR3, Q6 |

## 6. Malicious PDF (NFR10)

| ID | Requirement | Verification | Source |
|---|---|---|---|
| NFR10.1 | PDFs are parsed only by Mozilla PDF.js (`pdfjs-dist`, legacy Node build) inside a `worker_threads` worker, never on the request loop; text extraction only, no rendering | Scenario: a long extraction does not block a concurrent request | NFR10, Q2, BR1.7 |
| NFR10.2 | The upload route alone has a body limit sized for one 10,485,760-byte file plus multipart framing; Fastify's global 1 MB limit is unchanged; exactly one file part; 10,485,760 bytes accepted, one byte more refused | Scenario tests at the limit and one byte over | BR1.1, team Code Style |
| NFR10.3 | Type is decided by the first bytes (`%PDF-`), never the name or declared type; an empty file is refused | Scenario tests for wrong type and type-content mismatch | BR1.2, BR1.3 |
| NFR10.4 | Extraction bounds: more than 25 pages refused before any page text is read; 20-second wall-clock limit; 256 MB worker heap; extraction stops at 200,000 extracted characters as a runaway guard (`IMPORT_FILE_UNREADABLE`). The redacted text sent to the model is further bounded at 80,000 characters (NFR1.8); a PDF whose redacted text is longer is refused at intake with the existing `IMPORT_FILE_UNREADABLE` code and copy under BR1.6's extracted-text-length limit (NFR1.10). BR1.5's 25-page ceiling stands | Fixtures: 26 pages, compression bomb, text explosion, slow file, and a 25-page text-dense file whose redacted text is just over 80,000 characters | BR1.5, BR1.6, Q2, review R-01 |
| NFR10.5 | Scripts are never executed: PDF.js runs with `isEvalSupported: false`, no scripting support, no font loading from the document, XFA disabled. A document carrying JavaScript actions, embedded files or XFA forms is refused | Fixtures: PDF with JavaScript, with an attachment | BR1.6, NFR10 |
| NFR10.6 | An encrypted PDF is refused (`IMPORT_FILE_ENCRYPTED`); no password is ever requested or tried | Fixture | BR1.4 |
| NFR10.7 | On any limit or error the worker is terminated, its memory released and the file buffer dropped; the server keeps serving | Scenario: health and guest requests succeed during and after a hostile file | BR1.6, BR1.7 |
| NFR10.8 | A parser message is never logged or returned | Canary scenario with a parser error | BR1.6, BR9.2 |
| NFR10.9 | `pdfjs-dist` is at or above 4.2.67 (the fix for the 2024 font-matrix code-execution flaw, CVE-2024-4367), pinned by the lockfile, covered by `npm audit --audit-level=high`, and listed in the dependency-scan triage policy with an owner | CI audit; triage file | team Security scanning, Q2 |
| NFR10.10 | The upload scenario set runs through the real HTTP and multipart layer: valid, oversize at and over the limit, wrong type, type-content mismatch, empty, corrupt, encrypted, text-less scan, high page count, compression bomb, scripts or embedded files; pasted text empty and over 20,000 characters | CI | team Testing Posture |
| NFR10.11 | Code-detection patterns (and the link and contact patterns of NFR12.18) are linear-time: no nested quantifiers, no backreferences, no quantified alternation whose branches can match the same text, and no lookaround that rescans unbounded input. Enforced by a blocking lint rule over the detection module (TS-14) and by a worst-case test: an adversarial 200,000-character fixture (repeated keywords, near-miss values, long digit and whitespace runs, unterminated keyword lines) completes detection within 500 ms on the CI runner | Lint in CI; timing test with the adversarial fixture | review R-06, NFR2, BR2.1 |
| NFR10.12 | Where detection runs: for a PDF, code detection runs in the same `worker_threads` worker as extraction, inside its 20-second wall-clock limit and 256 MB heap, so the unredacted text never reaches the request loop; the worker returns only the redacted text, the token map and the detected values for the `201` response. Pasted listing text (at most 20,000 characters, one tenth of the fixture size) is detected on the request loop, which the linear-time rule bounds to well under 50 ms | Scenario: a slow detection inside the worker is terminated at 20 seconds and answers `IMPORT_FILE_UNREADABLE`; timing test for 20,000 characters of pasted adversarial text | review R-06, NFR2.6, BR1.7 |

## 7. Infrastructure and supply chain

| ID | Requirement | Verification | Source |
|---|---|---|---|
| NFR12.9 | The task role's Bedrock statement allows exactly `bedrock:InvokeModel` on the named US inference-profile ARN and each underlying foundation-model ARN in each region the profile routes to, named explicitly, with no `*` in action, model or region; no `InvokeModelWithResponseStream` (no streaming is used); plus `sns:Publish` on the existing alarm topic only | CDK assertion test (`Template.hasResourceProperties`) | NFR4, BR9.7, Q5 |
| NFR12.10 | The infrastructure gains a test runner and the assertion tests (Bedrock statement, budget, HTTPS, no new store) run in CI as a blocking step, because the Checkov `skip_check` list covers the IAM checks (CKV_AWS_107–111, 60–63) and would not examine the hand-written statement | CI job | team Checkov and bespoke IAM, Q5 |
| NFR12.11 | Semgrep in both backend jobs is pinned to an exact version (or a container image pinned by digest) instead of `pip install semgrep` | CI file review | team Supply-chain controls, Q5 |
| NFR12.12 | Type-aware linting for the new import module: `@typescript-eslint/no-unsafe-*` rules and `no-explicit-any` as errors, scoped to the module's directory, blocking in CI | Lint config test | team Code Style, Q5 |
| NFR9.1 | The real model is never called in automated checks: the Null adapter is the default; the Bedrock adapter is selected only by production configuration; CI jobs that run tests hold no AWS credentials | CI review; config test that the default reader is Null | NFR9, BR3.12 |
| NFR9.2 | The fake reader (`tests/doubles/fakeGuideReader.ts`) covers good, empty, truncated, off-schema, refusal, tool call, slow, throttled, and the hidden-instruction guide | Scenario tests | NFR9, team Testing Posture |
| NFR9.3 | Recorded real replies, if any, come only from made-up guides checked in beside each reply; no fixture holds a real host's data, door code or contact detail | Review; gitleaks | NFR9, BR11.4 |
| NFR9.4 | The reading trial script is never imported by the service and never run by CI | Lint import restriction or test | BR11.1 |
| NFR9.5 | The reading trial (WF12), including the guide with injected instructions, is run by hand before release and again on any prompt, model or profile change | Release checklist | NFR9, BR11.2, team Testing Posture |

## 8. Spend controls (NFR5)

| ID | Requirement | Verification | Source |
|---|---|---|---|
| NFR5.1 | Each model call is charged its worst case before it is sent, inside the transaction that proves the attempt current, and settled once with the reported usage (BR8.6, BR8.7) | Scenario tests including a late reply and a lost reading | NFR5, C-F1 |
| NFR5.2 | One content-free alert at a 15 USD monthly estimate on the existing alarm topic, claimed atomically so it is sent once (BR8.8) | Scenario test with a fake publisher | NFR5 |
| NFR5.3 | Starts and retries pause at a 20 USD monthly estimate until the 1st of the next UTC month (BR8.9) | Scenario test | NFR5 |
| NFR5.4 | The infrastructure defines an AWS budget on the billing lines the chosen model's usage appears under (including Marketplace lines if it bills there), notifying the alarm topic at 75% (15 USD) actual and 100% (20 USD) forecast; an assertion test pins the filter and target | CDK assertion test | NFR5, BR8.12 |
| NFR5.5 | The AWS SDK client runs with `maxAttempts: 1`; the only retries are the port's two throttling retries, each charged (BR3.9) | Request-shape test asserts client configuration | NFR5, team Code Style (retries on billed calls) |
| NFR5.11 | The global pause is lifted only by a manual, recorded procedure. Default: no action; imports resume on the 1st of the next UTC month (BR8.9). If the product owner (the single responder) decides imports must resume earlier: (1) confirm the cause from the content-free metrics (`ImportsStarted` by `AccountAge`, observability NFR11.12) and a read-only query of the month's usage records run through the existing one-off ECS task mechanism; (2) decide a new cap for the rest of the month, which accepts spend above the 20 USD constraint C-F1 as a human-made override; (3) raise the cap through configuration and deploy (the 15 and 20 USD thresholds are configuration values whose defaults are BR8.8's and BR8.9's figures, so no rule changes), then clear `pausedAt` on that month's `MonthlyImportSpend` row with a reviewed one-off SQL update; (4) record the date, cause, new cap and who decided in the RAID log and the release notes. No new per-IP or signup-age limit is added now | Configuration test that the defaults are 15 and 20 USD; runbook entry reviewed at NFR design | review R-05, T8, BR8.9, C-F1 |

## Assumptions & Open Questions

1. **Resolved (review R-02), finding for the gate.** AWS's own documentation (Amazon Bedrock User Guide, "Data retention", https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html, read 2026-10-18) shows that Bedrock has an account-level, per-Region data-retention mode with the values `none`, `default`, `aws_review`, legacy `provider_data_share` and `inherit`, readable through the control-plane `GET /data-retention` (IAM `bedrock:GetAccountDataRetention`). New accounts start at `inherit`, which falls back to each model's own default, and under `default` AWS may retain data for abuse detection depending on the model ("Amazon Bedrock abuse detection" page). Because a readable setting exists, NFR4.2 now requires the deploy check to read it and block on anything other than `none`, which is BR9.5 as written; the earlier manual-confirmation fallback is withdrawn and no amendment to BR9.5 or BR9.6 is needed. Consequences to carry to the gate: (a) the account owner must set the mode to `none` by hand in us-east-1 and each Region the US profile routes to before the first release, since the account is almost certainly at `inherit` today [assumption: not read from the live account in this stage]; (b) under account mode `none`, a model that requires retention is refused by Bedrock with `ValidationException`, so BR9.6 is enforced by the service itself and surfaces at the trial; (c) the control plane exposes no per-model retention signal, so the per-model view is the trial's successful call under `none`. [orchestrator assumption, for the gate]
2. Two details of the AWS behaviour are not settled by the documentation and are handled conservatively: whether a cross-region inference request is governed by the source Region's mode or the destination Region's (the page says the setting governs requests in the Region where it is set and that retained data is stored in the destination Region), so NFR4.2 requires `none` in every Region of the profile; and whether `@aws-sdk/client-bedrock` exposes the `GET /data-retention` operation as a command, so NFR design either uses the SDK command or a SigV4-signed request from the same role. [assumption]
3. **Decided (review R-03).** The scheduled daily read-only check (NFR4.7) is now a requirement: detection within 24 hours, one content-free alert on the existing alarm topic. Residual: GitHub may delay a scheduled run, and a run that does not happen at all is not itself alerted (a failed run is reported by GitHub to the repository owner); a heartbeat is not added at this scale. [orchestrator assumption, for the gate]
4. **Decided (review R-04).** `Cache-Control: no-store` and `Pragma: no-cache` are set on every import-route response, not only the start response, because a single rule is easier to test than a list; only the `201` start response carries code values (NFR12.7, NFR12.17). [orchestrator assumption, for the gate]
5. The production alarm topic exists only when the stack is built for production (`isProd`); in other environments the 15 USD alert has nowhere to go and is logged as a content-free event instead. [assumption: acceptable while there is no real staging]
6. The 200,000-character runaway guard in NFR10.4 is set in this stage; it protects memory and is not a product limit. The 80,000-character model-input bound (NFR1.8) is the product limit that a text-dense 25-page guide can meet; it reuses `IMPORT_FILE_UNREADABLE` and its existing copy under BR1.6, so no contract or functional-rule change is made and BR1.5's 25-page ceiling stands (performance item 1). [orchestrator assumption, for the gate]
7. The production deploy runs with no staging environment, by your recorded override (C-O6); production is the first real environment these controls meet.
8. **Accepted risk (review R-05).** The global-pause denial of service in T8 is accepted at the current scale (about 400 imports a month, no observed abuse): no per-IP or signup-age limit is added now. The controls are the imports-per-new-account metric (`ImportsStarted` by `AccountAge`, observability NFR11.12) and the manual unpause procedure (NFR5.11). Revisit if the metric shows new accounts driving a large share of imports or if the pause is ever reached. [orchestrator assumption, for the gate]
9. **Decided (review R-06).** Detection is linear-time by lint rule and a 500 ms test on a 200,000-character adversarial fixture; for a PDF it runs inside the extraction worker, and for pasted text (at most 20,000 characters) on the request loop. Running pasted-text detection on the loop is a deliberate choice: a worker per paste would compete with PDF intakes for the 2 worker slots (NFR2.2) to protect against work bounded well under 50 ms. [orchestrator assumption, for the gate]
10. **Decided (review R-07).** Links, phone numbers and email addresses in model output are flagged for the host on the review page; U3 detects and presents them from the text it already receives, so the contract is unchanged. A server-side flag field in the contents response was considered and not chosen, to keep contract C1 frozen; NFR design for U3 must adopt the same pattern list. The host's review remains the final control. [orchestrator assumption, for the gate]
11. **Recorded decision, not a new one (review R-08).** Indefinite draft retention is the human's decision D-F8 (constraint C-T6, FR8.2): drafts are kept until saved, deleted, or the property or account is deleted. No expiry is added. The 30-day persistence of deleted drafts in backups is disclosed in the privacy policy (US9.1, NFR12.15). A stale-draft expiry would change D-F8 and is for the product owner to raise, not this stage. [orchestrator assumption, for the gate]
12. Node 20, the base image in `Dockerfile` (`node:20-slim`), reached end of life in April 2026 [assumption: date from the Node.js release schedule, not checked in this stage]. A new parser of untrusted input lands on an unsupported runtime; upgrading is outside this unit but should be scheduled.

## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Iteration:** 2
**Request Challenge:** review:7963f9a336b2ad9cc187ada74de1157b

All eight iteration-1 findings are repaired. The retention repair was checked against the live AWS "Data retention" page (account-level per-Region mode, `GET https://bedrock.<region>.amazonaws.com/data-retention`, `bedrock:GetAccountDataRetention` / `PutAccountDataRetention`, no per-model signal). The cost arithmetic holds (0.0485 USD per worst-case call; 440 calls about 21.33 USD). The repair introduced one gap design could get wrong (the roles the new checks depend on live outside the repo) and three smaller items. Several repairs are orchestrator assumptions the human must confirm at the gate: the 20,000 to 80,000 cap change, the T8 accepted risk, and indefinite draft retention.

### Findings

**R-01 (Major).** Location: NFR10.4; performance NFR1.8, NFR1.10.
Issue: Cap raised to 80,000 characters so a 25-page guide fits; over-cap text uses the existing `IMPORT_FILE_UNREADABLE`; the trial records lengths (NFR1.13).
Required action: None; see R-10.
Status: Resolved

**R-02 (Major).** Location: NFR4.2, NFR4.6, TS-10.
Issue: The check reads the account retention mode and blocks on anything but `none` in every routed Region, keeping BR9.5 as written.
Required action: None for the requirement; see R-09.
Status: Resolved

**R-03 (Major).** Location: T10, NFR4.7.
Issue: A daily read-only check bounds drift detection to 24 hours with a content-free alert; a skipped run not being alerted is disclosed.
Required action: None; see R-09.
Status: Resolved

**R-04 (Major).** Location: NFR12.7, NFR12.17.
Issue: `Cache-Control: no-store` and `Pragma: no-cache` on every import route; only the 201 start response carries a code; no proxy body logging; asserted by a scenario.
Required action: None.
Status: Resolved

**R-05 (Minor).** Location: T8, NFR5.11.
Issue: The denial of service is stated with a manual unpause procedure, as an orchestrator-proposed accepted risk.
Required action: Confirm at the gate; see R-12.
Status: Resolved

**R-06 (Minor).** Location: NFR10.11, NFR10.12.
Issue: Linear-time patterns enforced by lint and a worst-case test; PDF detection in the extraction worker; pasted text on the request loop.
Required action: None; see R-11.
Status: Resolved

**R-07 (Minor).** Location: NFR12.18, T2.
Issue: Links and contact strings in model output are flagged on the review page with content-free counts; host review remains the control.
Required action: None.
Status: Resolved

**R-08 (Minor).** Location: NFR12.19, NFR11.20.
Issue: Indefinite draft retention recorded as the human's decision D-F8; 30-day backup persistence disclosed.
Required action: None.
Status: Resolved

**R-09 (Major).** Location: NFR4.3, NFR4.6, NFR4.7; TS-10.
Issue: The deploy role is not defined in the repo (it comes from the `AWS_DEPLOY_ROLE_ARN` secret with an out-of-band `environment:production` trust); NFR4.7's new scheduled-check role has no owner, home or trust subject; a scheduled run has no `production` environment unless declared; CDK assertion tests cannot verify NFR4.3 for roles outside the template. Because the check fails closed, the first deploy blocks until these roles exist.
Required action: Add a one-time pre-release checklist item for the account owner (read-only role and trust subject, the two read actions, retention `none` in each Region, SNS publish scoped to the alarm topic), state where the roles are defined, and rewrite NFR4.3's verification for the roles actually assumed or make it a by-hand review.
Status: New

**R-10 (Minor).** Location: NFR1.8, NFR1.10, NFR10.4; questions Q3; rules BR1.5, BR1.6.
Issue: BR1.6 now has two thresholds (200,000 extracted, 80,000 redacted) recorded in neither a rule nor the contract's `inputCeiling`; a valid 25-page PDF over the cap gets "unreadable" copy contrary to AC4.1.1; Q3 still says 20,000 with no amendment note; the NFR12 numbering argument is not in traceability.
Required action: Write both limits into the design's rules with 80,000 as `inputCeiling`; carry the copy gap to the gate as a U3 item; add an amendment note to Q3.
Status: New

**R-11 (Minor).** Location: NFR10.11, NFR10.12.
Issue: Wall-clock bounds (500 ms, 50 ms) on CI runners are flaky, and the team has no flake policy.
Required action: Prove linearity by scaling (growth ratio on doubling inputs) or use a generous bound, keeping the lint rule as the primary control.
Status: New

**R-12 (Minor).** Location: NFR5.6, NFR5.7, T8.
Issue: At unverified prices the pause binds after about 412 worst-case calls, so about 83 accounts could exhaust a month, not "about 400 imports".
Required action: State the ~80-account figure in T8 and NFR5.7 and bring it to the gate with the trial's real prices.
Status: New
