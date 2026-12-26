# Logical Components: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). This file maps the NFR patterns of this stage onto logical components: where each service boundary sits, which failures stay inside which domain, how far each failure can reach, how components are isolated and which resources they share. It bridges to infrastructure design, which places these components on concrete AWS resources. Component names reuse the domain-design catalogue (`../../../inception/domain-design/components.md`); entries tagged *(logical)* are runtime pieces introduced by this stage inside those components, not new catalogue components.

## Sources

- `nfr-design-questions.md` Q1, Q5, Q6 [Q5]
- `inception/domain-design/components.md` (GuideImport, ImportIntake, CodeRedaction, GuideReader, ImportReadingRunner, ImportStore, ImportUsage, ImportSave, ReadingTrial, AppRuntime, InfraU1, CiPipeline) and `decisions.md` ADR-001, ADR-004, ADR-009
- This stage: `performance-design.md`, `security-design.md`, `scalability-design.md`, `reliability-design.md`, `observability-design.md`
- `guestguideiq-app` at `80ca393`: `infra/lib/backend-api-stack.ts`, `.github/workflows/ci.yml`, `src/server.ts`, `src/app.ts`

## 1. Component inventory

| Component | Kind | Runs where | NFR patterns applied here | Design refs |
|---|---|---|---|---|
| GuideImport (routes) | in-process module | every public task's request loop | auth and ownership guard in `onRequest` at plugin level, before any body is read; 64 KB JSON limit on every import route; `no-store` headers; error mapping to content-free codes; request metrics | SD-1, SD-3, SD-7, SD-8, OB-2 |
| ImportIntake | in-process module | request loop (orchestration) | 30 s intake deadline through commit; multipart limit (10 MB plus 64 KB framing) on the start route's multipart parser only | PD-1, PD-2, RL-6, SD-3 |
| ExtractionWorkerPool *(logical)* | per-task semaphore of 2 plus short-lived `worker_threads` workers | inside each public task | bulkhead with a deadline-bounded wait; 256 MB heap; kill at min(20 s, intake time left − 1 s); no worker under 2 s left; PDF.js sandbox options; detection inside the worker | SC-2, SD-4, PD-1 |
| CodeRedaction | pure module | in the worker (PDF) or on the request loop (pasted text) | linear-time patterns; branded `RedactedText` | PD-3, SD-5 |
| GuideReader port, Null and Bedrock adapters | in-process adapter | inside the reading runner | 120 s abort; SDK retries off; request shape fixed; output untrusted | RL-2, SD-6, PD-6 |
| ImportReadingRunner and ReadingBulkhead *(logical)* | in-process background work with a per-task semaphore of 2 and FIFO | inside the task that accepted the start or retry | throttle retry policy; attempt identity; abort on `SIGTERM`; queue-time guard that ends a too-late reading at once as `TIMED_OUT` | RL-1, RL-8, RL-10, SC-3 |
| ImportStore, ImportUsage | repositories over PostgreSQL, with in-memory doubles | request loop and runner | interactive transactions 5 s / 15 s; lock order; deadlock retry once; charge before send | RL-3, RL-4, RL-7, SD-15 |
| ImportSave | transaction script | request loop | explicit `FOR UPDATE` on the guide row; one transaction | RL-5 |
| ImportTelemetry *(logical)* | typed log wrapper and EMF emitter | everywhere import code runs | allow-listed fields; closed dimension lists; `reqId` propagation | OB-1, OB-2, OB-3 |
| AppRuntime | composition root | process start | reader selected by config (Null default); `genReqId`; redaction paths | SD-6, SD-8, OB-3 |
| InfraU1 | CDK stack | AWS account | task-role grant; scheduled-check role; customer-managed key for the alarm topic and the KMS statements on both publishing roles; budget; import alarms and dashboard rows; assertion tests synthesized with dummy context, refused by the app entry point for deploy | SD-10, SD-12, SD-13, SD-17, OB-4, OB-5 |
| CiPipeline | GitHub Actions | GitHub runners | settings check before and after deploy; daily scheduled check; pinned semgrep; infra tests; `*.pg.test.ts` real-lock tests | SD-11, SD-14, RL-14 |
| ReadingTrial | operator script | operator's machine only | never in CI, never imported by the service | SD-6, PD-10 |

## 2. Service boundaries

The import is not a separate service. It is one area inside the existing public backend service (ADR-002), so its boundaries are process-internal plus three external ones:

| Boundary | Crosses | Contract | Guarded by |
|---|---|---|---|
| Owner app → GuideImport | HTTPS through the ALB | C1 (plus the `TEXT_TOO_LONG` detail, SD-9) | JWT authentication and ownership guard in `onRequest`, before the body is read; 64 KB JSON limit; 10 MB multipart only on the start route |
| Request loop → ExtractionWorker | thread boundary, structured-clone messages | closed `ok` / `refused` union; only redacted text, token map and detected values cross back | 256 MB heap, kill at min(20 s, intake time left − 1 s), 2 slots |
| ImportReadingRunner → Amazon Bedrock | AWS SDK over HTTPS from the task role | C3 | `RedactedText` type, IAM grant to named ARNs only, 120 s abort, 3-call cap, spend charge before send |
| Import code → PostgreSQL | Prisma | entities and rules of functional design | transaction limits, conditional writes, lock order |
| Workflows → Bedrock control plane, SNS | AWS SDK from OIDC roles | read-only settings; one alert message | Read-only actions, Region condition, topic-scoped publish, KMS use of the topic key only |
| CloudWatch alarms, AWS Budgets → alarm topic | AWS service principals | alarm and budget notifications | Customer-managed key policy limited to `kms:GenerateDataKey*` and `kms:Decrypt` for the two principals with `aws:SourceAccount`; topic policy for `budgets.amazonaws.com` (SD-17) |

## 3. Failure domains and blast radius

| Failure domain | What fails inside it | Stops at | Worst blast radius |
|---|---|---|---|
| One extraction worker | Parser exploit attempt, bomb, hang, crash | Worker termination; thread boundary; heap cap | One start request (refused); the task keeps serving |
| One reading attempt | Model throttling, timeout, refusal, bad output | Attempt marked `failed`; conditional writes | One host's import; they may retry |
| One task's import bulkheads | Both worker slots or both reading slots busy | Semaphores; intake deadline with a 2 s floor before a worker is created; queue-time guard | New PDF starts on that task wait and are refused as `BUSY` if under 2 s of their deadline remain; queued readings that reach the 150 s gate end at once as `TIMED_OUT`, not counted; guest routes and other routes unaffected |
| Unauthenticated or non-owning callers | Large bodies sent to import routes | `onRequest` guard before the body is read; 64 KB JSON limit | One rejected request, nothing buffered or parsed |
| One task | Crash, deploy replacement, scale-in | ALB health check; lazy timeout | At most 2 extractions and that task's readings and queue, all recovered or ended within 10 minutes |
| Amazon Bedrock (US profile) | Regional or service outage | Per-attempt failure; spend cap | Every reading fails until it recovers; starts still accepted and refused only by limits; guest app unaffected |
| PostgreSQL (single-AZ RDS) | Outage or failover | Existing recovery posture | Whole backend, not only imports (shared, pre-existing) |
| Monthly spend | Estimate reaches 20 USD | Pause claim | Every host's new imports until the 1st of next UTC month (accepted risk T8) |
| Account settings | Logging switched on or retention changed out of band | Deploy check; daily check | Content sent between change and detection (at most about 24 hours) is exposed to the changed setting |
| Alarm topic | Delivery fails (key policy, unconfirmed subscription) | Customer-managed key and topic policy pinned by assertion tests; checklist items 7 and 8 | Alerts silent until fixed; before this revision the AWS-managed key probably made all CloudWatch and budget notifications silent (`security-design.md` SD-17) |

## 4. Isolation strategy

- **Thread isolation** for untrusted PDFs: the only place PDF.js runs, with no shared state and a fresh worker per file (SD-4).
- **Bulkheads per task**: 2 extraction slots and 2 reading slots, so import work can take at most a bounded share of a 0.5 vCPU, 1 GB task, protecting guest routes on the same task (SC-2, SC-3).
- **Type isolation**: `RedactedText` is the only text the reader port, the store and the model can receive (SD-5).
- **Transaction isolation**: no transaction spans a network call or wait; conditional writes bound by attempt identity (PD-4, RL-8).
- **Permission isolation**: the task role can invoke only the named model ARNs and publish to one topic; the read-only roles can only read two settings; no role used by the product can change those settings (SD-10, SD-12).
- **Environment isolation**: the real model is reachable only from production configuration; CI test jobs hold no AWS credentials; the trial runs only on the operator's machine (SD-6).

## 5. Shared resources

| Resource | Shared with | Import's use | Protection |
|---|---|---|---|
| Public Fargate tasks (CPU, memory, event loop) | Every route, including the guest app | Intake orchestration, workers, readings | Bulkheads; off-loop extraction; existing CPU scaling |
| PostgreSQL instance and connection pool | Whole backend | New tables; short transactions | 5 s / 15 s limits; no transaction across a call; additive migration |
| Account-month counter and month's spend rows | All importing accounts | Locked briefly per start, retry, gate and settlement | Lock order; under 100 ms of work; deadlock retry once |
| Log group (one month) | Whole backend | Import logs and EMF records | Allow-listed fields; canary scenario |
| `ObservabilityAlarmTopic` and its new customer-managed key | Existing platform alarms, budget | Import alarms, spend alert, settings-drift alert | One tier; content-free bodies; key use limited to the two publishing roles and the two service principals |
| Existing dashboard | Platform widgets | Import rows | Additive rows only |
| ALB and its 60 s idle timeout | All routes | Start requests up to 30 s | Deadline below the idle timeout |
| Bedrock account quotas (tokens and requests per minute) | Any future Bedrock use in the account | Reading calls | Reading bulkhead; throttle retry; spend cap |

## 6. Hand-off to infrastructure design

Items infrastructure design must place or decide: the task-role statements and the scheduled-check role in `BackendApiStack` (production); the AWS budget resource and its billing-line filter; the import alarms and dashboard rows; the `infra/` test runner and CI step; the `infra/config/bedrock.ts` module; the alarm topic's move to a customer-managed key with its key policy, topic policy and the KMS statements on both publishing roles (SD-17, decided in this revision); the dummy synthesis context in `infra/config/synthDummies.ts` and the app entry point's refusal of it (SD-13); and, if performance validation asks for it, a task-size change. No new compute, queue, cache or data store is requested.

## Assumptions & Open Questions

1. The Bedrock per-account quotas for the chosen model in the US profile are assumed ample for at most 12 concurrent readings; the trial records any throttling seen. [assumption]
2. The import is co-located with the guest app by design (ADR-001, ADR-002); if bulkheads prove insufficient, separating imports onto their own service is the next step, and would be a new domain-design decision rather than an NFR change. [assumption]
3. The PostgreSQL single-AZ failure domain is pre-existing and shared by the whole backend; this unit adds no availability target of its own (NFR11.11). [assumption]
4. **Review R-01 to R-06 as they land on components.** InfraU1 gains the alarm topic's customer-managed key and the KMS statements (R-01) and the dummy synthesis context with its deploy guard (R-06); GuideImport moves its guard to `onRequest` and limits JSON bodies to 64 KB (R-02); ExtractionWorkerPool bounds its wait and timeout by the intake deadline (R-03); ImportReadingRunner ends a too-late queued reading at once (R-05); the pre-release checklist order (R-04) is an operator procedure, not a component. No component is added. [orchestrator assumption, for the gate]
