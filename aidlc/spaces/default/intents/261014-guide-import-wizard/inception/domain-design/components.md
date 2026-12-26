# Components: Guide Import Wizard

Upstream:
- The requirements (`../requirements-analysis/requirements.md`, FR1–FR13, NFR1–NFR10, and the review findings carried into design).
- The stories (`../user-stories/stories.md`, US1.1–US11.1 and Shared Rules SR1–SR7).
- The refined mockups (`../refined-mockups/mockups.md`, `interaction-spec.md`, `design-system-mapping.md`) and the orchestrator assumptions R-01 to R-04 recorded in `../refined-mockups/memory.md`.
- Team practices (`../practices-discovery/team-practices.md`, mirrored in `aidlc/spaces/default/memory/team.md`).
- The code knowledge bases for both repos (`aidlc/spaces/default/codekb/guestguideiq-app/` and `.../guestguideiq-frontend/`: architecture, component inventory, dependencies), cited as [codekb-app] and [codekb-fe].
- The answers in `domain-design-questions.md`, cited DQ1–DQ5. They were selected by the orchestrator on the human's instruction and confirmed in the consolidated summary.

This catalogue lists only the building blocks this work adds or changes, across three repositories: the backend (`guestguideiq-app`), the owner app (`guestguideiq-frontend`) and the marketing site (this workspace's root). Names follow the existing component inventories where a component already exists (`onboarding` becomes `Onboarding`, `foundation`'s `src/api/client.ts` becomes `ApiClient`, as in the places-filters catalogue). Three existing components are listed although this work does not change them, only because something new depends on them or references an entity they own: `Property`, `Identity` and `OwnerProperty`. Each says so in its summary.

Count: 25 components (12 new, 10 changed, 3 unchanged and listed as dependencies only), 8 entities.

```yaml
components:
  # ---------------------------------------------------------------- backend: new (src/guide-import/)
  - name: GuideImport
    summary: "Backend guide-import area: routes and the lifecycle of a property's import (new)"
    behaviour: >
      The only HTTP surface of the import. Every route is property-scoped and goes through the
      existing authenticate and requireOwnership guards; an import belonging to another owner
      answers "not found" on every route (status, contents, edit, code check, stop, delete,
      retry, save). A property has at most one import: starting one when one exists returns the
      existing import, including for two near-simultaneous requests (unique per property).
      Before a reading starts it asks ImportUsage whether this account may start one (5 per UTC
      calendar month) and whether importing is paused product-wide; when not, nothing is sent
      to ImportIntake. It hands an accepted upload to ImportIntake inside the upload request,
      writes the import through ImportStore, reserves the count with ImportUsage, starts the
      reading through ImportReadingRunner after the response is committed, and returns the
      detected codes only in that upload response (with no-store caching). On every status
      read, an import still "reading" whose reading started more than 10 minutes ago is marked
      failed with a product-side outcome (lazy timeout); the transition is a conditional update,
      so it is safe when several servers read the same import. Edits carry the version they were
      based on and are refused when it is stale (two tabs). Stop deletes the import; a reply that
      arrives later finds nothing to write. Retry re-runs the reading from the stored text with
      codes removed when present. No route, response or error body ever contains a code, guide
      text or AI output except the upload response's code list; errors are AppError subclasses
      with stable codes and content-free messages.
    responsibilities:
      - Import routes (start/upload, status, contents, edit, code-check metadata, stop, delete, retry, save)
      - One import per property; ownership checks on every route
      - Lazy 10-minute timeout applied when status is read
      - Optimistic concurrency on edits (version)
      - Availability for the start step (imports left this month, paused or not, reset date)
    depends_on:
      - component: ImportIntake
        interaction: Validates and extracts an upload, and removes codes, inside the upload request
        style: sync
      - component: ImportStore
        interaction: Creates, reads, edits, stops and deletes the property's import
        style: sync
      - component: ImportUsage
        interaction: Checks the monthly limit and the pause, reserves the count, records outcomes
        style: sync
      - component: ImportReadingRunner
        interaction: Starts the background reading once the upload response is committed, and on retry
        style: async
      - component: ImportSave
        interaction: Performs Save to my guide
        style: sync
      - component: Property
        interaction: Ownership lookup behind requireOwnership
        style: sync
    dependents:
      - component: AppRuntime
        interaction: Constructs the area and registers its routes
      - component: ApiClient
        interaction: Calls the import routes over HTTP
    external_dependencies: []
    entities: []

  - name: ImportIntake
    summary: "Backend upload boundary: limits, PDF text extraction off the event loop, scan detection (new)"
    behaviour: >
      Owns every limit on what comes in, in one place. The upload route alone gets a per-route
      body limit and multipart parser sized for one file of at most 10 MB; Fastify's global 1 MiB
      limit is not raised. A file is a PDF only if its bytes start with %PDF-, whatever its name
      or declared type. Refused: empty, corrupt, password-protected, over 25 pages, over 10 MB
      (25 pages and exactly 10 MB are accepted), and files with scripts or embedded files or that
      expand beyond the extraction limits. Pasted text is refused when empty or over 20,000
      characters. Text is extracted in memory on a worker thread with page, extracted-length and
      wall-clock limits, finishing well inside the load balancer's 60-second idle timeout; the
      file's bytes are never written to disk, the database, object storage or a log, and are
      released when extraction ends. Fewer than 100 characters per page on average is a scan
      (refused before any AI use, not counted). Extracted text goes straight to CodeRedaction;
      no unredacted text leaves this component except into CodeRedaction. Refusals map to the
      stable error codes behind the S2 messages; parser error messages are never logged or
      returned.
    responsibilities:
      - Per-route body limit and multipart parsing for the upload route only
      - Type by magic bytes; page, size, text-length and time limits
      - PDF text extraction in memory on a worker thread
      - Scan detection (under 100 characters per page on average)
      - Pasted-text validation (non-empty, at most 20,000 characters)
    depends_on:
      - component: CodeRedaction
        interaction: Removes codes from the extracted or pasted text before it goes anywhere else
        style: sync
    dependents:
      - component: GuideImport
        interaction: Hands it the upload inside the upload request
      - component: ReadingTrial
        interaction: Extracts trial PDFs with the same code the product uses
    external_dependencies:
      - name: PDF text library (open-source, chosen in NFR design per DQ5)
        kind: other
        purpose: Extracts text from untrusted PDFs; joins the dependency-scan triage policy
      - name: Node.js worker threads
        kind: other
        purpose: Runs extraction off the request event loop
      - name: Fastify multipart parser plugin
        kind: other
        purpose: Parses the one multipart upload route
    entities: []

  - name: CodeRedaction
    summary: "Backend pure module: finds door codes, alarm codes and Wi-Fi passwords and replaces each with a token (new)"
    behaviour: >
      A pure function with no I/O and no dependence on the AI service. Given text, it returns
      the text with each detected code replaced by one unique numbered token (SR1, for example
      the token for code 2), plus, for each token, its type (door code, alarm code, Wi-Fi
      password), a few surrounding words taken only from the text with codes removed, and the
      code value. The redacted text is a branded type that only this module can produce, and
      the AI port accepts only that type, so "remove codes before sending" is checked by the
      compiler. Detection is best effort and the module never reports "all codes found". The
      code values it returns are held in memory by the caller for the length of the request and
      never stored or logged. Detection formats are a fixture catalogue owned by functional
      design (AC3.1.1). Also offers the token-accounting check (SR2): which tokens sent came
      back exactly once.
    responsibilities:
      - Code detection and replacement with SR1 tokens
      - The branded redacted-text type accepted by the AI port
      - Surrounding-words snippets built only from redacted text
      - Token accounting check (SR2)
    depends_on: []
    dependents:
      - component: ImportIntake
        interaction: Redacts every extracted or pasted text
      - component: GuideReader
        interaction: Accepts only its redacted-text type; uses its token accounting on replies
      - component: ReadingTrial
        interaction: Measures detection on trial guides
    external_dependencies: []
    entities: []

  - name: GuideReader
    summary: "Backend AI port for reading a guide, its adapters, and the one parser of model output (new)"
    behaviour: >
      A narrow port, read(redactedText) returning a validated reading result plus token usage,
      following the existing ChatProvider pattern: one adapter selected by configuration, a Null
      default that refuses to read, a Bedrock adapter, and a fake for tests (named after the
      existing tests/doubles/fake<Port>.ts convention) that records the exact payload it receives
      and can return a good reply, empty, truncated, off-schema, a refusal, a tool call, a slow
      reply and a throttled reply. The Bedrock adapter calls Amazon Bedrock through the US
      cross-region inference profile, with no tools configured, fixed instructions in the system
      position and guide text only in the content position; it returns unknown, never a cast
      type. Exactly one parser in this component turns that unknown into the typed result:
      address, check-in and check-out times, Wi-Fi network name, pets, smoking and parties rules
      (unmentioned stays "Not stated"), contact name and email, sections (title, body), "Didn't
      fit anywhere" text, and source spans where available. A contact phone goes under "Didn't fit
      anywhere" (AC4.2.4). Anything empty, truncated, refused, off-schema or carrying a tool call
      is a failed reading and nothing from it is used. Tokens lost by the reply are reported for
      the code check ("We couldn't tell where this went"). A throttled call is retried at most
      twice; every attempt's token usage is reported for spend. Instructions inside guide text
      are content and never change behaviour. Neither the request nor the response nor an SDK
      error message is ever logged; failures surface as content-free error codes.
    responsibilities:
      - The GuideReader port, Null default, fake, and Bedrock adapter
      - The single parser and schema check of model output
      - Retry policy for throttling (at most two retries, each reported)
      - Token usage per attempt
    depends_on:
      - component: CodeRedaction
        interaction: Port signature accepts only redacted text; reply tokens checked with its token accounting
        style: sync
    dependents:
      - component: ImportReadingRunner
        interaction: Reads the stored redacted text in the background
      - component: AppRuntime
        interaction: Selects and constructs the adapter once from configuration
      - component: ReadingTrial
        interaction: Calls the real model by hand during the trial
    external_dependencies:
      - name: Amazon Bedrock (Claude model via US inference profile; model chosen in NFR design per DQ5)
        kind: third-party-api
        purpose: Reads the redacted guide text into structured results
      - name: AWS SDK Bedrock Runtime client
        kind: other
        purpose: Built once in the composition root
    entities: []

  - name: ImportReadingRunner
    summary: "Backend in-process background reading that always reaches an end (new)"
    behaviour: >
      Runs a reading inside the backend server that accepted the upload, after the upload
      response, with no queue, worker service or job table (DQ1). It records the time the AI
      request is about to be sent before sending it (AC4.6.4), calls GuideReader, and writes the
      outcome through ImportStore with a conditional update that succeeds only while the import
      still exists and is "reading", so a stopped, deleted or timed-out import is never written to.
      It classifies the outcome: ready (with or without codes), almost nothing (no section and no
      property detail, even with "Didn't fit anywhere" text), failed on the product's side.
      Whatever happens to the import, it reports the outcome and every attempt's token usage to
      ImportUsage. It holds no state that another server needs: a server replaced mid-reading
      simply leaves the import to the lazy timeout in GuideImport. Code here lives in the
      guide-import area, never in src/jobs, which is excluded from the coverage gate. Tests use a
      deterministic in-process runner, never real timers.
    responsibilities:
      - Starting and running the reading after the upload response
      - Recording the AI-request time before the call
      - Outcome classification and the conditional result write
      - Reporting outcomes and token usage for counting and spend
    depends_on:
      - component: GuideReader
        interaction: Reads the redacted text
        style: sync
      - component: ImportStore
        interaction: Reads the redacted text; writes the result only while still reading
        style: sync
      - component: ImportUsage
        interaction: Records AI-request time, outcome and token usage
        style: sync
    dependents:
      - component: GuideImport
        interaction: Starts a reading after upload and on retry
    external_dependencies: []
    entities: []

  - name: ImportStore
    summary: "Backend repository for the property's import, with an in-memory double (new)"
    behaviour: >
      Owns the PropertyImport record and is the only module that reads or writes it. State lives
      in PostgreSQL, never in server memory, because production runs 2 to 6 servers and any of
      them may serve a status read. The record never contains a code: it holds the text with
      tokens in place of codes, results, sources, edits, and per-token metadata (type,
      surrounding words, the host's Keep or Discard choice), never a code value, never the PDF.
      Every write carries the expected version and fails when it is stale; result writes are
      conditional on the status. The record is deleted on save (inside ImportSave's transaction),
      on delete, on stop, and by database cascade when the property or account is deleted; no
      timer deletes it. One record per property is enforced by the database.
    responsibilities:
      - The PropertyImport record and its version
      - Conditional status transitions (reading to ready, failed; stale reading to failed)
      - Deletion on save, delete and stop; cascade on property or account deletion
      - An in-memory double for scenario tests
    depends_on: []
    dependents:
      - component: GuideImport
        interaction: Lifecycle reads and writes
      - component: ImportReadingRunner
        interaction: Reads text, writes results
      - component: ImportSave
        interaction: Reads the import and deletes it in the save transaction
    external_dependencies:
      - name: PostgreSQL (existing RDS instance, via Prisma)
        kind: database
        purpose: Stores imports; 30-day backups mean a deleted import can remain in backups for up to 30 days
    entities:
      - name: PropertyImport
        identifier: id
        attributes: [propertyId, status, sourceType, redactedText, results, sourceSpans, edits, codeTokens, version, readingStartedAt, aiRequestSentAt, readingFinishedAt, failureCode, createdAt, updatedAt]
        references:
          - entity: Property
            owned_by: Property
            relationship: each import belongs to one property, which has at most one import; deleting the property deletes the import
          - entity: ImportUsageRecord
            owned_by: ImportUsage
            relationship: each import has one usage record, which outlives it

  - name: ImportUsage
    summary: "Backend usage and spend guard: monthly limit, spend estimate, alert, pause, success records (new)"
    behaviour: >
      Enforces limits in one place shared by every server, in the database, never per server.
      Each account may run 5 imports per UTC calendar month; a count is reserved when reading
      starts and released only for the outcomes the counting table (AC8.1.2) says do not count
      (shape failure, product-side failure, timeout, stop before the AI request was sent). Two
      starts at 4 of 5 on two servers accept exactly one. A running estimate of the month's
      product-wide AI spend is computed from every attempt's input and output tokens at
      configured prices. When the estimate reaches $15 exactly one alert is sent on the existing
      alarm channel, whichever server crosses it (claimed atomically); at $20 no new import starts
      for any host until the 1st (UTC); imports already running may finish. It keeps, per import,
      a content-free usage record (started, AI request sent, reading finished, saved, source,
      outcome, attempts, tokens, estimated cost) linked to the account, which outlives the import
      and the property, so deleting a property never resets the count. The same records, with the
      guide's first-published date, feed the success report (AC10.1.3), run by hand as a
      read-only query. The usage record also makes Save idempotent: a second save for an import
      whose record is already saved returns the saved result.
    responsibilities:
      - Monthly per-account limit and its counting rules
      - Product-wide spend estimate, the $15 alert and the $20 pause
      - Content-free usage records per import, kept after the import and property are gone
      - Read-only success report query
    depends_on: []
    dependents:
      - component: GuideImport
        interaction: Availability, limit check, count reservation
      - component: ImportReadingRunner
        interaction: Outcomes and token usage
      - component: ImportSave
        interaction: Marks the import saved; answers whether a save already happened
      - component: AppRuntime
        interaction: Constructs it with prices and the alert notifier from configuration
    external_dependencies:
      - name: PostgreSQL (existing RDS instance, via Prisma)
        kind: database
        purpose: Usage records, monthly spend, atomic limit and alert claims
      - name: Existing production alarm SNS topic (ObservabilityAlarmTopic)
        kind: other
        purpose: Carries the one $15 spend alert; behind a notifier port with a Null default outside production
    entities:
      - name: ImportUsageRecord
        identifier: id
        attributes: [accountId, propertyId, importId, sourceType, monthKey, startedAt, aiRequestSentAt, readingFinishedAt, savedAt, outcome, countsTowardsLimit, attempts, inputTokens, outputTokens, estimatedCostUsd]
        references:
          - entity: Account
            owned_by: Identity
            relationship: each usage record belongs to one account and is deleted with it; it keeps the property id as a plain value with no cascade, so it outlives the property
      - name: MonthlyImportSpend
        identifier: monthKey
        attributes: [estimatedCostUsd, alertSentAt, pausedAt]

  - name: ImportSave
    summary: "Backend Save to my guide: one transaction that writes details and sections and advances onboarding (new)"
    behaviour: >
      Takes the import, the host's final review values and the kept codes sent from the open page
      (keyed by token), and in one database transaction: puts each kept code into its token's place
      (a kept Wi-Fi password into the Wi-Fi password field; a door or alarm code where its token
      sits, or under "Didn't fit anywhere" if its token was lost), removes every other token,
      merges property details (an empty imported field never overwrites an existing value; a
      reviewed value replaces it), appends imported sections after existing ones, advances
      onboarding from the content source step, marks the usage record saved, and deletes the
      import. Either all of it happens or none of it. A Wi-Fi password with no network name is
      left out rather than sent, because the existing paired-field rule would refuse the whole
      save (refined-mockups assumption R-03). Saving never publishes the guide. A second save of
      the same import returns the saved result. Kept codes exist only in this request's memory;
      a failed save stores none of them and logs none of them.
    responsibilities:
      - Token substitution with kept codes at save time only
      - The merge rules for details and sections
      - The single save transaction, including deleting the import
      - Idempotent repeat saves
    depends_on:
      - component: ImportStore
        interaction: Reads the import and deletes it inside the transaction
        style: sync
      - component: ImportUsage
        interaction: Marks the record saved inside the transaction; detects a repeat save
        style: sync
      - component: Onboarding
        interaction: Applies the import to the property and guide and advances the step, inside the transaction
        style: sync
    dependents:
      - component: GuideImport
        interaction: Calls it from the save route
    external_dependencies:
      - name: PostgreSQL (existing RDS instance, via Prisma interactive transaction)
        kind: database
        purpose: One transaction across property details, guide content, onboarding progress, usage record and import
    entities: []

  - name: ReadingTrial
    summary: "Backend hand-run script for the reading trial; not part of the running service (new)"
    behaviour: >
      A script run by hand before the wizard is built (US11.1), using the product's own
      extraction, code detection and reader so the trial tests what will ship. It reads guides
      from a local folder outside every repository, calls the real model through the Bedrock
      adapter with the operator's own credentials, and writes results only to that local folder.
      Trial guides and results that hold real details are never committed. It is never run by
      CI and never imported by the service.
    responsibilities:
      - Running detection and reading on trial guides by hand
      - Keeping trial inputs and outputs out of the repositories
    depends_on:
      - component: ImportIntake
        interaction: Extracts trial PDFs
        style: sync
      - component: CodeRedaction
        interaction: Detects codes in trial guides
        style: sync
      - component: GuideReader
        interaction: Reads trial guides with the real model
        style: sync
    dependents: []
    external_dependencies:
      - name: Amazon Bedrock (operator credentials, US inference profile)
        kind: third-party-api
        purpose: Real model calls during the manual trial only
    entities: []

  # ---------------------------------------------------------------- backend: changed
  - name: Onboarding
    summary: "Backend onboarding step machine and property details (existing, changed)"
    behaviour: >
      The forward-only step machine is unchanged in shape: no new step and no enum migration. The
      stub importFromPdf (which accepts already-extracted sections, overwrites every section and
      advances either way) and its content-source/pdf route are replaced explicitly by one
      operation, apply import, which runs inside a caller-supplied transaction: it validates the
      property-details patch with the existing parsePropertyDetails and assertPairedFields, writes
      it, appends sections through Guide, and advances the step from content source to content
      review. It remains the only path from an import into the guide; no second path is opened.
    responsibilities:
      - Apply import inside a supplied transaction, replacing importFromPdf
      - Existing step rules and property-details validation, reused
    depends_on:
      - component: Guide
        interaction: Appends imported sections inside the transaction
        style: sync
      - component: Property
        interaction: Ownership lookup (unchanged)
        style: sync
    dependents:
      - component: ImportSave
        interaction: Applies the import and advances the step
      - component: AppRuntime
        interaction: Constructs it and registers its routes
    external_dependencies:
      - name: PostgreSQL (existing RDS instance, via Prisma)
        kind: database
        purpose: Onboarding progress and property detail columns
    entities:
      - name: OnboardingProgress
        identifier: propertyId
        attributes: [currentStep, completedAt]
        references:
          - entity: Property
            owned_by: Property
            relationship: each property has one onboarding progress record

  - name: Guide
    summary: "Backend guide aggregate: sections and publish state (existing, changed)"
    behaviour: >
      Gains two things. First, appending sections after the existing ones inside a caller-supplied
      transaction, written to the one live store (GuideContent.sections), without touching publish
      state; the unused GuideSection table is left alone. Second, the first time a guide is
      published it records that date, once, never changed by later unpublish and republish; this
      ships and starts collecting ahead of the import's release so a baseline exists (AC10.1.2).
    responsibilities:
      - Append sections in a supplied transaction
      - First-published date, set once on the first publish
    depends_on:
      - component: Property
        interaction: Ownership lookup (unchanged)
        style: sync
    dependents:
      - component: Onboarding
        interaction: Appends imported sections
      - component: AppRuntime
        interaction: Constructs it and registers its routes
    external_dependencies:
      - name: PostgreSQL (existing RDS instance, via Prisma)
        kind: database
        purpose: Guide content, including the new first-published date
    entities:
      - name: GuideContent
        identifier: propertyId
        attributes: [sections, publishStatus, firstPublishedAt, updatedAt]
        references:
          - entity: Property
            owned_by: Property
            relationship: each property has one guide content record

  - name: AppRuntime
    summary: "Backend composition root, configuration, logging and error handling (existing, changed)"
    behaviour: >
      Constructs the guide-import area in the single composition root, selects the reader
      adapter from configuration (Null by default, so an unconfigured environment reads nothing),
      builds the Bedrock client once, and supplies spend prices and the alert notifier. Registers
      the multipart parser for the upload route only. Log redaction gains the Wi-Fi password at
      every depth and every import body path, as a second layer; the control is the canary-log
      scenario test. The error handler stops logging whole error objects for import errors: it
      logs only the error code, status and sizes, never a message from the parser or the model
      client, and raw AWS SDK errors never reach it.
    responsibilities:
      - Wiring the area, the reader adapter and the alert notifier
      - Upload-route parser registration
      - Log redaction and content-free error logging for import errors
    depends_on:
      - component: GuideImport
        interaction: Constructs and registers the import routes
        style: sync
      - component: GuideReader
        interaction: Selects and constructs the adapter
        style: sync
      - component: ImportUsage
        interaction: Constructs it with prices and the notifier
        style: sync
      - component: Onboarding
        interaction: Constructs it (existing)
        style: sync
      - component: Guide
        interaction: Constructs it (existing)
        style: sync
    dependents: []
    external_dependencies:
      - name: Amazon CloudWatch Logs (existing one-month log group)
        kind: other
        purpose: Receives request logs, which must carry no content
    entities: []

  - name: InfraU1
    summary: "Backend infrastructure code, GuestGuideIQ-BackendApi stack (existing, changed)"
    behaviour: >
      The ECS task role gains a narrow bedrock:InvokeModel statement naming the US inference
      profile ARN and the underlying foundation-model ARNs for each region it routes to, with no
      wildcard model or region; InvokeModelWithResponseStream only if streaming is chosen; never
      PutModelInvocationLoggingConfiguration. It gains sns:Publish on the existing production alarm
      topic for the spend alert. An AWS budget alert filtered to the billing lines Bedrock usage
      appears under (including Marketplace lines if the chosen model bills there) notifies the same
      topic. A CDK assertion test pins the exact actions and resource ARNs with no star, because the
      Checkov skip list covers the IAM checks for the whole template.
    responsibilities:
      - Bedrock and SNS grants on the task role
      - The AWS budget alert for Bedrock
      - Assertion tests pinning the new IAM statements and the budget
    depends_on: []
    dependents:
      - component: CiPipeline
        interaction: Synthesizes, scans and deploys the stack
    external_dependencies:
      - name: AWS IAM (ECS task role)
        kind: other
        purpose: Grants model invocation and alert publishing
      - name: AWS Budgets
        kind: other
        purpose: Backstop alert on Bedrock billing lines
      - name: Existing production alarm SNS topic (ObservabilityAlarmTopic)
        kind: other
        purpose: Destination for the budget alert and the product's spend alert
      - name: Amazon Bedrock
        kind: third-party-api
        purpose: The resource the grant names
    entities: []

  - name: CiPipeline
    summary: "Backend CI and deploy workflow (existing, changed)"
    behaviour: >
      The production deploy gains a pre-deploy check against the real account that confirms
      Bedrock retention mode none and model invocation logging off, and stops the deploy if either
      is wrong (AC9.3.1). Automated test jobs never call the real model; the reader is the Null or
      fake adapter in CI. New runtime dependencies (PDF library, multipart plugin, Bedrock client)
      pass the existing blocking audit and scanners.
    responsibilities:
      - Pre-deploy Bedrock settings check
      - Keeping the real model out of every automated job
    depends_on:
      - component: InfraU1
        interaction: Synthesizes, scans and deploys the stack (existing)
        style: sync
    dependents: []
    external_dependencies:
      - name: Amazon Bedrock control plane (read-only configuration calls, deploy role)
        kind: third-party-api
        purpose: Reads retention and invocation-logging settings before deploying
    entities: []

  # ---------------------------------------------------------------- backend: unchanged, listed as dependencies only
  - name: Property
    summary: "Backend property creation and ownership directory (existing, unchanged; listed as a dependency only)"
    behaviour: >
      Unchanged. Its ownership lookup backs requireOwnership for the import routes. Deleting a
      property cascades to its import through the new table's foreign key; nothing in this
      component changes for that.
    responsibilities:
      - Property records and ownership checks (existing)
    depends_on: []
    dependents:
      - component: GuideImport
        interaction: Ownership lookup
      - component: Onboarding
        interaction: Ownership lookup
      - component: Guide
        interaction: Ownership lookup
    external_dependencies:
      - name: PostgreSQL (existing RDS instance, via Prisma)
        kind: database
        purpose: Property records
    entities:
      - name: Property
        identifier: id
        attributes: [accountId, name, address, checkInTime, checkOutTime, wifiNetwork, wifiPassword, petsAllowed, smokingAllowed, partiesAllowed, hostName, hostEmail]
        references:
          - entity: Account
            owned_by: Identity
            relationship: each property belongs to one account

  - name: Identity
    summary: "Backend accounts and owner authentication (existing, unchanged; listed only so the account reference resolves)"
    behaviour: >
      Unchanged. Deleting an account cascades to its properties, imports and usage records
      through foreign keys.
    responsibilities:
      - Account records (existing)
    depends_on: []
    dependents: []
    external_dependencies:
      - name: PostgreSQL (existing RDS instance, via Prisma)
        kind: database
        purpose: Account records
    entities:
      - name: Account
        identifier: id
        attributes: [email]

  # ---------------------------------------------------------------- owner app: new
  - name: GuideImportWizard
    summary: "Owner app guide-import area: the import screens and dialogs (new)"
    behaviour: >
      Holds the import's screens: the start step's import card and import notice (rendered inside
      the onboarding step by OwnerGuide), Import your guide (S2), Reading your guide (S3), We
      couldn't read this guide (S4), Check codes and passwords (S5) and Check what we read (S6),
      plus dialogs D2, D3 and D4 and the compositions CodeCheckRow and KeptCodeChip, which carry
      code rules and therefore live here, not in the design system. It never calls the backend and
      never reads browser storage; all data comes from ImportSession. Every switch is a radio group,
      never a tablist. Each screen moves focus to its heading on arrival; codes are never in a page
      title, address, announcement, error message, button name or browser storage; model-generated
      text renders only as text, never through a raw-HTML sink. The review's property-details part
      reuses the property details screen's draft and validation rules rather than forking them.
      Host-facing text says "import", never "draft".
    responsibilities:
      - Screens S2 to S6 and the start step's import card and notice
      - Dialogs D2, D3, D4; CodeCheckRow and KeptCodeChip
      - Focus, announcement and phone-layout rules of the interaction spec
    depends_on:
      - component: ImportSession
        interaction: All import state and actions
        style: sync
      - component: DesignSystem
        interaction: Primitives, FilePicker, StepProgressList
        style: sync
      - component: OwnerProperty
        interaction: Reuses the property-details draft and validation rules
        style: sync
    dependents:
      - component: OwnerGuide
        interaction: Mounts the wizard and the import card and notice on the content source step
    external_dependencies: []
    entities: []

  - name: ImportSession
    summary: "Owner app hook and state for one import, holding found codes in page memory only (new)"
    behaviour: >
      The logic unit behind the wizard. It starts the upload through ApiClient, keeps the codes
      returned by the upload response in page memory only (never in browser storage, the address,
      a log or an error report), polls reading status with fake-timer-testable timing, keeps
      retrying on network loss and stops on a final state, shows "taking longer" after 3 minutes,
      saves edits as they are made with the version they were based on, reports "changed in another
      tab" without reloading on its own, and sends kept codes only in the save request. After a
      reload or return the codes are gone by design, so the code check asks for typed re-entry.
      After save it re-reads the onboarding state from the server rather than patching it locally.
    responsibilities:
      - Upload, polling, edit, stop, delete, retry and save flows
      - Found and typed codes held in page memory only
      - Version tracking for edits
    depends_on:
      - component: ApiClient
        interaction: Every request to the import routes
        style: sync
    dependents:
      - component: GuideImportWizard
        interaction: Screen state and actions
      - component: OwnerGuide
        interaction: Import status for the start step's notice and card
    external_dependencies: []
    entities:
      - name: PageHeldCode
        identifier: token
        attributes: [type, value, choice]
        references:
          - entity: PropertyImport
            owned_by: ImportStore
            relationship: each page-held code matches one token in the property's import; the value exists only in page memory

  # ---------------------------------------------------------------- owner app: changed
  - name: ApiContract
    summary: "Owner app hand-written backend types and paths (existing, changed)"
    behaviour: >
      Gains the import's request and response types, the new error codes, availability, and paths,
      transcribed from the backend contract delta and recorded in PROVENANCE. The unused
      OnboardingPdfImport type and its path are removed with the backend stub they described.
    responsibilities:
      - Import types, error codes and paths
    depends_on: []
    dependents:
      - component: ApiClient
        interaction: Types and paths for import requests
      - component: Mocks
        interaction: Types for the import handlers
    external_dependencies: []
    entities: []

  - name: ApiClient
    summary: "Owner app's single module that calls the backend (existing, changed)"
    behaviour: >
      Remains the only fetch site. Gains a FormData branch for the PDF upload inside the client,
      with the upload classified as a write that is never replayed or retried automatically, and
      a body-size guard matching the server's 10 MB limit. Error envelopes for the new codes parse
      through the existing error module; an unrecognised code falls back to the defined default.
      The upload response's codes pass through to the caller and are never cached, logged or kept
      for replay.
    responsibilities:
      - Multipart upload branch
      - New import calls and their replay classification
    depends_on:
      - component: ApiContract
        interaction: Types and paths
        style: sync
      - component: GuideImport
        interaction: The import routes, over HTTPS
        style: sync
    dependents:
      - component: ImportSession
        interaction: Import requests
      - component: OwnerGuide
        interaction: Existing onboarding calls
    external_dependencies: []
    entities: []

  - name: DesignSystem
    summary: "Owner app shared controls (existing, changed)"
    behaviour: >
      Gains two components: FilePicker (keyboard-operable, a dropped file on desktop, "Choose a file"
      only on touch) and StepProgressList (states in words, no percentage). Extends existing primitives
      without changing today's callers: RadioGroup allows no option chosen and gains a linked error;
      CheckboxGroup gains a linked error; a small shared helper moves focus to a screen's heading
      without adding it to the Tab order. None of these carries a rule about imports or codes.
    responsibilities:
      - FilePicker and StepProgressList
      - Generic extensions to RadioGroup, CheckboxGroup and heading focus
    depends_on: []
    dependents:
      - component: GuideImportWizard
        interaction: Builds the screens
      - component: OwnerGuide
        interaction: Start step heading focus and existing primitives
    external_dependencies: []
    entities: []

  - name: OwnerGuide
    summary: "Owner app onboarding flow and guide editor (existing, changed)"
    behaviour: >
      The content source step of OnboardingFlow gains "Import my existing guide" beside "Start from
      scratch", the import notice when an import exists, the unavailable state when the limit is
      reached or importing is paused, and dialog D1 before starting from scratch with an import
      waiting. Its prompt becomes the step's heading. It mounts GuideImportWizard; it stays the single
      owner of the step machine on the client and re-reads the server's step after a save. The guide
      editor offers nothing new.
    responsibilities:
      - Import choice, notice and D1 on the content source step
      - Mounting the wizard; re-reading the step after save
    depends_on:
      - component: GuideImportWizard
        interaction: Mounts the import screens and the card and notice
        style: sync
      - component: ImportSession
        interaction: Import status and availability for the step
        style: sync
      - component: ApiClient
        interaction: Existing onboarding calls
        style: sync
      - component: DesignSystem
        interaction: Dialog and heading focus
        style: sync
    dependents: []
    external_dependencies: []
    entities: []

  - name: Mocks
    summary: "Owner app stateful network double for scenario tests (existing, changed)"
    behaviour: >
      Gains stateful handlers for every import route, modelling one import per property, versioned
      edits, the reading states with a controllable clock, the counting table, the pause, and save
      advancing onboarding. Fixtures use made-up guides and made-up codes only.
    responsibilities:
      - Import route handlers for scenario tests
    depends_on:
      - component: ApiContract
        interaction: Types for handler payloads
        style: sync
    dependents: []
    external_dependencies: []
    entities: []

  # ---------------------------------------------------------------- owner app: unchanged, listed as a dependency only
  - name: OwnerProperty
    summary: "Owner app property details screen and its draft rules (existing, unchanged; listed as a dependency only)"
    behaviour: >
      Unchanged. Its draft and validation rules (detailsDraft) are reused by the review's
      property-details part. Its own existing dependencies are not redrawn here.
    responsibilities:
      - Property details draft and validation rules (existing)
    depends_on: []
    dependents:
      - component: GuideImportWizard
        interaction: Reuses the draft and validation rules
    external_dependencies: []
    entities: []

  # ---------------------------------------------------------------- marketing site: new
  - name: PrivacyPolicyPage
    summary: "Marketing site privacy policy page (new; location an open question)"
    behaviour: >
      A published page stating that guide content is processed by an AI service on AWS in the US
      that keeps nothing, what is detected and removed, that the PDF is discarded once read, how long
      imports are kept, and that deleted imports can remain in database backups for up to 30 days.
      Each statement is listed, in a working note beside the draft, against the code or setting that
      makes it true. Presented as a draft for the product owner's approval, not legal advice; the
      release waits for it. The upload screen links to it.
    responsibilities:
      - The published policy text
      - The statement-to-evidence list kept with the draft
    depends_on: []
    dependents: []
    external_dependencies: []
    entities: []
```

## Component Diagram

```mermaid
graph TD
  subgraph FE["Owner app - guestguideiq-frontend"]
    OG["OwnerGuide"]
    GIW["GuideImportWizard"]
    IS["ImportSession"]
    AC["ApiClient"]
    CT["ApiContract"]
    DS["DesignSystem"]
    OP["OwnerProperty"]
    MK["Mocks"]
  end
  subgraph BE["Backend - guestguideiq-app"]
    RT["AppRuntime"]
    GI["GuideImport"]
    IN["ImportIntake"]
    CR["CodeRedaction"]
    GR["GuideReader"]
    RR["ImportReadingRunner"]
    ST["ImportStore"]
    US["ImportUsage"]
    SV["ImportSave"]
    TR["ReadingTrial"]
    ON["Onboarding"]
    GD["Guide"]
    PR["Property"]
    ID["Identity"]
    INF["InfraU1"]
    CI["CiPipeline"]
  end
  subgraph MS["Marketing site"]
    PP["PrivacyPolicyPage"]
  end
  OG -->|"mounts screens"| GIW
  OG -->|"import status"| IS
  OG -->|"onboarding calls"| AC
  OG -->|"dialog, heading focus"| DS
  GIW -->|"state and actions"| IS
  GIW -->|"primitives"| DS
  GIW -->|"details rules"| OP
  IS -->|"requests"| AC
  AC -->|"types"| CT
  AC -->|"HTTPS"| GI
  MK -->|"types"| CT
  RT -->|"registers"| GI
  RT -->|"selects adapter"| GR
  RT -->|"prices, notifier"| US
  RT -->|"constructs"| ON
  RT -->|"constructs"| GD
  GI -->|"validate, extract"| IN
  GI -->|"lifecycle"| ST
  GI -->|"limit, pause"| US
  GI -->|"start reading"| RR
  GI -->|"save"| SV
  GI -->|"ownership"| PR
  IN -->|"redact"| CR
  GR -->|"redacted type"| CR
  RR -->|"read"| GR
  RR -->|"conditional write"| ST
  RR -->|"outcome, tokens"| US
  SV -->|"read, delete"| ST
  SV -->|"mark saved"| US
  SV -->|"apply import"| ON
  ON -->|"append sections"| GD
  ON -->|"ownership"| PR
  GD -->|"ownership"| PR
  TR -->|"extract"| IN
  TR -->|"detect"| CR
  TR -->|"real model"| GR
  CI -->|"synth, deploy"| INF
```

Text version: in the owner app, `OwnerGuide`'s content source step mounts `GuideImportWizard` and reads import status from `ImportSession`; the wizard gets all state from `ImportSession`, builds screens from `DesignSystem` and reuses `OwnerProperty`'s draft rules; `ImportSession` calls the backend only through `ApiClient`, which uses `ApiContract` types and calls `GuideImport` over HTTPS. `Mocks` uses `ApiContract` types. In the backend, `AppRuntime` constructs `GuideImport`, `GuideReader`, `ImportUsage`, `Onboarding` and `Guide`. `GuideImport` calls `ImportIntake` (which calls `CodeRedaction`), `ImportStore`, `ImportUsage`, `ImportReadingRunner`, `ImportSave` and `Property`. `ImportReadingRunner` calls `GuideReader` (whose port accepts only `CodeRedaction`'s redacted type), `ImportStore` and `ImportUsage`. `ImportSave` calls `ImportStore`, `ImportUsage` and `Onboarding`, which calls `Guide`; `Onboarding` and `Guide` both check ownership through `Property`. `ReadingTrial` uses `ImportIntake`, `CodeRedaction` and `GuideReader`. `CiPipeline` deploys `InfraU1`. `Identity` and `PrivacyPolicyPage` have no call edges: `Identity` owns the account that records reference, and the policy page is linked, not called.

## Component Summary

| Component | Purpose | Depends On | Dependents | Entities Owned |
|---|---|---|---|---|
| GuideImport | Import routes and lifecycle (new) | ImportIntake, ImportStore, ImportUsage, ImportReadingRunner, ImportSave, Property | AppRuntime, ApiClient | — |
| ImportIntake | Upload limits, PDF extraction, scan detection (new) | CodeRedaction | GuideImport, ReadingTrial | — |
| CodeRedaction | Pure code detection and tokens; redacted-text type (new) | — | ImportIntake, GuideReader, ReadingTrial | — |
| GuideReader | AI port, adapters, the one output parser (new) | CodeRedaction | ImportReadingRunner, AppRuntime, ReadingTrial | — |
| ImportReadingRunner | In-process background reading (new) | GuideReader, ImportStore, ImportUsage | GuideImport | — |
| ImportStore | Repository for the import (new) | — | GuideImport, ImportReadingRunner, ImportSave | PropertyImport |
| ImportUsage | Limit, spend estimate, alert, pause, usage records (new) | — | GuideImport, ImportReadingRunner, ImportSave, AppRuntime | ImportUsageRecord, MonthlyImportSpend |
| ImportSave | One-transaction Save to my guide (new) | ImportStore, ImportUsage, Onboarding | GuideImport | — |
| ReadingTrial | Hand-run trial script (new) | ImportIntake, CodeRedaction, GuideReader | — | — |
| Onboarding | Step machine; apply import replaces importFromPdf (changed) | Guide, Property | ImportSave, AppRuntime | OnboardingProgress |
| Guide | Append sections; first-published date (changed) | Property | Onboarding, AppRuntime | GuideContent |
| AppRuntime | Wiring, logging, error handling (changed) | GuideImport, GuideReader, ImportUsage, Onboarding, Guide | — | — |
| InfraU1 | IAM grants, budget alert, assertion tests (changed) | — | CiPipeline | — |
| CiPipeline | Pre-deploy Bedrock settings check (changed) | InfraU1 | — | — |
| Property | Ownership directory (unchanged, dependency only) | — | GuideImport, Onboarding, Guide | Property |
| Identity | Accounts (unchanged, reference only) | — | — | Account |
| GuideImportWizard | Import screens and dialogs (new) | ImportSession, DesignSystem, OwnerProperty | OwnerGuide | — |
| ImportSession | Import state; codes in page memory only (new) | ApiClient | GuideImportWizard, OwnerGuide | PageHeldCode |
| ApiContract | Import types and paths (changed) | — | ApiClient, Mocks | — |
| ApiClient | Upload branch; import calls (changed) | ApiContract, GuideImport | ImportSession, OwnerGuide | — |
| DesignSystem | FilePicker, StepProgressList, extensions (changed) | — | GuideImportWizard, OwnerGuide | — |
| OwnerGuide | Content source step gains the import (changed) | GuideImportWizard, ImportSession, ApiClient, DesignSystem | — | — |
| Mocks | Import handlers for scenario tests (changed) | ApiContract | — | — |
| OwnerProperty | Details draft rules (unchanged, dependency only) | — | GuideImportWizard | — |
| PrivacyPolicyPage | Published privacy policy (new) | — | — | — |

## Entity Ownership

| Entity | Owning Component | Identifier | Attributes | References |
|---|---|---|---|---|
| PropertyImport | ImportStore | id | propertyId, status, sourceType, redactedText, results, sourceSpans, edits, codeTokens, version, readingStartedAt, aiRequestSentAt, readingFinishedAt, failureCode, createdAt, updatedAt | Property (Property): one import per property, cascade on delete; ImportUsageRecord (ImportUsage): one each, which outlives it |
| ImportUsageRecord | ImportUsage | id | accountId, propertyId, importId, sourceType, monthKey, startedAt, aiRequestSentAt, readingFinishedAt, savedAt, outcome, countsTowardsLimit, attempts, inputTokens, outputTokens, estimatedCostUsd | Account (Identity): deleted with the account; property id kept as a plain value with no cascade |
| MonthlyImportSpend | ImportUsage | monthKey | estimatedCostUsd, alertSentAt, pausedAt | — |
| GuideContent | Guide | propertyId | sections, publishStatus, firstPublishedAt (new), updatedAt | Property (Property) |
| OnboardingProgress | Onboarding | propertyId | currentStep, completedAt | Property (Property) |
| Property | Property | id | accountId, name, address, checkInTime, checkOutTime, wifiNetwork, wifiPassword, petsAllowed, smokingAllowed, partiesAllowed, hostName, hostEmail | Account (Identity) |
| Account | Identity | id | email | — |
| PageHeldCode | ImportSession | token | type, value, choice | PropertyImport (ImportStore): matches one token; the value exists only in page memory |

Notes on shape:
- `codeTokens` is a value list inside `PropertyImport`, not an entity of its own: one item per SR1 token with its type, surrounding words (from redacted text only) and the host's Keep or Discard choice. It never holds a code value. [DQ3; AC7.1.1]
- `Property`'s detail columns are written by `Onboarding`'s existing property-details path; ownership of the record stays with `Property`, as in the inventory.
- `firstPublishedAt` is a new attribute on the existing `GuideContent`, owned by `Guide`; the import area references it for reporting and does not own it.
- `PageHeldCode` is client state, never persisted anywhere. It is listed so that the one place a code value lives outside a request is explicit.

## External Dependencies

| Component | Dependency | Kind | Purpose |
|---|---|---|---|
| ImportIntake | PDF text library (chosen in NFR design) | other | Text from untrusted PDFs; joins the dependency-scan triage policy |
| ImportIntake | Node.js worker threads | other | Extraction off the request event loop |
| ImportIntake | Fastify multipart parser plugin | other | The one upload route |
| GuideReader | Amazon Bedrock, US inference profile (model chosen in NFR design) | third-party-api | Reads redacted text |
| GuideReader | AWS SDK Bedrock Runtime client | other | Built once in the composition root |
| ImportStore | PostgreSQL (existing RDS) | database | Imports; 30-day backups |
| ImportUsage | PostgreSQL (existing RDS) | database | Usage records, monthly spend, atomic claims |
| ImportUsage | Existing production alarm SNS topic | other | The one $15 alert |
| ImportSave | PostgreSQL interactive transaction | database | One transaction across five records |
| ReadingTrial | Amazon Bedrock (operator credentials) | third-party-api | Manual trial calls only |
| Onboarding, Guide, Property, Identity | PostgreSQL (existing RDS) | database | Existing records |
| AppRuntime | CloudWatch Logs (existing one-month group) | other | Content-free request logs |
| InfraU1 | AWS IAM task role | other | Bedrock and SNS grants |
| InfraU1 | AWS Budgets | other | Backstop alert on Bedrock billing lines |
| InfraU1 | Existing production alarm SNS topic | other | Budget alert destination |
| InfraU1 | Amazon Bedrock | third-party-api | Resource named by the grant |
| CiPipeline | Bedrock control plane (deploy role, read-only) | third-party-api | Pre-deploy retention and logging check |

## Rationale

| Component | Why it is a separate building block |
|---|---|
| GuideImport | Distinct concern: the only HTTP surface and lifecycle of a new capability; keeps routes, ownership and timeout rules in one place (DQ2) |
| ImportIntake | Distinct concern and risk: the only place untrusted bytes enter; limits in one place is a team rule (Code Style, Upload boundary) |
| CodeRedaction | Distinct concern and change rate: pure, security-critical, tuned by the trial independently of upload handling; its type is what the AI port accepts (ADR-008) |
| GuideReader | Distinct external dependency behind a port, with a fake for every automated check (DQ2, DQ5; NEVER call the real model in automated checks) |
| ImportReadingRunner | Distinct lifecycle: runs after the response, may die with its server; its own story US4.6 (project rule: an unowned background runner gets its own owner) |
| ImportStore | Distinct data ownership: the import record, deleted when done (DQ3) |
| ImportUsage | Distinct data ownership and lifecycle: records outlive imports and properties; product-wide shared state (DQ3; FR9.4) |
| ImportSave | Distinct concern: the one point where codes re-enter content and where several modules' records change together |
| ReadingTrial | Distinct lifecycle: run by hand, never shipped or run by CI |
| Onboarding, Guide | Changed, not new: the import must use the existing single path into the guide (team Code Style, Fit with existing onboarding) |
| AppRuntime, InfraU1, CiPipeline | Changed, not new: wiring, grants and deploy checks belong where the existing ones are |
| GuideImportWizard | Distinct feature area in the owner app (DQ4); code-rule compositions stay out of the design system |
| ImportSession | Distinct concern: the logic unit that holds codes in page memory and drives polling; tested as a logic unit, separate from presentational screens |
| ApiClient, ApiContract | Changed: the team rule that one module owns the backend and its types |
| DesignSystem | Changed: two generic components and four generic extensions (design-system mapping) |
| OwnerGuide | Changed: the onboarding screen is the step machine's single owner on the client (DQ4) |
| Mocks | Changed: scenario tests intercept only at the network |
| PrivacyPolicyPage | Distinct deliverable with its own release gate (US9.1), on a different site |

Notes on the graph:
- **Acyclic.** No component depends on itself and there is no cycle. Edges show calls and construction. Imports of the backend's shared library (`src/lib/errors.ts`, `src/lib/logger.ts`, owned by `AppRuntime` in the inventory) are shared-kernel imports used by every domain module and are not drawn as edges; drawing them would make every component depend on `AppRuntime` while `AppRuntime` constructs them, which is a module-layout fact, not a call cycle.
- **Cross-repo edge.** `ApiClient` to `GuideImport` is an HTTP contract, the only coupling between the repos. Its formal shape belongs to contract design; the team rule applies that the backend pull request merges first.
- **Unchanged components.** `Property`, `Identity` and `OwnerProperty` are listed only because a new component calls them or a new entity references theirs. Their own existing dependencies are not redrawn.

### Component-boundary options considered

Backend decomposition (DQ2):
- Option A, one new guide-import area of separate building blocks, calling existing modules: keeps new, risky code (untrusted input, the first AI service, codes) in one place behind one boundary each; matches the existing ports-and-adapters layering; the existing modules change only where the single path into the guide requires it. Reversible: blocks can be merged later.
- Option B, spread the work across onboarding, guide and property: fewer new modules, but onboarding would gain upload, AI and spend concerns with different change rates, and the code-handling rules would be spread over three modules. Harder to reverse.
- Recommendation and decision: A (confirmed DQ2).

Owner app decomposition (DQ4):
- Option A, a new guide-import area with a separate logic hook, the upload branch in the API client and generic design-system additions: keeps the API boundary rule and the step machine's single owner.
- Option B, everything inside the onboarding screen file: one file with five screens, polling and code handling; violates the presentational/logic split the testing posture relies on.
- Recommendation and decision: A (confirmed DQ4).

Alternatives Rejected:
- Spreading the backend work across existing modules (DQ2 option B); see ADR-002.
- Putting the owner app's import inside the onboarding screen file (DQ4 option B); see ADR-007.
- A separate one-off container task or a queue with a worker per reading (DQ1 options B and C); see ADR-001.
- One record for the import and its usage (DQ3 option B); see ADR-003.
- Code detection inside the intake component rather than its own (a refinement of DQ2's "intake part"); see ADR-008.

## Story placement

Each story is assigned to the component that owns the substance of its acceptance criteria; the screen that renders it is named beside it, so no screen is left without an owner. `traceability.json` carries the first column.

| Story | Owning component | Also touches (renders or supports) |
|---|---|---|
| US1.1 | GuideImport (one per property, availability) | OwnerGuide (card), ImportUsage (limit, pause) |
| US1.2 | OwnerGuide (notice on the start step) | ImportSession (status), GuideImportWizard (notice) |
| US1.3 | OwnerGuide (D1) | GuideImport (delete) |
| US2.1 | ImportIntake (limits, refusals) | GuideImportWizard (S2), ApiClient (upload branch), DesignSystem (FilePicker) |
| US2.2 | GuideImportWizard (S2 handling text, US box) | PrivacyPolicyPage (link) |
| US2.3 | ImportUsage (count) | GuideImportWizard (S2 line) |
| US3.1 | CodeRedaction | ImportIntake, GuideImport (upload response), GuideReader (port type) |
| US4.1 | ImportIntake | — |
| US4.2 | GuideReader | ImportReadingRunner |
| US4.3 | ImportSession (polling, retry) | GuideImportWizard (S3), DesignSystem (StepProgressList) |
| US4.4 | ImportReadingRunner (outcomes) | ImportIntake (scan), GuideImportWizard (S4) |
| US4.5 | GuideImport (stop) | ImportUsage (count), GuideImportWizard (D2) |
| US4.6 | ImportReadingRunner | GuideImport (lazy timeout), ImportStore |
| US5.1 | GuideImportWizard (S5, CodeCheckRow) | ImportSession (page-held codes) |
| US5.2 | ImportSession (re-entry, never stored) | GuideImportWizard (S5-b) |
| US6.1 | GuideImportWizard (S6) | OwnerProperty (draft rules) |
| US6.2 | GuideImportWizard (Original text panel) | GuideReader (source spans) |
| US6.3 | GuideImportWizard (D4) | ImportSession (edits) |
| US6.4 | ImportSave | Onboarding, Guide, GuideImportWizard (Save), ImportSession (kept codes) |
| US6.5 | GuideImport (delete) | GuideImportWizard (D3) |
| US7.1 | ImportStore (PropertyImport, version) | GuideImport (ownership, stale edits), ImportSession |
| US7.2 | ImportStore (deletion and cascade) | ImportSave |
| US8.1 | ImportUsage (ImportUsageRecord) | GuideImport |
| US8.2 | ImportUsage (MonthlyImportSpend) | AppRuntime (notifier), InfraU1 (SNS grant) |
| US8.3 | InfraU1 | — |
| US9.1 | PrivacyPolicyPage | GuideImportWizard (link) |
| US9.2 | AppRuntime (redaction, error logging) | GuideImport, GuideReader, ImportIntake, ImportSave |
| US9.3 | CiPipeline (pre-deploy check) | GuideReader (fake in CI), InfraU1 |
| US10.1 | ImportUsage (usage records, report) | Guide (firstPublishedAt) |
| US11.1 | ReadingTrial | CodeRedaction, ImportIntake, GuideReader |

## Platform and design notes

Platform (AWS), worn by the lead:
- **Bedrock** is reached only through the ECS task role, never a stored key. The grant names the US inference profile ARN and each underlying foundation-model ARN explicitly. Model choice (lowest-cost current Claude model that supports retention mode `none`) is for NFR design (DQ5); the grant and the budget filter follow from it.
- **Retention and invocation logging** are account-level settings that can change without a pull request, so the rule is enforced by the pre-deploy check in `CiPipeline`, which needs read-only Bedrock configuration permissions on the deploy role. The task role never holds the permission to change logging.
- **Alerts.** The only alarm topic (`ObservabilityAlarmTopic`) exists in production only (`infra/lib/backend-api-stack.ts:677-688`), so outside production the spend alert's notifier is the Null default. The AWS budget alert notifies the same topic. One notification tier, matching the team's real operations.
- **Load balancer idle timeout** is 60 seconds; extraction and detection finish inside the upload request (AC3.1.2), so the extraction time limit must sit well under it.
- **No new infrastructure**: no queue, worker service, bucket or table outside the existing database (DQ1).

Design (owner app screen structure), worn by the lead:
- The start step (S1) stays in `OwnerGuide`'s `OnboardingFlow`, because the onboarding screen owns the step; its import card and notice are built in `GuideImportWizard` and rendered there. S2 to S6 and dialogs D2 to D4 live in `GuideImportWizard`; D1 belongs to the start step.
- `CodeCheckRow` and `KeptCodeChip` live in the import area, not the design system, because they carry code rules; the team's shared-folder practice covers only rule-free presentational pieces.
- The four primitive extensions are treated as reuse within DQ4's "two new design-system components" (the refined-mockups open question); if counted as new components, DQ4 needs revisiting.

Coverage boundary, in component-category terms (project Testing Posture rule; concrete globs follow in code generation):
- Counted: every new backend component except `ReadingTrial`, including the Bedrock adapter, covered by a request-shape test with a mocked client (NFR8); `ImportSession`, `GuideImportWizard`, the new `DesignSystem` components and extensions, and the `ApiClient` upload branch.
- Excluded, with reason: `ReadingTrial` (hand-run script, never shipped); `Mocks` and the fake reader (test doubles); infrastructure code (covered by assertion tests, not line coverage). Nothing new is placed under `src/jobs/`, which the backend excludes from coverage.

## Assumptions & Open Questions

- **Q2's "intake part" is realised as two components**, `ImportIntake` and `CodeRedaction`, in the same area. This refines rather than changes DQ2; it is recorded in ADR-008 for your approval at the gate. [assumption]
- **Onboarding changes in one operation, not in shape.** DQ2 says existing modules are "called, not changed in shape". The team's Code Style rule says the import feeds `importFromPdf` "or replaces it explicitly". The design replaces it explicitly with an apply-import operation that runs inside a supplied transaction, and `Guide` gains a transactional append and the first-published date. No step, enum or record changes shape except the new `firstPublishedAt` column. Recorded in ADR-006. [assumption]
- **No route deletes a property or an account today** (route files checked: only stays, places, tips, favourites and a Google link have delete routes). Import deletion on property or account deletion is therefore met by database cascade whenever deletion happens, not by a new route. [assumption]
- **The privacy policy's home is not decided upstream.** No privacy page exists in any of the three repos; the marketing site (this workspace's Astro site) is assumed, since the upload screen can link to it. [open question]
- **Exactly-once spend alert** is assumed to be an atomic claim on `MonthlyImportSpend` followed by a publish to the existing topic. A CloudWatch metric with an alarm is the alternative (ADR-009); NFR design confirms. [assumption]
- **The counting mechanism** (how "exactly one of two starts at 4 of 5" is enforced: a per-account lock, a conditional counter, or a serialisable read) is for functional design. [open question]
- **Keep/Discard choices are persisted in `codeTokens`** (choices only, never the code), which answers the stories review's R-01 point that choices survive a reload while a kept code must be typed again. [assumption]
- **A Wi-Fi password without a network name is left out at Save with a notice** (refined-mockups R-03), not refused; the mockups' own assumption list says Save is refused. The server's existing paired-field rule (`assertPairedFields`) would otherwise refuse the whole save, so `ImportSave` drops the password before applying. Functional design reconciles the two texts. [assumption]
- **Model and PDF library** are chosen in NFR design (DQ5). The constraints that choice must keep: retention mode `none` in us-east-1, US inference profile only, no tools, and a maintained library that runs on a worker thread with page, text and time limits and passes the blocking dependency audit. If no model allows retention `none`, the release stops (AC9.3.2). [open question]
- **Graceful drain on deploy** (marking a server's in-flight readings failed on shutdown) is optional; the lazy timeout already guarantees an end. NFR design decides. [open question]
- **Running total of added work across repos**: three repos are touched (backend, owner app, marketing site), with one cross-repo HTTP contract, one infrastructure change and one deploy-check change, in addition to the feature itself. Stated here so the accumulation is visible at the gate. [assumption]

## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Iteration:** 1

The catalogue is well-formed and internally consistent: the yaml parses by eye, the 25 components (12 new, 10 changed, 3 unchanged) match the entries, and every `depends_on` edge has a matching `dependents` entry except the small gaps in R-05. There is no hidden cycle; `ApiClient` to `GuideImport` is a one-way cross-repo HTTP edge. Each entity has one owner, all 30 stories are traced, and the ADRs carry Context, Decision, Consequences and Alternatives Rejected. The code-handling path is sound. Two Majors would be built wrongly or left ambiguous without a fix (the retry and late-write race, and atomicity against the real repositories); both can be settled in functional design, so the verdict is READY.

### Findings

**R-01 (Major).** Location: components.md `ImportReadingRunner` and `ImportStore` behaviour; decisions.md ADR-001 and ADR-010.
Issue: Result writes are conditional only on "exists and still reading". After a timeout and Retry, a slow server's late reply passes that condition, overwrites or races the second reading, and reports spend twice.
Required action: Give every reading attempt an identity (attempt id or generation on `PropertyImport`) and make the result write, the timeout transition and the usage report match on it; say so in `ImportStore`, `ImportReadingRunner` and ADR-001.
Status: New

**R-02 (Major).** Location: components.md `ImportSave`, `Onboarding`, `Guide`, `ImportStore`, `ImportUsage`; decisions.md ADR-006.
Issue: One transaction across four modules has no stated mechanism: repositories are built once in `wiring.ts` over one `PrismaClient`, and only `Onboarding` and `Guide` are said to accept a caller-supplied transaction. Appending to the JSON `GuideContent.sections` is a read-modify-write that loses a concurrent edit without a lock, and the doubles must model rollback.
Required action: State the mechanism (repositories per transaction client, or a unit-of-work port), extend it to `ImportStore` and `ImportUsage`, require a row lock on the sections append, and require doubles that roll back.
Status: New

**R-03 (Minor).** Location: decisions.md ADR-001 and ADR-009; components.md `ImportUsage`.
Issue: A server that dies mid-reading never reports tokens, so the spend estimate misses that spend, and the timeout releases the count although the AI request was sent.
Required action: Define a conservative default charge for a timed-out reading after `aiRequestSentAt`, and say whether its count is released.
Status: New

**R-04 (Minor).** Location: components.md `GuideImport` and `ImportUsage` behaviour.
Issue: The check-then-reserve is separate steps, so "two starts at 4 of 5 accept exactly one" has no atomic operation, and import creation and reservation are not stated to share a transaction.
Required action: Specify one atomic reserve-and-check on `ImportUsage`; create the import and its usage record together, reserving before extraction or releasing on any refusal.
Status: New

**R-05 (Minor).** Location: `PropertyImport` and `ImportUsageRecord` attributes; `AppRuntime`, `ImportStore`, `ImportSave`, `ImportReadingRunner`, `ImportIntake` dependency lists.
Issue: `aiRequestSentAt` and `readingFinishedAt` appear in both entities; construction edges from `AppRuntime` are missing; one `ImportUsage` dependents description omits "records outcomes".
Required action: Name one owner per timestamp, list or explain the construction edges, and make the two edge descriptions match.
Status: New

**R-06 (Minor).** Location: decisions.md ADR-010; components.md `ImportSave`.
Issue: Save carries no version, so a stale tab can save over another tab's edits, and the repeat-save result's content is undefined.
Required action: State whether save carries the version and is refused when stale, and define the repeat-save result (the onboarding state).
Status: New
