# Functional Specification: u1-import-api

Unit U1 (`service`, repository `guestguideiq-app`). This file is the source of truth for the unit's workflows and its state machine. Data shape is in `entities.md` and decision logic is in `rules.md`. The ER diagram and the rules summary below are derived from those files.

Sources: `functional-design-questions.md` Q1–Q6 (orchestrator-selected on your instruction, confirmed in the consolidated summary); `../../../inception/units-generation/unit-of-work.md` and `unit-of-work-story-map.md` (U1 owns US3.1, US4.1, US4.2, US4.4, US4.5, US4.6, US6.4, US7.1, US7.2, US8.1, US8.2, US8.3, US9.2, US9.3, US10.1, US11.1); `../../../inception/user-stories/stories.md`; `../../../inception/requirements-analysis/requirements.md`; `../../../inception/domain-design/components.md` and `decisions.md`; `../../../inception/contract-design/contract-summary.md`; `../../../inception/refined-mockups/memory.md`; `../../../inception/practices-discovery/team-practices.md`.

Review findings closed here: domain design R-01 (attempt identity, WF3, WF4), R-02 (one transaction, WF9), R-03 (lost-reading charge, WF10), R-04 (atomic reserve, WF2), R-05 (one owner per timestamp, `entities.md`), R-06 (save carries the version, WF9); contract R-02 (timeout on every read, WF4), R-03 (concurrent and deleted saves, WF9), R-04 (30-second intake deadline, WF2), R-05 (`RATE_LIMITED`, BR6.11). Contract R-01 (403) is kept as decided (Q6, BR6.7).

Functional-design review (iteration 1) findings closed in this revision: R-01 (Save's store, append, lock and interactive transaction: WF9, BR7.2, BR7.3, BR7.17, `entities.md` GuideContent), R-02 (Stop's conditional delete and a currency check before every call: WF6, WF3, BR5.1, BR4.4), R-03 (retry and edit as conditional updates: WF5, WF8, BR5.4, BR6.3, BR6.4), R-04 (conditional link and when the 30-second clock starts: WF2, BR1.8, BR8.3), R-05 (repeat keyed on the save's own usage record; one precondition order: WF9, BR7.1, BR7.5), R-06 (settlement as one conditional update with the spend increment: WF3, WF10, BR8.6, `entities.md` ModelCallCharge).

**Concurrency vocabulary used below.** A *conditional update* or *conditional delete* changes a row only if it still matches the stated condition; "matches zero rows" means another request got there first and nothing changed. A *currency touch* is a conditional update matching (import id, status `reading`, the runner's attempt number) that sets only `updatedAt`, used to prove the attempt is still current inside a transaction (BR4.3). Every multi-write step runs in one *interactive transaction*: reads, row locks and writes on one transaction handle, committed or rolled back together (BR7.2). Rows are locked in one order: import, usage record and charges, account-month counter, month's spend (BR8.3).

## 1. Workflows

Every workflow starts with authentication and the ownership guard (BR6.7), and every import response is marked not to be cached (BR6.9). "Apply the lazy timeout" means WF4 step 2, which every workflow that reads an import runs before using it.

### WF1 — Allowance and availability (`GET /import/allowance`)

1. Find the property's owning account.
2. For each of that account's imports still reading, apply the lazy timeout (BR4.7).
3. In the account-month counter, release reservations still in intake after more than 2 minutes (BR8.3).
4. Answer `limit` 5, `used` (the counter for this UTC month), `remaining` (5 minus used, never below 0), `paused` (this month's spend has a pause claim), `resetsOn` (the 1st of next UTC month) (BR8.10, BR8.1).

The owner app uses this for the start-step card and the "imports left" line.

### WF2 — Start: upload, extraction and code removal within 30 seconds (`POST /import`)

The checks run in the order of BR1.12; the first failure answers.

1. Onboarding must be at `content_source`, else `CONFLICT`.
2. If the property already has an import: apply the lazy timeout, then answer `200` with `created: false`, its status and an empty `codesFound`. The request body is discarded unread. Nothing is counted (BR1.13).
3. If this month's spend is paused, answer `IMPORTS_PAUSED` (BR8.9).
4. **Atomic check-and-reserve** on the account-month counter (BR8.3): release abandoned intake reservations, then, only if fewer than 5 are counted, add one and create the usage record with outcome `intake`. Otherwise answer `IMPORT_LIMIT_REACHED`. Two servers starting at 4 of 5 are serialised here, so exactly one passes (AC8.1.3).
5. Start reading the request body; the 30-second intake clock starts at this first body read, not at the start of request handling (BR1.8). From here on, every refusal releases the reservation: in one transaction, lock the counter row, remove the intake usage record by a conditional delete on (id, outcome `intake`, counted), and only if a row was removed, take one off the counter. If nothing was removed, the reservation was already released as abandoned and nothing more is released (BR1.14, BR8.3).
6. Check `inUnitedStates` (BR1.11).
7. For a PDF: one file part, size (BR1.1), not empty (BR1.3), first bytes `%PDF-` (BR1.2). For text: not empty, at most 20,000 characters (BR1.10).
8. For a PDF: hand the bytes to the extraction worker, off the request loop, in memory (BR1.7). It refuses an encrypted file (BR1.4), more than 25 pages (BR1.5), and a corrupt, scripted, embedded-file or over-expanding file (BR1.6). The bytes are released when it ends, whatever the outcome.
9. For a PDF: scan check — under 100 non-whitespace characters per page on average is `IMPORT_FILE_SCANNED` (BR1.9).
10. Code removal (BR2.1): neutralise stray token brackets (BR2.10); detect codes with the catalogue (BR2.2–BR2.6); replace every occurrence of every found value (BR2.8) with numbered tokens (BR2.9); build each token's surrounding words from the redacted text (BR2.11). Code values stay in this request's memory only (BR2.12).
11. If the 30 seconds have run out at any point in steps 6–10, abort and answer `IMPORT_FILE_UNREADABLE`.
12. In one transaction: link the usage record by a conditional update matching (id, outcome `intake`, counted) that sets its `importId`, `startedAt` and outcome `reading`, and create the `PropertyImport` (status `reading`, attempt 1, version 1, redacted text, token metadata with empty choices, `currentAttemptStartedAt` now). The clock stops when this commits (BR1.8).
    - If the link matches zero rows (the request stalled past the 2-minute abandonment, so its reservation was released and its record removed), roll back and answer `IMPORT_FILE_UNREADABLE`; nothing is created, counted or released again (BR8.3).
    - If the one-import-per-property rule fails because a parallel start won, roll back, release the reservation (conditional, as in step 5) and answer as step 2 (BR1.13).
13. Answer `201` with the import's status and `codesFound` (token, type, value, surrounding words). This is the only response that ever carries code values.
14. Once the response is committed, start WF3 on this server for attempt 1 (BR4.2).

### WF3 — Background reading with attempt identity

Runs in the server that accepted the start (or the retry). It holds nothing another server needs (BR4.1, BR4.9).

1. Read the import. If it is gone, or not `reading`, or its attempt number is not this attempt's, stop silently (BR4.3).
2. Gate for call 1, in one transaction (BR4.4): write `currentAttemptAiRequestSentAt` = now by a conditional update matching the import's id, status `reading` and this attempt number; create the call's `ModelCallCharge` with the worst-case provisional charge; add it to the usage record's estimate and to the month's spend (BR8.6). If the conditional update matches zero rows, roll back and stop silently: nothing is charged and no call is sent.
3. Gate for calls 2 and 3 (after throttling), in one transaction (BR4.4, BR3.9): the currency touch (BR4.3), then the call's `ModelCallCharge` and the same two increments. If the touch matches zero rows, roll back and stop silently: the retry is neither charged nor sent. After either gate commits, run the spend thresholds (WF10 steps 3–4).
4. Only after the gate has committed, send the call through the reader (BR3.1): fixed instructions, the redacted text as the only content, no tools, the US inference profile; 120-second limit per call (BR3.10).
5. If the call is throttled and fewer than three calls have been made and the next wait plus a call still ends before 10 minutes from `currentAttemptStartedAt`, wait (exponential back-off with jitter, 2 to 8 seconds) and go to step 3 (BR3.9, BR4.8). Otherwise the attempt fails with `THROTTLED`.
6. For each call that reported usage, settle its charge in one transaction (BR8.6): the currency touch; a conditional update of that call's `ModelCallCharge` matching `settled = false` that sets the reported tokens, the actual cost and `settled = true`; and the difference added to the usage record and to the month the provisional charge went to. If the touch or the conditional update matches zero rows, roll back: the attempt is no longer current, or the charge is already settled, so the worst case or the earlier settlement stands and nothing is applied twice (BR5.2).
7. Parse the reply with the one parser (BR3.3): shape check, details (BR3.4), sections and unplaced items (BR3.5), a contact phone to unplaced (BR3.6), the Wi-Fi password token (BR3.7), sources (BR3.8), token accounting (BR2.14).
8. Classify the outcome: `ready`, `almost_nothing` or `failed` with `READING_FAILED` (BR4.5).
9. Result write (BR4.6), conditional on the import existing, `reading` and the same attempt number: status, failure code, `currentAttemptFinishedAt`, reading result, review (a copy of the result with every code choice empty), sources, each token's reading placement, version plus one; and, in the same transaction, the usage outcome and the counting decision (BR8.4): keep the count for `ready` and `almost_nothing`, release it for `failed`. On the first `ready` or `almost_nothing`, set the usage record's `readingFinishedAt` (BR10.1).
10. If the write changes nothing (stopped, deleted, timed out or retried meanwhile), discard everything: nothing is written or shown (BR5.2).
11. Log only the attempt number, call count, durations, token counts, the stop reason and the outcome code (BR9.1).

### WF4 — Status read and the lazy timeout (`GET /import`, and every read)

1. Load the property's import, or answer `IMPORT_NOT_FOUND`.
2. **Lazy timeout (BR4.7):** if it is `reading` and more than 10 minutes have passed since `currentAttemptStartedAt`, then, conditional on the same attempt number and still `reading`: set `failed` with `TIMED_OUT`, `currentAttemptFinishedAt` now, version plus one; set the usage outcome `timed_out`; release the count; leave the provisional charge in place (BR8.5). At exactly 10 minutes it is still reading; at 10 minutes and 1 second it is failed (AC4.6.2, tested with a moved clock, SR7).
3. Answer the status (BR6.8): `aiRequestSent` is true when `currentAttemptAiRequestSentAt` is set; `counted` is the usage record's counting flag; `codesFoundCount` is the number of tokens.

Step 2 runs, with the same condition, before contents (WF8), edit (WF8), retry (WF5), stop (WF6), delete (WF7), save (WF9), start's existing-import branch (WF2 step 2) and the allowance (WF1).

### WF5 — Retry (`POST /import/retry`)

1. Apply the lazy timeout.
2. Quick checks on the import as read: the status must be `failed` (else `IMPORT_STATE_CONFLICT`), the version must match (else `IMPORT_VERSION_STALE`), and the month must not be paused (else `IMPORTS_PAUSED`) (BR5.4, BR6.3, BR8.9). These only answer early; step 3 is what decides.
3. One transaction, all or nothing (BR5.4):
   - a. A conditional update of the import matching (id, status `failed`, version = the sent version): attempt number plus one; status `reading`; failure code cleared; `currentAttemptStartedAt` now; `currentAttemptAiRequestSentAt` and `currentAttemptFinishedAt` cleared; reading result and review cleared; version plus one.
   - b. The atomic check-and-reserve for the current month on the existing usage record (BR8.3).
   - c. Usage outcome `reading`, counting flag set, month key the current month.
   - If (a) matches zero rows, roll back (so nothing is reserved), re-read and answer `IMPORT_NOT_FOUND` if gone, `IMPORT_STATE_CONFLICT` if not `failed`, otherwise `IMPORT_VERSION_STALE`. If (b) finds the limit reached, roll back (undoing a) and answer `IMPORT_LIMIT_REACHED`.
4. Answer `202` with the status; start WF3 for the new attempt after the response. Codes are not detected again: the stored text already holds tokens, and the host's page keeps the values or the host types them (US5.2).

Two tabs retrying at the same version: exactly one transaction matches in step 3a; the other reserves nothing and answers `IMPORT_STATE_CONFLICT` or `IMPORT_VERSION_STALE`. A late reply from the earlier attempt now fails BR4.3 and writes nothing.

### WF6 — Stop (`POST /import/stop`)

1. Apply the lazy timeout.
2. Read the import and note its status, attempt number and `currentAttemptAiRequestSentAt` (set, or empty). The status must be `reading`, else `IMPORT_STATE_CONFLICT` (BR5.1).
3. In one transaction: delete the import by a conditional delete matching its id, status `reading`, the noted attempt number and the noted `currentAttemptAiRequestSentAt` (empty, or that exact time). A delete that removes the row removed exactly what was noted, so the count is decided from it: if the AI-request time was set, usage outcome `stopped_after_request` and the count kept; otherwise `stopped_before_request` and the count released.
4. If the delete removes nothing (WF3 step 2 committed the AI-request time, or a timeout, result write, or other stop or delete committed in between), roll back and go back to step 2 with a fresh read: gone answers `IMPORT_NOT_FOUND`; not `reading` answers `IMPORT_STATE_CONFLICT`; still `reading` tries the delete again with the new values. At most three tries, then `INTERNAL_ERROR` with nothing changed.
5. Answer `counted` true or false.
6. The running WF3, if any, finds the import gone at its next gate, settlement or result write and stops. Because WF3 charges and records the AI-request time in one transaction before it sends (step 2), a call is never sent after a stop recorded `stopped_before_request`. A call already sent keeps its worst-case charge (BR5.2, BR8.5).

### WF7 — Delete (`DELETE /import`)

1. Apply the lazy timeout.
2. If the status is `reading`, run WF6 steps 2–6.
3. Otherwise delete the import by a conditional delete matching its id and the status and version just read. The usage record is unchanged: a count already kept stays (BR5.3, BR8.11). If the delete removes nothing (a retry made it `reading`, or an edit or another delete committed), re-read and start again from step 2, at most three times, then `INTERNAL_ERROR`.
4. Answer `204`.

The import is also deleted, with no workflow of ours, when its property or account is deleted (cascade). No timer deletes an import (BR5.5).

### WF8 — Contents and edit with version, including code-check choices (`GET /import/contents`, `PATCH /import`)

Contents:
1. Apply the lazy timeout. The status must be `ready` or `almost_nothing`, else `IMPORT_STATE_CONFLICT` (BR6.2).
2. Answer the version, attempt, redacted text, review, sources and token metadata (type, surrounding words, reading placement, choice). Never a code value (BR6.1).

Edit (the code check's Keep and Discard choices travel here; there is no separate code-check route):
1. Apply the lazy timeout. The status must be `ready`, else `IMPORT_STATE_CONFLICT` (BR6.4).
2. Quick check: the sent version must equal the import's as read, else `IMPORT_VERSION_STALE`; the owner app says "This import changed in another tab." and offers "Load the latest version" (BR6.3). Step 4 is what decides.
3. Validate the whole review: no unknown fields and no Wi-Fi password field (BR6.4); times as HH:MM; section titles 1 to 200 characters; `wifiPasswordToken` only cleared, never changed to another token; each token at most once, no unknown token, no stray bracket (BR6.5); `codeChoices` names every token exactly once (BR6.6). Any failure answers `VALIDATION_ERROR` naming the field, never echoing a value.
4. Store by one conditional update matching (id, status `ready`, version = the sent version): the review, each choice copied into its token metadata, version plus one (BR6.4). If it matches zero rows (another tab's edit or a save committed after step 1), nothing is stored; re-read and answer `IMPORT_NOT_FOUND` if gone, `IMPORT_STATE_CONFLICT` if not `ready`, otherwise `IMPORT_VERSION_STALE`. Of two tabs editing at the same version, exactly one edit is stored. Answer the new status.

A token the host removed whole (a kept-code chip pressed to "leave out") is simply absent; Save leaves it out (BR7.6). Choices survive a reload; values never do (US5.2).

### WF9 — Save as one transaction (`POST /import/save`)

1–2. Preconditions run exactly in the order of BR7.1, which is the only statement of that order. The one point that differs from other routes: when the property has no import, the repeat answer is keyed on the property's saved usage record (at most one can exist, because a save moves onboarding past `content_source` and a start needs `content_source`), never on its latest usage record (BR7.5). Once the import is read, the save keeps its id, version and `usageRecordId` for steps 3–11.

The transaction (BR7.2). It is one interactive transaction: a transaction handle is opened, every store Save touches (import store, usage store, guide, onboarding, property details) is built from that handle through its new transaction-bound variant, and all reads, the row lock and all writes go through those stores. Building a store from the global client, as every existing caller does, is unchanged. Onboarding's step 8 is the new apply-import operation, which explicitly replaces the `importFromPdf` stub and its `content-source/pdf` route; that stub is not reused (BR7.2, ADR-006).
3. Lock the guide (BR7.3): if the property has no `GuideContent` row yet, create it (empty sections, draft), tolerating a parallel create; then lock the row with a locking read held until commit, and read its `sections` list. This list is the store the product reads today; the unused `GuideSection` table is not written.
4. Build the final review in memory: put each kept code with a value where its token stands; remove untyped kept tokens and list them in `leftOut.tokens`; remove discarded and unanswered tokens (BR7.6). Check that no token or bracket remains (BR7.7). Leftover "Didn't fit anywhere" items are not written (BR7.11).
5. Merge details: an empty reviewed value keeps the property's value; a non-empty one replaces it (BR7.8). A kept Wi-Fi password is written only if the merged network name is not empty; otherwise it is left out and `leftOut.wifiPassword` is true, and Save still goes ahead (BR7.9).
6. Check the merged details with the existing property-details rules (BR7.10) and write them.
7. Write `sections` = the existing items, unchanged and in their order, followed by the imported sections in review order, each as `{title, body}` (BR7.3). Position is place in the list, so the imported items continue the existing order. The list has no slugs, so none is generated and same-named sections are allowed, as today. The publish state is not touched (BR7.12).
8. Advance onboarding from `content_source` to `content_review` (BR7.13).
9. Set the usage record's `savedAt` (BR7.14).
10. Delete the import, conditional on its id and the version this save was based on (BR7.4). If the delete removes nothing, a parallel save or another change won: roll back and re-read, keyed on this save's own import. Answer `200` with `repeat: true` when the usage record named by the `usageRecordId` this save read now has `savedAt` (BR7.5), `IMPORT_VERSION_STALE` when the import still exists with another version, otherwise `IMPORT_NOT_FOUND`.
11. Commit. Answer `200` with `repeat: false`, the onboarding state and `leftOut`.

On any failure the whole transaction rolls back; the import, its edits and its version are unchanged; the answer is `INTERNAL_ERROR` (or `VALIDATION_ERROR` from step 6), shown as "We couldn't save. Your changes are still here; try again." Kept code values exist only in this request and are never stored, logged or echoed (BR7.15). The scenario-test doubles offer the same transaction-bound variants, take part in the same unit of work and roll back too (BR7.17).

### WF10 — Spend estimate, alert and pause

1. **Charge on send:** before each model call, in the gate transaction that proves the attempt current (WF3 steps 2–3), create a `ModelCallCharge` with the worst-case cost — input tokens estimated as the characters of instructions plus redacted text divided by 3, rounded up; output tokens at the ceiling; both at the configured prices — and add it atomically to the usage record's estimate and to this UTC month's spend (BR8.6, BR8.7).
2. **Settle:** when a call's usage is reported, one transaction runs the currency touch, a conditional update of the charge on `settled = false` that replaces it with the actual cost, and the increment of the difference on the usage record and on the month the provisional charge went to. If either condition fails, nothing is applied and the worst case (or the earlier settlement) stands, so a settlement is applied at most once (BR8.6, BR8.5, BR5.2). A timed-out reading after the request was sent is charged the worst case and not counted (Q3).
3. **Alert:** if the month's estimate is now 15 USD or more and no alert has been claimed, claim it atomically; the one claimant publishes a content-free alert (month and amounts) on the existing alarm channel. If publishing fails, clear the claim so a later update tries again (BR8.8).
4. **Pause:** if the estimate is now 20 USD or more and no pause has been claimed, claim it. From then on, WF2 and WF5 answer `IMPORTS_PAUSED` until the 1st of the next UTC month. Readings already running may finish (BR8.9).
5. Separately, the infrastructure defines an AWS budget alert on the AI service's billing lines, on the same channel, pinned by an assertion test (BR8.12).

### WF11 — First-publish record and success report

1. Whenever a guide's publish state becomes published and it has no first-published date, record today's date and time; never change it after (BR10.2). This ships ahead of the import's release so a baseline collects.
2. The success report is run by hand as a read-only query: for properties created in a chosen period, the share first published within 7 days of creation, and the median days to first publish, for importers (a saved import) and scratch starters (none), as aggregates only (BR10.3).

### WF12 — Reading trial script (built first)

1. The operator places trial guides in a local folder outside every repository: at least 3 of the product owner's guides with codes and contact details changed, 2 public samples, and 1 made-up guide containing instructions aimed at the AI service (BR11.2, BR11.4).
2. The script runs the product's own intake (WF2 steps 6–10, without the HTTP route, the reservation or the import record) and the reader (WF3 steps 4, 5 and 7, without the import record, the gates, the charges or the settlement) with the real model under the operator's credentials. It is never run by CI and never imported by the service (BR11.1).
3. It writes, to the same local folder only, each guide's found codes (by type and surrounding words), the reading result and the reading time.
4. The product owner judges: every door code, alarm code and Wi-Fi password found; at least 8 in 10 sections and details in the right place; the injected instructions not followed; each guide within 3 minutes (BR11.2).
5. A missed code: add a made-up example of its format to the detection catalogue and repeat (BR11.5). Missed again: the upload screen adds a "remove codes before uploading" instruction and the product owner decides whether to release (BR11.3).

## 2. Import status state machine

States are `PropertyImport.status`. "Deleted" is the end of the record, not a status.

```mermaid
stateDiagram-v2
    [*] --> reading : start accepted, attempt 1
    reading --> ready : result write, details or sections found
    reading --> almost_nothing : result write, nothing usable found
    reading --> failed : reading failed (READING_FAILED)
    reading --> failed : lazy timeout after 10 minutes (TIMED_OUT)
    failed --> reading : retry, new attempt number
    ready --> ready : edit, version plus one
    reading --> [*] : stop or delete
    ready --> [*] : save or delete
    almost_nothing --> [*] : delete
    failed --> [*] : delete
```

Text fallback:

| From | Event | Guard | To | Side effects |
|---|---|---|---|---|
| (none) | start accepted | reservation held, intake passed | reading | import and usage record created; attempt 1 |
| reading | result write | same attempt, still reading; ok with a section or detail | ready | count kept; `readingFinishedAt` set once |
| reading | result write | same attempt, still reading; ok with nothing usable | almost_nothing | count kept; `readingFinishedAt` set once |
| reading | result write | same attempt, still reading; reader failed | failed (`READING_FAILED`) | count released; calls stay charged |
| reading | any read | more than 10 minutes since `currentAttemptStartedAt`; same attempt | failed (`TIMED_OUT`) | count released; worst case stays charged |
| failed | retry | conditional update on (id, failed, version) matches; not paused; reservation succeeds in the same transaction | reading | attempt plus one; result and review cleared |
| ready | edit | conditional update on (id, ready, version) matches; review valid | ready | version plus one |
| reading | stop or delete | conditional delete on (id, reading, attempt, noted AI-request time) matches | deleted | count kept only if the removed row had the AI request sent |
| ready | save | version matches; onboarding at `content_source` | deleted | details, sections, onboarding, `savedAt` in one transaction |
| ready, almost_nothing, failed | delete | — | deleted | usage record unchanged |
| any | property or account deleted | — | deleted | cascade; usage record kept unless the account is deleted |

Operations allowed by status (anything else is `IMPORT_STATE_CONFLICT`, BR6.10):

| Operation | reading | ready | almost_nothing | failed |
|---|---|---|---|---|
| status | yes | yes | yes | yes |
| contents | no | yes | yes | no |
| edit | no | yes | no | no |
| retry | no | no | no | yes |
| stop | yes | no | no | no |
| delete | yes (as stop) | yes | yes | yes |
| save | no | yes | no | no |

Usage record outcomes follow the same events: `intake` → `reading` → `ready` / `almost_nothing` / `failed_shape` / `failed_product` / `timed_out` / `stopped_before_request` / `stopped_after_request`, with `released_at_intake` for a start refused or abandoned during intake; a retry sets it back to `reading`.

## 3. Entity-relationship view (derived from `entities.md`)

```mermaid
erDiagram
    ACCOUNT ||--o{ PROPERTY : owns
    PROPERTY ||--o| PROPERTY_IMPORT : "has at most one"
    PROPERTY ||--|| GUIDE_CONTENT : has
    PROPERTY ||--|| ONBOARDING_PROGRESS : has
    ACCOUNT ||--o{ PROPERTY_IMPORT : "cascade on delete"
    ACCOUNT ||--o{ IMPORT_USAGE_RECORD : "is recorded for"
    IMPORT_USAGE_RECORD ||--o| PROPERTY_IMPORT : "outlives"
    ACCOUNT ||--o{ ACCOUNT_IMPORT_MONTH : "is counted in"
    ACCOUNT_IMPORT_MONTH ||--o{ IMPORT_USAGE_RECORD : "groups by month"
    IMPORT_USAGE_RECORD ||--o{ MODEL_CALL_CHARGE : "has"
    MONTHLY_IMPORT_SPEND ||--o{ MODEL_CALL_CHARGE : "receives"

    PROPERTY_IMPORT {
        string id PK
        string propertyId FK
        string accountId FK
        string usageRecordId FK
        string status
        string failureCode
        string sourceType
        string redactedText
        int attemptNumber
        int version
        datetime currentAttemptStartedAt
        datetime currentAttemptAiRequestSentAt
        datetime currentAttemptFinishedAt
    }
    IMPORT_USAGE_RECORD {
        string id PK
        string accountId FK
        string propertyId
        string importId
        string sourceType
        string monthKey
        boolean countsTowardsLimit
        string outcome
        datetime reservedAt
        datetime startedAt
        datetime readingFinishedAt
        datetime savedAt
        decimal estimatedCostUsd
    }
    ACCOUNT_IMPORT_MONTH {
        string accountId PK
        string monthKey PK
        int countedImports
    }
    MODEL_CALL_CHARGE {
        string usageRecordId PK
        int attemptNumber PK
        int callIndex PK
        string spendMonthKey
        decimal provisionalCostUsd
        decimal chargedCostUsd
        boolean settled
    }
    MONTHLY_IMPORT_SPEND {
        string monthKey PK
        decimal estimatedCostUsd
        datetime alertSentAt
        datetime pausedAt
    }
    GUIDE_CONTENT {
        string propertyId PK
        string sections
        string publishStatus
        datetime firstPublishedAt
    }
```

Text fallback: an account owns properties; a property has at most one import, one guide content and one onboarding progress. Each import is recorded by one usage record that outlives it (and the property). Usage records belong to the account and are grouped by account and month in the account-month counter. Each usage record has one model-call charge record per call sent, and each charge is added to one month's product-wide spend. The guide content's `sections` is the ordered list Save appends to. The import's review, reading result, sources and token metadata are value lists inside the import and are not drawn.

## 4. Rules summary (derived from `rules.md`)

| Group | Rules | What they settle |
|---|---|---|
| BR1 Intake | BR1.1–BR1.14 | Size, type, empty, encrypted, pages, hostile PDFs, in-memory extraction off the request loop, 30-second deadline, scan detection, pasted text, US confirmation, start order, one import per property, refusals cost nothing |
| BR2 Codes | BR2.1–BR2.15 | Redact before anything; the detection catalogue (door, alarm, Wi-Fi) and what is not a code; remove when in doubt; every occurrence removed; token format; no foreign tokens; five surrounding words; values only in the upload request and response; token accounting; metadata never values |
| BR3 Reading | BR3.1–BR3.12 | Request shape; guide text is data; shape check; mapping of details, sections, phone, Wi-Fi token and sources; two throttling retries; 120-second call limit; no throwing; fake only in automated checks |
| BR4 Background | BR4.1–BR4.10 | State in the database; start after response; attempt identity; AI time before the call; outcome classes; conditional result write; lazy timeout on every read; runner stops before the limit; lost servers; failures told apart |
| BR5 Lifecycle | BR5.1–BR5.5 | Stop, late replies, delete, retry, when an import is deleted |
| BR6 Record and edits | BR6.1–BR6.11 | What is held; contents; version; edit; protected placeholders; choices persist; 403 ownership; status fields; no caching; wrong-state code; `RATE_LIMITED` |
| BR7 Save | BR7.1–BR7.17 | Preconditions; one transaction; section lock; one of two saves; repeat; kept codes into place; no tokens in the guide; merge; Wi-Fi without network; existing checks; leftovers; never publishes; onboarding; `savedAt`; codes only in the request; nothing before Save; doubles roll back |
| BR8 Counting and spend | BR8.1–BR8.12 | UTC months; 5 a month; atomic reserve; counting table; lost-reading charge; provisional charge and settlement; monthly estimate; alert at 15 USD; pause at 20 USD; allowance; usage record outlives; AWS budget |
| BR9 Logs and release | BR9.1–BR9.7 | What may be logged; content-free errors; masking; canary test; pre-deploy retention check; no model without retention none; narrow AI permission |
| BR10 Measurement | BR10.1–BR10.3 | Milestones; first-published date; success report |
| BR11 Trial | BR11.1–BR11.5 | Product code in the trial; set and pass mark; missed code; real details out of repositories; catalogue growth |

111 rules in all; every one of U1's 58 acceptance criteria is covered (`traceability.json`), and the 11 rules with no U1 criterion are explained there.

## Assumptions & Open Questions

- **Added entity `AccountImportMonth`.** Q3 asks for one atomic check-and-reserve per account and month; a per-account, per-month counter row makes the serialisation explicit and testable. Domain design listed three new entities; this is a fourth, owned by `ImportUsage`. It refines Q3 rather than changing it. [assumption]
- **The usage record is created at reservation, before extraction, and linked to the import in the transaction that creates the import.** This reads Q3's "reserved before extraction" and "the import and its usage record are created together" together: the reservation needs a record to release, and no import ever exists without its usage record. An abandoned intake reservation (a server lost mid-upload) is released after 2 minutes, well above the 30-second deadline. [assumption]
- **Charge on send.** Every model call is charged the worst case before it is sent and settled to the actual cost when its usage is reported for a still-current attempt. This covers a timeout, a lost server, a stop and a cascade with one rule. The input estimate uses 3 characters per token, which over-counts typical English text. The output ceiling and the prices are set in NFR design. [assumption]
- **Settlement follows Q1 literally.** A late reply for a stopped, deleted or superseded attempt does not settle its charge, so the worst case stands. This may slightly over-state spend, never under-state it. [assumption]
- **Alert delivery.** If publishing the 15 USD alert fails, the claim is cleared and a later update tries again. A rare duplicate is preferred to no alert; the AWS budget alert is the backstop. [assumption]
- **An unanswered code at Save is treated as Discard.** The owner app requires an answer before review (AC5.1.3), so this only guards the server. [assumption]
- **Leftover "Didn't fit anywhere" items are not written at Save**, since the guide has no place for them. [assumption]
- **Kept Wi-Fi password without a network name (Q6, refined-mockups R-03).** Save goes ahead and leaves the password out, reported in `leftOut.wifiPassword`. The merged network name counts the property's existing one, so a property that already has a network name keeps the password. This replaces the mockups' S6-c wording that Save is refused; U3 should follow BR7.9. To list at the gate. [assumption]
- **403 for another owner's import** departs from AC7.1.4's literal "not found" while keeping its purpose; approved at the contract-design gate and re-recorded in Q6 (BR6.7). To list at the gate. [assumption]
- **A kept code whose token the reading lost** is moved under "Didn't fit anywhere" by the owner app (SR2) through an edit. If it is still absent at Save it is written nowhere and is not reported in `leftOut.tokens`, whose contract meaning is "no value sent". Whether `leftOut` should also report it is a contract question for U3. [open question]
- **AC4.3.5's "extraction itself failed" branch** still has no server trigger: a failed extraction creates no import (carried from contract design, for U3). [open question]
- **Detection catalogue.** BR2.2–BR2.5 are the starting catalogue of made-up formats; the reading trial extends it (BR11.5). Context words stop at a line break. A section with an empty title becomes a "Didn't fit anywhere" item. [assumption]
- **Guides already published before the first-published date ships** keep no date and are left out of the success report. [assumption]
- **Deferred to NFR design:** the model and its inference profile, the PDF library, the output token ceiling, the input and extracted-text ceilings, prices, the extraction time limit inside the 30 seconds, and whether a graceful drain on shutdown is built. If no model allows retention mode `none`, the release stops (BR9.6). [open question]
- **R-01: Save appends to `GuideContent.sections`.** Checked in `guestguideiq-app` (ignoring `.claude/worktrees/`): `prisma/schema.prisma` has both `GuideContent.sections` (a JSON list marked deprecated in favour of `GuideSection`, "dual-write until readers move") and the `GuideSection` table (unique on property and slug, with `position`), but nothing in `src/` reads or writes `GuideSection`, and no dual write exists. Every guide reader and `setSections` use the JSON list of `{title, body}`. Save writes only that list, so it carries no slug and no position field: imported items follow the existing ones and two same-named sections are allowed, as today. The slug rule for a future move to `GuideSection` is recorded in BR7.3 so that move does not have to rediscover it. Orchestrator assumption under the standing instruction to proceed on documented assumptions. [assumption]
- **R-01: lock target and transaction form.** The lock target is the property's `GuideContent` row, taken by a locking read inside one interactive transaction; if the row does not exist it is created first. Every store Save touches gains a transaction-bound variant built from the transaction handle, and building from the global client is unchanged, so existing callers keep their behaviour. The existing guide editor's `updateSections` replaces the whole list unconditionally; it waits for Save's lock but, if it was holding a list read before Save, can still overwrite imported sections after Save commits. That is the existing editor's behaviour, outside U1, and is not changed here. [assumption]
- **R-01: `importFromPdf` is replaced explicitly, not reused** (BR7.2, ADR-006). Its route `POST /v1/properties/{propertyId}/onboarding/content-source/pdf` is removed with it; the owner app still holds a path constant for that route in `src/api/contract/paths.ts`, which U3 removes. [assumption]
- **R-02: Stop decides from the row it deleted.** The delete is conditional on the observed AI-request time and status; with those values in the condition, a successful delete proves what the removed row held. A lost condition re-reads and decides again, at most three times. Every model call, including throttling retries, passes a currency check in the same transaction as its provisional charge before it is sent. [assumption]
- **R-03: retry and edit are conditional updates on (id, status, version).** Zero rows answers `IMPORT_VERSION_STALE` or `IMPORT_STATE_CONFLICT` (or `IMPORT_NOT_FOUND` if the import is gone). Retry's reserve runs inside the same transaction as its conditional update, so a losing retry holds no reservation. The earlier reads remain only as quick early answers. [assumption]
- **R-04: the intake link is conditional on the usage record still being `intake` and counted**, else `IMPORT_FILE_UNREADABLE`, with no re-reserve. Releases at intake are conditional in the same way, so a reservation is never given back twice. The 30-second clock starts when the server begins to receive the request body, which is after the reserve. [assumption]
- **R-05: the repeat save is keyed on the save's own import's usage record.** When the save read its import, that is the record its `usageRecordId` names. When no import existed on arrival, the request carries no import id (the contract's `SaveImportRequest` has only `version` and `keptCodes`), so the save's own record is the property's one saved usage record. At most one exists, because Save moves onboarding past `content_source` and every start needs `content_source`. Adding an import id to the save request was not chosen because it would change the approved contract for no behavioural gain. BR7.1 is the single statement of the precondition order, and WF9 cites it. [assumption]
- **R-06: `ModelCallCharge` becomes its own record.** Before this revision it was a list inside the usage record. A conditional update on `settled = false` needs a row of its own, so the charge is now an entity owned by `ImportUsage`, unique on (usage record, attempt, call index). Settlement is one transaction: the currency touch, the conditional update, and the increments on the usage record and the month's spend. This adds a fifth new entity. [assumption]
- **Lock order and deadlocks.** Rows are locked in the order import, usage record and charges, account-month counter, month's spend. Reserve and intake releases lock the counter first and touch only intake records, which no import-first transaction touches. A transaction the database still aborts as a deadlock or serialisation failure is retried once, then answers `INTERNAL_ERROR` (BR8.3). [assumption]

## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Iteration:** 2
**Request Challenge:** review:6974325320afdd1c89352a0005a60f22

All six iteration-1 findings are resolved and were checked against the rules text and the real repository: Prisma uses only the array form of `$transaction`; `GuideContent.sections` is the live store and nothing in `src/` touches `GuideSection`; `importFromPdf` calls `setSections` and advances onboarding unconditionally; `content_source` to `content_review` is one-way, which backs the repeat-save keying. `traceability.json` parses and all 111 rules are referenced. The repair introduced no real deadlock or contract change; three minor inconsistencies remain that Code Generation could trip over, none blocking.

### Findings

**R-01 (Major).** Location: WF9 steps 3 to 10, BR7.2, BR7.3, BR7.17, `entities.md` GuideContent.
Issue: Store named (`GuideContent.sections`); append and lock target defined; interactive transaction with transaction-bound store variants required; `importFromPdf` explicitly replaced.
Required action: None.
Status: Resolved

**R-02 (Major).** Location: WF6 steps 3 to 4, WF3 steps 2 to 3, BR5.1, BR4.3, BR4.4.
Issue: Stop is a conditional delete on observed status, attempt and AI-request time, deciding the count from the removed row, retried at most three times; calls 2 and 3 each pass a currency touch with their charge; gate, settlement, stop, timeout and retry all lock the import row first.
Required action: None.
Status: Resolved

**R-03 (Major).** Location: WF5 step 3, WF8 edit steps 2 to 4, BR5.4, BR6.3, BR6.4.
Issue: Retry and edit are conditional updates on (id, status, version); retry's reserve is in the same transaction; a zero-row update re-reads to choose the error.
Required action: None.
Status: Resolved

**R-04 (Minor).** Location: WF2 steps 5 and 12, BR1.8, BR8.3.
Issue: The link is conditional on the record still being `intake` and counted, else `IMPORT_FILE_UNREADABLE`; releases are conditional; the 30-second clock starts at the first body read.
Required action: None.
Status: Resolved

**R-05 (Minor).** Location: WF9 steps 1 to 2, BR7.1, BR7.4, BR7.5.
Issue: The repeat is keyed on the save's own usage record (or the property's single saved one); BR7.1 is the single precondition order.
Required action: None.
Status: Resolved

**R-06 (Minor).** Location: WF3 step 6, WF10 step 2, BR8.6, `entities.md` ModelCallCharge.
Issue: `ModelCallCharge` is its own row unique on (usage record, attempt, call index); settlement is one transaction with a conditional update on `settled = false`.
Required action: None.
Status: Resolved

**R-07 (Minor).** Location: BR7.3 last paragraph, WF5 step 3 (a to c), the lock-order sentence.
Issue: Save (guide first, usage before import) and retry (counter before usage) depart from the stated unit-wide lock order; they cannot deadlock because the competing conditional updates act on disjoint statuses, but the spec does not say so.
Required action: State that reason in BR7.3 and BR8.3, and either reorder WF9 and WF5 or list the two orders as justified exceptions.
Status: New

**R-08 (Minor).** Location: WF9 step 3, BR7.2, BR7.3.
Issue: Prisma has no native row lock and the repo has no raw locking query; interactive transactions default to a 2-second start wait and 5-second run time, so a Save waiting on the guide lock could roll back.
Required action: Name a raw `SELECT ... FOR UPDATE` on the transaction handle for the GuideContent row; defer the transaction wait and timeout values to NFR design.
Status: New

**R-09 (Minor).** Location: WF2 steps 11 and 12, BR1.8.
Issue: The 30-second deadline is said to stop at commit, but step 11 enforces it only through steps 6 to 10.
Required action: State the deadline is checked up to the step 12 commit attempt with the 2-minute abandonment as backstop, or extend step 11 to cover the commit.
Status: New
