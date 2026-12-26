# Performance Design: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). This file turns the performance requirements (`../nfr-requirements/performance-requirements.md`, NFR1.x and NFR2.x) into design decisions. Decisions carry `PD-n` identifiers; each names the requirement IDs it serves. Everything here was settled by `nfr-design-questions.md` Q2, Q3 and Q5 (orchestrator-selected on your instruction, confirmed in the consolidated summary) or follows from the requirements without a new choice.

## Sources

- `nfr-design-questions.md` Q2, Q3, Q5 [Q2] [Q3] [Q5]
- `../nfr-requirements/performance-requirements.md`, `scalability-requirements.md`, `security-requirements.md` (`## Review` R-10, R-11), `tech-stack-decisions.md` TS-2, TS-3, TS-4, TS-5, TS-14
- `../functional-design/functional-spec.md` WF2, WF3, WF4, WF9; `rules.md` BR1.5, BR1.6, BR1.8, BR3.9, BR3.10, BR4.7, BR4.8
- Contract C1 client timing and C3 `retry`, `timeouts`, `inputCeiling` (`../../../inception/contract-design/contract-summary.md`)
- `guestguideiq-app` at `80ca393`: `infra/lib/backend-api-stack.ts` (0.5 vCPU / 1 GB tasks, 2 to 6, CPU target 70%, ALB idle timeout at its 60 s default); `src/app.ts` (Fastify global body limit unchanged at 1 MB); `docker-entrypoint.sh` (no `connection_limit` in `DATABASE_URL`)

## 1. Latency budgets

| Path | Budget (server side) | How the budget is spent | Serves |
|---|---|---|---|
| `POST /import` (PDF) | 30 s hard deadline from the first body read to the link commit | authentication and ownership in `onRequest`, before any body byte is read (`security-design.md` SD-1) → body read and multipart limits (under 2 s at 10 MB on the ALB path) → wait for a worker slot, if both are busy (SC-2) → worker extraction plus detection, at most min(20 s, time left − 1 s), no worker if under 2 s are left (PD-1) → main-loop token build, under 1 s → deadline check → link transaction, start wait capped at min(5 s, time left) | NFR1.4, NFR1.11 |
| `POST /import` (pasted text) | Same 30 s deadline; expected under 1 s | detection on the main loop (at most 20,000 characters) → link transaction | NFR1.4, NFR2.6 |
| Background reading attempt | 10 minutes hard, 180 s target at p95 | gate transaction (under 100 ms) → model call, at most 120 s → at most 2 throttle waits (see PD-5) → settle, parse, result write (under 1 s) | NFR1.1, NFR1.3 |
| `GET /import` | p95 under 300 ms | one indexed read by `propertyId`; the lazy-timeout conditional update only when the import is `reading` and past 10 minutes | NFR1.5 |
| allowance, contents, edit, retry, stop, delete | p95 under 1 s | one or two indexed reads plus one short transaction; no network call | NFR1.6 |
| `POST /import/save` | p95 under 2 s, never over 15 s | one interactive transaction with the guide row lock (`maxWait` 5 s, `timeout` 15 s) | NFR1.7 |

The owner app's 60-second start timeout and the ALB's 60-second idle timeout both sit above the 30-second deadline, so the server always answers first (NFR1.11). No change to the ALB idle timeout is needed.

## 2. Design decisions

**PD-1. Extraction and PDF detection run in a short-lived `worker_threads` worker, never on the request loop** (NFR2.2, NFR2.3, NFR2.6, NFR1.4). One worker is created per PDF intake with `resourceLimits.maxOldGenerationSizeMb: 256` and terminated by the main thread when its own timeout passes. The timeout is not a fixed 20 s (review R-03): time already spent reading the body and waiting for a worker slot (SC-2) comes out of the same 30-second intake deadline, so the timeout is computed when the slot is acquired, just before the worker is created:

| Step | Rule |
|---|---|
| Margin kept for the main loop | 1,000 ms, the budget of the token build after the worker returns (section 1); the deadline check and the link transaction's `maxWait` of min(5 s, time left) then use whatever is left |
| Refuse without a worker | if under 2,000 ms of intake time remain when the slot is acquired, the slot is released at once, no worker is created, and the start is refused as `IMPORT_FILE_UNREADABLE` (reservation released, nothing counted), recorded internally as `IntakeRefused` with `Reason` `BUSY` |
| Worker timeout | min(20,000 ms, remaining intake time − 1,000 ms), so at least 1,000 ms when a worker is created and never past the deadline |
| Slot wait | bounded by the same rule: the wait for a slot is abandoned, with the same `BUSY` refusal, as soon as under 2,000 ms remain, so a waiting start never outlives the deadline |

`BUSY` therefore means "intake time ran out before extraction could start", whether the time went on a slow upload or on a full bulkhead; the two are told apart, when it matters, by `IntakeDurationMs` and `ExtractionDurationMs`. A start can thus never run past 30 s plus a commit already in progress (RL-6), whatever the upload speed and however full the bulkhead.

The worker factory, the semaphore and the clock are injected, so this rule is tested with fake timers and a fake worker that finishes when the test says. **Full-bulkhead slow-release scenario** (added in this stage), through the real app with the fake worker factory: two PDF starts hold both slots with workers that do not finish; a third start's body is read at t = 3 s and it waits. (a) The first slot is released at t = 20 s: the third start's worker is created with a timeout of min(20 s, 30 − 20 − 1) = 9 s, the fake worker is held past it, the worker is terminated at t = 29 s, and the start answers `IMPORT_FILE_UNREADABLE` before t = 30 s with the reservation released. (b) No slot is released: the wait is abandoned as soon as under 2 s remain (t just past 28 s), no worker is created (the factory records no call), and the start answers `IMPORT_FILE_UNREADABLE` with `IntakeRefused` `Reason` `BUSY`. (c) A slow upload with a free slot: the body read ends at t = 28.5 s, the slot is acquired and released at once without a worker, and the start answers the same `BUSY` refusal. In every case the response arrives before the 30-second deadline, nothing is counted, and the worker factory is never asked for a third concurrent worker.

The file buffer is transferred to the worker (an `ArrayBuffer` transfer, not a copy), so the main thread drops its reference at hand-off. The worker returns only the redacted text, the token map and the detected values; the unredacted text never crosses back to the main loop. A worker is never reused, so no state crosses between files (TS-3). Worker slots are governed by the per-task bulkhead in `scalability-design.md` SC-2.

**PD-2. Two text limits, written as design rules** (Q2; resolves review R-10; NFR1.8, NFR1.10, NFR10.4).

| Rule | Limit | Where checked | Outcome when exceeded |
|---|---|---|---|
| DR-T1 Extracted-text runaway guard | 200,000 characters of extracted text | inside the worker, during extraction: the worker stops reading further pages as soon as the running count passes the limit | `422 IMPORT_FILE_UNREADABLE` with `details: [{ "reason": "TEXT_TOO_LONG" }]` |
| DR-T2 Model input ceiling (`inputCeiling` of contract C3) | 80,000 characters of redacted text | after code removal, before the deadline check and before any import is created | `422 IMPORT_FILE_UNREADABLE` with `details: [{ "reason": "TEXT_TOO_LONG" }]` |

Both refusals release the reservation as every intake refusal does (WF2 step 5), send nothing, charge nothing and count nothing. Pasted text is capped at 20,000 characters upstream (`IMPORT_TEXT_TOO_LONG`), so it can never reach either rule. The `details.reason` value is an additive contract change for U3; it is specified in `security-design.md` SD-9 and listed at the gate. The 20,000-character model input figure confirmed in the requirements questions Q3 is recorded as amended to 80,000 (requirements review R-01); this file is where the amendment is now stated as a design rule.

**PD-3. Code detection is proved linear by scaling, not by a tight wall-clock bound** (Q3; resolves review R-11; NFR10.11, NFR2.6). The primary control is the blocking lint rule (`eslint-plugin-regexp` `no-super-linear-backtracking` and `no-super-linear-move` as errors over the detection and output-parser modules, TS-14). The test is a growth-ratio test:

- Inputs: the adversarial fixture family (repeated keywords, near-miss values, long digit and whitespace runs, unterminated keyword lines) at 25,000, 50,000, 100,000 and 200,000 characters.
- Each size is timed as the median of 5 runs after 2 warm-up runs, using `process.hrtime.bigint()`.
- Pass: every doubling step's time ratio is at most 3.0 (a linear pass gives about 2; a quadratic pass gives about 4), and the 200,000-character case finishes within a generous 5 s absolute bound.
- No sleeps and no retries; the test runs in the ordinary Vitest suite (NFR8.4).

This replaces the 500 ms bound of NFR10.11 and the "well under 50 ms" figure of NFR10.12 as test oracles. The 50 ms figure remains a design expectation for pasted text on the main loop, not a test.

**PD-4. No transaction is held across a network call or a wait** (NFR2.5, NFR11.18). The runner's sequence is strictly: gate transaction commits → model call → settlement transaction. Back-off waits happen between transactions. The SNS publish of the spend alert (BR8.8) happens after the claim transaction commits. Code generation adds a test with a transaction double that records whether the fake reader or fake publisher was invoked while a transaction was open, and fails if so.

**PD-5. Throttle retry timing** (Q5; NFR1.3; contract C3 `retry`). At most 3 calls per attempt (the first plus 2 retries), only on `ThrottlingException`. Wait before retry *n* is drawn uniformly from 0 to min(8 s, 2 s × 4^(n−1)): 0–2 s before the first retry and 0–8 s before the second, averaging about 1 s and 4 s. This is "exponential with full jitter, base 2 s, cap 8 s" as contract C3 states, with a growth factor of 4 so the two waits average the 1 s and 4 s of Q5; the full detail is in `reliability-design.md` RL-1. A retry is skipped, and the attempt fails with `THROTTLED`, if the wait plus a full 120-second call would pass 10 minutes from `currentAttemptStartedAt` (BR4.8).

**PD-6. Model call shape bounds both latency and cost** (NFR1.8, NFR1.9; TS-4). Converse, no streaming, temperature 0, `maxTokens` 4,096, fixed instructions under 4,000 characters in `system`, the redacted text (at most 80,000 characters, PD-2) as the only user content. The per-call abort is an `AbortSignal` at 120 s combined with the request handler's `requestTimeout` at the same value, so a stalled socket cannot outlive the signal.

**PD-7. Status reads are cheap by construction** (NFR1.5). `PropertyImport` has a unique index on `propertyId` (one import per property, BR1.13), so every route's first read is a single index lookup. The lazy timeout is one conditional update executed only when the row is `reading` and older than 10 minutes, which is rare. There is no cache: import state must be read fresh from the database on any task (NFR11.15), and a cache would add a consistency problem for under 1 read a second at peak.

**PD-8. No caching, CDN or response compression change** (NFR1.5–NFR1.7). Every import response is `Cache-Control: no-store` (`security-design.md` SD-7), so neither the ALB path nor any intermediary may cache it. Responses are small JSON except contents (at most about 500 KB including the 80,000-character text), which is within the existing setup.

**PD-9. Connection pooling unchanged** (NFR11.18). Prisma keeps its default pool; no `connection_limit` is added. Bounding transaction wait (5 s) and duration (15 s) and never holding a transaction across a network call keeps each connection's hold short. See `scalability-design.md` SC-6 for the connection arithmetic.

**PD-10. The reading trial records lengths and times** (NFR1.2, NFR1.13). The trial script writes, per guide, page count, extracted and redacted character counts and reading time, numbers only, to the operator's local folder; the product owner is told before release if any guide's redacted text exceeds 72,000 characters (within 10% of DR-T2) or any reading exceeds 180 s.

**PD-11. Guest-app protection is verified by a by-hand load trial** (NFR2.1, NFR2.4). Method as in NFR2.4: guest traffic replayed at the recent peak rate while each task runs 2 concurrent maximum-size PDF intakes for 10 minutes, with the Null reader (the real model is never called by a load script, NFR9.1). Pass: guest-route p95 server time within 10% of the 7-day pre-release baseline taken from request-log durations (`observability-design.md` OB-6). The same run confirms the 256 MB heap cap keeps task memory under the 70% memory alarm with 2 workers (NFR2.3).

**PD-12. Task size, scaling policy and ALB timeout are not changed** (NFR2.7, NFR1.11). The import fits 0.5 vCPU and 1 GB per task through the bulkheads (SC-2). Any change of task size is for infrastructure design.

## 3. Illustrative shape of the intake deadline (interface level)

```ts
// performance-design PD-1, PD-2; reliability-design RL-6
interface IntakeDeadline {
  readonly startedAt: number; // first body read (BR1.8)
  remainingMs(now: number): number; // 30_000 - elapsed, never below 0
  assertTime(now: number): void; // throws IntakeTimedOut -> IMPORT_FILE_UNREADABLE
  // PD-1 (review R-03): null when under 2_000 ms remain (refuse as BUSY, create no worker);
  // otherwise min(20_000, remainingMs(now) - 1_000)
  workerTimeoutMs(now: number): number | null;
}
```

## Assumptions & Open Questions

1. The 2-second body-read estimate for a 10 MB upload assumes a reasonable host connection; a slow upload consumes the same 30-second deadline and is refused as unreadable, which the owner app already words as "try another file, or paste your listing text". [assumption]
2. Transferring the file buffer to the worker needs the multipart layer to hand over a standalone `ArrayBuffer` (not a slice of a pooled `Buffer`); code generation copies once into a fresh buffer if the plugin returns a pooled slice. [assumption: to be confirmed against `@fastify/multipart` at code generation]
3. The ratio threshold of 3.0 in PD-3 is chosen to separate linear (about 2) from quadratic (about 4) growth with margin for CI noise; if it proves noisy, the median count rises before the threshold changes. [assumption]
4. PD-10's 72,000-character warning line is 10% under the DR-T2 ceiling, as NFR1.13 asks. Whether real guides approach it is unknown until the trial. [assumption]
5. Open for the gate: the `TEXT_TOO_LONG` detail is an additive change U3 must render (see `security-design.md` SD-9).
6. **R-03 (worker timeout inside the intake deadline).** The worker timeout is min(20 s, remaining intake time − 1 s margin for the main-loop token build); no worker is created, and the start is refused as `BUSY`, when under 2 s of intake time remain; the slot wait is bounded by the same rule; the full-bulkhead slow-release scenario is added (PD-1). The 1 s margin is the token build's own budget in section 1; if the trial or the load trial shows the token build taking longer for a 200,000-character extraction, the margin rises before the 2 s floor does. [orchestrator assumption, for the gate]
7. **R-02 (authentication before the body).** The start's latency budget now begins with authentication and ownership in `onRequest`, before the body is read and before the 30-second clock starts (`security-design.md` SD-1); their database read is not charged to the intake deadline. [orchestrator assumption, for the gate]
