# Scalability Requirements: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). Requirement IDs inherit the inception NFR they refine. Capacity and data-growth requirements that no inception NFR covers use **NFR11** (import service reliability, capacity and data integrity), the next free top-level number, because the inception list has no capacity or reliability NFR; they derive from AC4.6.1, AC4.6.3 and AC8.1.3, team practice Q9 (state in the database because production runs several tasks) and the functional-design review. NFR11 is shared with `reliability-requirements.md` and `observability-requirements.md`; each sub-number is used once.

## Sources

- `nfr-requirements-questions.md` Q1, Q3, Q4, Q6 [Q3]
- Inception NFR2, NFR5; constraint C-F1 (about 20 USD a month)
- Functional design BR4.1, BR4.9, BR8.2, BR8.6, BR8.7; `../functional-design/entities.md`
- Contract C1 polling schedule (every 2 s for 60 s, then every 10 s)
- `infra/lib/backend-api-stack.ts` at `80ca393`: 2 to 6 Fargate tasks of 0.5 vCPU and 1 GB, CPU target 70% with 60-second scale-in and scale-out cooldowns; RDS `db.t4g.medium`, 20 GB with storage growth to 100 GB; connection alarm at 100
- The brief's load projection: about 400 imports a month on 2 to 6 tasks

## 1. Load projection

| Quantity | Projection | Basis |
|---|---|---|
| Imports started | About 400 a month, about 13 a day | Brief [assumption: product estimate, not measured] |
| Accounts importing | At least 80 a month, since each account may count at most 5 (BR8.2) | 400 / 5 |
| Peak hour | 5 starts in one hour; at most 2 intakes in flight at once across the service | [assumption: about 40% of a day's starts in one hour] |
| Readings in flight | At most 5 at once across the service | Peak hour times a 3-minute reading, with headroom [assumption] |
| Model calls | About 440 a month (1.1 calls per reading, allowing for throttling retries and host retries) | [assumption] |
| Status reads | About 45 per reading (30 in the first minute, then 1 every 10 s), so about 18,000 a month and under 1 a second at peak | Contract C1 polling schedule |
| Other import requests | Under 20 per import (contents, edits, save), so under 8,000 a month | [assumption] |

## 2. Capacity and concurrency requirements

| ID | Requirement | Target | Source |
|---|---|---|---|
| NFR11.14 | Design headroom | The unit meets its performance targets at 10 times the projected load (4,000 imports a month, 20 intakes in flight across 6 tasks) with no design change; the monthly spend pause (NFR5.3) is expected to bind first | Brief projection; NFR2 |
| NFR2.8 | Intake concurrency per task | At most 2 extraction workers per task (NFR2.2); at 6 tasks that is 12 concurrent PDF intakes service-wide, six times the projected peak | NFR2, NFR10 |
| NFR11.15 | Any task can serve any request | Import state, reading progress, reservations, charges and spend live in the database behind repository modules with in-memory doubles; no import state lives in server memory, so a status read, stop, retry or save may reach a different task from the start (BR4.1, BR4.9) | team Code Style Q9, AC4.6.1 |
| NFR11.16 | Scaling trigger | The existing CPU target of 70% stays the only trigger; this unit adds no scaling policy. Extraction is the only CPU-heavy work and is bounded per task by NFR2.2 | `infra/lib/backend-api-stack.ts` lines 411–416 |
| NFR11.17 | Scale-in and deploys lose in-flight readings | A task stopped by scale-in or a deploy abandons its readings; the lazy 10-minute timeout recovers them (no drain, NFR11.9). The share of attempts ending `TIMED_OUT` is watched (NFR11.10); above 2% in a rolling 30-day window, scale-in protection or a drain is reconsidered | Q4, BR4.7, BR4.9 |
| NFR11.18 | Database connections | Every interactive transaction waits at most 5 s for a connection and runs at most 15 s (NFR11.5); none is held across a network call (NFR2.5). The Prisma pool size stays at its default (no `connection_limit` is set in the connection URL today); at 6 tasks the service stays under the existing alarm of 100 connections | Q4; `docker-entrypoint.sh` sets no pool size [assumption: checked by search only] |
| NFR11.19 | Serialisation hot spots | The account-month counter and the month's spend row are the only rows every import touches; each is locked for under 100 ms of database work per transaction, so at the projected load they never queue | BR8.3, BR8.6 [assumption: duration target set here] |

## 3. Spend capacity (NFR5)

Prices below are an assumption for sizing only: the chosen model's configured prices replace them (Q1 picks the cheapest current Claude Haiku on Bedrock that allows retention `none`). Assumed list price 1 USD per million input tokens and 5 USD per million output tokens. [assumption: to be replaced by the price of the model chosen at the trial]

| ID | Requirement | Target | Source |
|---|---|---|---|
| NFR5.6 | Worst-case charge per call (recomputed for the 80,000-character cap, review R-01) | Input: (instructions of at most 4,000 characters + at most 80,000 characters of redacted text) / 3 characters per token = 84,000 / 3 = 28,000 tokens; 28,000 x 1 USD / 1,000,000 = 0.0280 USD. Output: 4,096 tokens x 5 USD / 1,000,000 = 0.0205 USD. Worst case per call: 0.0280 + 0.0205 = **0.0485 USD** (was 0.0285 at 20,000 characters). Per reading attempt, at most 3 calls (BR3.9): 3 x 0.0485 = **0.1454 USD**. Per import at the projected 1.1 calls: 1.1 x 0.0485 = **0.0533 USD** | BR8.6, NFR1.8, NFR1.9 |
| NFR5.7 | Projected monthly spend | Worst case at about 400 imports a month: 400 x 1.1 = 440 calls x 0.0485 = **about 21.33 USD**, which is above both the 15 USD alert and the 20 USD cap; with one call per import, 400 x 0.0485 = about 19.39 USD. The cap still holds: each call is charged its worst case before it is sent (BR8.6), so the pause (BR8.9) binds once the estimate reaches 20 USD, which at worst-case calls is after 20 / 0.0485 = about 412 calls, late in a 440-call month; spend may pass 20 USD only by readings already running (BR8.9); at the projected peak of 5 readings in flight with up to 3 calls each, at most 5 x 3 x 0.0485 = about 0.73 USD. Expected case: a typical 25-page guide of about 37,500 characters plus about 3,000 characters of instructions is about 13,500 input tokens (0.0135 USD) and, assuming about 2,000 output tokens (0.0100 USD), about 0.0235 USD a call, or about 10.3 USD for 440 calls, under the 15 USD alert. Because the worst case now exceeds the alert and the cap, the product owner is told at the trial before release, with the chosen model's real prices and the trial's measured lengths (NFR1.13) | C-F1; projection above; review R-01 [assumption: prices, characters-per-token ratio and typical output length] |

## 4. Data growth

| ID | Requirement | Target | Source |
|---|---|---|---|
| NFR11.20 | Import rows | At most one `PropertyImport` per property, deleted by save, delete, stop or cascade (BR5.5); each holds at most 80,000 characters of redacted text (NFR1.8) plus its review and sources, under 500 KB even with multi-byte characters. Drafts are kept with no expiry by the human's decision D-F8 (C-T6, FR8.2; security NFR12.19): no timer deletes them, so abandoned drafts accumulate at most one per property. Deleted drafts persist in database backups for up to 30 days, disclosed in the privacy policy (US9.1, NFR12.15) | BR1.13, BR5.5, C-T6, D-F8, review R-08 |
| NFR11.21 | Usage and charge rows | One usage record per start (about 400 a month) and at most 3 charge rows per attempt; under 1 MB a month. Kept with the account (BR8.11); no purge is required at this volume | BR8.11, `entities.md` |
| NFR11.22 | Storage | The import's growth stays under 1% of the 20 GB allocated database storage in its first year; no storage change is needed | `infra/lib/backend-api-stack.ts` lines 274–275 |

## Assumptions & Open Questions

1. The 400-a-month figure, the peak-hour share and the calls-per-reading ratio are planning assumptions; the first month of usage records replaces them. [assumption]
2. The token-price figures are illustrative until the trial confirms the model (Q1); the cap of 20 USD and the alert at 15 USD are fixed regardless; they are configuration values with those defaults, changed only by the recorded manual override of security NFR5.11. [assumption]
3. **Recorded decision (review R-08).** Abandoned drafts are never deleted by a timer: this is the human's feasibility decision D-F8 (C-T6, FR8.2), not an omission of this stage. At one per property the volume is bounded (at 80,000 characters each, 10,000 abandoned drafts would be under 5 GB, within the 20 GB allocation). A retention period for untouched drafts would change D-F8 and is for the product owner to raise. [orchestrator assumption, for the gate]
4. NFR11.17's 2% threshold is set in this stage as the point to revisit the "no drain" decision of Q4. [assumption]
5. **Cost of the raised input cap (review R-01).** NFR5.6 and NFR5.7 now show a worst case of about 21.33 USD at 440 calls, above the 20 USD cap; the pause, not the projection, is what keeps spend near 20 USD in a worst-case month. The typical-case figure (about 10.3 USD) depends on assumed page density and output length, which the trial measures. [orchestrator assumption, for the gate]
