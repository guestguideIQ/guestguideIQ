# Requirements: Guide Import Wizard

Sources and traceability:
- **Ideation:** the intent statement (`../../ideation/intent-capture/intent-statement.md`), the scope document with capabilities C1–C12 and backlog items 1–9 (`../../ideation/scope-definition/`), the feasibility constraint register (C-T*, C-O*, C-R*, C-F1) and RAID log (`../../ideation/feasibility/`), and the wireframes S1–S6 with review findings R-01 to R-08 (`../../ideation/rough-mockups/wireframes.md`).
- **Code knowledge bases:** business-overview, architecture and code-structure for `guestguideiq-app` and `guestguideiq-frontend` under `aidlc/spaces/default/codekb/`, cited as [codekb-app] and [codekb-fe].
- **Team practices:** `../practices-discovery/team-practices.md` and `discovered-rules.md`, affirmed 2026-10-17, cited as [practices].
- **Answers in this stage:** `requirements-analysis-questions.md`, cited RQ1–RQ9. They were selected by the orchestrator on the human's instruction and confirmed by the human in the consolidated summary.

Initial description (verbatim): "A wizard that creates a property guide from an existing Airbnb or Vrbo listing URL, or from an uploaded PDF of an existing property guide." The listing-URL route was replaced by pasted listing text in intent capture (Q9), because reading listing pages is prohibited by both platforms.

## Intent Analysis

- **Goal:** a new host starts their GuestGuideIQ guide from the guide they already have, a PDF or their listing text, and reviewing what was read is quicker than typing it. [intent-statement]
- **Type:** new feature inside an existing flow (onboarding), across two repos.
- **Scope:** multi-component: owner app screens, a new backend import capability, the product's first live AI service, infrastructure permissions, and a privacy policy.
- **Complexity:** complex. Reading quality and code detection are untested (A1, A2), and upload, background work and the AI service are all new to the codebase. [codekb-app]
- **Depth:** Standard.
- **First release vs later:** C1–C5 and C8–C12 now; C7 (catalogue matching) and C6 (import into an existing guide, from the editor) right after. [scope Q1–Q3]

## Functional Requirements

### FR1 — Starting an import [C10; wireframes S1; R-03]

- **FR1.1** Onboarding's content source step offers "Import my existing guide" beside "Start from scratch".
- **FR1.2** When the property has an import draft, the step shows a notice with the draft's date: "Continue checking" and "Delete draft" when reading has finished; "See progress" while reading; "Try again" and "Delete draft" when reading failed.
- **FR1.3** "Start from scratch" stays available while a draft exists. Choosing it asks "Start from scratch? Your imported draft will be deleted." and deletes the draft only on confirmation.
- **FR1.4** A property has at most one import draft; "Import my existing guide" opens the existing draft instead of starting a second. [C8]
- **FR1.5** The import is offered only during onboarding in this release; the guide editor offers nothing new. [scope Q1, Q3]

### FR2 — Choosing what to import [C1, C2, C11; wireframes S2; R-02, R-04, R-05]

- **FR2.1** The host chooses between "A PDF of my guide" and "Text from my listing" using a single-choice control that is not a set of tabs. [project rule: one tablist per page]
- **FR2.2** A PDF is accepted only if it is a PDF, not password-protected, at most 25 pages and at most 10 MB. [C-T3]
- **FR2.3** Pasted text is accepted only if it is not empty and at most 20,000 characters. [RQ8]
- **FR2.4** Each refusal shows the matching message from wireframes S2 beside the control, with its next action. Nothing is sent for reading.
- **FR2.5** The screen shows "How we handle your guide", describing code detection as best effort, the AI service on AWS in the US that does not keep content, that the PDF is discarded once read, and how long the draft is kept, with a link to the privacy policy. Every statement matches what the product does. [C-R4; R-05]
- **FR2.6** The host must confirm "My property is in the United States" before "Read my guide" is enabled. [RQ2; C-R1]
- **FR2.7** The screen shows how many imports the account has left this month. [RQ1; R-04]
- **FR2.8** An upload that fails or a dropped connection shows "Your guide didn't upload. Check your connection and try again." and does not count as an import. [R-02]

### FR3 — Removing codes before reading [C3; C-T7]

- **FR3.1** Before any text is sent to the AI service, the product looks for door codes, alarm codes and Wi-Fi passwords and removes each one it finds, leaving a marker in its place.
- **FR3.2** Each removed code is kept only in the server's working memory for that request or reading run, never in the draft, the database, a log or a file. [C-T6; RQ6]
- **FR3.3** The text sent to the AI service never contains a code the detection found. A test proves this with the fake AI service recording what it receives. [practices Q3]
- **FR3.4** Detection is best effort; the product never claims to have found every code. [R-05]

### FR4 — Reading the guide [C4; C-T4, C-T12, C-T13]

- **FR4.1** Text is extracted from the PDF in memory; the PDF is never written to disk, the database or storage, and is discarded as soon as its text is extracted. A test proves it is never stored. [C-T5; practices Q3]
- **FR4.2** The text, with codes removed, is read by Amazon Bedrock through a US inference profile, in an account with retention mode `none` and invocation logging off. [C-T12, C-T13]
- **FR4.3** Reading produces, where the guide contains them: address, check-in time, check-out time, Wi-Fi network name, house rules for pets, smoking and parties, host contact name, phone and email, guide sections (title and body), and text that fits none of these ("Didn't fit anywhere"). A local tips page becomes an ordinary section. [intent Q10; scope Q7]
- **FR4.4** For each item read, the product keeps where in the text it came from, so the review can highlight it. If the reading cannot supply this, the Original text panel shows plain text without highlighting. [wireframes Q5; assumption in wireframes]
- **FR4.5** Fields the guide does not contain are left empty, never guessed. House rules the guide does not mention stay "Not stated". [wireframes S6]
- **FR4.6** Reading runs in the background; the host can leave and return. Its state lives in the database, never in one server's memory, because production runs several servers. [C-T6; practices Q9; I2]
- **FR4.7** The AI service's output is checked against the expected shape before anything uses it; output that fails the check is treated as a failed reading, not shown. [practices Q3]
- **FR4.8** The model is given no tools, and instructions inside a guide's text are treated as content, never followed. [devsecops review]

### FR5 — Reading progress and failure [wireframes S3, S4; R-02, R-03, R-04]

- **FR5.1** The progress screen shows each stage once as it finishes ("Finding codes and passwords", "Reading sections and details") and says the host can leave.
- **FR5.2** "Stop and delete" asks "Stop reading and delete this import? Nothing is kept." and, on confirmation, stops the reading and deletes the draft. A stopped import still counts towards the month's imports.
- **FR5.3** A PDF yielding under 100 characters of text per page on average is treated as a scan and shows the scan message. [RQ8; C-T2]
- **FR5.4** A result with no section and no property detail shows "We found almost nothing we could use in this guide." [RQ8]
- **FR5.5** A failure on the product's side shows "Something went wrong on our side. Your import wasn't counted." with Try again and Start from scratch, and does not count towards the limit.
- **FR5.6** When the month's limit is reached, or imports are paused product-wide, the only action offered is Start from scratch, with the reset date. [RQ1]

### FR6 — Checking codes [C3; wireframes S5; R-01, R-07]

- **FR6.1** When reading found codes, the host sees each one's type and a few surrounding words, with the code hidden until they press Show, and chooses Keep or Discard for each. "Continue to review" is enabled once every code has a choice.
- **FR6.2** A kept Wi-Fi password goes into the Wi-Fi password field. A kept door or alarm code goes back where it appeared, in the section built from that part of the guide; if that part became "Didn't fit anywhere", the code goes with it. [wireframes Q7]
- **FR6.3** Keeping a door or alarm code shows "Guests with your link will see it." for both types. [R-07]
- **FR6.4** When the host returns to a draft whose reading found codes, the code check opens again with each code's type and surrounding words but without the code, and asks the host to type it in to keep it, or Discard. [R-01; RQ7]
- **FR6.5** When no codes were found, the code check is skipped and the review says "We found no codes or passwords. We may have missed some, so check the sections below." [R-05]

### FR7 — Reviewing and saving [C5; wireframes S6; R-02, R-03, R-07]

- **FR7.1** One page, in groups in the property details screen's order: Arriving (address, check-in, check-out), Wi-Fi, House rules, Your contact, Guide sections, Didn't fit anywhere. Every item is editable.
- **FR7.2** A warning at the top asks the host to check the sections for codes the detection missed. [R-05]
- **FR7.3** A section holding a kept code says so in text: "Includes a door code you chose to keep. Guests see it." [R-07]
- **FR7.4** Each "Didn't fit anywhere" item can be added to a section or left out.
- **FR7.5** A collapsible Original text panel shows the text that was read, with removed codes shown as "[removed]"; selecting a field highlights its passage without moving focus. [wireframes Q5; R-06]
- **FR7.6** The host's edits are kept in the draft as they are made, except typed codes. [RQ6]
- **FR7.7** Nothing reaches the property or the guide until the host presses "Save to my guide". Saving writes the property details and sections to the same places the property details screen and guide editor save to, then deletes the draft and continues onboarding to choosing recommended places. [RQ9]
- **FR7.8** Saving never publishes the guide. [RQ9]
- **FR7.9** A failed save shows "We couldn't save. Your changes are still here; try again." and keeps the draft. [R-02]
- **FR7.10** "Delete this import" asks first, then deletes the draft and returns to the content source step. [R-03]

### FR8 — Drafts [C8; C-T6]

- **FR8.1** A draft holds the text read (codes removed), the structured results, where each came from, and the host's edits; never the PDF and never a code. [RQ6]
- **FR8.2** A draft is kept until the host saves it, deletes it, or deletes the property or account, with no time limit. [D-F8]
- **FR8.3** A draft is visible only to the property's owner.

### FR9 — Spend guardrails [C9; C-F1]

- **FR9.1** Each account may run 5 imports per calendar month. An import counts when reading starts, except when it fails on the product's side. [RQ1]
- **FR9.2** The product keeps a running estimate of the month's AI spend from each reading's usage. When it reaches $20, no new import starts for any host until the 1st of the next month. [RQ1]
- **FR9.3** An alert reaches you when the estimate reaches $15, and an AWS budget alert watches the billing lines Bedrock usage appears under. [RQ1; D2]
- **FR9.4** Limits are enforced in one place shared by all servers, never per server. [codekb-app: per-task rate limits]

### FR10 — Privacy policy [C11; C-R4; D5]

- **FR10.1** A privacy policy is published before release and linked from the upload screen.
- **FR10.2** It states that guide content is processed by an AI service on AWS in the US that keeps nothing, what is detected and removed, that the PDF is discarded once read, and how long drafts and backups keep content.
- **FR10.3** Each statement is listed beside the code or setting that makes it true, and the policy is presented as a draft for your approval, not legal advice. [team formation T1]
- **FR10.4** The release waits for it. [scope Q5]

### FR11 — Keeping content out of logs [C12; C-R5]

- **FR11.1** No log contains guide text, codes, uploaded files, request bodies of the import, or anything sent to or returned by the AI service. [practices Q5]
- **FR11.2** Log masking covers the Wi-Fi password. [codekb-app: redaction gap]
- **FR11.3** A scenario test runs an import containing a made-up door code and checks it appears in no log output. [practices Q3]
- **FR11.4** Errors returned to the owner app never include extracted text or AI-service output. [codekb-app: chat error echo]

### FR12 — Measuring success [intent Q3; RQ5]

- **FR12.1** The product records, per property, when an import starts, when it is saved, and its source (PDF or text), without any content.
- **FR12.2** From those records and existing onboarding and publish dates, it is possible to report the share of hosts who publish within 7 days of starting onboarding, and median time to publish for importers versus scratch starters.

### FR13 — Reading trial [backlog item 1; scope Q4, Q6; RQ3, RQ4]

- **FR13.1** Before the wizard is built, reading and code detection are run on at least 5 guides: 3 of your real guides with codes and contact details changed, and 2 public samples.
- **FR13.2** It passes when every door code, alarm code and Wi-Fi password is found and at least 8 in 10 sections and details land in the right place, as you judge them.
- **FR13.3** If a code is missed: improve detection and repeat. If it still misses one, add a "remove codes before uploading" instruction to the upload screen, and you decide whether to release.
- **FR13.4** Trial guides and results are not committed to any repository if they hold real details. [project rule: no real host data in fixtures]

## Non-Functional Requirements

| ID | Requirement | Measure | Source |
|---|---|---|---|
| NFR1 | Reading a 25-page guide finishes within 3 minutes for 95% of imports | measured in the trial and from import records | I2; assumption |
| NFR2 | Uploads and readings do not slow the guest app | guest API p95 latency unchanged during a trial import load | R9 |
| NFR3 | No content in logs | FR11 tests pass in CI | C-R5 |
| NFR4 | AI service keeps nothing; invocation logging off | an automated check confirms both | practices Q5; C-T13 |
| NFR5 | AI spend under about $20 a month | product estimate and AWS budget alert | C-F1 |
| NFR6 | Accessibility WCAG 2.2 AA on every new screen; keyboard and screen reader; focus rules from the wireframes | scenario tests on focus and labels; advisory automated check | team practice; R-06 |
| NFR7 | Usable on a phone: every screen one column at 375px wide, no horizontal scroll | scenario test at phone width | wireframes Q6 |
| NFR8 | Coverage floor 80% lines on new code, enforced in the test runner config; the new AI adapter is covered by a request-shape test with a mocked client, not excluded | CI | practices; quality review |
| NFR9 | The real AI model is never called in automated checks | fake port in CI | practices Q3 |
| NFR10 | PDF parsing of untrusted input runs with page, text and time limits, off the request path | tests with oversized and malformed PDFs | devsecops review |

## Constraints

- US hosts only for this release (C-R1); Bedrock in the existing AWS account, US inference profile, retention `none` (C-T4, C-T12, C-T13).
- PDF discarded once read; codes never stored (C-T5, C-T6, C-T7).
- Text PDFs only, 25 pages and 10 MB (C-T2, C-T3).
- Team practices: short-lived branches, PRs merged only on green build, lint, test and coverage; blocking dependency and secret scanning (C-O4, C-O5).
- Released by hand with your approval without staging, by your deliberate override (C-O6).
- The onboarding step machine is forward-only on the server; adding a step is a database change, so the import lives inside the content source step. [codekb-fe]

## Assumptions

- Self-declared US location is enough for this release. [RQ2]
- 5 imports a month never blocks a genuine host. [RQ1]
- The 3-minute reading target (NFR1) is an estimate to confirm in the trial. [assumption]
- The AI service can return where each item came from (FR4.4); if not, highlighting falls back to plain text. [assumption]

## Out of Scope

- Catalogue matching for recommendations (C7) and importing into an existing guide from the editor (C6): Should Have, right after.
- Scanned PDFs; fetching listing pages from a link; hosts outside the US.
- Wiring the accessibility check into CI and building a staging environment.

## Open Questions

- Which Bedrock model, and whether it allows retention mode `none` (A5): for design.
- Whether drafts' text in 30-day database backups needs mention in the privacy policy (R3): yes per FR10.2; exact wording for the policy draft.
- Vrbo's terms on reusing listing text still to be checked on its own site (C-R3).

## Assumptions & Open Questions

- The nine RQ answers were selected by the orchestrator on the human's instruction and confirmed in the consolidated summary. [assumption]
- See the Assumptions and Open Questions sections above.

## Review

**Verdict:** NOT-READY
**Reviewer:** aidlc-product-lead-agent
**Iteration:** 1

The requirements are well structured. Almost every FR traces to a scope capability, a constraint or an RQ answer, and C6 and C7 stay out of scope. The wireframe findings R-01, R-02, R-03, R-04, R-05, R-07 and R-08 are resolved; R-06 only partly. The decisive problem is the handling of codes, the product's highest-risk behaviour: FR3.2, FR6.1, FR6.2, FR7.6 and FR8.1 cannot all be built as written, so a downstream stage would have to invent where a detected code lives between detection and the code check, and how a kept code survives editing. The remaining findings are smaller gaps in counting, timeouts, save semantics and measurable targets.

### Findings

**R-01 (Major).** Location: FR3.2, FR6.1, FR8.1.
Issue: FR3.2 holds a removed code only in working memory "for that request or reading run", yet FR6.1 has the host see and Keep each code after background reading finishes, possibly on a different server. After the run ends the code exists nowhere, so the first-pass Show and Keep cannot work; only the FR6.4 resume path is coherent.
Required action: State where a code lives between detection and the code check, and for how long; make first pass and FR6.4 consistent; say what a page reload during the first pass does.
Status: New

**R-02 (Major).** Location: FR6.2, FR7.6, FR8.1, FR7.5.
Issue: A kept door or alarm code placed in a section body is not a "typed code", so persisting section edits would put it in the draft, contradicting FR8.1; if stripped, nothing says how its position is remembered, or what happens when the host edits or deletes the marker.
Required action: Specify the persisted form of a section holding a kept code and the re-insertion rule on resume, including an edited or deleted marker; add a testable criterion that no draft record ever contains a kept code.
Status: New

**R-03 (Major).** Location: FR9.1, FR5.2, FR5.3, FR5.4, FR2.8.
Issue: Counting is unspecified for a scan, an "almost nothing" result, a schema failure, a timeout, Try again after a failure, and Stop and delete.
Required action: Add one table of outcomes against "counts towards the 5" and "counts towards the spend estimate", covering scan, empty, schema failure, timeout, retry, stop, and a success later deleted.
Status: New

**R-04 (Major).** Location: FR4.6, FR5.1, FR5.5, NFR1.
Issue: No hard timeout turns a reading that never finishes into the failed state; the host would see "Reading" indefinitely. Two tabs or devices on one draft, and pressing Save twice, are not covered.
Required action: Add a hard time limit after which the reading is marked failed with the FR5.5 message and the R-03 count outcome; state the two-tab and double-save behaviour.
Status: New

**R-05 (Minor).** Location: FR12.2 against RQ5.
Issue: The RQ5 targets and pre-release baseline are not requirements, so nothing makes the success measures pass or fail.
Required action: Add the targets as requirements, with the baseline measurement as a pre-release task.
Status: New

**R-06 (Minor).** Location: FR4.2, FR2.5 against Open Questions (A5).
Issue: Retention mode `none` is stated unconditionally while still unknown for the chosen model; if unavailable, three requirements and the privacy policy are false at release.
Required action: Make the retention setting an explicit release gate and state what happens if it is unavailable.
Status: New

**R-07 (Minor).** Location: FR7.7, FR4.5.
Issue: Save does not say what happens to values the property already holds, whether an empty imported field blanks an existing one, or how sections are added when some exist.
Required action: State the merge rule: empty imported fields never overwrite existing values, and whether imported values replace or are skipped.
Status: New

**R-08 (Minor).** Location: NFR6, FR7.5, NFR2.
Issue: Focus on the heading for S3 and S5 and what a screen reader announces for Show are not stated; NFR2 says "unchanged" with no tolerance.
Required action: State the focus and announcement rules, including that Show never makes a code audible by default; give NFR2 a numeric tolerance.
Status: New
