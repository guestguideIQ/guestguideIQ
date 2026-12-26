# Contract Summary: Guide Import Wizard

Sources: `contract-design-questions.md` Q1–Q4 (orchestrator-selected on your instruction, confirmed in the consolidated summary); `../units-generation/unit-of-work.md` and `unit-of-work-dependency.md`; `../domain-design/components.md` (including its review findings R-01 to R-06) and `decisions.md` (ADR-001 to ADR-011); `../requirements-analysis/requirements.md`; `../user-stories/stories.md` (SR1, SR2, the AC8.1.2 counting table, quoted copy); `../refined-mockups/interaction-spec.md`, `mockups.md` and `memory.md`. Existing conventions were read from the code: `guestguideiq-app/src/onboarding/routes.ts`, `src/lib/errors.ts`, `src/app.ts` (error handler), `src/auth/middleware.ts` (`requireOwnership`), `docs/frontend-contract-delta.md`, and `aidlc/spaces/default/codekb/guestguideiq-app/api-documentation.md`; in the owner app, `src/api/contract/` (`entities.ts`, `errors.ts`, `PROVENANCE.md`), `src/api/client.ts` and `src/design-system/primitives/`.

This feature has three contracts: one HTTP API across the two repositories, one set of component interfaces inside the owner app, and one outside service. Four dependency edges become three contracts, because the fourth edge (U4 to U1) is about release order, not code. U4 has no code contract, only a policy URL that U3 links to.

## Contracts

| # | Provider Unit | Consumer | Mechanism | Owner |
|---|---|---|---|---|
| C1 | U1 `u1-import-api`: the import HTTP API (`GuideImport`) | U3 `u3-import-wizard` (`ApiClient` → `ImportSession`) | Synchronous REST over HTTPS under `/v1/properties/{propertyId}/import`, JSON plus one multipart upload; existing error envelope | U1 |
| C2 | U2 `u2-import-design-system`: component interfaces (`DesignSystem`) | U3 `u3-import-wizard` (`GuideImportWizard`, `OwnerGuide`) | In-process TypeScript props interfaces, imported inside the owner app | U2 |
| C3 | External: Amazon Bedrock (Bedrock Runtime, US cross-region inference profile), reached through U1's `GuideReader` port | U1 `u1-import-api` (`ImportReadingRunner`; `ReadingTrial` by hand) | Port interface in-process, then a synchronous AWS SDK call (Bedrock Runtime `Converse`) authorised by the ECS task role | U1 (owns the port and its use; AWS owns the service) |
| — | U4 `u4-privacy-policy` | U3 (a link on S2) | No code contract. U3 links to one agreed URL (proposed `https://guestguideiq.com/privacy`, see Open Questions). U4's statements must match U1's behaviour, which makes it a release-order dependency, not a code dependency. | U4 for the page; the URL is agreed by U3 and U4 |

Edge-to-contract count: the unit graph has four edges (U1→U3, U2→U3, U1→U4, U3→U4 link). C1 and C2 cover the two code edges into U3. C3 is the external boundary, which has no edge in the unit graph. The two U4 edges carry no code contract.

---

## C1 — Import API (U1 → U3)

### Route overview

| # | Method and path (under `/v1/properties/{propertyId}`) | Purpose | Story |
|---|---|---|---|
| 1 | `GET /import/allowance` | Imports left this month, pause state and reset date | US2.3, AC1.1.3, US8.2 |
| 2 | `POST /import` | Start: one PDF (multipart) or pasted text (JSON). Returns the import and the codes found. **This is the only response that ever carries code values.** | US2.1, US3.1, AC1.1.2 |
| 3 | `GET /import` | Status, applying the 10-minute lazy timeout | US4.3, US4.6, US1.2 |
| 4 | `GET /import/contents` | The text read (tokens in place of codes), results, sources, edits, code-token metadata | US6.1, US6.2, US5.2, US7.1 |
| 5 | `PATCH /import` | Save edits and Keep/Discard choices, carrying the version they were based on; `409` when stale | US6.1, US6.3, US5.1, AC7.1.5 |
| 6 | `POST /import/retry` | "Try again" after a failed reading, from the stored text | AC4.3.5, AC4.4.3 |
| 7 | `POST /import/stop` | Stop a reading and delete the import | US4.5 |
| 8 | `DELETE /import` | Delete the import in any state | US6.5, US1.3, AC1.2.1 |
| 9 | `POST /import/save` | Save to my guide, carrying the version and the kept codes keyed by token; returns the onboarding state; a repeat returns the saved result | US6.4, AC6.4.6 |

Nine operations on six paths. The code check has no route of its own: Keep/Discard choices are part of the editable review sent by operation 5, because `codeTokens` persists choices (never values, components.md "Keep/Discard choices are persisted in `codeTokens`"). Code values travel only in the response to 2 and the request to 9.

**Removed with this contract:** `POST /v1/properties/{propertyId}/onboarding/content-source/pdf` (the `importFromPdf` stub, ADR-006). It is the one removal in `/v1` this feature makes. Its only typed consumer, `OnboardingPdfImport` in `src/api/contract/entities.ts`, is documented as "Typed but unused this release" and is removed by U3 in the same release. This applies the breaking-change rule below.

### Request order on start (operation 2)

Each check runs in this order, and the first that fails answers:
1. Authentication and the existing ownership guard (`401 UNAUTHORIZED`, `403 FORBIDDEN`).
2. Onboarding must be at `content_source` (`409 CONFLICT`, the existing step-out-of-order code).
3. An import already exists for the property: `200` with `created: false`, that import's status and `codesFound: []`. The body is discarded unread and nothing is counted (AC1.1.2; two near-simultaneous starts give one `201` and one `200`, enforced by the database's one-import-per-property rule).
4. Product-wide pause (`409 IMPORTS_PAUSED`), then the account's monthly limit (`429 IMPORT_LIMIT_REACHED`).
5. Intake checks: `inUnitedStates` must be `true` (`400 VALIDATION_ERROR`, `field: inUnitedStates`); then the file or text checks; then extraction, detection and scan detection, all within the request (AC3.1.2). Every refusal here creates nothing and counts nothing.
6. Atomic reserve-and-create: the count reservation, the `PropertyImport` and its `ImportUsageRecord` are written together, or none is (components.md review R-04). Losing the race at 4 of 5 answers `429 IMPORT_LIMIT_REACHED` (AC8.1.3).
7. `201` is sent; the reading starts only after the response is committed (ADR-001).

A failed or "almost nothing" import blocks a new start (step 3). The owner app must `DELETE` it before "Try another file" or "Paste listing text" on S4-b or S4-c. Deleting never gives back a count, because the usage record outlives the import (AC8.1.4).

### Specification

```yaml
openapi: 3.1.0
info:
  title: GuestGuideIQ guide import API (C1)
  version: v1-import-1
  description: >-
    Owned by U1 (guestguideiq-app, src/guide-import/). Consumed by U3
    (guestguideiq-frontend, src/api/). Hand-mirrored into src/api/contract/ and
    checked in review; no client is generated. Additive changes only within /v1.
    Every response under /import carries Cache-Control no-store. No response or
    error body contains a code, guide text or AI output, except the codesFound
    list in the 201 response of POST /import.
security:
  - bearerAuth: []
paths:
  /v1/properties/{propertyId}/import/allowance:
    parameters:
      - $ref: '#/components/parameters/PropertyId'
    get:
      operationId: getImportAllowance
      summary: Imports left this month for the property's owning account, and the pause
      responses:
        '200':
          description: The allowance. Counts are per account, read through the property for the ownership guard.
          headers:
            Cache-Control:
              $ref: '#/components/headers/NoStore'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ImportAllowance'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
  /v1/properties/{propertyId}/import:
    parameters:
      - $ref: '#/components/parameters/PropertyId'
    post:
      operationId: startImport
      summary: Start an import from one PDF or from pasted listing text
      description: >-
        Per-route body limit sized for one 10 MiB file plus multipart framing,
        on this route only; Fastify's global 1 MiB limit is not raised. The file
        part limit is exactly 10,485,760 bytes (accepted); one byte more is
        refused. Type is decided by the file's first bytes (%PDF-), never by its
        name or declared type. Extraction, code detection and scan detection
        finish inside this request on a worker thread, well inside the load
        balancer's 60-second idle timeout. The file's bytes are never stored or
        logged. Never replayed or retried automatically by the client.
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              $ref: '#/components/schemas/StartPdfRequest'
            encoding:
              file:
                contentType: application/pdf, application/octet-stream
          application/json:
            schema:
              $ref: '#/components/schemas/StartTextRequest'
      responses:
        '201':
          description: Import created and reading started. The only response carrying code values.
          headers:
            Cache-Control:
              $ref: '#/components/headers/NoStore'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/StartImportResponse'
        '200':
          description: >-
            An import already existed for this property. Its status is returned,
            codesFound is empty, the request body was discarded unread and
            nothing was counted.
          headers:
            Cache-Control:
              $ref: '#/components/headers/NoStore'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/StartImportResponse'
        '400':
          description: >-
            VALIDATION_ERROR (missing or false inUnitedStates, wrong parts, more
            than one file), IMPORT_FILE_EMPTY, IMPORT_TEXT_EMPTY or
            IMPORT_TEXT_TOO_LONG.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorEnvelope'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '409':
          description: CONFLICT (onboarding is not at content_source) or IMPORTS_PAUSED.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorEnvelope'
        '413':
          description: IMPORT_FILE_TOO_LARGE. Raised by the route's own limit and mapped to this code; Fastify's FST_ code is never passed through on this route.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorEnvelope'
        '415':
          description: IMPORT_FILE_NOT_PDF (the content is not a PDF, whatever its name or declared type).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorEnvelope'
        '422':
          description: >-
            IMPORT_FILE_UNREADABLE (corrupt, scripts or embedded files, or
            stopped by the extraction limits), IMPORT_FILE_ENCRYPTED,
            IMPORT_FILE_TOO_MANY_PAGES or IMPORT_FILE_SCANNED.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorEnvelope'
        '429':
          description: IMPORT_LIMIT_REACHED (5 imports used this UTC month, including losing the race at 4 of 5).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorEnvelope'
        '500':
          $ref: '#/components/responses/Internal'
    get:
      operationId: getImportStatus
      summary: The property's import status
      description: >-
        If the import has been reading for more than 10 minutes since
        readingStartedAt, it is moved to failed with failureCode TIMED_OUT by a
        conditional update matching the current attemptId before it is returned
        (lazy timeout, ADR-001). Safe to call from any server.
      responses:
        '200':
          description: The import's status.
          headers:
            Cache-Control:
              $ref: '#/components/headers/NoStore'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ImportStatus'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/ImportNotFound'
    patch:
      operationId: editImport
      summary: Save the host's edits and Keep/Discard choices
      description: >-
        Replaces the whole editable review with the one sent. Allowed only when
        status is ready. Refused with 409 IMPORT_VERSION_STALE when version is
        not the current one. Never carries a code value or a Wi-Fi password;
        unknown properties are refused.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EditImportRequest'
      responses:
        '200':
          description: Saved. The new version is returned.
          headers:
            Cache-Control:
              $ref: '#/components/headers/NoStore'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ImportStatus'
        '400':
          $ref: '#/components/responses/ValidationError'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/ImportNotFound'
        '409':
          $ref: '#/components/responses/VersionOrStateConflict'
    delete:
      operationId: deleteImport
      summary: Delete the import, in any state
      description: >-
        While reading, behaves exactly as POST /import/stop. Never gives back a
        count already made; the usage record outlives the import.
      responses:
        '204':
          description: Deleted.
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/ImportNotFound'
  /v1/properties/{propertyId}/import/contents:
    parameters:
      - $ref: '#/components/parameters/PropertyId'
    get:
      operationId: getImportContents
      summary: The text read, the results with the host's edits, sources and code-token metadata
      description: >-
        Allowed when status is ready. Never contains a code value: codes appear
        only as SR1 tokens. The owner app renders a token as "[removed]" in the
        Original text panel and as the bracketed type in a section.
      responses:
        '200':
          description: The contents.
          headers:
            Cache-Control:
              $ref: '#/components/headers/NoStore'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ImportContents'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/ImportNotFound'
        '409':
          $ref: '#/components/responses/VersionOrStateConflict'
  /v1/properties/{propertyId}/import/retry:
    parameters:
      - $ref: '#/components/parameters/PropertyId'
    post:
      operationId: retryImport
      summary: Try again after a failed reading, from the stored text with codes removed
      description: >-
        Allowed only when status is failed. Starts a new attempt with a new
        attemptId; a late reply from the earlier attempt writes nothing (R-01).
        Checks the pause and the limit again and reserves a count, which is
        kept only if this attempt succeeds (AC8.1.2). No code is found again:
        the stored text already holds tokens, and the host's page keeps the
        codes from the first upload, or the host types them (US5.2).
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/VersionOnly'
      responses:
        '202':
          description: Reading restarted.
          headers:
            Cache-Control:
              $ref: '#/components/headers/NoStore'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ImportStatus'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/ImportNotFound'
        '409':
          description: IMPORT_VERSION_STALE, IMPORT_STATE_CONFLICT or IMPORTS_PAUSED.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorEnvelope'
        '429':
          description: IMPORT_LIMIT_REACHED.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorEnvelope'
  /v1/properties/{propertyId}/import/stop:
    parameters:
      - $ref: '#/components/parameters/PropertyId'
    post:
      operationId: stopImport
      summary: Stop a reading and delete the import
      description: >-
        Allowed only when status is reading. Deletes the import; a reply that
        arrives later finds nothing to write and is charged to spend only. The
        count is kept only if the AI request had been sent (AC4.5.2, AC8.1.2).
      responses:
        '200':
          description: Stopped and deleted.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/StopImportResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/ImportNotFound'
        '409':
          $ref: '#/components/responses/VersionOrStateConflict'
  /v1/properties/{propertyId}/import/save:
    parameters:
      - $ref: '#/components/parameters/PropertyId'
    post:
      operationId: saveImport
      summary: Save to my guide
      description: >-
        One database transaction (ADR-006): puts each kept code into its token's
        place, removes every other token, merges property details (an empty
        imported field never overwrites; a reviewed value replaces), appends the
        sections after existing ones, advances onboarding from content_source
        to content_review, marks the usage record saved and deletes the import.
        All or nothing. Never publishes. Kept codes exist only in this request's
        memory and are never stored on failure or logged. A second save of an
        import already saved (the import is gone, its usage record says saved)
        answers 200 with repeat true and the current onboarding state.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SaveImportRequest'
      responses:
        '200':
          description: Saved, or already saved (repeat).
          headers:
            Cache-Control:
              $ref: '#/components/headers/NoStore'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SaveImportResponse'
        '400':
          $ref: '#/components/responses/ValidationError'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/ImportNotFound'
        '409':
          description: IMPORT_VERSION_STALE, IMPORT_STATE_CONFLICT, or CONFLICT when onboarding is no longer at content_source.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorEnvelope'
        '500':
          $ref: '#/components/responses/Internal'
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: Owner access token. The existing authenticate and requireOwnership guards run on every route.
  parameters:
    PropertyId:
      name: propertyId
      in: path
      required: true
      schema:
        type: string
  headers:
    NoStore:
      description: Always no-store on import responses.
      schema:
        type: string
        const: no-store
  responses:
    Unauthorized:
      description: UNAUTHORIZED (existing code).
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorEnvelope'
    Forbidden:
      description: >-
        FORBIDDEN (existing code) from the shared ownership guard. The same
        answer for a property that is not the caller's and one that does not
        exist, so no owner can probe another owner's property or import.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorEnvelope'
    ImportNotFound:
      description: IMPORT_NOT_FOUND. The caller's property has no import.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorEnvelope'
    VersionOrStateConflict:
      description: >-
        IMPORT_VERSION_STALE (the change was based on an older version) or
        IMPORT_STATE_CONFLICT (the operation is not allowed in the import's
        current status; details carries field status and the status as reason).
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorEnvelope'
    ValidationError:
      description: VALIDATION_ERROR (existing code). details name the field and a content-free reason; a reason never echoes a submitted value.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorEnvelope'
    Internal:
      description: INTERNAL_ERROR (existing code). Generic message; nothing from the parser, the PDF library or the AI client.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorEnvelope'
  schemas:
    ErrorEnvelope:
      type: object
      required: [error]
      additionalProperties: false
      properties:
        error:
          type: object
          required: [code, message]
          additionalProperties: false
          properties:
            code:
              $ref: '#/components/schemas/ErrorCode'
            message:
              type: string
              description: Content-free, for logs and developers. The owner app shows its own copy keyed on code.
            details:
              type: array
              items:
                type: object
                required: [reason]
                additionalProperties: false
                properties:
                  field:
                    type: string
                  reason:
                    type: string
    ErrorCode:
      description: Open set. The owner app keeps a default branch for codes it does not recognise.
      anyOf:
        - type: string
          enum:
            - IMPORT_NOT_FOUND
            - IMPORT_VERSION_STALE
            - IMPORT_STATE_CONFLICT
            - IMPORT_LIMIT_REACHED
            - IMPORTS_PAUSED
            - IMPORT_FILE_NOT_PDF
            - IMPORT_FILE_EMPTY
            - IMPORT_FILE_TOO_LARGE
            - IMPORT_FILE_TOO_MANY_PAGES
            - IMPORT_FILE_ENCRYPTED
            - IMPORT_FILE_UNREADABLE
            - IMPORT_FILE_SCANNED
            - IMPORT_TEXT_EMPTY
            - IMPORT_TEXT_TOO_LONG
            - VALIDATION_ERROR
            - UNAUTHORIZED
            - FORBIDDEN
            - CONFLICT
            - INTERNAL_ERROR
        - type: string
    ImportAllowance:
      type: object
      required: [limit, used, remaining, paused, resetsOn]
      properties:
        limit:
          type: integer
          const: 5
        used:
          type: integer
          minimum: 0
          description: Counted imports this UTC calendar month, per the AC8.1.2 table.
        remaining:
          type: integer
          minimum: 0
        paused:
          type: boolean
          description: True when the product-wide spend estimate has reached the pause level for this UTC month.
        resetsOn:
          type: string
          format: date
          description: The 1st of the next UTC month, for example 2026-11-01.
    StartPdfRequest:
      type: object
      required: [file, inUnitedStates]
      properties:
        file:
          type: string
          contentEncoding: binary
          description: Exactly one file part. At most 10,485,760 bytes; at most 25 pages.
        inUnitedStates:
          type: string
          const: 'true'
    StartTextRequest:
      type: object
      required: [source, text, inUnitedStates]
      additionalProperties: false
      properties:
        source:
          type: string
          const: text
        text:
          type: string
          minLength: 1
          maxLength: 20000
          description: Counted in characters as the owner app counts them (UTF-16 code units). Whitespace-only is empty.
        inUnitedStates:
          type: boolean
          const: true
    StartImportResponse:
      type: object
      required: [created, import, codesFound]
      properties:
        created:
          type: boolean
        import:
          $ref: '#/components/schemas/ImportStatus'
        codesFound:
          type: array
          description: >-
            Present only in this response. Empty when created is false. The
            owner app holds these in page memory only (ADR-005) and never
            caches, logs, stores or replays them.
          items:
            $ref: '#/components/schemas/CodeFound'
    CodeFound:
      type: object
      required: [token, type, value, context]
      additionalProperties: false
      properties:
        token:
          $ref: '#/components/schemas/CodeToken'
        type:
          $ref: '#/components/schemas/CodeType'
        value:
          type: string
          minLength: 1
          maxLength: 120
          description: The code itself. Never stored, never logged.
        context:
          $ref: '#/components/schemas/CodeContext'
    CodeToken:
      type: string
      pattern: '^⟦code:[1-9][0-9]*⟧$'
      description: SR1 token, unique within one import, for example ⟦code:2⟧. Hosts never see it.
    CodeType:
      type: string
      enum: [door_code, alarm_code, wifi_password]
    CodeContext:
      type: string
      maxLength: 160
      description: >-
        A few surrounding words taken only from the text with codes removed;
        any other code inside it appears as its own token.
    ImportStatus:
      type: object
      required: [id, status, sourceType, attemptId, version, createdAt, readingStartedAt, aiRequestSent, finishedAt, failureCode, codesFoundCount, counted]
      properties:
        id:
          type: string
        status:
          type: string
          enum: [reading, ready, almost_nothing, failed]
          description: >-
            reading until the attempt ends. ready (with or without codes) leads
            to S5 or S6; almost_nothing to S4-b; failed to S4-c. Final states
            are ready, almost_nothing and failed; polling stops on any of them.
        sourceType:
          type: string
          enum: [pdf, text]
        attemptId:
          type: string
          description: Identity of the current reading attempt; changes on retry (components.md R-01).
        version:
          type: integer
          minimum: 1
          description: Increases on every write to the import (result write, edit, retry).
        createdAt:
          type: string
          format: date-time
          description: Shown as the import's date on the start step notice.
        readingStartedAt:
          type: string
          format: date-time
        aiRequestSent:
          type: boolean
          description: True once the AI request time has been recorded for the current attempt; drives D2's "This still counts" line.
        finishedAt:
          type: [string, 'null']
          format: date-time
        failureCode:
          type: [string, 'null']
          enum: [READING_FAILED, TIMED_OUT, null]
          description: Set only when status is failed. Both values show the product-side failure copy.
        codesFoundCount:
          type: integer
          minimum: 0
          description: How many tokens the import holds. Above zero sends the host to the code check (S5-a, or S5-b after a reload).
        counted:
          type: boolean
          description: Whether this import currently counts towards the month's 5, per the AC8.1.2 table.
    ImportContents:
      type: object
      required: [version, attemptId, originalText, review, sources, codeTokens]
      properties:
        version:
          type: integer
          minimum: 1
        attemptId:
          type: string
        originalText:
          type: string
          description: The text read, with each code replaced by its token. Shown in the Original text panel.
        review:
          $ref: '#/components/schemas/ImportReview'
        sources:
          type: object
          description: >-
            Where each item came from, keyed by a details field name or a
            section or unplaced item id. A key is absent when the reading could
            not say (AC6.2.4).
          additionalProperties:
            $ref: '#/components/schemas/SourceSpan'
        codeTokens:
          type: array
          items:
            $ref: '#/components/schemas/CodeTokenInfo'
    ImportReview:
      type: object
      description: The editable review, as last saved. Read in contents; sent whole in PATCH.
      required: [details, sections, unplaced, codeChoices]
      additionalProperties: false
      properties:
        details:
          $ref: '#/components/schemas/ReviewDetails'
        sections:
          type: array
          items:
            $ref: '#/components/schemas/ReviewSection'
        unplaced:
          type: array
          description: Didn't fit anywhere.
          items:
            $ref: '#/components/schemas/UnplacedItem'
        codeChoices:
          type: array
          items:
            $ref: '#/components/schemas/CodeChoice'
    ReviewDetails:
      type: object
      description: >-
        Same field names and meanings as the existing PropertyDetails. Null
        means not stated or left empty; the house rules are tri-state (null is
        Not stated). There is no wifiPassword field: a Wi-Fi password exists
        here only as its token.
      required: [address, checkInTime, checkOutTime, wifiNetwork, wifiPasswordToken, petsAllowed, smokingAllowed, partiesAllowed, hostName, hostEmail]
      additionalProperties: false
      properties:
        address:
          type: [string, 'null']
        checkInTime:
          type: [string, 'null']
          pattern: '^([01][0-9]|2[0-3]):[0-5][0-9]$'
        checkOutTime:
          type: [string, 'null']
          pattern: '^([01][0-9]|2[0-3]):[0-5][0-9]$'
        wifiNetwork:
          type: [string, 'null']
          maxLength: 120
        wifiPasswordToken:
          description: The token of the Wi-Fi password the reading placed here, or null. An edit may clear it, never invent one.
          oneOf:
            - $ref: '#/components/schemas/CodeToken'
            - type: 'null'
        petsAllowed:
          type: [boolean, 'null']
        smokingAllowed:
          type: [boolean, 'null']
        partiesAllowed:
          type: [boolean, 'null']
        hostName:
          type: [string, 'null']
        hostEmail:
          type: [string, 'null']
    ReviewSection:
      type: object
      required: [id, title, body]
      additionalProperties: false
      properties:
        id:
          type: string
        title:
          type: string
        body:
          type: string
          description: >-
            May contain tokens. A token may appear at most once across the
            whole review; a token-like string that is not one of the import's
            tokens is refused with VALIDATION_ERROR.
    UnplacedItem:
      type: object
      required: [id, text]
      additionalProperties: false
      properties:
        id:
          type: string
        text:
          type: string
          description: May contain tokens, under the same rule as a section body.
    CodeChoice:
      type: object
      required: [token, choice]
      additionalProperties: false
      properties:
        token:
          $ref: '#/components/schemas/CodeToken'
        choice:
          type: [string, 'null']
          enum: [keep, discard, null]
          description: Null until the host answers; no choice is made in advance (AC5.1.3).
    CodeTokenInfo:
      type: object
      required: [token, type, context, placement, choice]
      properties:
        token:
          $ref: '#/components/schemas/CodeToken'
        type:
          $ref: '#/components/schemas/CodeType'
        context:
          $ref: '#/components/schemas/CodeContext'
        placement:
          type: string
          enum: [section, unplaced, wifi_password, lost]
          description: >-
            Where the token sits in the review. lost means the reading did not
            return it (SR2), shown as "We couldn't tell where this went"; if
            kept, Save puts it under Didn't fit anywhere.
        choice:
          type: [string, 'null']
          enum: [keep, discard, null]
    SourceSpan:
      type: object
      required: [start, end]
      additionalProperties: false
      properties:
        start:
          type: integer
          minimum: 0
          description: Offset into originalText, in UTF-16 code units.
        end:
          type: integer
          minimum: 0
    EditImportRequest:
      type: object
      required: [version, review]
      additionalProperties: false
      properties:
        version:
          type: integer
          minimum: 1
        review:
          $ref: '#/components/schemas/ImportReview'
    VersionOnly:
      type: object
      required: [version]
      additionalProperties: false
      properties:
        version:
          type: integer
          minimum: 1
    StopImportResponse:
      type: object
      required: [counted]
      properties:
        counted:
          type: boolean
          description: True when the AI request had been sent, so the stop counts towards the 5.
    SaveImportRequest:
      type: object
      required: [version, keptCodes]
      additionalProperties: false
      properties:
        version:
          type: integer
          minimum: 1
        keptCodes:
          type: array
          description: >-
            Values for tokens whose choice is keep, from the host's open page or
            typed again (US5.2). A kept token sent with no value is left out.
            Sent only in this request; never logged; never echoed in an error.
          items:
            $ref: '#/components/schemas/KeptCode'
    KeptCode:
      type: object
      required: [token, value]
      additionalProperties: false
      properties:
        token:
          $ref: '#/components/schemas/CodeToken'
        value:
          type: string
          minLength: 1
          maxLength: 120
    SaveImportResponse:
      type: object
      required: [repeat, onboarding]
      properties:
        repeat:
          type: boolean
          description: True when this import had already been saved; nothing was written this time.
        onboarding:
          $ref: '#/components/schemas/OnboardingState'
        leftOut:
          type: object
          description: Absent on a repeat. What Save left out, for the owner app's notice.
          required: [wifiPassword, tokens]
          properties:
            wifiPassword:
              type: boolean
              description: True when a kept Wi-Fi password was left out because no network name was given (refined-mockups R-03).
            tokens:
              type: array
              description: Kept tokens left out because no value was sent.
              items:
                $ref: '#/components/schemas/CodeToken'
    OnboardingState:
      type: object
      description: The existing onboarding status shape, unchanged.
      required: [currentStep, completed]
      properties:
        currentStep:
          type: string
          enum: [property_basics, content_source, content_review, confirm]
        completed:
          type: boolean
```

### Error codes and the copy they map to

Every new failure is an `AppError` subclass in `src/lib/errors.ts` with the stable code below and a content-free `message`. The owner app maps each code to its own copy in its single error module, keyed on `error.code`, with the existing default for unrecognised codes. Copy quoted in a story is exact (SR6). Copy marked *proposed* is the wording from `mockups.md` S2-d, S1-e and S1-f, which still needs your approval (see Open Questions).

| Code | HTTP | Raised by | Owner app shows | Copy source |
|---|---|---|---|---|
| `IMPORT_FILE_NOT_PDF` | 415 | start | "This file isn't a PDF. Choose a PDF of your guide." | proposed (S2-d) |
| `IMPORT_FILE_EMPTY` | 400 | start | "This file is empty. Choose another file." | proposed (S2-d) |
| `IMPORT_FILE_TOO_LARGE` | 413 | start | "This file is larger than 10 MB. Choose a smaller file." | proposed (S2-d) |
| `IMPORT_FILE_TOO_MANY_PAGES` | 422 | start | "This PDF has more than 25 pages. Choose a shorter file, or paste your listing text." | proposed (S2-d) |
| `IMPORT_FILE_ENCRYPTED` | 422 | start | "This PDF is protected by a password. Remove the password and try again, or paste your listing text." | proposed (S2-d) |
| `IMPORT_FILE_UNREADABLE` | 422 | start | "We couldn't open this PDF. Try another file, or paste your listing text." | proposed (S2-d) |
| `IMPORT_FILE_SCANNED` | 422 | start | S4-a: "This PDF looks like a scan, so it has no text we can read." with "Try another file", "Paste listing text", "Start from scratch". No import exists. | AC4.4.1 (exact) |
| `IMPORT_TEXT_EMPTY` | 400 | start | "Paste your listing text first." | proposed (S2-d) |
| `IMPORT_TEXT_TOO_LONG` | 400 | start | "This is over 20,000 characters. Shorten it to 20,000 or fewer." | proposed (S2-d) |
| `IMPORT_LIMIT_REACHED` | 429 | start, retry | "You've used your 5 imports for this month. You can import again on {resetsOn}." The owner app re-reads the allowance for the date. | proposed (S1-e) |
| `IMPORTS_PAUSED` | 409 | start, retry | "Importing is paused for now. You can still write your guide yourself." with "Start from scratch" | AC8.2.2 (exact) |
| `IMPORT_VERSION_STALE` | 409 | edit, retry, save | "This import changed in another tab." with "Load the latest version" | AC7.1.5 (exact) |
| `IMPORT_STATE_CONFLICT` | 409 | contents, edit, stop, retry, save | No copy of its own: the owner app re-reads the status and shows the matching screen. | — |
| `IMPORT_NOT_FOUND` | 404 | status, contents, edit, stop, delete, retry, save | On status: no import (the start step without a notice). Elsewhere: the import is gone; return to the start step. | — |

Existing codes reused: `VALIDATION_ERROR` (400; `details[].field` is `inUnitedStates` for "Tick this to continue", AC2.2.2, which the page normally catches before sending), `UNAUTHORIZED` (401), `FORBIDDEN` (403), `CONFLICT` (409, onboarding step out of order), `INTERNAL_ERROR` (500; on save it shows "We couldn't save. Your changes are still here; try again.", AC6.4.7). A dropped connection on start is not an error code: the owner app re-reads `GET /import` before saying anything, and shows "Your guide didn't upload. Check your connection and try again." only on `404` (AC2.1.6).

Reading outcomes are status values, not errors. `failed` with `READING_FAILED` or `TIMED_OUT` shows "Something went wrong on our side. Your import wasn't counted." (AC4.4.3, AC4.6.2). `almost_nothing` shows "We found almost nothing we could use in this guide." (AC4.4.2) and "This still counted as one of your 5 imports this month." (S4-b, proposed).

### Response-shape rules

1. **Codes:** a code value appears in exactly one place on the wire, `codesFound[].value` in the `201` from `POST /import`, and once in the other direction, `keptCodes[].value` in `POST /import/save`. Status, contents, edit and every error never carry one. The scenario test with the recording fake and canary values proves it (AC3.1.3, AC9.2.1).
2. **Errors are content-free:** no `message` or `details[].reason` contains guide text, extracted text, a code, a file name, AI output, or a message from the PDF library, the multipart parser or the AWS SDK. Raw SDK errors never reach the global error handler. On the upload route, Fastify's own `FST_*` client errors (body too large, bad multipart) are mapped to the codes above rather than passed through with their own messages.
3. **No caching:** every response under `/import` sends `Cache-Control: no-store`.
4. **Version in the body, not a header:** CORS allows only `Content-Type`, `Authorization` and `X-Locality-Domain` (`docs/frontend-contract-delta.md` §2), so `If-Match` would need a CORS change. Versions go in the JSON body.
5. **Strict requests:** request bodies refuse unknown properties, so a `wifiPassword` or code value cannot reach the stored import by mistake (FR7.6).
6. **Additive responses:** the owner app ignores response fields it does not know.

### Client timing (U3, confirmed Q4)

| Call | Timeout | Retry |
|---|---|---|
| `POST /import` | 60 s | Never retried or replayed. On timeout or network loss, re-read `GET /import` (AC2.1.6). |
| Every other call | 15 s | Reads (`GET`) may be repeated. Writes (`PATCH`, `POST`, `DELETE`) are never retried automatically. |
| Status polling while `reading` | — | Every 2 s for the first 60 s, then every 10 s; keeps trying on network loss ("We lost the connection. Trying again…"); stops on `ready`, `almost_nothing`, `failed` or `404`. "This is taking longer than usual…" after 3 minutes from `readingStartedAt`. |

---

## C2 — Design-system component interfaces (U2 → U3)

These additions carry no rule about imports or codes; anything about codes stays in U3's `CodeCheckRow` and `KeptCodeChip` (components.md, `DesignSystem`). Existing callers must compile and behave unchanged. Props follow `interaction-spec.md` §4 and the existing `OptionDefinition` in `src/design-system/primitives/OptionText.tsx`.

```typescript
// src/design-system/primitives/FilePicker.tsx (new)
export interface ChosenFile {
  readonly name: string;
  readonly size: number; // bytes, shown as text
}

export interface FilePickerProps {
  /** Visible label, also the group's name: "Your guide PDF". */
  readonly label: string;
  /** Visible guidance linked to the button: "Up to 25 pages and 10 MB." */
  readonly description?: string;
  /** Hint for the system picker only. Never a check; the content is checked by the server. */
  readonly accept?: string;
  /** The chosen file, or null when none. Controlled. */
  readonly file: ChosenFile | null;
  /** Called with the chosen or dropped file. The picker itself checks nothing. */
  readonly onChoose: (file: File) => void;
  /** Called by "Remove". Focus then moves to "Choose a file". */
  readonly onRemove: () => void;
  /** The current error message, linked to the button as its error and announced once. */
  readonly error?: string;
  /** Whether the drop area may appear. It still appears only with a fine pointer and hover. Default true. */
  readonly allowDrop?: boolean;
  /** Ignores presses and drops during upload. Default false. */
  readonly busy?: boolean;
  /** Button text when empty. Default "Choose a file". */
  readonly chooseLabel?: string;
}

/** Imperative handle so a screen can move focus to the picker's button (S2-h). */
export interface FilePickerHandle {
  focus(): void;
}

// src/design-system/primitives/StepProgressList.tsx (new)
export type StepState = 'not-started' | 'in-progress' | 'done' | 'failed';

export interface ProgressStep {
  readonly label: string; // "Finding codes and passwords"
  readonly state: StepState;
}

export interface StepProgressListProps {
  /** The list's accessible name: "Progress". */
  readonly label: string;
  /** In order. Rendered as a native <ol>; each item reads "<label> — <state word>". */
  readonly steps: readonly ProgressStep[];
}
// Announces nothing itself and never takes focus. The screen announces a step finishing once.

// src/design-system/primitives/RadioGroup.tsx (extended; additive)
interface RadioGroupProps<V extends string> {
  readonly legend: string;
  readonly options: readonly OptionDefinition<V>[];
  /** Widened from `V`: null means no option chosen yet (AC5.1.3). Existing callers pass a V and are unaffected. */
  readonly value: V | null;
  readonly onChange: (value: V) => void;
  /** New. Shown under the group, linked to it as its error: "Choose Keep or Discard". */
  readonly error?: string;
}

// src/design-system/primitives/CheckboxGroup.tsx (extended; additive)
interface CheckboxGroupProps<V extends string> {
  readonly legend: string;
  readonly options: readonly OptionDefinition<V>[];
  readonly selected: readonly V[];
  readonly onChange: (selected: V[]) => void;
  /** New. Shown under the group, linked to it as its error: "Tick this to continue". */
  readonly error?: string;
}

// Both groups gain a way to receive focus when the screen's main button finds their error
// (interaction-spec §1 Errors): an imperative handle whose focus() moves to the first input.
export interface GroupFocusHandle {
  focus(): void;
}

// src/design-system/ (small shared helper, not a primitive)
/** Moves focus to a screen's heading on arrival without adding it to the Tab order (tabIndex -1). */
export function focusHeading(heading: HTMLElement | null): void;
```

Rules: no prop takes or returns a code, a token, or an import type; error strings are passed in by the caller and rendered as text only; nothing renders through a raw-HTML sink. U2's own tests cover the states in `interaction-spec.md` §4 (default, chosen, error, busy for FilePicker; each state word for StepProgressList; no value and error for the groups).

---

## C3 — GuideReader port and Amazon Bedrock (U1 → External: Amazon Bedrock)

Platform view (AWS), worn by the lead. The port is the contract every caller in U1 relies on; the adapter section is the contract with AWS. The model and its inference profile are chosen in NFR design (ADR-011); this contract fixes everything that does not depend on that choice.

```yaml
contract: GuideReader
owner: U1 (src/guide-import/)
callers:
  - ImportReadingRunner   # in the running service, one call per reading attempt
  - ReadingTrial          # by hand only, operator credentials, never in CI
port:
  operation: read
  input:
    text:
      type: RedactedText
      description: >-
        Branded type that only CodeRedaction can produce. Plain strings do not
        compile. Contains SR1 tokens in place of every detected code.
    attemptId:
      type: string
      description: The PropertyImport attempt this call belongs to (components.md R-01).
    signal:
      type: AbortSignal
      description: Aborts the whole read, including any retry wait; used by stop and shutdown.
  output:
    type: ReadOutcome
    variants:
      ok:
        result: ReadingResult
        tokenAccounting: TokenAccounting
        attempts: list of AttemptUsage
      failed:
        code:
          enum: [EMPTY, TRUNCATED, REFUSED, OFF_SCHEMA, TOOL_CALL, THROTTLED, TIMEOUT, UNAVAILABLE, NOT_CONFIGURED]
        attempts: list of AttemptUsage
    rule: >-
      read never throws for a model or network failure; it returns failed with
      a content-free code. Every variant carries the usage of every attempt,
      including failed ones, for the spend estimate (AC8.1.2, AC4.2.6).
  adapters:
    null:
      default: true
      behaviour: Returns failed NOT_CONFIGURED without any network call. Selected when no reader is configured, so an unconfigured environment reads nothing.
    fake:
      file: tests/doubles/fakeGuideReader.ts
      behaviour: >-
        Records the exact RedactedText it receives. Scripted replies: good,
        empty, truncated, off-schema, refusal, tool call, slow, throttled, and a
        guide carrying hidden instructions (must come back as data). Reports
        input and output tokens per attempt. The only reader in automated checks.
    bedrock:
      behaviour: Described under bedrock below. Returns the raw response as unknown; never a cast type.
parser:
  description: >-
    Exactly one module turns the adapter's unknown into ReadingResult. Nothing
    else reads a raw response. Anything empty, truncated, refused, off the
    schema or carrying a tool call is failed, and nothing from it is used.
  stopReasonMapping:
    end_turn: parse the single text block as JSON and validate; invalid gives OFF_SCHEMA
    max_tokens: TRUNCATED
    tool_use: TOOL_CALL
    content_filtered: REFUSED
    guardrail_intervened: REFUSED
    other: OFF_SCHEMA
  emptyReply: EMPTY
  resultSchema:
    ReadingResult:
      details:
        address: string or null
        checkInTime: HH:MM or null
        checkOutTime: HH:MM or null
        wifiNetwork: string or null, at most 120 characters
        wifiPasswordToken: one of the tokens sent, or null
        petsAllowed: true, false or null (null is Not stated)
        smokingAllowed: true, false or null
        partiesAllowed: true, false or null
        hostName: string or null
        hostEmail: string or null
      sections:
        type: list
        item: {title: non-empty string, body: string}
      unplaced:
        type: list
        item: {text: non-empty string}
        note: A contact phone goes here, never into details (AC4.2.4).
      sources:
        optional: true
        shape: per item, start and end offsets into the text sent; dropped when out of range
    unknownFields: ignored
  tokenAccounting:
    rule: SR2. Every token sent must come back exactly once, in a section body, an unplaced item or wifiPasswordToken.
    lost: Tokens sent but not returned. Reported as placement lost; shown as "We couldn't tell where this went".
    duplicated: Second and later occurrences removed; the first is kept.
    foreign: Token-like strings that were not sent are removed.
    note: Lost tokens do not fail the reading.
retry:
  on: ThrottlingException only
  maxRetries: 2
  maxAttempts: 3
  backoff: exponential with full jitter, base 2 s, cap 8 s, abandoned if the 10-minute reading limit would be passed
  counting: each attempt's usage is reported and charged to spend; the import counts once, by its final outcome
  sdkRetries: disabled (client maxAttempts 1), so the SDK never retries behind the port's count
timeouts:
  perCall: 120 s, by AbortSignal on the SDK call
  perReading: 10 minutes from readingStartedAt, enforced by the lazy timeout in GuideImport; the runner stops retrying before it
usage:
  AttemptUsage:
    attempt: 1-based
    sent: true once the request left the process
    inputTokens: from the response usage, or null when the call failed without one
    outputTokens: from the response usage, or null
    outcome: ok, or the failed code
  noUsageRule: >-
    An attempt with sent true and no usage reported (timeout, lost server) is
    charged a conservative default from the input length and the output token
    ceiling (components.md R-03); the formula is set in functional design.
bedrock:
  service: Amazon Bedrock Runtime
  region: us-east-1
  api: Converse (no streaming)
  target: US cross-region inference profile ARN (model chosen in NFR design, ADR-011)
  request:
    system: fixed instructions only; never contains guide text
    messages: one user message whose only content is the RedactedText
    toolConfig: absent (no tools)
    inferenceConfig:
      temperature: 0
      maxTokens: output token ceiling set in NFR design
  authorisation:
    principal: ECS task role
    allow: bedrock:InvokeModel on the inference profile ARN and each underlying foundation-model ARN in each region it routes to, named explicitly
    never: [bedrock:InvokeModelWithResponseStream, bedrock:PutModelInvocationLoggingConfiguration, 'wildcard model or region']
    pinnedBy: CDK assertion test (InfraU1)
  client: AWS SDK Bedrock Runtime client, built once in the composition root
  retention: none. Model invocation logging off; retention mode none in the account. Confirmed by the pre-deploy check (CiPipeline), which stops the deploy if either is wrong (AC9.3.1).
  dataResidency: US regions only, through the US inference profile
  inputCeiling: maximum characters of RedactedText per call, set in NFR design with the PDF text limit
logging:
  never: [the RedactedText, the request body, the response body, the SDK error message, a raw error object]
  allowed: [attemptId, attempt number, duration in ms, input and output token counts, outcome code, stopReason]
testing:
  automated: fake only; the real model is never called in automated checks
  requestShape: a test with a mocked SDK client asserts no toolConfig, guide text only in the user message and never in system, and the inference profile ARN as modelId (AC4.2.7)
  manual: ReadingTrial against the real model before the wizard is built (US11.1)
```

---

## Contract ownership rules

1. **U1 owns C1 and C3.** The C1 specification above is the contract of record. When U1 builds it, U1 transcribes it into a new section of `guestguideiq-app/docs/frontend-contract-delta.md` (the hand-kept contract note) in the same pull request.
2. **U2 owns C2.** The interfaces live in the design system's own files; U3 consumes them as published.
3. **U3 mirrors C1 by hand** in `guestguideiq-frontend/src/api/contract/`: types in `entities.ts`, codes in `errors.ts`, paths in `paths.ts`, with the delta's new digest and commit recorded in `PROVENANCE.md`. The pull-request review checks the transcription against U1's spec. No client is generated (Q3); whether the backend publishes a machine-readable document is an open team decision outside this feature.
4. **Additive only within `/v1`.** New optional response fields, new routes, new error codes and new enum values in responses are allowed. Consumers ignore unknown fields and keep a default branch for unknown error codes and status values.
5. **Breaking change means a new path.** Removing or renaming a field, tightening a request rule, or changing a status meaning needs a new path, with both units changed and released together. The removal of `.../onboarding/content-source/pdf` follows this rule: its only consumer type is removed by U3 in the same release.
6. **Merge order:** the U1 backend pull request merges first. U3 is cut from U1's branch when U1 is unmerged, and every build plan states the merge order across the two repositories (team Way of Working).
7. **C3 changes** (model, inference profile, output schema, retry policy) are U1-internal, but a change of model or profile also changes the IAM grant, the budget filter and the pre-deploy check, and needs the reading trial re-run by hand before release.
8. **U4 and the policy URL:** U3 links to the agreed URL; U4 must publish at that URL before release (AC9.1.1). Changing the URL is a change to both units.

## Open Questions

| Contract | Question | Blocks |
|---|---|---|
| C1 | AC7.1.4 says another owner's import answers "not found". The existing `requireOwnership` guard answers `403 FORBIDDEN` for a property that is not the caller's or does not exist, deliberately the same for both. The contract reuses the guard, so another owner gets `403`, which meets the criterion's purpose (no disclosure) but not its literal word. Keep `403`, or add an import-only mapping to `404`? | U1, U3 |
| C1 | "10 MB": the contract fixes 10,485,760 bytes (10 MiB) for the file part, with the route body limit slightly above it for multipart framing. Confirm, or choose 10,000,000. The boundary tests and the owner app's guard use the same number. | U1, U3 |
| C1 | The eight refusal messages and the limit line are wording proposed in `mockups.md` (SR6 pointed to a table the wireframes never had). Approve the wording before U3 writes exact-copy assertions. | U3 |
| C1 | A kept Wi-Fi password with no network name: the contract follows refined-mockups R-03 (Save proceeds, the password is left out, `leftOut.wifiPassword` reports it). The mockups' S6-c refuses Save instead. Functional design reconciles the two texts. | U1, U3 |
| C1 | AC4.3.5's "when extraction itself failed, choose the file again" branch has no server trigger: extraction runs inside the upload request, so a failed extraction creates no import and every existing import holds its text. S2-h is then reached only from an upload failure. Confirm, or name the case that should reach it. | U3 |
| C1 | The privacy policy URL. Proposed `https://guestguideiq.com/privacy` (`src/pages/privacy.astro` on the marketing site, where no privacy page exists yet). | U3, U4 |
| C3 | Model, inference profile ARN, output token ceiling and input character ceiling (NFR design, ADR-011). If no model allows retention `none`, the release stops (AC9.3.2). | U1 |
| C3 | The default charge for an attempt sent with no usage reported (R-03): the formula and whether the timed-out import's count is released (the AC8.1.2 table says it is not counted). | U1 |
| C3 | Duplicate and unknown tokens in a reply are removed rather than failing the reading. Confirm in functional design. | U1 |
| C2 | Widening `RadioGroup`'s `value` to `V \| null`: confirm every existing caller still type-checks and none reads `value` back expecting non-null. | U2 |

## Assumptions & Open Questions

- The code check has no route of its own; Keep/Discard choices travel in the edit request, because `codeTokens` persists choices and never values (components.md). [assumption]
- A failed or "almost nothing" import blocks a new start until the owner app deletes it; deleting never gives back a count. This keeps one import per property without a "replace" operation. [assumption]
- Wrong-state operations share one code, `IMPORT_STATE_CONFLICT`, with the current status in `details`, because the owner app answers each the same way: re-read the status and show the matching screen. [assumption]
- Retry starts a new attempt with a new `attemptId` and re-checks the pause and the limit; the count is kept only if that attempt succeeds (AC8.1.2 "Try again" row). [assumption]
- The Bedrock call uses the `Converse` API without streaming; it is authorised by `bedrock:InvokeModel`, so the grant in components.md is unchanged and `InvokeModelWithResponseStream` is not granted. NFR design may choose `InvokeModel` with the same grant, in which case the stop-reason mapping is restated for that response shape. [assumption]
- The AWS SDK's own retries are switched off so that the "at most 2 retries, each counted" rule (AC4.2.6) is the only retry behaviour. [assumption]
- Text length is counted in UTF-16 code units on both sides, which is what the owner app's running count measures. [assumption]
- Open points that block a unit are listed in the Open Questions table above; the 403-versus-404 point is a departure from AC7.1.4's literal wording and should be listed at the gate. [open question]

## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Iteration:** 1

The contract summary is sound enough for U1, U2 and U3 to build from. Checked against the code: the error envelope matches `toErrorEnvelope`; CORS already allows PATCH and DELETE and only the `Content-Type`, `Authorization` and `X-Locality-Domain` headers, so the version in the body is right; `requireOwnership` uses `propertyId`; the `/onboarding/content-source/pdf` stub being removed exists. Codes appear on the wire only in the 201 start response and the save request. Attempt identity, version checks, idempotent save, timeouts and the Bedrock port agree with team practice and the stories; every error code maps to story or proposed copy; open questions name the units they block. The findings are gaps to close at the gate or in functional design; none would make a downstream stage build the wrong thing.

### Findings

**R-01 (Minor).** Location: Open Questions (C1 first row), Error codes table, `ImportNotFound` and `Forbidden` responses.
Issue: The contract decides 403 for another owner's import where AC7.1.4 says "not found"; U1 and U3 are blocked until the gate rules on it.
Required action: Make it an explicit approve-or-change item at the gate; if 404, say whether it applies to the property guard or only to import routes.
Status: New

**R-02 (Minor).** Location: C1 request order step 3, `GET /import`, `GET /import/allowance`.
Issue: The 10-minute lazy timeout is stated only for `GET /import`, so an import can stay "reading" in start, retry, stop and the allowance count.
Required action: State that every read of an import's state applies the same conditional timeout (matching `attemptId`) first.
Status: New

**R-03 (Minor).** Location: C1 `POST /import/save`, AC6.4.6.
Issue: Concurrent in-flight saves are not serialised, and a save of a deleted-but-never-saved import is not specified.
Required action: Add serialisation (conditional delete or row lock in the single transaction) and say a deleted-unsaved import gets 404, only a saved one `repeat: true`.
Status: New

**R-04 (Minor).** Location: C1 `POST /import`, Client timing table.
Issue: The 60-second client upload timeout equals the load balancer's idle timeout, with no server-side bound on extraction.
Required action: Fix a server-side deadline for upload plus extraction (e.g. 30 s, mapped to `IMPORT_FILE_UNREADABLE`) below the client timeout, or name it for NFR design.
Status: New

**R-05 (Minor).** Location: C1 `ErrorCode` enum and the start/retry 429 responses.
Issue: The global limiter's `429 RATE_LIMITED` is undocumented on the import routes, so the monthly-limit message could show for a short throttle.
Required action: Add `RATE_LIMITED` to the import routes' codes and say the owner app keys every 429 on `error.code`.
Status: New

**R-06 (Minor).** Location: opening paragraph and "Edge-to-contract count".
Issue: The text counts four dependency edges; the unit graph has three.
Required action: Restate: three depends_on edges, two with code contracts (C1, C2); U1→U4 is release order; the U3→U4 link is an integration point; C3 is external.
Status: New
