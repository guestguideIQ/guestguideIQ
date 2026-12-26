# Scalability Design: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). This file turns the scalability requirements (`../nfr-requirements/scalability-requirements.md`: NFR2.8, NFR5.6, NFR5.7, NFR11.14–NFR11.22) into design decisions. Decisions carry `SC-n` identifiers. The shape was settled by `nfr-design-questions.md` Q5: each server runs at most 2 readings and 2 PDF extractions at once, so imports cannot crowd out the guest app; no queue service, no circuit breaker.

## Sources

- `nfr-design-questions.md` Q4, Q5 [Q5]
- `../nfr-requirements/scalability-requirements.md`, `performance-requirements.md` NFR2.2, NFR2.3, `reliability-requirements.md` NFR11.5, NFR11.9, NFR11.10
- `../functional-design/functional-spec.md` WF2, WF3, WF4; `rules.md` BR4.1, BR4.7, BR4.8, BR4.9, BR8.3, BR8.6
- `inception/domain-design/decisions.md` ADR-001 (in-process reading, state in the database, lazy timeout)
- `guestguideiq-app` at `80ca393`: `infra/lib/backend-api-stack.ts` lines 315–317 and 411–416 (0.5 vCPU / 1 GB tasks, 2 to 6, CPU target 70%, 60 s cooldowns, `minHealthyPercent` 100 in production); RDS `db.t4g.medium`, 20 GB with growth to 100 GB, connection alarm at 100; `docker-entrypoint.sh` (no `connection_limit`)

## 1. Scaling architecture

The import adds no compute, queue, cache or store. It scales with the existing public Fargate service: 2 to 6 stateless tasks behind the ALB, scaled on CPU at 70% (SC-5). All import state is in PostgreSQL, so any task can serve any request (SC-1). Per-task bulkheads (SC-2, SC-3) cap what one task can spend on imports, which is what protects guest routes on the same task.

```mermaid
flowchart LR
  ALB[ALB] --> R
  ALB --> T2[Other tasks, up to 6]
  subgraph TASK1 [One task: 0.5 vCPU, 1 GB]
    R[Request loop: all routes]
    WB[PDF worker bulkhead: 2 slots]
    RB[Reading bulkhead: 2 slots]
  end
  R --> WB
  R --> RB
  RB --> BR[Amazon Bedrock US profile]
  R --> DB[(PostgreSQL: import state, counters, spend)]
  RB --> DB
```

Text fallback: the ALB spreads requests over 2–6 identical tasks; inside each task the request loop serves every route, hands PDF extraction to a 2-slot worker bulkhead and background readings to a 2-slot reading bulkhead; readings call Bedrock; all state is in PostgreSQL.

## 2. Design decisions

**SC-1. Stateless tasks; the database is the only shared state** (NFR11.15). Import status, reading progress, reservations, charges and the month's spend live in PostgreSQL behind `ImportStore` and `ImportUsage`, each with an in-memory double. A task holds only transient work: an extraction in a worker, or a reading in progress, both recoverable by the lazy timeout. No sticky sessions; a status read, stop, retry or save may reach any task.

**SC-2. PDF worker bulkhead: at most 2 extraction workers per task** (NFR2.2, NFR2.8, Q5). A per-process counting semaphore of 2 guards worker creation. A third PDF start on the same task waits for a slot inside its own 30-second intake deadline; the wait counts against the deadline. The wait is abandoned as soon as under 2 s of intake time remain, and a slot acquired with under 2 s left is released without creating a worker; either way the start is refused as `IMPORT_FILE_UNREADABLE` (the reservation released, nothing counted) and recorded internally as `IntakeRefused` with `Reason` `BUSY`. A worker created after a wait gets only the time left: its timeout is min(20 s, remaining − 1 s) (`performance-design.md` PD-1, review R-03), so a start delayed by the bulkhead still answers within the deadline; the full-bulkhead slow-release scenario in PD-1 proves it. Pasted-text starts never take a slot (their detection runs on the request loop, bounded by the linear-time rule). Service-wide capacity is 4 concurrent PDF intakes at 2 tasks and 12 at 6 tasks, against a projected peak of 2.

**SC-3. Reading bulkhead: at most 2 readings in flight per task** (Q5; NFR11.14, NFR2.5). A second per-process semaphore of 2 guards readings (from gate to result write). A reading started while both slots are busy waits in a per-task FIFO holding only `{ importId, attempt, reqId }`. When it reaches a slot, its gate refuses to send if less than 150 seconds remain before the 10-minute limit (a full 120-second call plus margin, BR4.8). In that case nothing is charged or sent, and the runner ends the attempt at once (review R-05) rather than leaving it `reading` until a later status read applies the lazy timeout: in the same gate transaction it writes `failed` with reason `TIMED_OUT`, conditional on the import id, status `reading` and the attempt number (RL-8), and the attempt is not counted, exactly as a lazily timed-out attempt with nothing sent is treated (BR8.5). If the conditional write matches zero rows (the host stopped or deleted the import, or a lazy timeout or a retry got there first), it writes nothing. The outcome is recorded as `ReadingAttemptsFinished` with `Outcome` `failed` and `Reason` `TIMED_OUT`, like any other lost reading, so it counts in the lost-readings SLI and the reading-failures alarm (`observability-design.md` OB-4, OB-6). The host's next status read therefore sees `failed` straight away and can retry. Scenario (added in this stage): with the fake clock, a reading queued behind two held slots reaches its gate with 149 s left; the fake reader records no call, no charge row is written, the import reads `failed` / `TIMED_OUT` on the next `GET /import` without any time passing, and the account's monthly count is unchanged; a second case stops the import while it is queued and proves the gate's write matches zero rows. The wait is visible as `ReadingQueueWaitMs` (`observability-design.md` OB-2). Readings are mostly I/O waits; the bulkhead bounds memory (redacted text plus a 4,096-token reply) and the burst of billed calls one task can make, not CPU.

**SC-4. Concurrency arithmetic at projected and 10× load** (NFR11.14, NFR2.8).

| Quantity | Projected | 10× (NFR11.14) | Capacity at 2 tasks | Capacity at 6 tasks |
|---|---|---|---|---|
| Starts in the peak hour | 5 | 50 | — | — |
| PDF intakes in flight, average in the peak hour | under 0.1 (5 × at most 30 s ÷ 3,600 s) | under 0.5 | 4 | 12 |
| PDF intakes in flight, burst bound | 2 | 20 | 4 | 12 |
| Readings in flight, average in the peak hour | about 0.25 (5 × 180 s ÷ 3,600 s) | about 2.5 | 4 | 12 |
| Readings in flight, burst bound (every start of the hour within one reading time) | 5 | 50 | 4 | 12 |
| Status reads per second at peak | under 1 | under 10 | far above | far above |

Reconciliation (review R-05). The earlier single figure of "5 readings in flight" was the burst bound, not a steady value, and is now shown beside the average it came from. The projection is a peak hour of 5 starts (Assumptions item 1); a reading takes at most 180 s at p95, so on average about 0.25 readings are in flight in that hour, and 5 are in flight only if all of the hour's starts land within one reading time. In that burst the ALB spreads the 5 over 2 tasks, so one task holds at most 3: 2 run and 1 waits in its queue for at most one reading time, well inside the 150-second gate. At 10× (50 starts an hour) the average is about 2.5, inside the 4 slots of 2 tasks; the 50-reading burst bound would queue for several reading times, and queued readings reaching the 150-second gate end at once as `TIMED_OUT` (SC-3), but the monthly spend pause (20 USD, about 412 worst-case calls) binds long before 10× volume is sustained, which is the requirement's expected limit. Raising either slot count is a configuration change confirmed by performance validation.

**SC-5. Scaling trigger unchanged** (NFR11.16, NFR2.7). The existing CPU target (70%, 60 s cooldowns) remains the only scaling policy. Extraction is the only CPU-heavy import work and is capped at 2 workers per task; at 0.5 vCPU two busy workers can drive the task over 70% and trigger scale-out, which is the intended response. No import-specific scaling metric is added.

**SC-6. Database connections and hot rows** (NFR11.18, NFR11.19). Prisma's default pool is kept (its size follows the CPU count reported to Node; on a 0.5 vCPU task this is a single-digit pool [assumption]); at 6 tasks plus the admin service this stays well under the 100-connection alarm. Every interactive transaction waits at most 5 s and runs at most 15 s, and none spans a network call (`performance-design.md` PD-4). The two rows every import touches, the account-month counter and the month's spend row, are locked only for the database work inside one short transaction (target under 100 ms), always in the unit-wide lock order (`reliability-design.md` RL-4).

**SC-7. Scale-in and deploys lose in-flight readings by design** (NFR11.17, Q4). A task stopped by scale-in or a deploy aborts its readings and its queued readings; the lazy timeout ends them as `TIMED_OUT`. No drain and no scale-in protection are added. The share of attempts ending `TIMED_OUT` is watched (OB-4); above 2% over 30 days the decision is reopened.

**SC-8. Spend scales by cap, not by capacity** (NFR5.6, NFR5.7, Q4). The worst case per call is 0.0485 USD at the assumed price (84,000 input characters / 3 per token at 1 USD per million, plus 4,096 output tokens at 5 USD per million). 440 worst-case calls would be about 21.33 USD; the pause stops starts at 20 USD, after about 412 such calls, which at 5 imports an account is about 80 accounts. Readings already running may add at most about 0.73 USD at the projected burst bound of 5 in flight (SC-4; about 0.04 USD at the peak-hour average of 0.25) (and at most 12 × 3 × 0.0485, about 1.75 USD, with every reading slot full at 6 tasks). The typical case (about 0.0235 USD a call, about 10.3 USD a month) stays under the 15 USD alert. The trial's real prices replace these figures.

**SC-9. Data growth needs no partitioning** (NFR11.20, NFR11.21, NFR11.22). At most one `PropertyImport` per property (under 500 KB each), one usage record per start and at most 3 charge rows per attempt. Indexes: unique `PropertyImport.propertyId`; `ImportUsageRecord (accountId, monthKey)`; `ModelCallCharge (usageRecordId)`; the month's spend keyed by `monthKey`. Growth stays under 1% of the 20 GB allocation in the first year; no partitioning, archiving or purge job is added. Drafts have no expiry (decision D-F8).

## 3. Capacity thresholds that would change this design

| Signal | Threshold | Response |
|---|---|---|
| `IntakeRefused` with `Reason` `BUSY` | any in a month | Performance validation reviews raising the worker slots or the task size (infrastructure design) |
| `ReadingQueueWaitMs` p95 | over 30 s in a week | Raise reading slots to 3 after checking task memory |
| `TIMED_OUT` share of attempts | over 2% in 30 days | Reopen no-drain (scale-in protection during a reading, or a drain) |
| Imports started | over 2,000 a month | Revisit the spend cap and the in-process runner (ADR-001) with the product owner |

## Assumptions & Open Questions

1. The load projection (about 400 imports a month and a peak hour of 5 starts, giving about 0.25 readings in flight on average in that hour and a burst bound of 5, SC-4) is a product estimate; the first month of usage records replaces it. [assumption]
2. Prisma's default pool size on a Fargate task with 0.5 vCPU depends on what `os.availableParallelism()` reports inside the container; it is not set explicitly today and is read at performance validation. [assumption]
3. The 150-second minimum remaining time at a queued reading's gate (SC-3) is set in this stage as one full call plus margin. [assumption]
4. The `BUSY` refusal reuses `IMPORT_FILE_UNREADABLE`, whose copy suggests another file or pasting text; at the projected load it should not occur, and the metric shows if it does. Giving it distinct copy would be a further contract addition and is not proposed. [assumption]
5. The capacity thresholds in section 3 are starting values for performance validation. [assumption]
6. **R-05 (in-flight figures and the 150-second gate).** The projected in-flight readings are restated as an average (about 0.25 in the peak hour) and a burst bound (5), which reconciles them with the hourly estimate and the 4-slot capacity at 2 tasks (SC-4). A queued reading refused at the 150-second gate is ended at once as `failed` / `TIMED_OUT` in the gate transaction, conditional on attempt identity and not counted, instead of waiting for the lazy timeout (SC-3). [orchestrator assumption, for the gate]
7. **R-03 (bulkhead wait inside the deadline).** A start waiting for a PDF worker slot abandons the wait, and a slot acquired late creates no worker, when under 2 s of intake time remain; a worker created after a wait gets min(20 s, remaining − 1 s) (SC-2, `performance-design.md` PD-1). [orchestrator assumption, for the gate]
