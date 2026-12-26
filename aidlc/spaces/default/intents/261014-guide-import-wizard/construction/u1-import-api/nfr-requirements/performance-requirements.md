# Performance Requirements: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). Every requirement below inherits its inception NFR ID (`../../../inception/requirements-analysis/requirements.md`) and adds a sub-number. Targets were confirmed in `nfr-requirements-questions.md` Q3 (orchestrator-selected on your instruction, confirmed in the consolidated summary). Workflow and rule references (WF, BR) point to `../functional-design/functional-spec.md` and `rules.md`.

## Sources

- `nfr-requirements-questions.md` Q1, Q2, Q3, Q4 [Q3]
- Inception NFR1, NFR2, NFR10 and requirements review R-08 (NFR2 needs a numeric tolerance)
- Contract C1 client timing table and C3 timeouts (`../../../inception/contract-design/contract-summary.md`)
- Functional design WF2, WF3, WF4, BR1.8, BR3.9, BR3.10, BR4.7, BR4.8
- Infrastructure as read at `guestguideiq-app` `80ca393`: `infra/lib/backend-api-stack.ts` (Fargate tasks of 0.5 vCPU and 1 GB, 2 to 6 tasks, scale on CPU at 70%; RDS PostgreSQL 16 on `db.t4g.medium`, single-AZ; ALB idle timeout left at its 60-second default)

## 1. Response time and duration targets

| ID | Requirement | Target | Measured by | Source |
|---|---|---|---|---|
| NFR1.1 | Reading time for a guide of up to 25 pages | 95% of reading attempts that end `ready` or `almost_nothing` finish within 180 seconds of `currentAttemptStartedAt`, over a rolling 30-day window | Per-attempt reading-duration metric (observability NFR11.12); usage-record milestones `startedAt` to `readingFinishedAt` for the record-based view | NFR1, Q3 |
| NFR1.2 | Reading trial timing | Every trial guide (WF12) reads within 180 seconds with the chosen model; a guide over the limit is reported to the product owner before release | Trial script output, by hand | NFR1, BR11.2 |
| NFR1.3 | Per-call and per-reading bounds | One model call is abandoned at 120 seconds (BR3.10). A reading attempt never runs past 10 minutes from `currentAttemptStartedAt` (BR4.7, BR4.8). Throttling back-off is exponential with full jitter, base 2 s, cap 8 s, at most 3 calls per attempt (BR3.9) | Scenario tests with a moved clock and the slow and throttled fake replies | NFR1, contract C3 |
| NFR1.4 | Start (`POST /import`) server time | From the first body read to the commit of the link transaction: at most 30 seconds, enforced as a deadline (BR1.8, resolved for R-09 in reliability NFR11.7). Text extraction alone: at most 20 seconds wall-clock, enforced inside the extraction worker | Scenario tests with a slow extraction double; intake-duration metric | NFR1, NFR10, Q3 |
| NFR1.5 | Status read (`GET /import`) | 95th percentile under 300 ms server-side over a rolling 30-day window, including the lazy-timeout check | Request-log durations for the route | NFR1, Q3 |
| NFR1.6 | Other import routes (allowance, contents, edit, retry, stop, delete) | 95th percentile under 1 second server-side; every call completes inside the owner app's 15-second client timeout | Request-log durations | NFR1; contract client timing [assumption: the 1-second figure is derived here from the 15-second client timeout, not stated upstream] |
| NFR1.7 | Save (`POST /import/save`) | 95th percentile under 2 seconds server-side; never more than the 15-second interactive-transaction limit (NFR11.5) | Request-log durations | NFR1; contract client timing [assumption: derived here] |

## 2. Model call budget (latency and cost bound together)

| ID | Requirement | Target | Source |
|---|---|---|---|
| NFR1.8 | Input ceiling per call | At most 80,000 characters of redacted text in the user message, so a 25-page guide (about 37,500 characters at an estimated 1,500 a page) fits with room for denser pages; the fixed instructions are counted separately and kept under 4,000 characters. Raised from Q3's 20,000 to resolve review R-01 (Assumptions & Open Questions, item 1). Pasted listing text is capped at 20,000 characters upstream and always fits | Q3 as amended by review R-01; contract C3 `inputCeiling` (the contract leaves its value to NFR work, so raising it is not a contract change) |
| NFR1.9 | Output ceiling per call | `maxTokens` 4,096 (unchanged); temperature 0; no streaming | Q3; contract C3 `inferenceConfig` |
| NFR1.10 | A PDF whose redacted text exceeds NFR1.8 | Never truncated silently and never split across calls. It is refused at intake, before the import is created and before any model call, so nothing is sent, charged or counted. The refusal uses the existing `422 IMPORT_FILE_UNREADABLE` code and its existing copy, as an extracted-text-length limit under BR1.6; no new code, no contract change and no functional-rule change. BR1.5's 25-page ceiling stands. The refusal is visible in metrics as `IntakeRefused` with the internal reason `TEXT_TOO_LONG` (observability NFR11.12), never in the API | Q3; BR1.6; BR3.4 "nothing guessed"; review R-01 |
| NFR1.13 | Trial records text lengths | The reading trial (US11.1, WF12) records, for each trial guide, its page count, extracted character count and redacted character count (numbers only, never text), and the product owner is told before release if any real guide's redacted text exceeds 80,000 characters or comes within 10% of it | Trial script output, by hand; BR11.1, BR11.2; review R-01 |

## 3. Guest app protection (NFR2)

| ID | Requirement | Target | Measured by | Source |
|---|---|---|---|---|
| NFR2.1 | Guest-route latency during imports | The 95th-percentile server time of guest routes (stay-token routes) during a trial import load is no more than 10% above the baseline measured over the 7 days before release | Request-log durations for guest routes, before and during the load (NFR2.4) | NFR2, Q3, requirements review R-08 |
| NFR2.2 | Extraction off the request loop | PDF parsing runs in a `worker_threads` worker, one worker per extraction, at most 2 concurrent extraction workers per task; a third start on the same task waits for a free worker inside its own 30-second deadline | Scenario test that a long extraction does not delay a concurrent health or guest request | NFR2, NFR10, BR1.7 |
| NFR2.3 | Worker resource bounds | Each extraction worker runs with a V8 heap limit of 256 MB (`resourceLimits.maxOldGenerationSizeMb`) and is terminated on its 20-second wall-clock limit; with 2 workers the task's memory stays under the existing 70% memory alarm | Test with the largest allowed and the compression-bomb fixture; performance validation | NFR2, NFR10 |
| NFR2.4 | Trial import load (method) | In a non-production environment or a quiet production window: guest traffic replayed at the recent peak rate while 2 concurrent maximum-size PDF intakes run per task, repeated for 10 minutes. Model calls are not needed to load the CPU (extraction is the heavy part), so the reader is the Null adapter or the load runs pasted text; the real model is never called by an automated load script (NFR9.1) | Performance-validation stage, by hand | NFR2, NFR9 |
| NFR2.5 | No transaction held across a network call | No interactive transaction is open while a model call, a back-off wait, an SNS publish or the extraction worker runs; gate and settlement transactions (WF3) wrap database work only | Code review; a test asserting the fake reader is never called inside a transaction double | NFR2, BR4.4 |
| NFR2.6 | Reading runner and detection cost on the event loop | The background reading does only I/O waits plus parsing of a reply of at most 4,096 tokens (and the linear-time link and contact count of security NFR12.18) on the main loop; no PDF work runs there. Code detection for a PDF runs inside the extraction worker (security NFR10.12); only pasted text, at most 20,000 characters, is detected on the main loop. All detection patterns are linear-time, proven by a 200,000-character adversarial fixture finishing within 500 ms (security NFR10.11) | Code review; lint rule; timing tests with the adversarial fixture | NFR2, review R-06 |

## 4. Resource constraints (as found)

| ID | Constraint | Value | Source |
|---|---|---|---|
| NFR2.7 | Task size is not changed by this unit | 0.5 vCPU and 1 GB per task, 2 to 6 tasks; the import must fit these. A change of task size is an infrastructure-design decision, not taken here | `infra/lib/backend-api-stack.ts` lines 315–317, 411 |
| NFR1.11 | Load-balancer idle timeout | The 60-second ALB idle timeout is unchanged; the 30-second intake deadline (NFR1.4) stays inside it, and the owner app's 60-second start timeout matches it | contract C1 `POST /import` description |

## Assumptions & Open Questions

1. **Decided (review R-01), for the gate: the model input cap is raised from 20,000 to 80,000 characters of redacted text per call; the output cap stays 4,096 tokens.** A 25-page guide at about 1,500 characters a page is about 37,500 characters [assumption: page density not measured; NFR1.13 measures it at the trial], so the 25-page limit BR1.5 and AC4.1.1 promise is met without any new refusal. Text still over 80,000 characters after extraction and redaction is refused with the existing `IMPORT_FILE_UNREADABLE` code and copy under BR1.6's extracted-text-length limit, so no contract or functional-rule change is needed, and BR1.5's 25-page ceiling stands. The cost effect is recomputed in `scalability-requirements.md` NFR5.6 and NFR5.7: the worst case per call rises from about 0.0285 to about 0.0485 USD, and 440 worst-case calls a month would reach about 21.33 USD, above the 20 USD cap, which then binds through the pause (BR8.9). A larger input also lengthens reading time; the 180-second target (NFR1.1) is unchanged and the trial confirms it (NFR1.2). Known gap: the existing `IMPORT_FILE_UNREADABLE` copy does not tell the host the file was too long to read, which the product owner may want to revisit in U3's copy. [orchestrator assumption, for the gate]
2. The 1-second and 2-second targets in NFR1.6 and NFR1.7 are derived in this stage from the client timeouts and the transaction limit; they were not in Q3. [assumption]
3. The guest-route baseline for NFR2.1 assumes the existing request logger records a per-request duration that can be grouped by route. [assumption: checked by reading `src/lib/logger.ts` comments only, not the log output]
4. NFR2.2's limit of 2 concurrent workers per task is sized for the projected load (scalability NFR11.14); it is a starting value for performance validation to confirm. [assumption]
