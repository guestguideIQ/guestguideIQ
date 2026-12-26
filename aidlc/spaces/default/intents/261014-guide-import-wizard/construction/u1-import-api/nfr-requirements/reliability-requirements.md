# Reliability Requirements: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). Requirement IDs inherit the inception NFR they refine. Availability, data-integrity and recovery requirements use **NFR11**, the next free top-level number, because the inception list (NFR1–NFR10) has no reliability NFR; they derive from AC4.6.1–AC4.6.4, AC6.4.6, AC8.1.3, the functional-design review findings R-07 to R-09 and Q4. The quality perspective (NFR8, testing gates) is adopted inline in section 5. NFR11 is shared with `scalability-requirements.md` and `observability-requirements.md`; each sub-number is used once.

## Sources

- `nfr-requirements-questions.md` Q4 and Q6 [Q4]
- Functional-design review R-07, R-08, R-09 (`../functional-design/functional-spec.md` `## Review`)
- Functional design WF2–WF10, BR1.8, BR4.1–BR4.10, BR5.1–BR5.4, BR7.2–BR7.4, BR8.3, BR8.6
- Inception NFR1, NFR8, NFR9
- `infra/lib/backend-api-stack.ts` at `80ca393`: RDS single-AZ with 30-day backups and deletion protection in production; ECS deployment circuit breaker with rollback; 2 to 6 tasks; `src/server.ts` closes both HTTP servers on `SIGTERM`
- Team Testing Posture (`aidlc/spaces/default/memory/team.md`); `vitest.config.ts` sets a global line threshold of 80 only
- Project corrections: one honest notification tier; runbooks as manual procedures for a single responder

## 1. Service level objectives

Every SLO is measured over a rolling 30-day window. Every alert threshold fires before the objective is breached. All alerts go to the one existing notification channel (observability NFR11.13).

| ID | SLO | Objective | Error budget at projected load | Alert threshold (below breach) | Source |
|---|---|---|---|---|---|
| NFR11.1 | Import API availability | 99.5% of requests to `/import` routes answer with a status below 500, over a rolling 30-day window | About 130 failed requests in 26,000 | 5 or more import-route 5xx answers within 60 minutes; the existing ALB alarm (more than 10 target 5xx in 5 minutes) stays as is | AC4.6.1 [assumption: objective set here] |
| NFR11.2 | Reading completion | 95% of reading attempts that sent a model request end `ready` or `almost_nothing`, over a rolling 30-day window. Bad: `failed` with `READING_FAILED` (any reader code) or `TIMED_OUT`. Excluded: host stop or delete, and intake refusals (too large, scanned, encrypted and similar), which are the host's file, not the service | About 22 failed attempts in 440 | 3 or more failed attempts within 60 minutes (repeated reading failures, Q6) | NFR1, Q6 [assumption: objective set here] |
| NFR1.12 | Reading time | NFR1.1: 95% of successful attempts within 180 seconds, over a rolling 30-day window | 5% of successful attempts | The 95th percentile of reading duration over the trailing 24 hours exceeds 150 seconds | NFR1, Q3 |
| NFR5.8 | Spend | The month's estimate stays under 20 USD; at 20 USD starts pause (NFR5.3) | — | 15 USD product alert (NFR5.2); AWS budget at 75% actual and 100% forecast (NFR5.4) | NFR5, C-F1 |

## 2. Fault tolerance and graceful degradation

| ID | Requirement | Verification | Source |
|---|---|---|---|
| NFR11.3 | An AI-service failure is contained: throttling, timeout, unavailability, a refusal or a bad reply ends that attempt as `failed` with a content-free reason; no other route, the guest app, or other imports are affected; the host can retry (counted again only if it succeeds, BR8.4) | Fake replies for each failure; scenario that guest routes answer during a failing reading | BR3.11, BR4.5, BR4.10 |
| NFR11.4 | An unconfigured environment reads nothing: the Null reader answers `NOT_CONFIGURED` without a network call | Config test | contract C3 `null` adapter |
| NFR11.9 | No graceful drain on shutdown (Q4). On `SIGTERM` the server stops accepting requests and aborts in-flight readings through their `AbortSignal`; an aborted attempt writes nothing. The lazy 10-minute timeout is the backstop: the attempt becomes `failed` with `TIMED_OUT`, keeps its worst-case charge if a request was sent and is not counted (BR8.5) | Scenario with an aborted runner and a moved clock | Q4, BR4.7, BR4.9 |
| NFR11.10 | Lost readings are watched: if more than 2% of reading attempts end `TIMED_OUT` over a rolling 30-day window, the "no drain" decision is reopened (scale-in protection during a reading, or a drain) | Metric (observability NFR11.12) | Q4; scalability NFR11.17 |

## 3. Data integrity and concurrency (closing review findings R-07 to R-09)

| ID | Requirement | Resolves | Verification | Source |
|---|---|---|---|---|
| NFR11.23 | Every multi-write step runs in one Prisma interactive transaction; every store a transaction touches is built from the transaction handle | — | Scenario tests with transaction-bound doubles that roll back (BR7.17) | BR7.2 |
| NFR11.5 | Interactive transaction limits: `maxWait` 5 seconds to start, `timeout` 15 seconds to run, isolation Read Committed (the PostgreSQL default). A transaction that cannot start or finish in time rolls back and answers `INTERNAL_ERROR` with nothing changed | R-08 (second half) | Test with a held lock and a short configured timeout | Q4, R-08 |
| NFR11.6 | Save locks the `GuideContent` row with an explicit locking read on the transaction handle: a parameterised `SELECT … FOR UPDATE` through Prisma's tagged-template raw query, never the unsafe string form. The lock is held until commit or rollback | R-08 (first half) | Integration test against PostgreSQL: a concurrent guide edit waits and neither write is lost [assumption: needs a real database, see item 2] | Q4, BR7.3 |
| NFR11.24 | Lock-order exceptions are written down as justified. The unit-wide order is import, usage record and charges, account-month counter, month's spend (BR8.3). Two transactions depart from it: Save locks the guide row first and touches the usage record before the import; retry touches the counter before the usage record. Neither can deadlock with the ordered transactions, because their conditional updates act on disjoint import statuses: Save matches status `ready`, retry matches `failed`, while the runner's gates and settlement, stop and the lazy timeout match `reading`; and the reserve and release paths that lock the counter first touch only intake usage records, which no import-first transaction locks. Code generation states this reason beside BR7.3 and BR8.3 in code comments citing this ID | R-07 | Review; the deadlock metric (observability NFR11.12) stays at zero | Q4, R-07 |
| NFR11.8 | A transaction the database aborts as a deadlock or serialisation failure (Prisma `P2034`) is retried once from the start, then answers `INTERNAL_ERROR` with nothing changed; each such retry increments a content-free counter | — | Test with a double that raises the error once and twice | BR8.3, Q4 |
| NFR11.7 | The 30-second intake deadline covers the commit attempt: it is checked after code removal and again immediately before the link transaction (WF2 step 12) begins; the link transaction's start wait is bounded by the time left, capped at 5 seconds; a commit already in progress is not interrupted. A request that stalls past 2 minutes is caught by the conditional link (zero rows matched, `IMPORT_FILE_UNREADABLE`), which stays the backstop | R-09 | Scenario with a slow extraction double at 29 s and 31 s, and with a stall past 2 minutes | Q4, R-09, BR1.8 |
| NFR11.25 | Every runner write is conditional on the import id, status `reading` and the attempt number, so a late result after a stop, delete, timeout or retry writes nothing and charges nothing twice | — | Scenario with a late fake reply | BR4.3, BR5.2 |

## 4. Backup and recovery

| ID | Requirement | Source |
|---|---|---|
| NFR11.11 | The import uses the existing database's recovery posture (automated backups kept 30 days, deletion protection in production, single-AZ) and adds no recovery target of its own. A restore may bring back drafts deleted since the backup; drafts hold redacted text and token metadata only, never code values or file bytes, so a restore exposes no secret. The 30-day backup window is part of the disclosure (security NFR12.15) | `infra/lib/backend-api-stack.ts` lines 263–293; C-R4 |
| NFR11.26 | Rollback of a deploy uses the existing ECS circuit breaker and rollback runbook. The import's schema migration is additive (new tables and columns only), so the previous task definition runs against the migrated database | team Artifact versioning/rollback [assumption: additive migration to be confirmed at code generation] |

## 5. Verification and quality gates (NFR8, NFR9)

| ID | Requirement | Verification | Source |
|---|---|---|---|
| NFR8.1 | Coverage on the new import module: 80% lines and 70% branches, enforced in the backend test runner's own config by a per-directory threshold, as well as in CI; the existing global 80% line floor is unchanged | `vitest.config.ts` threshold; CI `backend-api` job | NFR8, Q6 |
| NFR8.2 | The Bedrock adapter is covered by a request-shape test with a mocked SDK client (no tools; guide text only in the user message, never in system; the inference-profile ARN as model id; `maxTokens` 4,096; temperature 0; client `maxAttempts` 1); it is not excluded from coverage | Unit test | NFR8, contract C3 `testing` |
| NFR8.3 | Build, lint, type-check, tests, coverage, `npm audit`, gitleaks and semgrep are blocking on every pull request; the new infrastructure assertion tests join them (NFR12.10) | CI | project Mandated rules |
| NFR8.4 | Flaky-test policy: time-dependent scenarios use fake timers and the deterministic in-process runner, never real timers or sleeps; no automatic test retries are configured; a test found flaky is fixed or removed before the pull request merges | Runner config has no retry setting; review | Q6, team Testing Posture |
| NFR8.5 | Scenario-first ordering: each workflow's given/when/then scenario is written before its code, through the real Fastify app with doubles only at ports (database, reader, publisher, clock) | Review | team Testing Posture |
| NFR8.6 | Concurrency rules that a double cannot prove (row locks, `FOR UPDATE`, deadlock retry) are covered by tests against a real PostgreSQL, if the team accepts a database in CI; otherwise they are listed as manual verification at performance validation | Open item 2 | R-08 |

## Assumptions & Open Questions

1. The availability and reading-completion objectives (99.5% and 95%) are set in this stage from the projected volume; they were not stated upstream. With about 440 readings a month, a 30-day window holds enough events for a meaningful ratio; a 7-day window would not. [assumption]
2. Open: the backend's scenario tests use in-memory doubles, so nothing today exercises a real row lock. Whether CI gains a PostgreSQL service for the few lock and deadlock tests (NFR8.6) is a decision for NFR design; until then, those behaviours are verified by hand.
3. A single notification tier (email through the existing alarm topic) reflects one responder and no paging; there is no out-of-hours response target. [assumption, per project corrections]
4. The functional-design artifacts are frozen after review; the R-07 to R-09 resolutions above are recorded here and carried to code generation, which states them beside BR7.3, BR8.3 and BR1.8 in code comments.
