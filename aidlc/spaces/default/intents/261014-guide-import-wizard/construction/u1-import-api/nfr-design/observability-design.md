# Observability Design: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). This file turns the observability requirements (`../nfr-requirements/observability-requirements.md`: NFR3.7–NFR3.12, NFR4.8, NFR5.9, NFR5.10, NFR11.12, NFR11.13, NFR11.27–NFR11.38) into a metrics, logging, alerting and dashboard design. Decisions carry `OB-n` identifiers. The shape was settled by `nfr-design-questions.md` Q6: content-free metrics written as structured log metrics to the existing monitoring service; one dashboard page for imports; the alarms from the requirements on the existing alarm topic as one tier; a request ID carried through every import log line. No separate tracing system.

The rule that governs every decision below: the import is observed through numbers and fixed codes only. No text a host wrote, no code, no model input or output, and no account, property, import or request id ever becomes a metric value, a metric dimension or an alert body.

## Sources

- `nfr-design-questions.md` Q6 [Q6]
- `../nfr-requirements/observability-requirements.md`, `reliability-requirements.md` section 1, `security-requirements.md` NFR3.1–NFR3.6, NFR4.7, `tech-stack-decisions.md` TS-8
- `../functional-design/rules.md` BR9.1–BR9.4, BR8.8; `functional-spec.md` WF3 step 11, WF10
- `guestguideiq-app` at `80ca393`: `src/lib/logger.ts` (pino, `LOG_REDACT_PATHS`); `src/app.ts` line 122 (Fastify logger with the shared redaction, no `genReqId`, so request ids are per-process counters today); `src/lib/otel.ts` (tracing off unless `OTEL_ENABLED=true`); `infra/lib/backend-api-stack.ts` lines 299–307 (log group, one month, `awslogs` driver), 678–806 (production-only `ObservabilityAlarmTopic` with two email subscriptions, six alarms, dashboard `GuestGuideIQ-BackendApi-production`)
- Project corrections: one honest notification tier; single responder; manual runbooks; build the minimal real slice

## 1. Telemetry architecture

```mermaid
flowchart LR
  APP[Import code on each task] -->|pino JSON lines incl. EMF records| STDOUT[stdout]
  STDOUT -->|awslogs driver| LG[(Existing log group, 1 month)]
  LG -->|EMF extraction| CW[CloudWatch metrics: GuestGuideIQ/Import]
  CW --> DASH[Existing dashboard: Import rows]
  CW --> ALM[Import alarms]
  ALM --> SNS[Existing ObservabilityAlarmTopic]
  APP -->|spend alert, BR8.8| SNS
  GHA[Daily settings-check workflow] -->|on failure| SNS
  SNS --> EMAIL[Two email subscriptions]
```

Text fallback: import code writes JSON log lines, some of them embedded-metric-format records, to stdout; the existing `awslogs` driver ships them to the existing one-month log group; CloudWatch extracts the metrics into the `GuestGuideIQ/Import` namespace; the existing dashboard gains Import rows; import alarms, the service's spend alert and the daily settings check all notify the existing alarm topic, which emails two addresses.

## 2. Design decisions

**OB-1. Structured, allow-listed import logs** (NFR3.7–NFR3.9, NFR3.11). Import code logs through a typed wrapper over the existing pino logger. The wrapper's signature accepts only the event names of NFR3.7 and the fields of NFR3.8; there is no free-text, `msg` interpolation or `err` parameter. Levels: `info` for lifecycle events; `warn` for a refused intake or a failed attempt, with its code; `error` only for an unexpected failure, with the error code. Logs stay in the existing log group with one-month retention; no log group is added. The canary scenario (`security-design.md` SD-8) proves the wrapper and every metric record carry no content.

**OB-2. Metrics as embedded-metric-format records** (NFR11.12, NFR11.27, NFR3.6; TS-8). A small typed emitter writes CloudWatch embedded-metric-format JSON through the same logger, namespace `GuestGuideIQ/Import`. Its types admit only numbers and dimension values from closed lists, so an id or a string from content cannot be passed. Metrics, units and dimension sets:

| Metric | Unit | Dimension sets | Notes |
|---|---|---|---|
| `ImportsStarted` | Count | `[Source]`, `[AccountAge]` | `AccountAge`: `new` under 7 days, else `established`; creation time read, never emitted |
| `IntakeRefused` | Count | `[Reason]` | Reasons: the start route's error codes, plus internal `TEXT_TOO_LONG` and `BUSY` |
| `IntakeDurationMs`, `ExtractionDurationMs` | Milliseconds | `[Source]` | |
| `ReadingAttemptsFinished` | Count | `[Outcome]`, `[Outcome, Reason]` | The `[Outcome]` set lets an alarm sum all failure reasons without metric math |
| `ReadingDurationMs` | Milliseconds | none | Attempts ending `ready` or `almost_nothing` |
| `ReadingQueueWaitMs` | Milliseconds | none | Added in this stage for the reading bulkhead (`scalability-design.md` SC-3) |
| `ModelCalls`, `ModelThrottleRetries` | Count | none | |
| `ModelInputTokens`, `ModelOutputTokens` | Count | none | |
| `ModelOutputContactsFlagged` | Count | `[Kind, InSource]` | Counts only; strings never logged |
| `TokensLost` | Count | none | Placement lost (SR2) |
| `ImportsSaved`, `ImportsDeleted` | Count | none | |
| `ImportsStopped` | Count | `[Outcome]` | `counted`, `not_counted` |
| `ImportRequests`, `ImportRequestDurationMs` | Count, Milliseconds | `[Route]`, `[Route, StatusClass]` | Added in this stage: `Route` is a fixed list of the nine import route names; `StatusClass` is `2xx`, `4xx`, `5xx`. Gives the availability denominator and the status-read latency without a log query |
| `ImportServerErrors` | Count | none | 5xx on import routes |
| `TransactionRetries` | Count | none | RL-7 deadlock retries |
| `MonthSpendEstimateUsd` | None | none | The month's estimate after each change |

**OB-3. Request ID propagation** (Q6; NFR3.10). The public Fastify app gains `genReqId: () => randomUUID()`, so every request id is unique across tasks (today it is a per-process counter). A client-supplied request-id header is not trusted or echoed. The id travels as `reqId` on every log line through Fastify's request-scoped child logger, and the import service passes it explicitly to the reading runner, so every background log line carries the `reqId` of the start or retry request that launched it, plus `importId` and `attempt`. A reading can therefore be followed across its whole life, and across tasks, with one Logs Insights query on `importId`. The id is a log field only, never a metric dimension.

**OB-4. Alarms: one tier, on the existing topic** (NFR11.13, NFR11.34, NFR11.35, NFR11.36, NFR5.9, NFR5.10, NFR4.8). All alarms are production-only, notify `ObservabilityAlarmTopic`, and treat missing data as not breaching (days without imports are normal). Each description names its runbook step.

| Alarm | Metric and statistic | Threshold | Period | Runbook step (by hand) |
|---|---|---|---|---|
| `ImportReadingFailuresAlarm` | `ReadingAttemptsFinished` `[Outcome=failed]`, Sum | ≥ 3 | 60 min, 1 of 1 | Group failures by `Reason` on the dashboard; if `THROTTLED` or `UNAVAILABLE`, check the Bedrock service health and quotas; if `BAD_OUTPUT`, check for a model change and re-run the trial |
| `ImportServerErrorsAlarm` | `ImportServerErrors`, Sum | ≥ 5 | 60 min, 1 of 1 | Query error codes by `reqId` in Logs Insights; check `TransactionRetries` and RDS alarms |
| `ImportSlowReadingsAlarm` | `ReadingDurationMs`, p95 | > 150,000 ms | 24 h, 1 of 1 | Compare `ModelInputTokens` and `ModelThrottleRetries`; check `ReadingQueueWaitMs` |
| Spend at 15 USD | Published by the service (BR8.8) | once a month | — | Check `ImportsStarted` by `AccountAge`; decide whether to act before the 20 USD pause (`security-design.md` SD-15) |
| AWS budget | AWS Budgets on the model's billing lines | 75% actual, 100% forecast of 20 USD | — | Compare real billing with `MonthSpendEstimateUsd`; revisit configured prices |
| Settings drift | Daily check workflow (`security-design.md` SD-11) | any failure | daily | Restore logging off or retention `none` in the named Region; run the check by hand |
| Existing platform alarms | Unchanged, except that their notifications can now be delivered (topic key, `security-design.md` SD-17) | — | — | Extraction load shows in the existing ECS CPU and memory alarms at 70% |

There is no second severity tier, no paging and no on-call rotation: one responder reads email. Every row above reaches that email only through the alarm topic, which this revision moves to a customer-managed KMS key so that CloudWatch and AWS Budgets can publish to it (`security-design.md` SD-17, review R-01). The 5-minute existing ALB 5xx alarm stays as it is.

**OB-5. One dashboard page: Import rows on the existing dashboard** (NFR11.37, Q6). The "one dashboard page for imports" of Q6 is realised as an "Import" section of rows appended to the existing `GuestGuideIQ-BackendApi-production` dashboard, as NFR11.37 requires (no new dashboard, so the responder has one page to open). Widgets: starts by `Source` and by `AccountAge`; refusals by `Reason`; reading outcomes by `Outcome` and `Reason`; reading duration p50 and p95 with a 180 s line; queue wait p95; model calls and throttle retries; input and output tokens; imports saved, stopped and deleted; flagged links and contacts by `Kind` and `InSource`; `MonthSpendEstimateUsd` with horizontal annotations at 15 and 20 USD; import request p95 for `GET /import` with a 300 ms line; `TransactionRetries`.

**OB-6. SLI definitions and how each is computed** (NFR11.28–NFR11.33).

| SLI | Computation | SLO (rolling 30 days) | Where |
|---|---|---|---|
| Import availability | 1 − `ImportServerErrors` / `ImportRequests` | 99.5% | Dashboard metric math |
| Reading completion | `ReadingAttemptsFinished[Outcome in ready, almost_nothing]` / all finished attempts where a request was sent, excluding host stops | 95% | Dashboard metric math (failures before send are reasons `NOT_CONFIGURED`, which never occurs in production) |
| Reading time | share of `ReadingDurationMs` samples at or under 180,000 ms | 95% | CloudWatch percentile-rank statistic `PR(:180000)` on the metric |
| Status read latency | p95 of `ImportRequestDurationMs[Route=getImport]` | under 300 ms | Dashboard |
| Lost readings | `ReadingAttemptsFinished[Reason=TIMED_OUT]` / all finished attempts | at most 2% | Dashboard metric math |
| Guest-route latency during imports | p95 of guest-route durations from request logs versus the 7-day pre-release baseline | at most 10% above | Logs Insights query saved with the dashboard; run by hand at the load trial and after release |

The SLO review is by hand, monthly, by the single responder; no SLO burn-rate machinery is built at this volume.

**OB-7. No distributed tracing** (NFR11.38). Correlation is by `reqId`, `importId` and `attempt` (OB-3). If `OTEL_ENABLED` is ever turned on, an attribute-allow-list span processor drops every span attribute outside the NFR3.8 field list on import routes and the reader, and no request or response body is recorded.

**OB-8. Check reports are content-free** (NFR3.12, NFR4.8). The deploy-time and daily settings checks print and publish only the setting name, the Region and pass or fail (and, for retention, the mode name). The daily check's alert names one setting and one Region per failing item.

## 3. What is deliberately not built

- No custom metrics agent, ADOT sidecar, X-Ray or `PutMetricData` call (TS-8).
- No per-account or per-import metric dimension, and no alarm on new-account imports (a metric only, per the accepted risk T8).
- No second dashboard, no severity routing, no paging.

## Assumptions & Open Questions

1. **To verify at code generation (first deploy):** CloudWatch extracts embedded-metric-format records written by an ECS task through the `awslogs` driver. If a post-deploy check finds the namespace empty, the fallback is CloudWatch Logs metric filters on the same JSON fields, defined in infrastructure code, with the same metric names, so alarms and dashboard are unchanged and no application change is needed. [assumption]
2. Alarm thresholds come from the projected volume and are revisited at performance validation and after the first month. [assumption]
3. `ReadingQueueWaitMs`, `ImportRequests`, `ImportRequestDurationMs` and the `BUSY` and `TEXT_TOO_LONG` refusal reasons are additions made in this stage to serve the bulkheads, the availability denominator (closing observability open item 3) and the new text-limit reason; they are content-free and fit NFR3.6. [orchestrator assumption, for the gate]
4. **R-01 (alarm delivery).** CloudWatch alarms and AWS Budgets cannot publish to a topic encrypted with the AWS-managed `alias/aws/sns` key, so the alarm topic moves to a customer-managed key whose policy allows `cloudwatch.amazonaws.com` and `budgets.amazonaws.com` (`security-design.md` SD-17); every alarm, the budget, the spend alert and the settings-drift alert in OB-4 depend on it. The six existing platform alarms have probably never delivered an email and are fixed by the same change (finding stated in SD-17 for the gate). Delivery is confirmed in the account by checklist items 7 and 8. [orchestrator assumption, for the gate]
5. The reading-completion SLI counts `NOT_CONFIGURED` outside the denominator because no request is sent; in production the Bedrock adapter is configured, so it should never appear there. [assumption]
6. **R-03 and R-05 (meaning of two existing outcomes).** `IntakeRefused` `Reason` `BUSY` now means "intake time ran out before extraction could start", from a full worker bulkhead or a slow upload (`performance-design.md` PD-1); `ReadingAttemptsFinished` `Reason` `TIMED_OUT` now also includes queued readings ended at once at the 150-second gate (`scalability-design.md` SC-3), so they count in the lost-readings SLI and the reading-failures alarm. They stay outside the reading-completion denominator, because no request was sent. No metric, dimension value or alarm is added. [orchestrator assumption, for the gate]
