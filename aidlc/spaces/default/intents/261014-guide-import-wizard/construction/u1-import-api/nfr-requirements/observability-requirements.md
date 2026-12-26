# Observability Requirements: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). Requirement IDs inherit the inception NFR they refine; monitoring, alerting and SLI requirements use **NFR11** (shared with reliability and scalability, each sub-number used once), because the inception list has no observability NFR; they serve NFR1, NFR3, NFR5 and the SLOs in `reliability-requirements.md`.

The guiding rule is that the import is observed through numbers and codes only. Nothing a host wrote, no code, and no model input or output is ever a log field, a metric value, a metric dimension or an alert body.

## Sources

- `nfr-requirements-questions.md` Q6 [Q6]
- Inception NFR1, NFR3, NFR5; constraint C-R5
- Functional design BR9.1–BR9.4, WF3 step 11, WF10
- `infra/lib/backend-api-stack.ts` at `80ca393`: production-only SNS alarm topic (`ObservabilityAlarmTopic`) with two email subscriptions; six platform alarms; one dashboard; log group kept one month. OpenTelemetry tracing is present but off unless `OTEL_ENABLED=true` (codekb `technology-stack.md`)
- Project corrections: one honest notification tier; no paging; build the minimal real slice

## 1. Logging standard

| ID | Requirement | Source |
|---|---|---|
| NFR3.7 | Import code logs through the existing pino logger as structured JSON with fixed event names (`import.started`, `import.intake_refused`, `import.reading_call`, `import.reading_finished`, `import.stopped`, `import.deleted`, `import.saved`, `import.spend_alert`, `import.spend_paused`, `import.tx_retried`) | BR9.1 |
| NFR3.8 | Allowed fields are only those of BR9.1: `reqId`, `importId`, `usageRecordId`, `attempt`, `callIndex`, `sizeBytes`, `pageCount`, `charCount`, `tokenCount`, `durationMs`, `inputTokens`, `outputTokens`, `stopReason`, `outcome`, `errorCode`. No free-text field, no `err` object, no `message` from a parser, upload layer or SDK | BR9.1, BR9.2, team AI service logging |
| NFR3.9 | Levels: `info` for lifecycle events, `warn` for a refused intake or a failed attempt (with its code), `error` only for an unexpected failure, carrying the error code and never the error | BR9.2 |
| NFR3.10 | Correlation is by `reqId` for a request and by `importId` plus `attempt` for background reading, so a reading can be followed across tasks without distributed tracing | BR4.1 |
| NFR3.11 | Log retention stays at the existing one month; the import adds no log group | `infra/lib/backend-api-stack.ts` line 300 |

## 2. Metrics (content-free)

| ID | Requirement | Source |
|---|---|---|
| NFR11.12 | The import emits these metrics in the namespace `GuestGuideIQ/Import`, with no account, property, import or request id as a dimension; the only dimensions are `Source` (`pdf`, `text`), `Outcome`, `Reason` (an error or reader code from a fixed list, plus the internal intake reason `TEXT_TOO_LONG` for redacted text over 80,000 characters, which the API answers as `IMPORT_FILE_UNREADABLE`), `AccountAge` (`new` when the account was created less than 7 days before the start, otherwise `established`), `Kind` (`url`, `phone`, `email`) and `InSource` (`yes`, `no`): `ImportsStarted` by `AccountAge` (the imports-per-new-account signal for the accepted spend-abuse risk, security T8 and NFR5.11); `IntakeRefused` by `Reason`; `ModelOutputContactsFlagged` by `Kind` and `InSource` (security NFR12.18); `IntakeDurationMs`; `ExtractionDurationMs`; `ReadingAttemptsFinished` by `Outcome` and `Reason`; `ReadingDurationMs` (attempts ending `ready` or `almost_nothing`); `ModelCalls`; `ModelThrottleRetries`; `ModelInputTokens`; `ModelOutputTokens`; `TokensLost` (placement lost, SR2); `ImportsSaved`; `ImportsStopped` by `Outcome` (`counted`, `not_counted`); `ImportsDeleted`; `ImportServerErrors` (5xx on `/import` routes); `TransactionRetries`; `MonthSpendEstimateUsd` (the month's estimate after each change) | Q6, NFR3 |
| NFR11.27 | Metrics are emitted as CloudWatch embedded-metric-format records written through the logger, so no new agent, sidecar or permission is needed; the emitter accepts only numbers and values from the fixed dimension lists, enforced by its types | tech-stack TS-8 |

## 3. SLI and SLO definitions

| ID | SLI | Computation | SLO (rolling 30 days) | Source |
|---|---|---|---|---|
| NFR11.28 | Import availability | 1 − (`ImportServerErrors` / import-route requests from the ALB request count for `/import` paths, or from request logs) | 99.5% (NFR11.1) | reliability NFR11.1 |
| NFR11.29 | Reading completion | `ReadingAttemptsFinished` with `Outcome` in (`ready`, `almost_nothing`) / all `ReadingAttemptsFinished` where a model request was sent, excluding host stops | 95% (NFR11.2) | reliability NFR11.2 |
| NFR11.30 | Reading time | Share of `ReadingDurationMs` samples at or under 180,000 ms | 95% (NFR1.1) | NFR1 |
| NFR11.31 | Status read latency | 95th percentile of `GET /import` server time from request logs | under 300 ms (NFR1.5) | NFR1 |
| NFR11.32 | Lost readings | `ReadingAttemptsFinished` with `Reason` `TIMED_OUT` / all finished attempts | at most 2% (NFR11.10) | Q4 |
| NFR11.33 | Guest-route latency during imports | 95th percentile of guest-route server time, compared with the 7-day pre-release baseline | at most 10% above baseline (NFR2.1) | NFR2 |

## 4. Alerting (one notification tier)

All alarms are production-only and notify the existing `ObservabilityAlarmTopic`; there is no second severity tier, no paging and no on-call rotation, because there is one responder. Each alarm description names the runbook step to take by hand.

| ID | Alarm | Threshold | Fires before | Source |
|---|---|---|---|---|
| NFR11.13 | Repeated reading failures | `ReadingAttemptsFinished` with `Outcome` `failed`, sum 3 or more in one 60-minute period | Completion SLO breach (about 22 failures a month allowed) | Q6, NFR11.2 |
| NFR11.34 | Import server errors | `ImportServerErrors` sum 5 or more in one 60-minute period | Availability SLO breach (about 130 a month allowed) | NFR11.1 |
| NFR11.35 | Slow readings | `ReadingDurationMs` p95 over 150,000 ms in one 24-hour period | Reading-time SLO breach at 180 s | NFR1.1 |
| NFR5.9 | Spend at 15 USD | Published once a month by the service itself (BR8.8), content-free: month and amounts only | The 20 USD pause | NFR5.2 |
| NFR5.10 | AWS budget | AWS Budgets on the model's billing lines: 75% actual and 100% forecast of 20 USD (NFR5.4) | Real billing passing the cap | BR8.12 |
| NFR4.8 | AI-service settings drift | The daily read-only check (security NFR4.7) finds model-invocation logging on, an account retention mode other than `none` in any Region of the inference profile, or a setting it cannot read: one content-free message to the alarm topic naming the setting and Region only | Detection within 24 hours of a console or API change between deploys | review R-03, NFR4 |
| NFR11.36 | Existing platform alarms | The six existing ECS, RDS and ALB alarms stay unchanged; extraction load shows up in the existing ECS CPU and memory alarms at 70% | — | `infra/lib/backend-api-stack.ts` lines 690–764 |

Missing data is treated as not breaching for every import alarm, since days with no imports are normal at this volume.

## 5. Dashboard and tracing

| ID | Requirement | Source |
|---|---|---|
| NFR11.37 | One "Import" row is added to the existing `GuestGuideIQ-BackendApi-production` dashboard: starts and refusals by reason, reading outcomes by reason, reading-duration p50 and p95, model calls and throttle retries, input and output tokens, month's spend estimate against the 15 and 20 USD lines. No new dashboard | Q6; project correction (minimal real slice) |
| NFR11.38 | Distributed tracing is not required for this unit. If `OTEL_ENABLED` is turned on, spans on import routes and the reader carry no request or response body and no attribute beyond the allowed log fields (NFR3.8) | NFR3 |
| NFR3.12 | Deploy-time and daily checks (NFR4.1, NFR4.2, NFR4.7) report pass or fail with the setting names and Regions only, never configuration values beyond on and off or the retention mode name | NFR4 |

## Assumptions & Open Questions

1. Embedded-metric-format records are log lines; they are subject to the same canary scenario (NFR3.4), which also proves they carry no content. [assumption]
2. Reading duration for NFR1.1 is measured per attempt. The usage record's `startedAt` to `readingFinishedAt` includes host retries and is reported separately in the by-hand success report, not used for the SLO. [assumption]
3. Import-route request counts for the availability SLI may need a request-log query, because the ALB request count is per target group, not per path. [assumption]
4. The alarm thresholds were set in this stage from the projected volume; performance validation and the first month of real data should revisit them. [assumption]
5. Added for review findings R-03, R-05 and R-07: the drift alert (NFR4.8), the `AccountAge` dimension on `ImportsStarted`, and `ModelOutputContactsFlagged`. The 7-day boundary for a "new" account and the absence of an alarm on new-account imports (a metric only, per the accepted risk in security T8) are set in this stage. The account's creation time is read at start to choose the dimension value and is never itself emitted. [orchestrator assumption, for the gate]
