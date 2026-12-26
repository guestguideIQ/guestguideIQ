# Entities: u1-import-api

Sources: `functional-design-questions.md` Q1–Q10 (orchestrator-selected, confirmed in the consolidated summary of 2026-12-26); `../../../inception/domain-design/components.md` (entities PropertyImport, ImportUsageRecord, MonthlyImportSpend, GuideContent, and its review findings R-01 to R-06); `../../../inception/contract-design/contract-summary.md` (C1 schemas, C3 port; review R-01 to R-06); `../../../inception/user-stories/stories.md` (SR1, SR2, AC8.1.2); `../../../inception/refined-mockups/memory.md` (assumptions R-01 to R-03).

The YAML block is the source of truth. Logical types are technology-agnostic: `identifier`, `text`, `integer`, `decimal`, `boolean`, `timestamp` (UTC instant), `date`, `month-key` (`YYYY-MM`, UTC), `enum`, `list<…>` and named value objects. Nothing here names a database, framework or language.

```yaml
entities:
  # ------------------------------------------------------------------ new, persisted
  - name: PropertyImport
    owner_component: ImportStore
    kind: entity
    persisted: true
    description: >-
      The property's one import while it is being read, checked and edited. Deleted on save,
      delete, stop, and when its property or account is deleted. Never holds a code value,
      a Wi-Fi password value or the uploaded file.
    identifier: id
    attributes:
      - name: id
        type: identifier
        required: true
        unique: true
      - name: propertyId
        type: identifier
        required: true
        unique: true
        references: Property.id
        constraints: [one import per property, deleted with the property (cascade)]
      - name: accountId
        type: identifier
        required: true
        references: Account.id
        constraints: [the property's owning account at creation; deleted with the account (cascade)]
      - name: usageRecordId
        type: identifier
        required: true
        unique: true
        references: ImportUsageRecord.id
        constraints: [set in the same transaction that creates the import (BR8.3)]
      - name: status
        type: enum
        required: true
        allowed_values: [reading, ready, almost_nothing, failed]
        default: reading
        constraints: [transitions only as in functional-spec.md state machine]
      - name: failureCode
        type: enum
        required: false
        allowed_values: [READING_FAILED, TIMED_OUT]
        default: null
        constraints: [set if and only if status is failed]
      - name: sourceType
        type: enum
        required: true
        allowed_values: [pdf, text]
      - name: redactedText
        type: text
        required: true
        min: 1
        max: 45000 (BR1.15); pasted text is at most 20000 before codes are replaced
        constraints:
          - every detected code occurrence replaced by its SR1 token (BR2.8)
          - contains no code value as a substring (BR2.8, BR2.11)
          - token bracket characters appear only as whole tokens of this import (BR2.10)
      - name: attemptNumber
        type: integer
        required: true
        min: 1
        default: 1
        constraints:
          - increases by exactly 1 on every retry, never decreases (Q1, BR4.3)
          - exposed on the wire as the string attemptId
      - name: version
        type: integer
        required: true
        min: 1
        default: 1
        constraints:
          - "increases by 1 on every write (result write, timeout, edit, retry) (BR6.3)"
          - "edit and retry are conditional updates matching (id, expected status, version); Save's delete matches (id, version) (BR6.3, BR6.4, BR5.4, BR7.4)"
          - "not changed by the runner's AI-request time write or by a currency touch (BR4.3, BR4.4)"
      - name: currentAttemptStartedAt
        type: timestamp
        required: true
        constraints: [owned here only (Q4); reset on retry; the 10-minute timeout is measured from it]
      - name: currentAttemptAiRequestSentAt
        type: timestamp
        required: false
        default: null
        constraints: [owned here only (Q4); written before the first model call of the attempt is sent (BR4.4); reset to null on retry]
      - name: currentAttemptFinishedAt
        type: timestamp
        required: false
        default: null
        constraints: [owned here only (Q4); set when the attempt reaches ready, almost_nothing or failed]
      - name: readingResult
        type: ReadingResult
        required: false
        default: null
        constraints: [written once per attempt by the result write; present when status is ready or almost_nothing; never contains a code value]
      - name: review
        type: ReviewContent
        required: false
        default: null
        constraints: [initialised from readingResult at the result write; replaced whole by each edit; present when status is ready or almost_nothing]
      - name: sources
        type: list<SourceSpanEntry>
        required: true
        default: []
        constraints: [spans outside redactedText are dropped (BR3.8)]
      - name: codeTokens
        type: list<CodeTokenMetadata>
        required: true
        default: []
        constraints: [one entry per token in redactedText, in token order; never holds a code value (BR2.15)]
      - name: createdAt
        type: timestamp
        required: true
      - name: updatedAt
        type: timestamp
        required: true
        constraints: [also the only attribute a currency touch sets (BR4.3); carries no meaning beyond that]
    entity_constraints:
      - At most one PropertyImport per property (unique propertyId).
      - Every write by the reading runner, the timeout, stop, delete, retry, edit and Save is conditional on the row's current state (BR4.3, BR5.1, BR5.3, BR5.4, BR6.4, BR7.4); none reads, decides and then writes unconditionally.
      - No attribute, at any depth, holds a code value, a Wi-Fi password value, file bytes or a file name.
      - status = failed if and only if failureCode is set.
      - readingResult and review are null while status is reading on the first attempt; on retry they are cleared.
      - Every token in review appears at most once across details, sections and unplaced items, and is one of codeTokens.
    relationships:
      - to: Property
        cardinality: "Property 1 — 0..1 PropertyImport"
        direction: PropertyImport references Property; deleting Property deletes the import
      - to: Account
        cardinality: "Account 1 — 0..n PropertyImport"
        direction: PropertyImport references Account; deleting Account deletes the import
      - to: ImportUsageRecord
        cardinality: "PropertyImport 1 — 1 ImportUsageRecord"
        direction: PropertyImport references ImportUsageRecord; the usage record outlives the import

  - name: ImportUsageRecord
    owner_component: ImportUsage
    kind: entity
    persisted: true
    description: >-
      The content-free record of one import, created when its count is reserved. It owns the
      import's outcome, its counting flag, its model-call charges and the lifecycle milestones
      used by the success report. It outlives the import and the property.
    identifier: id
    attributes:
      - name: id
        type: identifier
        required: true
        unique: true
      - name: accountId
        type: identifier
        required: true
        references: Account.id
        constraints: [deleted with the account (cascade)]
      - name: propertyId
        type: identifier
        required: true
        constraints: [plain value, no reference constraint and no cascade, so the record outlives the property (AC8.1.4)]
      - name: importId
        type: identifier
        required: false
        default: null
        constraints: [plain value; null while the reservation is in intake; kept after the import is deleted]
      - name: sourceType
        type: enum
        required: true
        allowed_values: [pdf, text]
      - name: monthKey
        type: month-key
        required: true
        constraints: [UTC month of the reservation that currently holds or last held the count; updated on retry (BR8.1)]
      - name: countsTowardsLimit
        type: boolean
        required: true
        default: true
        constraints: [true while the reservation is held; set by the counting table (BR8.4)]
      - name: outcome
        type: enum
        required: true
        default: intake
        allowed_values:
          - intake                  # count reserved, intake checks running in the upload request
          - released_at_intake      # intake refused or abandoned; record then removed (BR8.3)
          - reading
          - ready
          - almost_nothing
          - failed_shape            # model reply failed the shape check (EMPTY, TRUNCATED, REFUSED, OFF_SCHEMA, TOOL_CALL)
          - failed_product          # throttled out, timeout per call, unavailable, not configured, internal error
          - timed_out               # 10-minute lazy timeout
          - stopped_before_request
          - stopped_after_request
      - name: reservedAt
        type: timestamp
        required: true
        constraints: [time of the atomic check-and-reserve; used to release abandoned intake reservations (BR8.3)]
      - name: startedAt
        type: timestamp
        required: false
        default: null
        constraints: ["owned here only (Q4) — when the import was created; never changed by retry (AC10.1.1)"]
      - name: readingFinishedAt
        type: timestamp
        required: false
        default: null
        constraints: ["owned here only (Q4) — the first time any attempt reached ready or almost_nothing; set once (AC10.1.1)"]
      - name: savedAt
        type: timestamp
        required: false
        default: null
        constraints: ["owned here only (Q4) — set inside the save transaction; once set, a repeat save answers repeat (BR7.5)"]
      - name: inputTokens
        type: integer
        required: true
        default: 0
        min: 0
        constraints: [sum of settled entries' reported input tokens]
      - name: outputTokens
        type: integer
        required: true
        default: 0
        min: 0
        constraints: [sum of settled entries' reported output tokens]
      - name: estimatedCostUsd
        type: decimal
        required: true
        default: 0
        min: 0
        constraints: [sum of the chargedCostUsd of its ModelCallCharge records, provisional or settled; changed only in the same transaction as the charge it reflects (BR8.6)]
    entity_constraints:
      - Holds no content — no text, code, file name, AI input or output (AC8.1.4).
      - "Linking to an import and releasing an intake reservation are conditional on outcome intake and countsTowardsLimit true (BR8.3)."
      - The timestamps named here are owned only here; PropertyImport owns the current attempt's timestamps (Q4).
      - countsTowardsLimit is true only while outcome is intake, reading, ready, almost_nothing or stopped_after_request.
    relationships:
      - to: Account
        cardinality: "Account 1 — 0..n ImportUsageRecord"
        direction: ImportUsageRecord references Account; deleted with the account
      - to: PropertyImport
        cardinality: "ImportUsageRecord 1 — 0..1 PropertyImport"
        direction: referenced by PropertyImport; survives its deletion
      - to: AccountImportMonth
        cardinality: "AccountImportMonth 1 — 0..n ImportUsageRecord"
        direction: grouped by (accountId, monthKey); the counter equals the number of counting records in its group
      - to: ModelCallCharge
        cardinality: "ImportUsageRecord 1 — 0..n ModelCallCharge"
        direction: ModelCallCharge references ImportUsageRecord; deleted with it (and so with the account)

  - name: ModelCallCharge
    owner_component: ImportUsage
    kind: entity
    persisted: true
    description: >-
      The spend ledger entry for one model call, charged before it is sent, across all attempts of an import. Its own
      record, rather than an item inside the usage record, so that settlement is one conditional update on
      settled = false (BR8.6, functional-design review R-06). Holds amounts and token counts only.
    identifier: [usageRecordId, attemptNumber, callIndex]
    attributes:
      - {name: usageRecordId, type: identifier, required: true, references: ImportUsageRecord.id}
      - {name: attemptNumber, type: integer, required: true, min: 1}
      - {name: callIndex, type: integer, required: true, min: 1, max: 3, constraints: [1 for the first call of an attempt, 2 and 3 for throttling retries]}
      - {name: spendMonthKey, type: month-key, required: true, constraints: [the UTC month the provisional charge was added to]}
      - {name: provisionalCostUsd, type: decimal, required: true, min: 0, constraints: [worst-case charge added before sending (BR8.6)]}
      - {name: settled, type: boolean, required: true, default: false, constraints: [changes from false to true at most once, by a conditional update on settled = false (BR8.6)]}
      - {name: inputTokens, type: integer, required: false, default: null, min: 0}
      - {name: outputTokens, type: integer, required: false, default: null, min: 0}
      - {name: chargedCostUsd, type: decimal, required: true, min: 0, constraints: ["equals provisionalCostUsd until settled, then the cost of the reported tokens; zero for a call refused by the service or never sent (BR8.6)"]}
      - {name: outcome, type: enum, required: false, allowed_values: [ok, EMPTY, TRUNCATED, REFUSED, OFF_SCHEMA, TOOL_CALL, THROTTLED, TIMEOUT, UNAVAILABLE]}
      - {name: createdAt, type: timestamp, required: true}
    entity_constraints:
      - Unique (usageRecordId, attemptNumber, callIndex).
      - Created only in the transaction that proves the attempt current and adds the provisional charge to the usage record and the month's spend (BR4.4, BR8.6).
      - Settled only in the transaction that proves the attempt current and applies the difference to the usage record and the month's spend (BR8.6).
    relationships:
      - to: ImportUsageRecord
        cardinality: "ImportUsageRecord 1 — 0..n ModelCallCharge"
        direction: ModelCallCharge references ImportUsageRecord
      - to: MonthlyImportSpend
        cardinality: "MonthlyImportSpend 1 — 0..n ModelCallCharge"
        direction: each charge names the spend month it was added to (spendMonthKey, plain value)

  - name: AccountImportMonth
    owner_component: ImportUsage
    kind: entity
    persisted: true
    description: >-
      The per-account, per-UTC-month counters that make the monthly limit and the cap on failed charged
      attempts one atomic check-and-reserve (Q3, Q9, domain design R-04). Added in functional design; see Assumptions in functional-spec.md.
    identifier: [accountId, monthKey]
    attributes:
      - name: accountId
        type: identifier
        required: true
        references: Account.id
        constraints: [deleted with the account (cascade)]
      - name: monthKey
        type: month-key
        required: true
      - name: countedImports
        type: integer
        required: true
        default: 0
        min: 0
        max: 5
        constraints: [changed only by the conditional reserve (only when below 5) and by releases, never below 0]
      - name: failedPaidAttempts
        type: integer
        required: true
        default: 0
        min: 0
        constraints: ["attempts that gave their count back after a call that still carries a cost; raised by one only in the update that releases the count; never lowered; a reserve needs it below 10 (BR8.13)"]
    entity_constraints:
      - Unique (accountId, monthKey).
      - countedImports equals the number of ImportUsageRecord rows with the same accountId and monthKey whose countsTowardsLimit is true.
      - Every reserve and release for one account and month is serialised on this row, so two servers cannot both pass at 4 of 5 (AC8.1.3).
    relationships:
      - to: Account
        cardinality: "Account 1 — 0..n AccountImportMonth"
        direction: AccountImportMonth references Account

  - name: MonthlyImportSpend
    owner_component: ImportUsage
    kind: entity
    persisted: true
    description: Product-wide estimated AI spend for one UTC month, with the one-time alert and pause claims.
    identifier: monthKey
    attributes:
      - name: monthKey
        type: month-key
        required: true
        unique: true
      - name: estimatedCostUsd
        type: decimal
        required: true
        default: 0
        min: 0
        constraints: [changed only by atomic increments and settlement adjustments (BR8.6, BR8.7)]
      - name: alertSentAt
        type: timestamp
        required: false
        default: null
        constraints: [claimed atomically at most once per month when the estimate reaches 15 USD (BR8.8)]
      - name: pausedAt
        type: timestamp
        required: false
        default: null
        constraints: [claimed atomically once per month when the estimate reaches 20 USD; never cleared within the month (BR8.9)]
    entity_constraints:
      - One row per UTC month; created on the first charge of the month.
      - Holds amounts and times only, no content.
    relationships:
      - to: ModelCallCharge
        cardinality: "MonthlyImportSpend 1 — 0..n ModelCallCharge"
        direction: each charge names the spend month it was added to

  # ------------------------------------------------------------------ changed, persisted
  - name: GuideContent
    owner_component: Guide
    kind: entity
    persisted: true
    change: >-
      adds firstPublishedAt; the guide store gains a transaction-bound variant (built from a transaction
      handle, BR7.2) with a locked append of sections; building it from the global client is unchanged
    description: >-
      The property's guide sections and publish state (existing). Only the attributes this unit uses are
      listed. The sections Save appends to are this row's sections list, the store every guide reader in
      guestguideiq-app src/ uses today. The schema also has a GuideSection table (unique on property and
      slug, with a position), marked as the future replacement, but nothing in src/ reads or writes it, so
      this unit does not touch it (BR7.3).
    identifier: propertyId
    attributes:
      - name: propertyId
        type: identifier
        required: true
        unique: true
        references: Property.id
      - name: sections
        type: list<GuideSectionValue>
        required: true
        default: []
        constraints:
          - "Save locks this row with a locking read inside its interactive transaction, then writes the existing items unchanged followed by the imported ones in review order (BR7.3)"
          - "if the row does not exist yet, Save creates it first, as the existing ensureExists does, then locks it (BR7.3)"
      - name: publishStatus
        type: enum
        required: true
        allowed_values: [existing publish states, unchanged]
        constraints: [never changed by Save (BR7.12)]
      - name: firstPublishedAt
        type: timestamp
        required: false
        default: null
        constraints: [new; set once, on the first transition to published; never changed or cleared afterwards (BR10.2)]
    entity_constraints:
      - firstPublishedAt, once set, is immutable.
    relationships:
      - to: Property
        cardinality: "Property 1 — 1 GuideContent"
        direction: GuideContent references Property (existing)

  # ------------------------------------------------------------------ existing, referenced only (not changed)
  - name: Property
    owner_component: Property
    kind: entity
    persisted: true
    change: none (detail columns written through Onboarding's existing property-details path)
    description: The property and its details. Listed for the merge rules and the cascade.
    identifier: id
    attributes:
      - {name: id, type: identifier, required: true, unique: true}
      - {name: accountId, type: identifier, required: true, references: Account.id}
      - {name: createdAt, type: timestamp, required: true, constraints: [used by the success report (BR10.3)]}
      - {name: address, type: text, required: false}
      - {name: checkInTime, type: text, required: false, constraints: ["HH:MM, 24-hour"]}
      - {name: checkOutTime, type: text, required: false, constraints: ["HH:MM, 24-hour"]}
      - {name: wifiNetwork, type: text, required: false, max: 120}
      - {name: wifiPassword, type: text, required: false, constraints: [paired with wifiNetwork by the existing paired-field rule]}
      - {name: petsAllowed, type: boolean, required: false, constraints: [null is Not stated]}
      - {name: smokingAllowed, type: boolean, required: false, constraints: [null is Not stated]}
      - {name: partiesAllowed, type: boolean, required: false, constraints: [null is Not stated]}
      - {name: hostName, type: text, required: false}
      - {name: hostEmail, type: text, required: false}
    relationships:
      - to: Account
        cardinality: "Account 1 — 0..n Property"
        direction: Property references Account

  - name: OnboardingProgress
    owner_component: Onboarding
    kind: entity
    persisted: true
    change: none in shape; Save advances it inside the save transaction
    identifier: propertyId
    attributes:
      - {name: propertyId, type: identifier, required: true, unique: true, references: Property.id}
      - {name: currentStep, type: enum, required: true, allowed_values: [property_basics, content_source, content_review, confirm]}
      - {name: completedAt, type: timestamp, required: false}
    relationships:
      - to: Property
        cardinality: "Property 1 — 1 OnboardingProgress"
        direction: OnboardingProgress references Property

  - name: Account
    owner_component: Identity
    kind: entity
    persisted: true
    change: none
    identifier: id
    attributes:
      - {name: id, type: identifier, required: true, unique: true}

# ---------------------------------------------------------------------- value objects
value_objects:
  - name: CodeTokenMetadata
    persisted: true (inside PropertyImport.codeTokens)
    description: What is kept about one detected code. Never the code value.
    attributes:
      - name: token
        type: text
        required: true
        unique: within one import
        constraints: ["exactly ⟦code:n⟧ with n a positive integer, numbered from 1 in text order (BR2.9)"]
      - name: type
        type: enum
        required: true
        allowed_values: [door_code, alarm_code, wifi_password]
      - name: context
        type: text
        required: true
        max: 160
        constraints: [up to five words either side, from redactedText only; other codes appear as their tokens; contains no character run of any code value (BR2.11)]
      - name: readingPlacement
        type: enum
        required: false
        default: null
        allowed_values: [section, unplaced, wifi_password, lost]
        constraints: [set by the result write from token accounting (BR2.14); null while reading]
      - name: choice
        type: enum
        required: false
        default: null
        allowed_values: [keep, discard]
        constraints: [null until the host answers; written only by an edit (BR6.6); no choice is made in advance]

  - name: ReadingResult
    persisted: true (inside PropertyImport.readingResult)
    description: The validated, typed reading of one successful attempt, as the parser produced it.
    attributes:
      - {name: details, type: ReviewDetails, required: true}
      - {name: sections, type: list<ReviewSection>, required: true, default: []}
      - {name: unplaced, type: list<UnplacedItem>, required: true, default: []}

  - name: ReviewContent
    persisted: true (inside PropertyImport.review)
    description: The editable review as last saved by the host. Same shape as ReadingResult plus the choices.
    attributes:
      - {name: details, type: ReviewDetails, required: true}
      - {name: sections, type: list<ReviewSection>, required: true}
      - {name: unplaced, type: list<UnplacedItem>, required: true}
      - name: codeChoices
        type: list<{token, choice}>
        required: true
        constraints: [exactly one entry per codeTokens entry; choice is keep, discard or null]

  - name: ReviewDetails
    description: Property details as read and edited. Null means not stated or left empty. There is no Wi-Fi password value.
    attributes:
      - {name: address, type: text, required: false, constraints: ["the reading never puts a town, area or region alone here (BR3.4)"]}
      - {name: checkInTime, type: text, required: false, constraints: ["HH:MM, 00:00 to 23:59"]}
      - {name: checkOutTime, type: text, required: false, constraints: ["HH:MM, 00:00 to 23:59"]}
      - {name: wifiNetwork, type: text, required: false, max: 120, constraints: [never a code (BR2.6)]}
      - {name: wifiPasswordToken, type: text, required: false, constraints: [a token of this import or null; an edit may clear it, never set a different one (BR6.4)]}
      - {name: petsAllowed, type: boolean, required: false, constraints: [null is Not stated]}
      - {name: smokingAllowed, type: boolean, required: false, constraints: [null is Not stated, false when allowed only outside]}
      - {name: partiesAllowed, type: boolean, required: false, constraints: [null is Not stated]}
      - {name: hostName, type: text, required: false}
      - {name: hostEmail, type: text, required: false}

  - name: ReviewSection
    attributes:
      - {name: id, type: identifier, required: true, unique: within the review}
      - {name: title, type: text, required: true, min: 1, max: 200}
      - {name: body, type: text, required: true, constraints: [may hold tokens, each at most once across the review]}

  - name: UnplacedItem
    description: '"Didn''t fit anywhere" text.'
    attributes:
      - {name: id, type: identifier, required: true, unique: within the review}
      - {name: text, type: text, required: true, min: 1, constraints: [may hold tokens, same rule as a section body]}

  - name: SourceSpanEntry
    description: Where one item came from in redactedText, found by the product itself where it can (BR3.8).
    attributes:
      - {name: key, type: text, required: true, constraints: [a ReviewDetails field name, or a section or unplaced item id]}
      - {name: start, type: integer, required: true, min: 0}
      - {name: end, type: integer, required: true, constraints: [start < end <= length of redactedText, in UTF-16 code units]}

  - name: GuideSectionValue
    description: >-
      An item of GuideContent.sections (existing shape {title, body}, as the guide repository's GuideSection
      interface declares it). It has no slug and no position field; its position is its place in the list.
      Save writes title and body only.
    attributes:
      - {name: title, type: text, required: true, max: 200, constraints: [not unique; two items may share a title, as today]}
      - {name: body, type: text, required: true}

# ---------------------------------------------------------------------- transient, never persisted
transient:
  - name: DetectedCode
    lifetime: the upload request only
    description: One code found by detection, returned only in the 201 start response (codesFound).
    attributes:
      - {name: token, type: text, required: true}
      - {name: type, type: enum, allowed_values: [door_code, alarm_code, wifi_password], required: true}
      - {name: value, type: text, required: true, min: 1, max: 120, constraints: [never stored, logged or placed in an error]}
      - {name: context, type: text, required: true, max: 160}
  - name: KeptCode
    lifetime: the save request only
    description: A value for a kept token, sent from the host's open page or typed again.
    attributes:
      - {name: token, type: text, required: true}
      - {name: value, type: text, required: true, min: 1, max: 120, constraints: [never stored on failure, logged or echoed]}
```

## Summary

| Entity | Kind | Owner | Purpose |
|---|---|---|---|
| PropertyImport | new | ImportStore | The one import per property: redacted text, result, review, token metadata, attempt number, version, current-attempt timestamps |
| ImportUsageRecord | new | ImportUsage | Content-free record per import: outcome, counting flag, model-call charges, start, reading-finished and saved milestones; outlives import and property |
| AccountImportMonth | new (added here) | ImportUsage | Per-account, per-month counters for the one atomic check-and-reserve: counted imports and failed charged attempts |
| MonthlyImportSpend | new | ImportUsage | Product-wide monthly spend estimate with the one-time alert and pause claims |
| ModelCallCharge | new (own record since review R-06) | ImportUsage | One model call's provisional and settled charge, settled at most once by a conditional update |
| GuideContent | changed | Guide | Gains `firstPublishedAt`, set once; Save appends to its `sections` list under a row lock |
| Property, OnboardingProgress, Account | existing, referenced | Property, Onboarding, Identity | Merge target, step advance, ownership and cascade |

Eight value objects (CodeTokenMetadata, ReadingResult, ReviewContent, ReviewDetails, ReviewSection, UnplacedItem, SourceSpanEntry, and the existing GuideSectionValue shape) live inside the entities. ModelCallCharge was a value object inside the usage record until review R-06; it is now its own record so that its settlement can be a single conditional update. Two transient shapes, DetectedCode and KeptCode, are the only places a code value exists on the server, and only for the length of one request.

Timestamp ownership (Q4, domain design R-05): PropertyImport owns `currentAttemptStartedAt`, `currentAttemptAiRequestSentAt` and `currentAttemptFinishedAt`; ImportUsageRecord owns `reservedAt`, `startedAt`, `readingFinishedAt` and `savedAt`. No timestamp is stored in both.
