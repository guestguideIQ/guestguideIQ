# Monitoring Design: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). This file implements `../nfr-design/observability-design.md` (OB-1 to OB-8) on the existing CloudWatch resources of `GuestGuideIQ-BackendApi-production`: the one-month log group, embedded-metric-format (EMF) metrics in namespace `GuestGuideIQ/Import`, alarms on the existing `ObservabilityAlarmTopic` (now encrypted with the customer-managed `AlarmTopicKey`, `infrastructure-specification.md` section 2), and Import rows on the existing dashboard. One notification tier, two email addresses, one responder; no paging, no tracing system, no second dashboard.

Rule for every row below: metric values are numbers, dimension values come from closed lists, and no guide text, code, model input or output, or account, property, import or request id is ever a metric value, dimension or alert body (NFR3.6, OB-8).

## Sources

- `infrastructure-design-questions.md` Q1 and Q3 [Q1] [Q3]
- `../nfr-design/observability-design.md` OB-1 to OB-8, `security-design.md` SD-8, SD-11, SD-15, SD-17, `scalability-design.md` SC-3 and its watch-list table, `reliability-design.md` section 4 (SLOs), `performance-design.md` PD-11
- `../nfr-requirements/observability-requirements.md` (NFR3.7 to NFR3.12, NFR11.12, NFR11.13, NFR11.27 to NFR11.38)
- `../functional-design/rules.md` BR8.8, BR9.1 to BR9.4; `functional-spec.md` WF3, WF10
- `guestguideiq-app` at `80ca393`: `infra/lib/backend-api-stack.ts` lines 299 to 307 (log group) and 677 to 806 (topic, six alarms, dashboard); `src/lib/logger.ts`
- Project corrections: one honest notification tier; single responder; manual runbooks

## 1. Metrics & KPIs

Written by the service as EMF records through the existing pino logger and `awslogs` driver (OB-2, TS-8). If the post-deploy check finds the namespace empty, CloudWatch Logs metric filters in CDK produce the same metric names from the same JSON fields, with no application change.

| Metric | Source | Threshold | Why it matters |
|---|---|---|---|
| `ImportsStarted` by `Source`, by `AccountAge` | EMF, `GuestGuideIQ/Import` | No alarm; read when the spend alert fires | Volume and the accepted new-account abuse risk T8 |
| `IntakeRefused` by `Reason` | EMF | `Reason=BUSY`: any in a month triggers a performance-validation review (SC watch list) | Upload refusals; `BUSY` means the worker bulkhead or a slow upload ran out of intake time |
| `IntakeDurationMs`, `ExtractionDurationMs` by `Source` | EMF | Line at 30,000 ms on the dashboard | Intake must answer inside its 30 s deadline (NFR1.4, NFR1.11) |
| `ReadingAttemptsFinished` by `Outcome`, by `Outcome, Reason` | EMF | Alarm at 3 `failed` in 60 min | Reading failures and their causes (`THROTTLED`, `UNAVAILABLE`, `BAD_OUTPUT`, `TIMED_OUT`, `REFUSED`) |
| `ReadingDurationMs` | EMF | Alarm at p95 over 150,000 ms in 24 h; SLO line at 180,000 ms | Reading-time SLO (NFR1.12) |
| `ReadingQueueWaitMs` | EMF | p95 over 30 s in a week: raise reading slots to 3 after checking memory (SC watch list) | Reading bulkhead pressure (SC-3) |
| `ModelCalls`, `ModelThrottleRetries` | EMF | No alarm; read with the failure alarm | Retry behaviour and Bedrock quota pressure (RL-1) |
| `ModelInputTokens`, `ModelOutputTokens` | EMF | No alarm | Cost driver; compared with the real bill |
| `MonthSpendEstimateUsd` | EMF | Annotations at 15 and 20 USD | The product's own spend estimate (SD-15) |
| `ModelOutputContactsFlagged` by `Kind, InSource` | EMF | No alarm | Links and contacts the model produced that were not in the source (NFR12.18) |
| `TokensLost` | EMF | No alarm | Code placeholders the reading lost (SR2) |
| `ImportsSaved`, `ImportsDeleted`, `ImportsStopped` by `Outcome` | EMF | No alarm | Funnel and stop behaviour |
| `ImportRequests`, `ImportRequestDurationMs` by `Route`, by `Route, StatusClass` | EMF | `getImport` p95 line at 300 ms | Availability denominator and status-read latency (NFR1.5) |
| `ImportServerErrors` | EMF | Alarm at 5 in 60 min | 5xx on import routes |
| `TransactionRetries` | EMF | No alarm; read with the server-error alarm | Deadlock retries (RL-7) |
| ECS `CPUUtilization`, `MemoryUtilization` (existing) | `AWS/ECS` | Existing alarms at 70%, 3 of 5 | Extraction load shows here; the load trial confirms 2 workers stay under 70% memory (PD-11) |
| RDS `CPUUtilization`, `DatabaseConnections` (existing) | `AWS/RDS` | Existing alarms at 80% and 100 | New tables and short transactions share the instance |
| AWS Budgets actual and forecast spend (new budget) | AWS Budgets | 75% actual, 100% forecast of 20 USD | Billing backstop on the model's real billing lines (NFR5.10) |

## 2. Alerts

Every alert is production-only, treats missing data as not breaching, routes to the same topic and is read by the same person. The single severity is honest: there is nothing to route a second tier to.

| Alert | Condition | Severity | Routes to |
|---|---|---|---|
| `ImportReadingFailuresAlarm` (new) | `ReadingAttemptsFinished` `[Outcome=failed]` Sum ≥ 3 in one 60-minute period, 1 of 1 | Notify (single tier) | `ObservabilityAlarmTopic` → two emails. Runbook: group failures by `Reason`; check Bedrock health and quotas for `THROTTLED`/`UNAVAILABLE`; re-run the trial for `BAD_OUTPUT` |
| `ImportServerErrorsAlarm` (new) | `ImportServerErrors` Sum ≥ 5 in 60 min, 1 of 1 | Notify (single tier) | `ObservabilityAlarmTopic`. Runbook: Logs Insights by `reqId` and error code; check `TransactionRetries` and RDS alarms |
| `ImportSlowReadingsAlarm` (new) | `ReadingDurationMs` p95 > 150,000 ms over 24 h, 1 of 1 | Notify (single tier) | `ObservabilityAlarmTopic`. Runbook: compare input tokens, throttle retries, queue wait |
| Spend alert at 15 USD (new, service-published) | Month's estimate crosses `IMPORT_SPEND_ALERT_USD`; claimed atomically once a month (BR8.8) | Notify (single tier) | `ObservabilityAlarmTopic` via the task role's `sns:Publish` and KMS use of `AlarmTopicKey`. Body content-free. Runbook: `ImportsStarted` by `AccountAge`; decide before the 20 USD pause |
| `ImportModelBudget` notifications (new) | 75% of 20 USD actual; 100% forecast | Notify (single tier) | `ObservabilityAlarmTopic` (topic policy and key policy allow `budgets.amazonaws.com`). Runbook: compare real billing with `MonthSpendEstimateUsd`; revisit configured prices |
| Bedrock settings drift (new, daily workflow) | Logging configured, or retention not exactly `none`, in any checked Region, or any read unreadable | Notify (single tier) | `ObservabilityAlarmTopic` via `BedrockSettingsCheckRole`; message `Bedrock settings check failed: <setting> in <region>`; the workflow run also fails. Runbook: restore the setting, re-run the workflow by hand |
| Deploy-time settings check (new) | Same check, before rollout and after rollout | Blocks the deploy | GitHub Actions job failure (not the topic); post-rollout failure points to the rollback runbook |
| Six existing platform alarms (ECS CPU, ECS memory, RDS CPU, RDS connections, ALB unhealthy hosts, ALB 5xx) | Unchanged thresholds | Notify (single tier) | Same topic; their notifications become deliverable once the topic uses `AlarmTopicKey` (SD-17). Delivery proven by checklist item 8 |

## 3. SLIs / SLOs

Reviewed by hand monthly by the single responder; no burn-rate alarms are built at this volume.

| SLI | SLO target | Measurement window |
|---|---|---|
| Import availability: 1 − `ImportServerErrors` / `ImportRequests` | 99.5% | Rolling 30 days (dashboard metric math) |
| Reading completion: `ReadingAttemptsFinished[Outcome in ready, almost_nothing]` / finished attempts where a request was sent, excluding host stops | 95% | Rolling 30 days |
| Reading time: share of `ReadingDurationMs` at or under 180,000 ms, statistic `PR(:180000)` | 95% | Rolling 30 days |
| Status read latency: p95 of `ImportRequestDurationMs[Route=getImport]` | under 300 ms | Rolling 30 days |
| Lost readings: `ReadingAttemptsFinished[Reason=TIMED_OUT]` / all finished attempts | at most 2% | Rolling 30 days |
| Guest-route latency during imports: p95 of guest-route request durations versus the 7-day pre-release baseline | at most 10% above baseline | At the load trial and the first 30 days after release (saved Logs Insights query, by hand) |
| Monthly spend: `MonthSpendEstimateUsd` | under 20 USD | UTC calendar month |

## 4. Logs & Tracing

| Aspect | Design |
|---|---|
| Aggregation | Existing `BackendApiLogGroup`, one-month retention, retained on stack deletion in production; `awslogs` driver, stream prefix `backend-api`. No new log group, no subscription filter, no export (NFR3.11) |
| Content | Typed import logger accepting only the BR9.1 fields and the NFR3.7 event names; no `err` or free-text parameter; raw SDK and parser errors mapped to content-free codes inside adapters; the import plugin's own error handler never logs an error object or message (R-08). The canary scenario on every pull request is the control; `LOG_REDACT_PATHS` is a second layer (SD-8) |
| Correlation | `genReqId: randomUUID()`; `reqId` on every line, passed from the start or retry request to the reading runner with `importId` and `attempt`; one Logs Insights query on `importId` follows a reading across tasks (OB-3). Ids are log fields only, never metric dimensions |
| Saved queries | (1) Import errors by code and route, last 24 h; (2) one import's lifecycle by `importId`; (3) guest-route p95 versus baseline (SLI 6). Defined in CDK as `QueryDefinition` resources on the existing log group |
| Tracing | None (NFR11.38, OB-7). `OTEL_ENABLED` stays off; if ever enabled, an attribute allow-list span processor drops every attribute outside the BR9.1 fields on import routes |
| Bedrock invocation logging | Deliberately off in every routed Region, verified at deploy and daily; Bedrock logs nothing of the content (NFR4.1, NFR4.2) |

## 5. Dashboard

Import rows appended to the existing `GuestGuideIQ-BackendApi-production` dashboard (OB-5, NFR11.37), below the existing platform rows. Width 24 per row.

| Row | Widgets (width) |
|---|---|
| Import 1: volume | `ImportsStarted` by `Source` (8); `ImportsStarted` by `AccountAge` (8); `IntakeRefused` by `Reason` (8) |
| Import 2: readings | `ReadingAttemptsFinished` by `Outcome` and by `Outcome, Reason` (8); `ReadingDurationMs` p50 and p95 with a 180,000 ms line (8); `ReadingQueueWaitMs` p95 (8) |
| Import 3: model and cost | `ModelCalls` and `ModelThrottleRetries` (8); `ModelInputTokens` and `ModelOutputTokens` (8); `MonthSpendEstimateUsd` with annotations at 15 and 20 USD (8) |
| Import 4: requests | `ImportRequestDurationMs[Route=getImport]` p95 with a 300 ms line (8); `ImportServerErrors` and `TransactionRetries` (8); SLI single-value widgets: availability, completion, `PR(:180000)`, lost readings, 30 days (8) |
| Import 5: outcomes | `ImportsSaved`, `ImportsStopped` by `Outcome`, `ImportsDeleted` (12); `ModelOutputContactsFlagged` by `Kind, InSource` and `TokensLost` (12) |

## Assumptions & Open Questions

1. EMF records written to stdout by an ECS task through the `awslogs` driver are extracted by CloudWatch; confirmed at the first deploy by a post-deploy look at the namespace, with the metric-filter fallback otherwise (OB Assumption 1). [assumption]
2. Alarm thresholds come from the projected volume (about 440 calls a month) and are revisited at performance validation and after the first month. [assumption]
3. The saved Logs Insights query definitions are a small addition in this stage to make SLI 6 and the runbooks one click; they hold no content and cost nothing at rest. [orchestrator assumption, for the gate]
4. A delayed or skipped scheduled GitHub run is not itself alerted; accepted at this scale (`security-design.md` Assumption 5).
5. The `ImportModelBudget` filter depends on the billing-line name read after the trial (`infrastructure-specification.md` Assumption 2); until then the 75% and 100% notifications cannot be shown to fire on model spend. [assumption]
