# Reliability Design: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). This file turns the reliability requirements (`../nfr-requirements/reliability-requirements.md`: NFR11.1–NFR11.11, NFR11.23–NFR11.26, NFR1.12, NFR5.8, NFR8.1–NFR8.6) into resilience patterns. Decisions carry `RL-n` identifiers. The shape was settled by `nfr-design-questions.md` Q5: throttled model calls retry at most twice with randomised waits of about 1 and 4 seconds, each retry charged; no circuit breaker; readings lost to a deploy end through the 10-minute limit (no drain).

## Sources

- `nfr-design-questions.md` Q5 [Q5]
- `../nfr-requirements/reliability-requirements.md`, `performance-requirements.md` NFR1.3, NFR1.4, `scalability-requirements.md` NFR11.17, NFR11.18
- `../functional-design/functional-spec.md` WF2–WF10; `rules.md` BR1.8, BR3.9–BR3.11, BR4.3–BR4.10, BR5.1–BR5.4, BR7.2, BR7.3, BR8.3–BR8.6
- Contract C3 `retry` and `timeouts` (`../../../inception/contract-design/contract-summary.md`)
- `inception/domain-design/decisions.md` ADR-001
- `guestguideiq-app` at `80ca393`: `.github/workflows/ci.yml` (the `backend-api` job runs a `postgres:16` service, `prisma migrate deploy`, and `tests/integration/*.pg.test.ts` with `RUN_DB_SMOKE_TEST=1`); `src/server.ts` (`SIGTERM` closes both servers, then exits); `infra/lib/backend-api-stack.ts` (ECS circuit breaker with rollback, `minHealthyPercent` 100 in production, `/health` target-group check, RDS single-AZ with 30-day backups and deletion protection)

## 1. Failure modes and responses

| Component or dependency | Failure | Response | Blast radius |
|---|---|---|---|
| Bedrock throttling | `ThrottlingException` | RL-1: up to 2 charged retries, then `failed` / `THROTTLED` | One attempt |
| Bedrock slow or stalled | No reply in 120 s | RL-2: abort; `failed` / `TIMED_OUT` for the call; attempt fails | One attempt |
| Bedrock unavailable, refusal, bad output | Error or off-schema reply | Attempt fails with a content-free reader code; nothing stored; host may retry (BR8.4) | One attempt |
| Reader not configured | No adapter | Null reader answers `NOT_CONFIGURED`, no network call (NFR11.4) | All readings in that environment, by design |
| PDF parser hang, bomb or crash | Worker over its timeout (at most 20 s, less when the intake deadline is closer, `performance-design.md` PD-1) or 256 MB | Worker terminated; `IMPORT_FILE_UNREADABLE`; reservation released | One start request |
| Intake time nearly spent (slow upload or full worker bulkhead) | Under 2 s of the 30 s deadline left before extraction | No worker created; `IMPORT_FILE_UNREADABLE`, internal reason `BUSY`; reservation released | One start request |
| Queued reading too late to send | Under 150 s of the 10-minute limit left at the gate | Nothing sent or charged; `failed` / `TIMED_OUT` written at once in the gate transaction, conditional on attempt identity, not counted (`scalability-design.md` SC-3) | One attempt |
| PostgreSQL lock wait | Transaction cannot start in 5 s or finish in 15 s | RL-3: roll back, `INTERNAL_ERROR`, nothing changed | One request |
| PostgreSQL deadlock or serialisation failure | Prisma `P2034` | RL-7: retry once, then `INTERNAL_ERROR` | One request |
| Task stopped (deploy, scale-in, crash) | In-flight readings lost | RL-10: lazy timeout ends them as `TIMED_OUT` within 10 minutes | Readings on that task (at most 2 running plus its queue) |
| Late reply after stop, delete, timeout or retry | Stale attempt writes | RL-8: every write conditional on attempt identity; writes nothing, charges nothing twice | None |
| SNS publish fails (spend alert) | Publish error, including a KMS refusal on the encrypted topic | Claim cleared so a later update tries again (BR8.8); the task role holds `kms:GenerateDataKey*` and `kms:Decrypt` on the topic's key so the normal path succeeds (`security-design.md` SD-10, SD-17) | Alert delayed |
| Alarm topic missing (non-production) | No topic | Alert logged as a content-free event instead | Non-production only |

## 2. Resilience patterns

**RL-1. Retry policy for billed model calls** (Q5; NFR1.3, NFR5.5, NFR11.3; contract C3 `retry`).

| Setting | Value |
|---|---|
| Retried errors | `ThrottlingException` only; every other error fails the attempt at once |
| Calls per attempt | at most 3 (first call plus 2 retries) |
| Wait before retry *n* | uniform random in [0, min(8 s, 2 s × 4^(n−1))]: 0–2 s before retry 1 (about 1 s on average), 0–8 s before retry 2 (about 4 s on average) |
| Time guard | a retry is made only if now + wait + 120 s ends before 10 minutes from `currentAttemptStartedAt` (BR4.8); otherwise `failed` / `THROTTLED` |
| SDK retries | off (`maxAttempts: 1` on the client), so the port's count is the only count |
| Charging | each call sent is charged its worst case in its own gate transaction before it is sent (BR8.6) |
| Clock and randomness | injected (`Clock`, `Random` ports), so scenario tests are deterministic with fake timers (NFR8.4) |

This is contract C3's "exponential with full jitter, base 2 s, cap 8 s" with a growth factor of 4, chosen so that the average waits match Q5's "about 1 and 4 seconds" while the ceilings stay inside C3's 2-to-8-second range; no contract change is needed. Host-initiated retries (WF5) are a separate, counted operation and are not part of this policy.

```ts
// reliability-design RL-1 (illustrative)
function throttleWaitMs(retry: 1 | 2, random: () => number): number {
  const ceiling = Math.min(8_000, 2_000 * 4 ** (retry - 1));
  return Math.floor(random() * ceiling);
}
```

**RL-2. Timeouts on every external call** (NFR1.3, NFR11.3). Model call: 120 s through an `AbortSignal` combined with the SDK request handler's `requestTimeout`. Reading attempt: 10 minutes from `currentAttemptStartedAt`, enforced lazily by WF4 on any read. Extraction: min(20 s, intake time left − 1 s) wall-clock on the worker, and no worker under 2 s left (`performance-design.md` PD-1). Intake: 30 s deadline (RL-6). Transactions: RL-3. SNS publish: the SDK default with `maxAttempts: 2`, outside any transaction.

**RL-3. Interactive transaction limits** (NFR11.5, NFR11.23; TS-5). Every multi-write step is one Prisma interactive transaction, `$transaction(fn, { maxWait: 5000, timeout: 15000 })`, at the PostgreSQL default Read Committed isolation. Every store a transaction touches is built from the transaction handle through its transaction-bound variant; the in-memory doubles offer the same variants and roll back together (BR7.17). A transaction that cannot start in 5 s or finish in 15 s rolls back and answers `INTERNAL_ERROR` with nothing changed.

**RL-4. Lock order, and its two justified exceptions** (NFR11.24; review R-07). The unit-wide order is: import row → usage record and its charges → account-month counter → month's spend row (BR8.3). Two transactions depart from it, and code generation writes this reason beside BR7.3 and BR8.3 in code comments citing NFR11.24:

| Transaction | Departure | Why it cannot deadlock with the ordered transactions |
|---|---|---|
| Save (WF9) | Locks the guide row first, and touches the usage record before deleting the import | Its conditional writes match import status `ready`; the runner's gates, settlement and result write, stop and the lazy timeout match `reading`; so no other transaction holds or waits for the same import row in the opposite order |
| Retry (WF5) | Touches the account-month counter before the usage record | It matches import status `failed`; the reserve and release paths that lock the counter first touch only usage records still in `intake`, which no import-first transaction locks |

Any third departure needs the same written argument at code review. The deadlock counter (`TransactionRetries`, OB-2) is expected to stay at zero.

**RL-5. Explicit locking read on the guide row** (NFR11.6; review R-08). Save, inside its transaction, creates the `GuideContent` row if absent (tolerating a parallel create through the unique key) and then locks it with a parameterised locking read through the tagged-template raw query on the transaction handle:

```ts
// reliability-design RL-5 (illustrative; tagged template only, never $queryRawUnsafe)
await tx.$queryRaw`SELECT id FROM "GuideContent" WHERE "propertyId" = ${propertyId} FOR UPDATE`;
```

The lock is held to commit or rollback, so a concurrent guide edit waits and neither write is lost.

**RL-6. The intake deadline runs through the commit** (NFR1.4, NFR11.7; review R-09). The 30-second clock starts at the first body read (authentication and ownership have already run in `onRequest`, `security-design.md` SD-1). It is checked when a worker slot is acquired (no worker is created, and the start is refused as `BUSY`, under 2 s left; otherwise the worker's timeout is min(20 s, time left − 1 s), `performance-design.md` PD-1), after extraction, after code removal and immediately before the link transaction begins. The link transaction's `maxWait` is min(5 s, time left); a commit already in progress is not interrupted. If time runs out before the transaction starts, the start answers `IMPORT_FILE_UNREADABLE` and releases the reservation. A request that stalls past 2 minutes is still caught by the conditional link (zero rows matched, because its reservation was already released as abandoned), which remains the backstop.

**RL-7. Deadlock and serialisation retry, once** (NFR11.8). A transaction aborted with Prisma `P2034` is re-run once from the start (re-reading everything, so no stale value is reused); a second `P2034` answers `INTERNAL_ERROR` with nothing changed. Each re-run increments `TransactionRetries`. The retry wraps the whole transaction function in one helper used by every import transaction, so no call site retries on its own.

**RL-8. Attempt identity makes every background write idempotent** (NFR11.25; ADR-001). Every runner write (gate, settlement, result write) is conditional on the import id, status `reading` and the attempt number; settlement is also conditional on the charge's `settled = false`. A late result after a stop, delete, timeout or retry matches zero rows and writes and charges nothing. Stop and delete use conditional deletes and retry at most three times on a changed row, then `INTERNAL_ERROR` (WF6, WF7).

**RL-9. No circuit breaker** (Q5). At about 440 calls a month a breaker would rarely have enough samples to open meaningfully, and failure is already bounded three ways: each attempt ends within 10 minutes; each call is charged before it is sent, so the spend pause caps the cost of a failing provider; and the reading bulkhead (2 per task, `scalability-design.md` SC-3) caps concurrent exposure. The alarm on repeated reading failures (OB-4) tells the responder when the provider is failing. Revisit if volume grows tenfold.

**RL-10. No graceful drain on shutdown** (NFR11.9, NFR11.10, NFR11.17; Q4). On `SIGTERM` the existing shutdown closes both servers. Before closing, the runner registry aborts every in-flight reading through its `AbortSignal` and empties its queue; an aborted attempt writes nothing. (A queued reading that is not lost to shutdown but reaches its gate with under 150 s left is a different case: it is ended at once as `TIMED_OUT` by the gate, `scalability-design.md` SC-3.) The lazy 10-minute timeout is the backstop: the attempt becomes `failed` / `TIMED_OUT`, keeps its worst-case charge if a request was sent and is not counted (BR8.5). Production deploys keep `minHealthyPercent` 100, so capacity never drops during a rollout; only the readings on the replaced tasks are lost. The `TIMED_OUT` share is watched (OB-4); above 2% over 30 days, scale-in protection during a reading or a drain is reconsidered.

**RL-11. Health checks unchanged** (NFR11.3). The ALB keeps checking `/health`. The health route does not consult Bedrock, the worker pool or import state: an AI-service outage must not make tasks look unhealthy and cycle them, which would also lose in-flight readings. A task whose request loop is blocked would fail the existing check; the worker design (`performance-design.md` PD-1) is what keeps that from happening.

**RL-12. Graceful degradation and containment** (NFR11.3, NFR11.4). An AI-service failure fails only the attempt it touches; guest routes, other imports and every other route keep serving, because the model call runs off any transaction, behind the reading bulkhead, with a hard timeout. The degraded modes are explicit: Null reader (`NOT_CONFIGURED`), spend pause (`IMPORTS_PAUSED`), and the pasted-text path, which still works when the PDF bulkhead is busy.

## 3. Backup, recovery and rollback

**RL-13. Existing recovery posture, additive migration** (NFR11.11, NFR11.26). The import uses the existing RDS recovery posture (automated backups kept 30 days, deletion protection in production, single-AZ) and adds no recovery target. A restore can bring back deleted drafts, which hold redacted text and token metadata only, never a code or file bytes. The schema migration adds tables and columns only (no rename, no drop, no `NOT NULL` without a default on an existing table), so the previous task definition runs against the migrated database and the existing ECS circuit breaker and rollback runbook cover a bad deploy. Code generation states the migration's additive nature in the build plan; a non-additive change would reopen this decision.

## 4. Service level objectives

| SLO | Objective, rolling 30 days | Alert before breach | Serves |
|---|---|---|---|
| Import API availability | 99.5% of `/import` requests answer below 500 | 5 or more import 5xx in 60 minutes | NFR11.1 |
| Reading completion | 95% of attempts that sent a request end `ready` or `almost_nothing` | 3 or more failed attempts in 60 minutes | NFR11.2 |
| Reading time | 95% of successful attempts within 180 s | p95 over 150 s in 24 hours | NFR1.12 (NFR1.1) |
| Spend | month's estimate under 20 USD | product alert at 15 USD; AWS budget at 75% actual and 100% forecast | NFR5.8 |

SLI definitions, alarms and the dashboard are in `observability-design.md`.

## 5. Verification design (quality gates)

**RL-14. Test design for the reliability rules** (NFR8.1–NFR8.6).

- Coverage: a per-directory threshold for the import module in `vitest.config.ts` (80% lines, 70% branches), beside the unchanged global 80% line floor (NFR8.1).
- The Bedrock adapter is covered by a request-shape test with a mocked SDK client (no tools; guide text only in the user message; the profile ARN as model id; `maxTokens` 4,096; temperature 0; `maxAttempts` 1); it is not excluded from coverage (NFR8.2).
- Every gate of NFR8.3 stays blocking, joined by the infrastructure assertion tests (`security-design.md` SD-13).
- Flake policy (NFR8.4): time-dependent scenarios use fake timers, the injected `Clock` and `Random`, and the deterministic in-process runner; no automatic test retries are configured; a flaky test is fixed or removed before merge.
- Scenario-first through the real Fastify app with doubles only at ports (NFR8.5).
- **Real-lock tests run in CI today** (NFR8.6; closes reliability open item 2). The `backend-api` job already provides a `postgres:16` service and runs `tests/integration/*.pg.test.ts` with `RUN_DB_SMOKE_TEST=1`. The import adds `importLocking.pg.test.ts` there: a concurrent guide edit waits on Save's `FOR UPDATE` and neither write is lost; two starts at 4 of 5 let exactly one through; a forced deadlock is retried once and then answers `INTERNAL_ERROR`; a held lock with a short configured timeout rolls back. No by-hand verification is needed for these.

## Assumptions & Open Questions

1. The availability and completion objectives (99.5%, 95%) were set in the requirements stage from projected volume; the first month of real data revisits them. [assumption]
2. The runner registry that aborts readings on `SIGTERM` is per process; a task killed without `SIGTERM` (out of memory, host failure) leaves the same outcome through the lazy timeout. [assumption]
3. Prisma surfaces PostgreSQL deadlocks (`40P01`) and serialisation failures (`40001`) inside interactive transactions as `P2034`; code generation confirms this against the pinned Prisma 5 version and maps both codes if not. [assumption]
4. The SNS client's `maxAttempts: 2` is an SDK-level retry on a non-billed call and does not conflict with the "retries on billed calls are explicit" rule, which concerns the model client only. [assumption]
5. **R-05 (queued reading at the 150-second gate).** The gate writes `failed` / `TIMED_OUT` at once, conditional on import id, status `reading` and attempt number (RL-8), sends and charges nothing and does not count the attempt; the lazy timeout is no longer the path for this case, only the backstop for lost tasks (RL-10). [orchestrator assumption, for the gate]
6. **R-03 (extraction timeout).** The extraction timeout in RL-2 and RL-6 is min(20 s, intake time left − 1 s), with no worker created under 2 s left. [orchestrator assumption, for the gate]
7. **R-01 (alert delivery).** Spend-alert publishes depend on the task role's KMS permissions on the alarm topic's new customer-managed key (`security-design.md` SD-17). [orchestrator assumption, for the gate]
