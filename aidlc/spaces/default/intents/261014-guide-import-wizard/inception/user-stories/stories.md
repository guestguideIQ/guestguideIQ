# User Stories: Guide Import Wizard

Sources: `../requirements-analysis/requirements.md` (FR1–FR13, NFR1–NFR10, and its review findings R-01 to R-08, carried into design with the fixes proposed at that gate), `personas.md`, `user-stories-questions.md`, and the three mob contributions in `contributions/`. Personas: P1 new host, P2 product owner, P3 guest. Each story lists the requirements it covers; `traceability.json` holds the full map.

All first-release stories are **Must Have**. Catalogue matching (C7) and importing into an existing guide (C6) are not written here (Q4). Criteria marked **manual** are release-gate checks done by a person, not automated tests. Criteria marked **regression** need no new build.

## Shared Rules

These apply to every story that names them.

- **SR1 — Code tokens.** Each detected code is replaced in the text by one unique numbered token (for example `⟦code:2⟧`). The upload response, the draft text, the AI reply, the code-check rows and Save all key on that token. Hosts never see the token itself: the Original text panel shows "[removed]", and a section editor shows a kept code as one indivisible chip labelled with its type, such as "Door code you chose to keep". [developer 2; design 9]
- **SR2 — Token accounting.** Every token sent to the AI service must come back exactly once, in a section or under "Didn't fit anywhere". A token the reply lost is shown in the code check as "We couldn't tell where this went"; if kept, it goes under "Didn't fit anywhere". [developer 3]
- **SR3 — Confirmation dialogs.** Every confirmation is a modal dialog named by its question. Focus starts on the safe option, Escape chooses the safe option, focus returns to the button that opened it, and the destructive option is identified in its text, not only by colour. Targets are at least 24×24px. [design 16, 23]
- **SR4 — Phone layout.** Every new screen and dialog is one column at 375px with no sideways scrolling, checked in a real browser (**manual** until a browser test tool is chosen). [design 24; quality 25]
- **SR5 — One word for it.** Host-facing text calls it an "import" everywhere: "Delete this import", never "draft". [design 10]
- **SR6 — Exact copy.** Message text quoted in a criterion is the exact text a test asserts. Refusal messages not quoted here are the wireframe S2 table's text. [quality 12]
- **SR7 — Clock.** Months are calendar months in UTC, and every time limit is tested with a moved clock, never by waiting. [developer 11, 16; quality 4]

## Group 1 — Starting an import

### US1.1 — Choose to import my existing guide
As P1, I want to choose "Import my existing guide" during setup, so that I can start from the guide I already have.
- **AC1.1.1** Given I reach "How would you like to start your guide?" and the property has no import, when the step shows, then I see "Import my existing guide" beside "Start from scratch".
- **AC1.1.2** Given the property already has an import, when I choose "Import my existing guide", even twice quickly, then the existing import opens and no second one is created.
- **AC1.1.3** Given the account has used all 5 imports this month, or importing is paused, then the "Import my existing guide" card says so with the reset date and does not open the import screen. [design 3]
- **AC1.1.4** (regression) Given setup is finished, when I open the guide editor, then it offers no import.
- Requirements: FR1.1, FR1.4, FR1.5, FR5.6. Priority: Must. Depends on: US8.1.

### US1.2 — Come back to an import
As P1, I want setup to show my unfinished import when I return, so that I can carry on where I stopped.
- **AC1.2.1** Given reading has finished, when I return to the step, then a notice shows the import's date with "Continue checking" and "Delete this import" (SR3, SR5).
- **AC1.2.2** Given "Continue checking", then I land on the code check with typed re-entry (US5.2) when codes were found, otherwise on the review, with my earlier edits. [design 2]
- **AC1.2.3** Given reading is still running, then the notice says so and offers "See progress".
- **AC1.2.4** Given reading failed after I left, then the notice offers "Try again" (US4.3 rules) and "Delete this import".
- **AC1.2.5** Given the notice is shown, when the step opens, then a screen reader announces it.
- Requirements: FR1.2. Priority: Must. Depends on: US7.1, US4.6.

### US1.3 — Start from scratch with an import waiting
As P1, I want to start from scratch even when I have an import, so that an import I abandoned never traps me.
- **AC1.3.1** Given an import exists, when I choose "Start from scratch", then a dialog (SR3) asks "Start from scratch? Your import will be deleted." with "Keep my import" and "Delete and start from scratch".
- **AC1.3.2** Given I choose "Keep my import", then nothing is deleted and I stay on the step.
- **AC1.3.3** Given I confirm, then the import is deleted and setup continues as from scratch.
- Requirements: FR1.3. Priority: Must. Depends on: US7.1.

## Group 2 — Choosing what to import

### US2.1 — Upload a PDF or paste listing text
As P1, I want to upload my guide PDF or paste my listing text, so that the product can read what I already wrote.
- **AC2.1.1** Given the import screen opens, then its heading "Import your guide" takes focus, and I choose between "A PDF of my guide" and "Text from my listing" with a single-choice control that is not a set of tabs. [design 18]
- **AC2.1.2** Given a touch device, then the file control says "Choose a file" only; on desktop it also accepts a dropped file. The text box shows "Up to 20,000 characters" and a running count. [design 13]
- **AC2.1.3** Given a file that is not a PDF (by its content, whatever its name), is empty, corrupt, password-protected, over 25 pages or over 10 MB, then the matching message (SR6) appears beside the control and is announced, and nothing reaches the AI service. Boundaries: 25 pages and 10 MB are accepted; 26 pages and 10 MB plus one byte are refused. [quality 15; developer 18]
- **AC2.1.4** Given pasted text that is empty, or 20,001 characters or more, then the matching message appears and nothing is sent; exactly 20,000 is accepted.
- **AC2.1.5** Given I press "Read my guide", then it shows "Uploading your guide…", announced once, and a second press does nothing. [design 4]
- **AC2.1.6** Given the upload fails or the connection drops, then the page re-checks whether the import was created before saying anything; if it was not, I see "Your guide didn't upload. Check your connection and try again." and nothing is counted. [developer 18]
- **AC2.1.7** Given SR4, then the screen fits a phone.
- Requirements: FR2.1, FR2.2, FR2.3, FR2.4, FR2.8, NFR7. Priority: Must. Depends on: US1.1.

### US2.2 — Know how my guide is handled before I send it
As P1, I want to see plainly what happens to my guide, so that I can decide to import with confidence.
- **AC2.2.1** Given the import screen, then "How we handle your guide" says exactly: codes are looked for and removed but some may be missed; the text is read by an AI service on AWS in the US that does not keep it; the PDF is discarded once read; the import is kept until I save or delete it; with a link to the privacy policy. No screen says every code was found. [quality 9]
- **AC2.2.2** Given I have not ticked "My property is in the United States", when I press "Read my guide", then nothing is sent and focus moves to the box with "Tick this to continue". [design 17]
- **AC2.2.3** Given my property is not in the US, then the screen also says "Importing is only for properties in the United States for now. You can start from scratch." with that action. [design 14]
- Requirements: FR2.5, FR2.6, FR3.4. Priority: Must. Depends on: US9.1.

### US2.3 — See how many imports I have left
As P1, I want to see my imports left this month, so that the limit never surprises me.
- **AC2.3.1** Given I have used 2 of 5 imports this month, when the import screen shows, then it says "You have 3 of 5 imports left this month."
- Requirements: FR2.7. Priority: Must. Depends on: US8.1.

## Group 3 — Removing codes before reading

### US3.1 — Codes are taken out before anything is read
As P1, I want codes and passwords removed before my guide reaches the AI service, so that they never leave the product.
- **AC3.1.1** Given a guide containing every format in the detection fixture catalogue (owned by functional design: for example "door code 4821", "keypad: 4821#", "alarm 1234", "Wi-Fi password: …"), when I press "Read my guide", then every one is replaced by its SR1 token before any text is sent to the AI service. [quality 7]
- **AC3.1.2** Given extraction and detection, then both finish inside the upload request, on a worker thread rather than the server's main loop, and the codes found are returned only in the response to my upload. [developer 1]
- **AC3.1.3** Given the import's status and contents are read later, then those responses never contain a code, and no stored record contains a code. [quality 8]
- **AC3.1.4** Given an automated test with a fake AI service that records what it receives, when a guide with made-up codes is imported, then none of the codes appears in what the fake received.
- Requirements: FR3.1, FR3.2, FR3.3. Priority: Must. Depends on: US2.1. Review fix: R-01.

## Group 4 — Reading

### US4.1 — The PDF's text is extracted safely
As P1, I want the text taken from my PDF without the file being kept, so that only the words are used.
- **AC4.1.1** Given a PDF, then its text is extracted in memory with page, text and time limits; no storage receives the file's bytes, which an automated test checks. [developer 10; quality 8]
- **AC4.1.2** Given a PDF with scripts or embedded files, or built to expand enormously, then extraction stops within its limits and shows the failure message, without crashing the server. [quality 15]
- Requirements: FR4.1, NFR10. Priority: Must. Depends on: US2.1.

### US4.2 — The text is read into sections and details
As P1, I want the AI service's reading turned into property details and sections, so that I only have to check them.
- **AC4.2.1** Given a fake reply containing an address, check-in and check-out times, a Wi-Fi network name, pets, smoking and parties rules, and a contact name and email, then the import shows each in its field. [quality 2]
- **AC4.2.2** Given a fake reply with sections and text marked as fitting nowhere, then they appear as guide sections and under "Didn't fit anywhere"; a reply section titled as local tips is an ordinary section.
- **AC4.2.3** Given a fake reply without a field, then that field is empty and an unmentioned house rule stays "Not stated".
- **AC4.2.4** Given a contact phone in the reply, then it goes under "Didn't fit anywhere", because the product has no saved contact phone yet. [developer 14; orchestrator assumption]
- **AC4.2.5** Given a reply that is empty, truncated, a refusal, off the expected shape, or carrying a tool call, then the reading fails and nothing from it is shown. [quality 3, 16]
- **AC4.2.6** Given a throttled reply, then the call is retried at most twice, each retry counted towards spend. [quality 16]
- **AC4.2.7** Given the request to the AI service, then a request-shape test shows no tools configured, guide text only in the content position and never in the instructions, and the US inference profile ARN as the target. [quality 3, 6]
- **AC4.2.8** Given SR2, then tokens are accounted for.
- **AC4.2.9** (manual, trial) Whether the real model finds details accurately and ignores instructions hidden in a guide is shown by US11.1, not by these tests.
- Requirements: FR4.2, FR4.3, FR4.5, FR4.7, FR4.8. Priority: Must. Depends on: US3.1, US4.1.

### US4.3 — Watch progress or leave and come back
As P1, I want to see progress and be free to leave, so that I'm not stuck waiting.
- **AC4.3.1** Given reading has started, then the progress heading takes focus; "Finding codes and passwords" is shown done straight away, and "Reading sections and details" is announced once when it finishes. [developer 1]
- **AC4.3.2** Given reading passes 3 minutes, then the screen adds "This is taking longer than usual. You can leave and come back.", announced once. [design 5]
- **AC4.3.3** Given I reload or leave during reading, then when I return the code check asks me to type kept codes again (US5.2), as expected. [developer 4]
- **AC4.3.4** Given polling fails on the network, then the screen says "We lost the connection. Trying again…" and keeps trying; polling stops once reading reaches a final state. [quality 24]
- **AC4.3.5** Given "Try again" after a failure, then when the import still holds the text read (codes removed), reading re-runs from it; when extraction itself failed, I return to the import screen with my source type chosen and "Choose your file again. We don't keep it.", focus on the file control. [design 1; developer 13]
- Requirements: FR5.1. Priority: Must. Depends on: US4.6.

### US4.4 — Told plainly when my guide can't be read
As P1, I want a clear reason and a next step when my guide can't be read, so that I can still finish setup.
- **AC4.4.1** Given a PDF yielding under 100 characters per page on average (fixtures at 99 and 100), then I see "This PDF looks like a scan, so it has no text we can read." with "Try another file", "Paste listing text" and "Start from scratch", and the AI service is not called. [quality 23]
- **AC4.4.2** Given a result with no section and no property detail, even if it has "Didn't fit anywhere" text, then I see "We found almost nothing we could use in this guide." with the same actions. [quality 23]
- **AC4.4.3** Given a failure on the product's side, then I see "Something went wrong on our side. Your import wasn't counted." with "Try again" (AC4.3.5) and "Start from scratch".
- **AC4.4.4** Given the cannot-read screen appears, then its heading takes focus.
- Requirements: FR5.3, FR5.4, FR5.5. Priority: Must. Depends on: US4.2.

### US4.5 — Stop a reading
As P1, I want to stop a reading I started by mistake, so that nothing of it is kept.
- **AC4.5.1** Given reading is in progress, when I press "Stop and delete", then a dialog (SR3) asks "Stop reading and delete this import? Nothing is kept." with "Keep reading" and "Stop and delete"; when the AI service has already been called it adds "This still counts as one of your 5 imports this month." [design 11]
- **AC4.5.2** Given I confirm, then the import is marked stopped and deleted; a reply arriving later writes nothing and shows nothing. It counts towards my 5 only if the request to the AI service had been sent. [developer 12; quality 17]
- Refinement: the counting table in US8.1 supersedes FR5.2's "a stopped import still counts".
- Requirements: FR5.2. Priority: Must. Depends on: US4.6. Review fix: R-03.

### US4.6 — Reading runs in the background and always ends
As P1, I want reading to carry on when I leave and always reach an end, so that I never wait forever.
- **AC4.6.1** Given reading starts, then its state is kept in the database, so any server can report it. [FR4.6]
- **AC4.6.2** Given a reading started 10 minutes and 1 second ago (SR7) that has not finished, when its status is read, then it is marked failed, shows "Something went wrong on our side. Your import wasn't counted.", and does not count towards my 5.
- **AC4.6.3** Given the server running a reading is replaced mid-reading (for example by a deploy), then the reading ends as completed or as the AC4.6.2 failure, never "reading" for ever. [developer 10]
- **AC4.6.4** Given the AI service is about to be called, then the time is recorded before the call, so a stop or timeout can be counted correctly. [developer 12]
- Requirements: FR4.6, FR5.5. Priority: Must. Depends on: US4.2. Review fix: R-04.

## Group 5 — Checking codes

### US5.1 — Keep or discard each code found
As P1, I want to decide for each code what happens to it, so that only codes I choose reach my guide.
- **AC5.1.1** Given codes were found, when the code check opens, then its heading takes focus and each code is a group labelled with its type, showing a few surrounding words from the text with codes removed, and the code hidden.
- **AC5.1.2** Given a hidden code, then a screen reader hears "hidden", never the code. Show is a toggle announced as "Show door code" (or the type) with a pressed state; after Show the code is readable when I move to it but is never announced on its own. [design 19]
- **AC5.1.3** Given each code, I choose Keep or Discard, with neither chosen in advance; pressing "Continue to review" with a code unanswered moves focus to it with "Choose Keep or Discard". [design 12, 17]
- **AC5.1.4** Given I keep a Wi-Fi password, then it fills the Wi-Fi password field; if no network name was read, the review marks the Wi-Fi network field "Add the network name to keep this password" before Save. [developer 6]
- **AC5.1.5** Given I keep a door or alarm code, then I see "Guests with your link will see it." and the code goes to its token's place (SR1, SR2).
- **AC5.1.6** Given no codes were found, then the check is skipped and the review says "We found no codes or passwords. We may have missed some, so check the sections below."
- Requirements: FR6.1, FR6.2, FR6.3, FR6.5. Priority: Must. Depends on: US3.1, US4.2. Review fixes: R-01, R-08.

### US5.2 — Re-enter a code after leaving
As P1, I want to type a kept code again after a reload or a return, so that codes are never stored while I'm away.
- **AC5.2.1** Given I reload or return to an import whose reading found codes, when the code check opens, then each code shows its type and surrounding words without the code, and "For your security we don't keep codes while you're away. Type a code in if you want to keep it, or choose Discard."
- **AC5.2.2** Given the typed field, then it is masked with its own Show toggle, is not offered for autofill, and is never written to browser storage. [design 19]
- **AC5.2.3** Given I type a code and keep it, then it is treated as in US5.1; choosing Discard removes its chip.
- **AC5.2.4** Asking again is the security exception to WCAG 3.3.7 Redundant Entry, recorded here so an audit does not count it as a failure. [design 20]
- Requirements: FR6.4. Priority: Must. Depends on: US5.1, US7.1. Review fix: R-01.

## Group 6 — Reviewing and saving

### US6.1 — Check and edit everything on one page
As P1, I want everything read shown on one page grouped like the property details screen, so that I can check it quickly.
- **AC6.1.1** Given the review opens, then its heading takes focus and groups appear in order: Arriving, Wi-Fi, House rules, Your contact, Guide sections, Didn't fit anywhere, each with a level-3 heading, every item editable.
- **AC6.1.2** Given the top of the page, then it says "Your changes are kept as your import. Nothing goes into your guide until you press Save to my guide." and warns me to check the sections for any code I don't want guests to see. [design 8]
- **AC6.1.3** Given a section holds a kept code, then it says in text "Includes a door code you chose to keep. Guests see it."
- **AC6.1.4** Given SR4, then the page fits a phone with the original text below the form.
- Requirements: FR7.1, FR7.2, FR7.3, NFR6, NFR7. Priority: Must. Depends on: US5.1.

### US6.2 — See where each item came from
As P1, I want to see the original text and where each item came from, so that I can check the reading.
- **AC6.2.1** Given the "Original text" panel is open, then it shows the text read, with each token shown as "[removed]".
- **AC6.2.2** Given the panel is open and I select a field, then its passage is highlighted without moving focus, and the field's description says "Matching text highlighted in Original text"; nothing is announced while the panel is closed. [design 21]
- **AC6.2.3** Given a screen under 768px, then each field has "Show where this came from", which opens the panel, scrolls to and highlights the passage, and offers "Back to <field>", which returns focus; the panel starts collapsed. [design 24]
- **AC6.2.4** Given the reading could not say where an item came from, then the panel shows plain text without highlighting.
- Requirements: FR4.4, FR7.5. Priority: Must. Depends on: US6.1. Review fix: R-08.

### US6.3 — Place what didn't fit
As P1, I want to add leftover text to a section or leave it out, so that nothing useful is lost.
- **AC6.3.1** Given an item under "Didn't fit anywhere", then a line explains "Things we read but couldn't match to a detail or section", and I can add it to a chosen section or choose "Leave out"; focus then moves to the next item, or the group heading when none is left. [design 22]
- Requirements: FR7.4. Priority: Must. Depends on: US6.1.

### US6.4 — Save to my guide
As P1, I want to save what I checked into my guide, so that setup can carry on.
- **AC6.4.1** Given I press "Save to my guide", then in one operation the property details are merged, the sections are added, kept codes are put into their tokens' places from my open page, the import is deleted, and setup moves to choosing recommended places, with focus on that step's heading. Either all of this happens or none of it. [developer 7]
- **AC6.4.2** Given an imported field is empty, then the property's existing value is kept.
- **AC6.4.3** Given both the property and the review have a value, then the reviewed value replaces it, and the review shows "Currently: <existing value>" under that field. [developer 21; design 6; orchestrator assumption]
- **AC6.4.4** Given the property already has sections, then imported sections are added after them.
- **AC6.4.5** Given I saved, then the guide is not published; P3 sees nothing new until I publish, and then sees any kept code.
- **AC6.4.6** Given two save requests for the same import, then the content is saved once, and the second returns the saved result. [quality 20]
- **AC6.4.7** Given saving fails, then I see "We couldn't save. Your changes are still here; try again." and the import stays.
- **AC6.4.8** Given I edited the review and left without saving, then the property details and guide sections are unchanged. [quality 10]
- **AC6.4.9** Given a kept code's chip was removed while editing, then an inline notice said "The door code will be left out." when it was removed, and Save leaves it out. [design 9]
- Requirements: FR7.7, FR7.8, FR7.9. Priority: Must. Depends on: US6.1. Review fixes: R-02, R-04, R-07.

### US6.5 — Delete an import
As P1, I want to delete an import I don't want, so that it doesn't linger.
- **AC6.5.1** Given I press "Delete this import", then a dialog (SR3) asks "Delete this import? Everything we read is removed, and you go back to choosing how to start." with "Keep checking" and "Delete"; on Delete the import is removed and I return to the start step.
- Requirements: FR7.10. Priority: Must. Depends on: US6.1. Review fix: R-03.

## Group 7 — The import while I'm away

### US7.1 — My work is kept, without codes
As P1, I want my results and edits kept while I'm away, so that I never lose work.
- **AC7.1.1** Given reading finished, then the import holds the text read with tokens in place of codes, the results, where each came from, my edits as I make them, and each code's token, type and surrounding words taken only from the text with codes removed. [developer 5]
- **AC7.1.2** Given a section holding a kept code, then the import stores its token, never the code (SR1).
- **AC7.1.3** Given an automated test that imports a guide with made-up codes, edits it and fails a save, then no stored record and no surrounding-words snippet contains any character sequence of the codes.
- **AC7.1.4** Given another owner, then every import route (status, contents, edit, delete, save, code check) answers "not found" for my import.
- **AC7.1.5** Given the import is open in two tabs, when one tab's change is based on an older version, then it is refused, and that tab says "This import changed in another tab." with "Load the latest version"; it does not reload on its own. [developer 9; design 7]
- Requirements: FR7.6, FR8.1, FR8.3. Priority: Must. Depends on: US4.2. Review fixes: R-02, R-04.

### US7.2 — An import goes when I'm done with it
As P1, I want an import removed when I save, delete it, or remove my property or account, so that my guide text isn't kept longer than needed.
- **AC7.2.1** Given I save, delete the import, delete the property or delete my account, then the import is deleted; no job deletes it on a timer. [quality 11]
- Requirements: FR8.2. Priority: Must. Depends on: US7.1.

## Group 8 — Limits and spend

### US8.1 — Five imports a month
As P2, I want each account limited to 5 imports a calendar month (UTC), so that spend stays predictable.
- **AC8.1.1** Given an account has used 5 imports this month, when the host tries another, then only "Start from scratch" is offered, with the reset date (AC1.1.3).
- **AC8.1.2** Given the outcomes below, then they count as shown:

| Outcome | Counts towards the 5 | Counts towards spend |
|---|---|---|
| Upload refused (not PDF, too big, empty text) | No | No |
| Scan detected before reading | No | No |
| Reading finished, any result including "almost nothing" | Yes | Yes |
| AI reply failed the shape check | No | Yes |
| Throttled and retried | Counted once, by the final outcome | Yes, every attempt |
| Failure on the product's side, or 10-minute timeout | No | Yes, for any AI use |
| "Try again" after a failure | Counts once if it then succeeds | Yes, for any AI use |
| Stopped before the AI request was sent | No | No |
| Stopped after the AI request was sent | Yes | Yes |
| Saved, then the property later deleted | Yes | Yes |

- **AC8.1.3** Given two app instances over one shared database, when two imports start at 4 of 5, then exactly one is accepted. [quality 21]
- **AC8.1.4** Given an import record, then it holds no content, is linked to the account, and outlives the import's contents and the property, so deleting a property never resets the count. [developer 16]
- Requirements: FR9.1, FR9.4. Priority: Must. Depends on: none. Review fix: R-03.

### US8.2 — Imports pause before spend runs away
As P2, I want imports to pause product-wide at about $20 a month, with warning first, so that AI spend never surprises me.
- **AC8.2.1** Given a fake that reports input and output tokens for each call, when the month's estimate from that usage reaches $15, then exactly one alert is sent on the product's existing alarm channel, whichever server sees it. [quality 5; developer 17]
- **AC8.2.2** Given the estimate reaches $20, then no new import starts for any host until the 1st (UTC), and hosts see "Importing is paused for now. You can still write your guide yourself." with "Start from scratch". Imports already running may finish, so spend may pass $20 slightly; this is accepted.
- Requirements: FR5.6, FR9.2, FR9.3, NFR5. Priority: Must. Depends on: US8.1.

### US8.3 — An AWS budget alert for Bedrock
As P2, I want an AWS budget alert on Bedrock's billing lines, so that I hear about spend even if the product's estimate is wrong.
- **AC8.3.1** Given the infrastructure code, then an assertion test shows a budget alert filtered to the billing lines Bedrock usage appears under, including Marketplace lines if the model bills there. [quality 6; developer size note]
- Requirements: FR9.3. Priority: Must. Depends on: none.

## Group 9 — Privacy, logs and safety

### US9.1 — A privacy policy that matches the product
As P2, I want a published privacy policy that matches what the product does, so that hosts are told the truth before they import.
- **AC9.1.1** (manual, release gate) Given release, then a privacy policy is published and linked from the upload screen.
- **AC9.1.2** (manual, release gate) Given the policy, then it states AI processing on AWS in the US with nothing kept, what is detected and removed, that the PDF is discarded once read, how long imports are kept, and that deleted imports can remain in database backups for up to 30 days.
- **AC9.1.3** (manual, release gate) Given each statement, then it is listed beside the code or setting that makes it true, and the policy is presented to you as a draft, not legal advice.
- **AC9.1.4** (manual, release gate) Given the policy is not approved by you, then the release does not go ahead.
- Requirements: FR10.1, FR10.2, FR10.3, FR10.4. Priority: Must. Depends on: none.

### US9.2 — Nothing sensitive in logs or errors
As P2, I want guide text, codes and AI input and output kept out of logs and errors, so that a log is never a leak.
- **AC9.2.1** Given canary values (a code, a guide-text sentence and a fake AI output string), when an import runs through success and each failure path (extraction error, AI error, shape failure, timeout, stop, failed save carrying a kept code), then no captured log line and no error body contains any canary. [quality 8; developer 8]
- **AC9.2.2** Given log masking, then it covers the Wi-Fi password.
- Requirements: FR11.1, FR11.2, FR11.3, FR11.4, NFR3. Priority: Must. Depends on: US3.1.

### US9.3 — The AI service keeps nothing, checked before release
As P2, I want the AI service's "keep nothing" setting confirmed before release, so that the privacy promise is true.
- **AC9.3.1** Given a deploy, then a check run against the real account confirms retention mode `none` and invocation logging off, and the deploy stops if either is wrong.
- **AC9.3.2** (manual, release gate) Given the chosen model does not allow retention mode `none`, then the release stops and you decide between another model or a changed promise with a recorded override.
- **AC9.3.3** Given automated checks, then the real model is never called; a fake stands in.
- Requirements: FR4.2, NFR4, NFR9. Priority: Must. Depends on: none. Review fix: R-06.

## Group 10 — Measuring success

### US10.1 — Know whether importing helps
As P2, I want to measure whether importing helps hosts publish, so that I know if the feature works.
- **AC10.1.1** Given an import, then its record (US8.1) holds when it started, when reading finished, when it was saved, and its source (PDF or text), with no content. [quality 1]
- **AC10.1.2** Given a guide is published for the first time, then the product records that date; this starts collecting as soon as it is built, ahead of the import's release. [developer 15]
- **AC10.1.3** Given those records and property creation dates, then a report shows the share of hosts who publish within 7 days of creating their property, and median time to publish for importers and scratch starters.
- **Success measure (post-release, not an acceptance criterion):** baseline is the share before release, from AC10.1.2's records; targets are up 10 percentage points within 3 months, and importers publishing in half the median time. [quality 13]
- Requirements: FR12.1, FR12.2. Priority: Must. Depends on: US8.1. Review fix: R-05.

## Group 11 — Reading trial

### US11.1 — Prove reading and code detection before building
As P2, I want reading and code detection tried on real and sample guides first, so that the wizard isn't built on a guess.
- **AC11.1.1** (manual) Given at least 5 guides (3 of yours with codes and contact details changed, 2 public samples, plus 1 made-up guide containing instructions aimed at the AI service), when the trial runs, then every door code, alarm code and Wi-Fi password is found, at least 8 in 10 sections and details across all guides land in the right place as you judge them, the injected instructions are not followed, and each guide finishes reading within 3 minutes. [quality 1, 3, 14]
- **AC11.1.2** (manual) Given a code is missed, then detection is improved and the trial repeated; if one is still missed, the upload screen adds a "remove codes before uploading" instruction and you decide whether to release.
- **AC11.1.3** (manual, process) Given trial guides or results holding real details, then they are not committed to any repository.
- Requirements: FR13.1, FR13.2, FR13.3, FR13.4, NFR1. Priority: Must. Depends on: US3.1, US4.1, US4.2 (their modules, used from a script). Plan it with the walking skeleton at delivery planning. [developer 20]

## Integration Decisions

Mob objections and how they were resolved. Decisions marked *orchestrator assumption* are judgment calls I made on your standing instruction to proceed on documented assumptions; they are listed for your approval at the gate.

| Objection | Resolution |
|---|---|
| Quality: AC4.1.7 (95% in 3 minutes) needs the real model | Moved to the manual trial (AC11.1.1, each guide within 3 minutes) and production measurement via AC10.1.1's reading-finished time; NFR1 traced to US11.1 |
| Quality: AC3.1.1 passes with no detections | Reworded against a fixture catalogue owned by functional design |
| Quality: reading criteria mix mapping and model behaviour | Split: US4.2 tests mapping against the fake; model behaviour is the manual trial |
| Quality: INVEST note overstated | Circular and universal criteria rewritten (AC2.2.1, AC6.4.8, AC7.2.1, US10.1 targets moved to a success measure) |
| Design: "Try again" impossible for a PDF | AC4.3.5: re-run from stored text when present, otherwise choose the file again |
| Design: unconfirmed delete on the start step | AC1.2.1 uses SR3 and SR5 |
| Design: limit and pause found only after upload | AC1.1.3 on the start step |
| Design: dialogs lack accessibility criteria | SR3 |
| Design: highlight invisible on a phone | AC6.2.3 |
| Developer: US4.1 too big; runner unowned | Split into US4.1 (extraction), US4.2 (reading), US4.6 (background runner) |
| Developer: marker format implicit | SR1 and SR2 |
| Developer: contact phone has no save path | AC4.2.4 puts it under "Didn't fit anywhere" (*orchestrator assumption*; exposing a saved phone is later work) |
| Developer: baseline cannot be measured | AC10.1.2 records first publish now; the baseline collects before release |
| Developer: US11.1 dependencies wrong | Corrected; planned with the walking skeleton |
| R-07 both-values case | AC6.4.3: reviewed value wins, existing shown (*orchestrator assumption*) |
| FR5.2 vs the counting table | The table supersedes FR5.2's last sentence (recorded on US4.5) |

No dissent is maintained: every objection was a knowledge or completeness point the revision addresses.

## INVEST Notes

- **Independent:** the shared contracts (SR1–SR7) are stated once, so stories can be built separately once SR1 exists; dependencies are build order.
- **Small:** reading is split into US4.1, US4.2 and US4.6; the review into US6.1–US6.5; code handling into US3.1, US5.1, US5.2 and US7.1; the AWS budget alert into US8.3.
- **Testable:** automated criteria use the fake AI service, moved clocks and canary values; manual criteria are labelled.
- **Non-functional coverage:** NFR2 (guest app speed within 10%) and NFR8 (coverage floor and the adapter test) belong to NFR Requirements; see `traceability.json`.

## Review

**Verdict:** READY
**Reviewer:** aidlc-product-lead-agent
**Iteration:** 1

The stories are ready for engineering to start from. All 11 groups name an actor, action and value. Criteria are Given/When/Then and testable, with manual and regression criteria labelled. Every FR1 to FR13 sub-requirement maps to a story in `traceability.json`, and NFR2 and NFR8 are explicitly deferred to nfr-requirements. The Integration Decisions table covers every objection recorded under `## Positions` in the three contributions; nothing was silently dropped, and there is no scope creep. The findings below are wording and completeness gaps; none would make a downstream stage build the wrong thing.

### Findings

**R-01 (Minor).** Location: US7.1 AC7.1.1, US1.2 AC1.2.2, US5.2.
Issue: Whether a host's Keep/Discard choices survive a reload between code check and review is unstated, so a build could re-ask every choice or silently drop a kept code.
Required action: Add a criterion saying what survives (for example Discard persists, Keep needs the code typed again), in US5.2 or US7.1.
Status: New

**R-02 (Minor).** Location: AC4.4.2, AC8.1.2 table, AC4.4.3.
Issue: An "almost nothing" result counts towards the 5, but its message does not say so, while AC4.4.3 says "wasn't counted" for product-side failures.
Required action: State the count outcome and wording on the "almost nothing" screen, or change the table so it does not count.
Status: New

**R-03 (Minor).** Location: Integration Decisions table, AC4.2.4, AC4.4.2, AC4.3.5.
Issue: Only AC4.2.4 and AC6.4.3 are labelled orchestrator assumptions; AC4.4.2's treatment of "Didn't fit anywhere" alone and AC4.3.5's Try-again branching are judgment calls too, and AC4.2.4 narrows FR4.3's phone wording without noting it.
Required action: Label every judgment call as an orchestrator assumption and note the FR4.3 narrowing.
Status: New

**R-04 (Minor).** Location: Shared Rules / `user-stories-questions.md` Q5 against `traceability.json` NFR2.
Issue: The 10% guest-app speed tolerance named in Q5 is in no story; NFR2 is deferred.
Required action: Note that the tolerance is carried to nfr-requirements, or add a story-level criterion.
Status: New

**R-05 (Minor).** Location: Integration Decisions, design contribution item 12.
Issue: The deliberate departures from the wireframes are applied but never listed, so refined mockups may follow the wireframes instead.
Required action: Add a "Departures from the wireframes" list or a table row saying where it is recorded.
Status: New

**R-06 (Minor).** Location: AC3.1.2, AC4.2.7, AC4.6.1.
Issue: "On a worker thread", "US inference profile ARN" and "kept in the database" set design choices inside acceptance criteria.
Required action: Mark them as constraints handed to functional design and NFR design.
Status: New
