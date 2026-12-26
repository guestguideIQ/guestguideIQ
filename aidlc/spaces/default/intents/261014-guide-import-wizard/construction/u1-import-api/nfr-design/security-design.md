# Security Design: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). This file turns the security requirements (`../nfr-requirements/security-requirements.md`: NFR3, NFR4, NFR5, NFR9, NFR10, NFR12) into design decisions, wearing the devsecops, compliance and AWS platform perspectives inline. Decisions carry `SD-n` identifiers. It also closes the requirements review's open findings R-09 (roles outside the repo) and R-10 (text limits and the "too long" reason), with R-11 closed in `performance-design.md` PD-3 and R-12 recorded in SD-15. This revision answers this stage's own review (iteration 1, `## Review` below): R-01 in SD-10, SD-12, SD-13 and the new SD-17; R-02 in SD-1 and SD-3; R-03 in SD-4 and `performance-design.md` PD-1; R-04 in the SD-12 checklist; R-05 in `scalability-design.md` SC-3 and SC-4; R-06 in SD-13.

The guiding rule throughout: content (guide text, codes, model input or output, file bytes) never leaves the request or the database row it belongs in, and every check that can drift without a pull request is read from the real account.

## Sources

- `nfr-design-questions.md` Q1, Q2, Q4 [Q1] [Q2] [Q4]
- `../nfr-requirements/security-requirements.md` (threats T1–T12, requirements, `## Review` R-09 to R-12), `tech-stack-decisions.md` TS-1 to TS-14
- `../functional-design/rules.md` BR1.x, BR2.x, BR3.x, BR6.7, BR6.9, BR8.x, BR9.x; `functional-spec.md` WF2, WF3, WF9, WF10
- Contract C1 `ErrorEnvelope` (details items: `reason` required, `field` optional) and C3 `bedrock` (`../../../inception/contract-design/contract-summary.md`)
- `inception/domain-design/components.md` (InfraU1, CiPipeline, AppRuntime), `decisions.md` ADR-004, ADR-005, ADR-009, ADR-011
- `aidlc/spaces/default/memory/team.md` Deployment (AI service credentials and logging; Checkov and bespoke IAM; security scanning; supply chain) and Code Style (AI boundary; upload boundary; error envelope)
- `guestguideiq-app` at `80ca393`: `.github/workflows/ci.yml` (deploy role from secret `AWS_DEPLOY_ROLE_ARN`, OIDC, `environment: production` as a label; Checkov `skip_check` includes CKV_AWS_107–111 and 60–63; `pip install semgrep` unpinned at lines 164 and 263); `infra/lib/backend-api-stack.ts` (production refuses to synthesize without `certificateArn`, lines 131–137; alarm topic production-only, encrypted with `alias/aws/sns`, lines 678–688; no budget resource in the stack); `src/lib/logger.ts` (`LOG_REDACT_PATHS`); `src/chat/provider.ts` (port and Null adapter pattern)

## 1. Threat-to-design matrix

| Threat (requirements §1) | Design controls |
|---|---|
| T1 Malicious PDF | SD-3, SD-4 |
| T2 Prompt injection | SD-6 |
| T3 Code leakage to the model | SD-5, SD-11 |
| T4 Code or text in logs | SD-8 |
| T5 Code or text in error bodies | SD-8, SD-9 |
| T6 Code in a store or cache | SD-5, SD-7 |
| T7 Cross-owner access | SD-1 |
| T8 Spend abuse and global pause | SD-2, SD-15, SD-17 (alert delivery) |
| T9 AI permission over-grant | SD-10, SD-13 |
| T10 Retention or logging drift | SD-11, SD-12, SD-17 (alert delivery) |
| T11 Supply chain | SD-14 |
| T12 Detection stalls the server | SD-4, `performance-design.md` PD-3 |

## 2. Authentication, authorisation and abuse bounds

**SD-1. Every import route sits behind the existing authentication and ownership guard, run before any body byte is read** (NFR12.1, NFR12.2; review R-02). The import routes are registered as one Fastify plugin with `onRequest: [authenticate, requireOwnership]` applied at plugin level, so a route added later cannot forget it. `onRequest` runs before Fastify reads or parses the body: the JWT comes from the `Authorization` header and the property id from the URL path parameters, which are both available at that point, so an unauthenticated or non-owning caller is answered without the task buffering or parsing anything it sent (not `preHandler`, which runs after parsing, and not `preParsing`, which would still accept the stream into the parser pipeline). Another owner's property answers `403 FORBIDDEN` with the generic body and nothing about the import (contract decision R-01). Verification: one scenario per route without a token (401) and with a second owner (403), plus the unparsed-refusal scenario of SD-3.

**SD-2. Abuse bounds live in the database, not in process memory** (NFR12.3). One import per property (unique index on `propertyId`, BR1.13); 5 counted imports per account per UTC month by the atomic check-and-reserve on the account-month counter (BR8.3); the spend pause (SD-15). The existing per-process `RATE_LIMITED` limiter still runs on import routes but is not relied on (codekb TD-34). Verification: the "two starts at 4 of 5" scenario, plus a `*.pg.test.ts` case against the CI PostgreSQL service proving exactly one start wins under real row locks.

## 3. Upload and PDF handling

**SD-3. One upload boundary on one route, and a small limit for every JSON body** (NFR10.2, NFR10.3, NFR10.10, NFR12.8, NFR3.3; review R-02). Two body limits apply inside the import plugin, and the large one is reachable only by multipart:

| Body | Where | Limit | How it is enforced |
|---|---|---|---|
| `multipart/form-data` (the PDF) | `POST /import` only | 10,485,760 bytes of file plus 65,536 bytes of framing (10,551,296 in total) | `@fastify/multipart` registered for this route only, with `limits: { files: 1, fileSize: 10_485_760, fields: 4, fieldSize: 1024, parts: 5 }`, plus a byte counter on the raw request stream that refuses at 10,551,297 |
| `application/json` (pasted text on `POST /import`, and every other import route) | every import route | 65,536 bytes | the plugin removes the inherited JSON parser and re-registers it with `addContentTypeParser('application/json', { parseAs: 'string', bodyLimit: 65_536 }, …)`, so the route-level limit never governs JSON |

Pasted text is at most 20,000 characters (`IMPORT_TEXT_TOO_LONG`), which fits in 64 KB even at 3 bytes a character. The start route's own `bodyLimit` is set to the multipart total, and only the multipart parser can consume up to it; Fastify's global 1 MB limit is unchanged for every other route in the app. Any content type other than these two answers `415` before reading the body. A JSON body over 65,536 bytes answers `413` with the import's generic `VALIDATION_ERROR` body [assumption: the exact code for an over-limit JSON body follows the existing `FST_ERR_CTP_BODY_TOO_LARGE` mapping in `src/app.ts`, confirmed at code generation].

Because authentication and ownership run in `onRequest` (SD-1), no body of any size is read for a caller who fails them. **Unparsed-refusal scenario** (added in this stage): through Supertest against the real app, (a) a 1 MB JSON body to `POST /import` with no token answers `401`; (b) the same body with a second owner's token answers `403`; (c) the same body with the owner's token answers `413`; (d) a 10 MB multipart body with no token answers `401`. In (a), (b) and (d) a spy on the JSON parser and on the multipart handler records zero invocations, and the import store and usage doubles record no call; in (c) the JSON parser is refused at the limit without the handler running.

The file stream is read into memory with an explicit byte counter (refuse at 10,485,761); `attachFieldsToBody` and every temporary-file helper are not used, so nothing touches disk. The type is decided by the first five bytes (`%PDF-`), never the declared type or name; an empty part is refused. The plugin's `FST_*` errors are caught in the route's error mapper and turned into `IMPORT_FILE_TOO_LARGE`, `IMPORT_FILE_NOT_PDF`, `IMPORT_FILE_EMPTY` or `VALIDATION_ERROR` with the import's own generic messages. The full upload scenario set of NFR10.10 runs through Supertest against the real app.

**SD-4. PDF.js in a sandboxed, time- and memory-bounded worker** (NFR10.1, NFR10.4–NFR10.7, NFR10.9, NFR10.12, T1, T12). Design of the extraction worker (TS-2, TS-3):

- Library: `pdfjs-dist` legacy Node build, at or above 4.2.67, pinned by the lockfile and entered in the dependency-scan triage policy with the product owner as owner.
- Load options: `isEvalSupported: false`, `enableXfa: false`, `disableFontFace: true`, `useSystemFonts: false`, `stopAtErrors: true`, no worker-of-its-own (`GlobalWorkerOptions` unused in Node), no `standardFontDataUrl`, no `cMapUrl` fetches from the network.
- Refusals, in order: encrypted (password exception) → `IMPORT_FILE_ENCRYPTED`; `numPages > 25`, read before any page text → `IMPORT_FILE_TOO_MANY_PAGES`; any JavaScript action, embedded file (attachments) or XFA form detected from the document catalogue → `IMPORT_FILE_UNREADABLE`; corrupt or parser error → `IMPORT_FILE_UNREADABLE`; running text over 200,000 characters (DR-T1) → `IMPORT_FILE_UNREADABLE` with reason `TEXT_TOO_LONG`.
- Bounds: heap 256 MB (`resourceLimits`); wall-clock at most 20 s and never more than the intake time left less a 1 s margin (`performance-design.md` PD-1), enforced by the parent with `worker.terminate()`; no worker is created when under 2 s of intake time remain; a heap overrun ends the worker with `ERR_WORKER_OUT_OF_MEMORY`, mapped to `IMPORT_FILE_UNREADABLE`. Whatever the outcome the parent drops its reference to the buffer and the worker.
- Detection for PDFs runs inside the same worker (NFR10.12); the parent receives only the redacted text, the token map and the detected values destined for the `201` body.
- Messages from the worker to the parent are a closed discriminated union (`ok` or `refused` with a code); no string from PDF.js crosses the boundary (NFR10.8).

## 4. Codes, model input and model output

**SD-5. Redact before anything is stored or sent, enforced by type** (NFR12.6, NFR12.7, T3, T6). Detection and removal is the pure `CodeRedaction` module. It returns a branded type, `RedactedText` (`string & { readonly __brand: 'RedactedText' }`), whose only constructor is that module; the `GuideReader` port and `ImportStore`'s text field accept only `RedactedText`, so passing raw text does not compile (a type-level test with `// @ts-expect-error` pins this). Code values exist only in the intake request's memory, the `201` response body and the save request; they are never in a store, a log, an error or another response. Verification: the fake reader records its exact payload and the canary scenario asserts every canary code is absent from it, from every repository double's inputs, from every captured log line, and from every import-route response body except the `201` start response.

**SD-6. The model is a narrow port with untrusted output** (NFR12.4, NFR12.5, NFR12.18, NFR9.1–NFR9.5, T2).

- Port: `GuideReader.read(text: RedactedText, signal: AbortSignal): Promise<ReaderOutcome>` where the adapter returns `unknown` content plus usage; exactly one parser module validates it with one Ajv instance against the ReadingResult schema. Tool requests, refusals, `stopReason` `max_tokens`, empty or off-schema replies fail the attempt; nothing from them is stored. Unknown fields are ignored (contract C3). Section text is stored as plain text; the owner app renders it only through the no-raw-HTML rule.
- Adapters: `NullGuideReader` (default; answers `NOT_CONFIGURED` with no network call) and `BedrockGuideReader`, selected by `GUIDE_READER=bedrock` set only in the production task definition. CI jobs that run tests hold no AWS credentials (the `backend-api` job has only `contents: read` and `pull-requests: read`). The fake (`tests/doubles/fakeGuideReader.ts`) covers good, empty, truncated, off-schema, refusal, tool call, slow, throttled and the hidden-instruction guide.
- The reading-trial script lives outside `src/`, and an ESLint `no-restricted-imports` rule bars any `src/` file from importing it (NFR9.4).
- **Link and contact flagging, the pattern list fixed here for U1 and U3** (NFR12.18). One list, held in U1 as `src/guide-import/contactPatterns.ts` and copied by U3, defined by these semantics and pinned by a shared table of positive and negative examples that both units' tests use:

| Kind | Matches | Does not match |
|---|---|---|
| `url` | `http://` or `https://` followed by non-space characters; a bare host of two or more dot-separated labels ending in a 2–24 letter top-level label, optionally followed by `/` and non-space characters (`example.com/x`, `www.site.co.uk`) | a version number (`v1.2.3`), a time (`10.30`), a decimal price |
| `email` | a local part of letters, digits and `._%+-`, then `@`, then a host as above | `@handle` with no host, a lone `@` |
| `phone` | 7 to 15 digits in total, optionally led by `+`, with digits separated by at most one space, dot, hyphen or parenthesis at a time | a run of fewer than 7 digits, a date such as `2026-10-19`, a token placeholder |

  The concrete regular expressions are written at code generation, must pass the linear-time lint rule (TS-14) and the growth-ratio test (`performance-design.md` PD-3), and each match is counted as `ModelOutputContactsFlagged` by `Kind` and `InSource` (whether the same string occurs in the redacted text sent). The strings themselves are never logged.

## 5. Transport, caching and error bodies

**SD-7. HTTPS only, and nothing cached** (NFR12.14, NFR12.17). Production already refuses to synthesize without a certificate (stack lines 131–137) and the ALB redirects HTTP to HTTPS when a certificate is set. An infrastructure assertion test pins, for the production stack, a 443 HTTPS listener and an 80 listener whose only action is a redirect. Every import-route response carries `Cache-Control: no-store` and `Pragma: no-cache`, set by one `onSend` hook in the import plugin. No WAF logging configuration, API gateway, CDN or body-logging resource is added; an assertion test checks that the template contains no `AWS::WAFv2::LoggingConfiguration`. Fastify's request serialisers log method, URL path, status and duration only (no body, no query string for import routes).

**SD-8. Content-free logs and errors** (NFR3.1–NFR3.6, NFR10.8, T4, T5).

- A typed import logger accepts only the BR9.1 fields (`reqId`, `importId`, `usageRecordId`, `attempt`, `callIndex`, `sizeBytes`, `pageCount`, `charCount`, `tokenCount`, `durationMs`, `inputTokens`, `outputTokens`, `stopReason`, `outcome`, `errorCode`) and the fixed event names of NFR3.7; it has no `err` or free-text parameter, so a call that passes one does not compile.
- Raw AWS SDK and parser errors are caught inside their adapters and mapped to content-free codes (`THROTTLED`, `TIMED_OUT`, `UNAVAILABLE`, `REFUSED`, `BAD_OUTPUT`, `NOT_CONFIGURED`); the global error handler only ever sees `AppError` subclasses from `src/lib/errors.ts` for import routes, and for those it logs `code`, status and sizes, never the error object.
- `LOG_REDACT_PATHS` gains `wifiPassword`, `*.wifiPassword`, `*.*.password`, `codesFound`, `*.codesFound`, `redactedText`, `*.redactedText` as a second layer (codekb TD-31).
- The canary scenario (BR9.4) runs on every pull request as a blocking test across success and every failure path, capturing every log line (including embedded-metric-format records) and every error body.

**SD-9. Telling the host a guide is too long: an additive contract change for U3** (Q2; review R-10). The refusals of DR-T1 and DR-T2 (`performance-design.md` PD-2) answer:

```json
{ "error": { "code": "IMPORT_FILE_UNREADABLE",
             "message": "The file could not be read.",
             "details": [ { "reason": "TEXT_TOO_LONG" } ] } }
```

This fits contract C1's existing `ErrorEnvelope` (a details item requires only `reason`), and the code and status are unchanged, so an owner app that ignores `details` still shows the existing "We couldn't open this PDF" copy. It is nevertheless a **contract addition**: a new documented `reason` value with its own copy, "This guide is too long for us to read in one go. Try pasting the main parts as text." It travels through the contract-delta chain (`docs/frontend-contract-delta.md`, `src/api/contract/errors.ts`, `PROVENANCE.md`) and must be picked up by U3 (owner app). No other refusal carries a `details` entry, and the reason never contains a number from the file (character counts stay in metrics only). The confirmed requirements answer of a 20,000-character model input is recorded as amended to 80,000 (DR-T2).

## 6. AI service access, settings checks and the roles they need

**SD-10. The task role's Bedrock grant** (NFR12.9, NFR4.3, NFR4.4, NFR4.5, T9). One non-secret, checked-in configuration module (`infra/config/bedrock.ts`) is the single source of the inference-profile ARN, the underlying foundation-model id and the list of Regions the US profile routes to. CDK builds from it one statement on the task role: `Effect: Allow`, `Action: ["bedrock:InvokeModel"]`, `Resource:` the profile ARN plus `arn:aws:bedrock:<region>::foundation-model/<model-id>` for each listed Region, no wildcard. No `InvokeModelWithResponseStream` (no streaming, TS-4), no Bedrock control-plane write. A second statement grants `sns:Publish` on the alarm topic ARN only (spend alert), and a third grants `kms:GenerateDataKey*` and `kms:Decrypt` on the alarm topic's customer-managed key ARN only (SD-17), without which a publish to the encrypted topic is refused. The service reads the profile ARN from the task's environment, written by CDK from the same module, so code never holds it (NFR4.4). Changing the module is the "model or profile change" of NFR4.5 and re-runs the assertions, the budget filter, the settings check's Region list and the trial in the same pull request.

**SD-11. One settings-check script, run at deploy and daily** (NFR4.1, NFR4.2, NFR4.6, NFR4.7, NFR3.12, T10; TS-10).

- A standalone Node script under `scripts/`, never imported by the service, with its decision logic in a pure function tested by Vitest against a stubbed client.
- For us-east-1 and every Region in `infra/config/bedrock.ts`: read `GetModelInvocationLoggingConfiguration` (fail if any delivery destination is configured) and the account data-retention mode (`GET https://bedrock.<region>.amazonaws.com/data-retention`, IAM `bedrock:GetAccountDataRetention`; fail on anything but exactly `none`, including `inherit` and `default`). Reading logging in every routed Region, not only us-east-1, is a conservative widening of NFR4.1 at no cost. Any unreadable response or missing Region fails.
- The retention read uses an `@aws-sdk/client-bedrock` command if the pinned version exposes one; otherwise a SigV4-signed request (`@smithy/signature-v4`, already in the SDK's dependency tree) with the same credentials. Never a Bedrock API key.
- Output: pass or fail lines naming the setting and Region and, for retention, the mode name only.
- Deploy: the production job runs it after credentials are configured and before `cdk deploy`, and again after rollout; either failure fails the job (a post-rollout failure points to the rollback runbook).
- Daily: a new workflow `.github/workflows/bedrock-settings-check.yml`, `on: schedule` (once a day) and `workflow_dispatch`, gated `if: github.ref_name == github.event.repository.default_branch`, with `permissions: { id-token: write, contents: read }`, no `environment`, SHA-pinned actions, assuming the scheduled-check role (SD-12). On failure it publishes one message to the alarm topic, `"Bedrock settings check failed: <setting> in <region>"`, and fails the run.

**SD-12. Where each role lives, and the one-time pre-release checklist** (Q1; review R-09; NFR4.3, NFR4.6, NFR4.7).

| Role | Defined where | Permissions | Trust | Verified by |
|---|---|---|---|---|
| ECS task role | Infrastructure code (`BackendApiStack`) | SD-10's three statements | ECS tasks | CDK assertion test |
| Scheduled-check role (`BedrockSettingsCheckRole`, new) | Infrastructure code, production stack only (beside the alarm topic it publishes to) | `bedrock:GetModelInvocationLoggingConfiguration` and `bedrock:GetAccountDataRetention` with `Resource: "*"` restricted by an `aws:RequestedRegion` condition to the configured Region list; `sns:Publish` on the alarm topic ARN; `kms:GenerateDataKey*` and `kms:Decrypt` on the alarm topic's key ARN only (SD-17) | The account's existing GitHub OIDC provider, imported by ARN; `aud` = `sts.amazonaws.com`; `sub` = `repo:sripradeep/guestguideiq-app:ref:refs/heads/main` exactly | CDK assertion test pinning actions, condition, topic ARN and trust condition; its ARN is a stack output |
| Deploy role (existing) | Outside the repository (secret `AWS_DEPLOY_ROLE_ARN`, trust on `environment:production`) | Gains, by hand, the same two read actions with the same Region condition, and nothing else on Bedrock | Unchanged | By-hand review in the checklist (an assertion test cannot see it) |

The `Resource: "*"` on the two read actions is because those control-plane reads are not resource-scoped [assumption: confirm in the IAM Service Authorization Reference at code generation, and use ARNs if they are]; the Region condition and the read-only action list are what bound it. NFR12.9's no-wildcard rule is about the task role's invoke grant and is kept exactly.

**One-time pre-release checklist for the account owner** (carried out by hand; review R-04). The items are in the order they can be done. Items 1–5 come before the first deploy of the import release: items 1–3 are what the deploy-time settings check enforces, so the deploy fails closed until they are done, and items 4–5 are needed by the reading trial, which itself comes before that deploy. Items 6–9 need the deployed stack (a stack output, the new key and topic configuration) and follow the first deploy; imports are not announced to hosts until item 9 is recorded.

*Before the first deploy*

1. In the Bedrock console or with an administrator identity, set the account data-retention mode to `none` in us-east-1 and in every Region listed in `infra/config/bedrock.ts`; confirm model-invocation logging is off in each.
2. Add to the existing deploy role a policy allowing only `bedrock:GetModelInvocationLoggingConfiguration` and `bedrock:GetAccountDataRetention`, conditioned on `aws:RequestedRegion` in that list.
3. Review the deploy role and confirm it holds no `bedrock:Put*`, `bedrock-mantle:Put*` or other Bedrock write, and no `bedrock:InvokeModel*` (NFR4.3, by hand).
4. Enable model access for the chosen Claude Haiku model in us-east-1 and in every Region listed in `infra/config/bedrock.ts` (a cross-Region inference profile can route a call to any of them, and a Region without access fails that call). For an Anthropic model this includes submitting Anthropic's first-time-use form (use-case details) for the account; confirm in each Region that access shows as granted, not pending. [assumption: the console's model-access flow and the first-use form are confirmed against the account at the trial; the trial's first call is the end-to-end proof]
5. Read the Bedrock quotas that apply to the US inference profile for that model in Service Quotas (tokens per minute and requests per minute for cross-Region inference, read in us-east-1, the Region the service calls from) and record them. The need at full reading bulkheads is 12 concurrent calls (2 per task at 6 tasks), each of up to about 28,000 input tokens plus 4,096 output tokens, so about 390,000 tokens a minute if all 12 start within one minute; at the projected load the need is under one call a minute. If the token quota is below the full-bulkhead figure, either request an increase or record that bursts above it end as `THROTTLED` after RL-1's retries, which is acceptable at the projected load. [assumption: whether Bedrock counts `maxTokens` or actual output tokens against the quota at request time is read from the quota page at this step]

*After the first deploy*

6. Copy the `BedrockSettingsCheckRoleArn` output into a repository secret `AWS_SETTINGS_CHECK_ROLE_ARN`, then run the daily workflow once by hand and confirm it passes.
7. Confirm the alarm topic's subscriptions: in the SNS console both email subscriptions show `Confirmed` (not `PendingConfirmation`; re-send and confirm if not), and the AWS budget's two notifications list the alarm topic as their subscriber with no error shown on the budget.
8. Confirm the alarm topic actually delivers now that it uses the customer-managed key (SD-17): trigger one existing alarm and one import alarm with `aws cloudwatch set-alarm-state`, and publish one test message with the scheduled-check role; all three emails must arrive. If an alarm email does not arrive, check the key policy's `cloudwatch.amazonaws.com` statement and the alarm's history for a KMS error before release.
9. Record the date, who did it, the Region list, the quota figures of item 5 and the result of item 8 in the release notes.

**SD-13. Infrastructure assertion tests as a blocking CI step** (NFR12.10, NFR12.13, NFR12.14, NFR5.4; TS-9). `infra/` gains Vitest with `aws-cdk-lib/assertions`, run as a blocking step in the `backend-api` job after `cdk synth`. The tests synthesize the production stack and pin: the task-role Bedrock statement exactly (actions and resources, no `*`); the absence of `InvokeModelWithResponseStream` and any Bedrock `Put*` anywhere in the template; the scheduled-check role's actions, Region condition, topic and trust; on both the task role and the scheduled-check role, the `kms:GenerateDataKey*` and `kms:Decrypt` statement with the alarm key's ARN as its only resource; the alarm key itself (SD-17: rotation on, key policy statements for `cloudwatch.amazonaws.com` and `budgets.amazonaws.com` limited to `kms:GenerateDataKey*` and `kms:Decrypt` with the `aws:SourceAccount` condition, the account root for administration, and no other principal); the alarm topic's `KmsMasterKeyId` referencing that key and not `alias/aws/sns`; the topic policy's `budgets.amazonaws.com` publish statement; the AWS budget (filter on the chosen model's billing lines, 20 USD, notifications at 75% actual and 100% forecast to the alarm topic); the HTTPS listener and redirect; and that the template adds no `AWS::S3::Bucket`, `AWS::SQS::Queue`, `AWS::DynamoDB::Table` or `AWS::RDS::DBInstance` beyond the existing database. The Checkov skip list is left as it is; these tests are the examination it skips.

**Synthesizing the production stack in CI without AWS values** (review R-06). The production stack refuses to synthesize without `certificateArn` (stack lines 131–137), the scheduled-check role needs the GitHub OIDC provider ARN, and the `backend-api` job holds no AWS credentials or account values. The tests therefore synthesize with fixed, non-secret dummy values held in one checked-in module, `infra/config/synthDummies.ts`:

| Value | Dummy |
|---|---|
| Account | `111111111111` |
| Region | `us-east-1` |
| `certificateArn` | `arn:aws:acm:us-east-1:111111111111:certificate/00000000-0000-0000-0000-000000000000` |
| GitHub OIDC provider ARN | `arn:aws:iam::111111111111:oidc-provider/token.actions.githubusercontent.com` |

The tests construct the stack directly with an explicit `env` and these context values; no lookup (`fromLookup`, `Vpc.fromLookup` and the like) runs in the production stack's test path, so synthesis never needs credentials [assumption: the existing stack performs no context lookup for production; if code generation finds one, its cached value is supplied the same way and recorded in `cdk.context.json` with dummy values only in the test path]. The dummy values are not secrets: they name no real account or resource and gitleaks treats them as such.

Guard against deploying them: the CDK app entry point (`infra/bin/`), which is what `cdk synth` and `cdk deploy` run, imports the same module and throws before constructing any stack when the resolved account, `certificateArn` or OIDC provider ARN equals any dummy value, naming the value's key and never the value. A test calls that guard with each dummy and expects it to throw. As a second layer, CDK itself refuses to deploy a stack whose `env.account` differs from the credentials' account, so a dummy account cannot reach the real account even if the guard were removed.

**SD-17. The alarm topic moves to a customer-managed key** (review R-01; NFR5.4, NFR5.9, NFR5.10, NFR11.13, NFR4.8). The existing `ObservabilityAlarmTopic` is encrypted with the AWS-managed key `alias/aws/sns` (stack lines 678–688). That key's policy cannot be edited and does not let AWS service principals use it, so CloudWatch alarms and AWS Budgets cannot publish to the topic. InfraU1 therefore adds one customer-managed KMS key in the production stack (alias `alias/guestguideiq-alarm-topic`, rotation on, removal policy retain) and sets it as the topic's `masterKey`:

- Key policy: the account root (`arn:aws:iam::<account>:root`) for administration, which lets IAM policies in the account grant use of the key; `cloudwatch.amazonaws.com` and `budgets.amazonaws.com` allowed `kms:GenerateDataKey*` and `kms:Decrypt`, each conditioned on `aws:SourceAccount` equal to the account; no other principal.
- Topic policy: a statement allowing `budgets.amazonaws.com` to `sns:Publish` to the topic, conditioned on `aws:SourceAccount`, which AWS Budgets needs to deliver to SNS. CloudWatch alarms in the same account need no topic-policy statement.
- Identity policies: the task role (SD-10) and the scheduled-check role (SD-12) each gain `kms:GenerateDataKey*` and `kms:Decrypt` with the key's ARN as the only resource, beside their topic-scoped `sns:Publish`. The deploy role is not involved.
- Changing a topic's key is an in-place update: the topic keeps its ARN and its two email subscriptions, so the alarms' actions and the confirmations survive [assumption: CloudFormation updates `KmsMasterKeyId` on `AWS::SNS::Topic` without replacement; confirmed when the change set is reviewed at the first deploy].
- The key costs about 1 USD a month plus requests, which is negligible at this volume.

Pinned by the assertion tests (SD-13) and confirmed in the real account by checklist items 7 and 8.

**Finding for the gate (pre-existing defect).** Because CloudWatch cannot use the AWS-managed key, the six existing production alarms (stack lines 678–806) have probably never been able to send an email since the topic was created: each alarm would change state on its own, but its notification would fail with a KMS error that nobody sees. This change fixes them as well as the new import alarms and the budget. It is stated as "probably" because the alarms' action history has not been read in this stage; checklist item 8 triggers an existing alarm deliberately to prove delivery after the change, and the responder may wish to read the existing alarms' history for failed actions before then.

## 7. Supply chain and static analysis

**SD-14. Pinned scanners and type-aware lint on the new module** (NFR12.11, NFR12.12, NFR10.9, T11). Semgrep in both backend jobs runs as `pip install semgrep==<exact version>` (or the `semgrep/semgrep` container pinned by digest) instead of the unpinned install. The import module directory gets a scoped ESLint override with the type-checked parser config: `@typescript-eslint/no-unsafe-assignment`, `no-unsafe-member-access`, `no-unsafe-call`, `no-unsafe-return`, `no-unsafe-argument` and `no-explicit-any` as errors, plus the `eslint-plugin-regexp` rules of TS-14. New runtime dependencies (`pdfjs-dist`, `@fastify/multipart`, `@aws-sdk/client-bedrock-runtime`, the settings script's client) pass the existing blocking `npm audit --audit-level=high` and gitleaks; `pdfjs-dist` is entered in the triage policy with an owner.

## 8. Spend controls

**SD-15. Charge before send, alert once, pause, and a manual unpause** (NFR5.1–NFR5.5, NFR5.11; Q4; review R-12). Each call's worst-case charge is written inside the gate transaction that proves the attempt current and settled once with reported usage (BR8.6, BR8.7). The 15 USD alert is claimed atomically on the month's spend row and published once by the claimant (BR8.8); the 20 USD pause claim stops starts and retries until the 1st of the next UTC month (BR8.9). Both thresholds are configuration values defaulting to 15 and 20, pinned by a configuration test. The SDK client runs with `maxAttempts: 1`; the port's two throttle retries are the only retries and each is charged. The AWS budget (SD-13) is the billing backstop. The unpause procedure of NFR5.11 is adopted as a runbook entry, unchanged: no action by default; otherwise confirm the cause from `ImportsStarted` by `AccountAge`, decide a new cap as a recorded human override of C-F1, raise it through configuration and clear `pausedAt` with a reviewed one-off SQL update through the existing one-off ECS task, and record it.

Recorded for the gate (Q4, accepted): at the assumed worst-case price of 0.0485 USD a call, the pause binds after about 412 calls, so about 80 accounts each using all 5 imports could reach it in a month; the 15 USD alert comes first. Real prices and typical costs from the reading trial are recorded and these thresholds revisited then.

## 9. Data at rest, residency and retention

**SD-16. No new store; US only; indefinite drafts by decision** (NFR12.13, NFR12.15, NFR12.16, NFR12.19). Import rows live in the existing encrypted, private RDS instance; nothing new is added (asserted by SD-13). The start request requires `inUnitedStates: true` (BR1.11) and the reader invokes only the US inference profile. Drafts are kept with no expiry by the human's decision D-F8; deleted drafts persist in automated backups for up to 30 days. The privacy policy and upload screen disclosure of NFR12.15 is a release-checklist item owned by U3/U4.

## Assumptions & Open Questions

1. The Regions the US Claude Haiku inference profile routes to are taken to be us-east-1, us-east-2 and us-west-2 until the trial reads them from `GetInferenceProfile`; whatever it returns is written into `infra/config/bedrock.ts` and drives the grant, the settings check and checklist item 1. [assumption]
2. The account's GitHub OIDC provider already exists (the deploy job uses it); the scheduled-check role imports it by ARN passed as stack context rather than creating a second provider. The real ARN is supplied as context by the deploy job; tests use the dummy of SD-13, which the app entry point refuses for deploy. [assumption: provider ARN to be read from the account at code generation]
3. **Closed in this revision (review R-01): the alarm topic moves to a customer-managed key (SD-17).** CloudWatch alarms and AWS Budgets cannot use the AWS-managed SNS key. The finding that the six existing alarms have probably never delivered an email is stated in SD-17 for the gate. The task role and the scheduled-check role gain `kms:GenerateDataKey*` and `kms:Decrypt` on that key only (SD-10, SD-12), pinned by the assertion tests (SD-13); checklist item 8 remains the confirmation in the real account. [orchestrator assumption, for the gate]
4. Whether `@aws-sdk/client-bedrock` exposes the data-retention read as a command is settled at code generation (SD-11 covers both paths). [assumption]
5. A scheduled run that GitHub delays or skips is not itself alerted (requirements item 3); accepted at this scale.
6. The `TEXT_TOO_LONG` detail (SD-9) is a contract addition U3 must adopt; until U3 ships it, hosts see the existing "couldn't open this PDF" copy, which is still correct, only less specific.
7. Node 20 is past end of life [assumption, from requirements item 12]; PDF.js 4.x runs on it, but a runtime upgrade should be scheduled outside this unit.
8. **R-02 (authentication before the body is read).** Authentication and ownership move from `preHandler` to `onRequest` at plugin level (SD-1); the 10,551,296-byte limit applies only to the multipart parser on the start route; JSON bodies on every import route are limited to 65,536 bytes (SD-3); the unparsed-refusal scenario is added. [orchestrator assumption, for the gate]
9. **R-04 (checklist order and additions).** The checklist is reordered so that the deploy-gating items (1–3) and the trial's needs (model access including Anthropic's first-use form in every routed Region, item 4; the profile's token and request quotas, item 5) come before the first deploy, and the items that need the deployed stack (role secret, subscription confirmation, delivery test, record; items 6–9) follow it. The old item 4 is now item 6 and the old item 5 is now item 8. [orchestrator assumption, for the gate]
10. **R-06 (test synthesis).** The assertion tests synthesize the production stack with the fixed, non-secret dummy context of SD-13 (account `111111111111`, `us-east-1`, a dummy certificate ARN and OIDC provider ARN); the CDK app entry point refuses those values, so `cdk synth` and `cdk deploy` cannot use them. [orchestrator assumption, for the gate]
11. The key-policy shape of SD-17 (service principals limited to `kms:GenerateDataKey*` and `kms:Decrypt` with an `aws:SourceAccount` condition, the account root for administration) follows the documented pattern for CloudWatch and AWS Budgets publishing to an encrypted topic [assumption: re-read against the SNS and Budgets documentation at code generation].

## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Iteration:** 2
**Request Challenge:** review:4f185ca74e7612908a1c9f4489cc218d

All six iteration-1 findings are resolved: the SD-17 key and topic design, `onRequest` authentication, the intake-deadline worker timeout, the reordered checklist, the reconciled SC-4 figures and the dummy-context synthesis. The repair introduced one Major and three Minor problems. The Major (SD-3's claim that the start route's `bodyLimit` never governs JSON is false in the installed Fastify 5.12.5) is within the READY threshold but must be fixed in the code-generation plan, or unparsed-refusal scenario (c) fails. The KMS key policy, in-place key change and plugin-level `onRequest` hooks check out; SD-17 assumption 11 (SNS and Budgets documentation) stays open for code generation.

### Findings

**R-01 (Major).** Location: SD-10, SD-12, SD-13, SD-17.
Issue: Customer-managed key with a policy for CloudWatch and Budgets scoped by `aws:SourceAccount`; Budgets publish on the topic policy; key-scoped KMS on both roles; assertions pin it; `KmsMasterKeyId` changes in place, keeping the ARN and subscriptions; checklist item 8 proves delivery.
Required action: None.
Status: Resolved

**R-02 (Major).** Location: SD-1; SD-3.
Issue: Authentication and ownership run in plugin-level `onRequest`; the unparsed-refusal scenario exists. The 64 KB JSON limit is not actually enforced; see R-07.
Required action: None here; tracked as R-07.
Status: Resolved

**R-03 (Minor).** Location: PD-1; SC-2; RL-6.
Issue: Worker timeout is min(20 s, remaining intake minus 1 s); refusal as `BUSY` under 2 s; slot wait bounded the same way; scenario arithmetic checks out.
Required action: None.
Status: Resolved

**R-04 (Minor).** Location: SD-12 checklist.
Issue: Items 1–5 precede the first deploy and 6–9 follow; model access, the first-use form, quotas, subscription confirmation and the delivery test are covered.
Required action: None.
Status: Resolved

**R-05 (Minor).** Location: SC-3; SC-4; RL-10.
Issue: Average and burst figures reconcile with capacity; a reading refused at the 150 s gate is written `failed` / `TIMED_OUT` at once, conditional on attempt identity.
Required action: None.
Status: Resolved

**R-06 (Minor).** Location: SD-13; Assumptions 2 and 10.
Issue: Fixed dummy context and an app-entry guard exist; part rests on a false premise, see R-09 and R-10.
Required action: None beyond R-09 and R-10.
Status: Resolved

**R-07 (Major).** Location: SD-3 `application/json` row and "The start route's own `bodyLimit` is set to the multipart total"; Assumptions 8; `logical-components.md` line 17.
Issue: In Fastify 5.12.5 a route `bodyLimit` overrides the JSON parser's own limit (`content-type-parser.js` line 247, `route.js` line 381), so a 10 MB pasted-text JSON body would be parsed, contradicting NFR10.3 and failing scenario (c); multipart does not use `rawBody`, so the route limit adds nothing for it.
Required action: Set no `bodyLimit` on the start route; rely on the multipart limits and stream counter, with the JSON parser's 65,536; correct SD-3, Assumption 8 and `logical-components.md`; keep scenario (c).
Status: New

**R-08 (Minor).** Location: SD-3 content types and 413 mapping; `src/app.ts` `registerErrorHandler`.
Issue: Fastify's default `text/plain` parser remains (read under 1 MB, not 415); multipart registered in the plugin applies to every import route; the app handler returns `FST_ERR_CTP_BODY_TOO_LARGE` and logs `{ err }`, against SD-3 and SD-8.
Required action: `removeAllContentTypeParsers` in the plugin; nest the start route with multipart; give the import plugin its own `setErrorHandler` mapping `FST_ERR_CTP_*` and JSON-parse failures to generic bodies without logging the error object or message.
Status: New

**R-09 (Minor).** Location: SD-13 CI synthesis assumption.
Issue: `BackendApiStack` creates `ec2.Vpc(..., maxAzs: 2)`, which uses the availability-zones context lookup; `cdk.context.json` caches it only for the real account, so synthesis with the dummy account fails in CI.
Required action: Pass `availability-zones:account=111111111111:region=us-east-1` as App context in the test path only (or set explicit `availabilityZones`), and test that synthesis makes no lookup.
Status: New

**R-10 (Minor).** Location: SD-11 daily workflow; Assumptions 2; SD-13 guard.
Issue: The OIDC provider ARN is "supplied as context by the deploy job" but `ci.yml` passes none, and a missing value's behaviour is unstated; the daily workflow's alarm topic ARN has no stated source.
Required action: Derive the provider ARN from the stack account or throw at synth when missing; name where the daily workflow reads the topic ARN.
Status: New
