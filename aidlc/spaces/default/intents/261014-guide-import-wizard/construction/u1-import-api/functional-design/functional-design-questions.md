# Functional Design — u1-import-api — Questions

Context: unit U1 (`../../../inception/units-generation/unit-of-work.md`), its 16 stories, the component catalogue and its review findings R-01 to R-06, the contract summary and its review findings R-01 to R-06, the refined-mockups assumptions (`../../../inception/refined-mockups/memory.md`), and the team practices.

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. How is a late reply after a retry kept out? (domain design R-01)

A. Each reading attempt gets a number that goes up on every start and retry; the result write, the timeout and the usage report only take effect when the attempt number still matches
B. Rely on the status alone
X. Other (please specify)

[Answer]: A. Each reading attempt gets a number that goes up on every start and retry; the result write, the timeout and the usage report only take effect when the attempt number still matches (orchestrator-selected: the only way a slow server's reply after a timeout and retry cannot overwrite the new reading or be charged twice)

## Q2. How does Save write four things at once? (domain design R-02, contract R-03)

A. One database transaction through a unit-of-work port: every repository the save touches (import, usage, guide, onboarding, property) is built from the transaction; the guide's sections row is locked before appending; the import row is deleted conditionally on its version, so of two saves in flight exactly one writes and the other gets the saved result; a deleted, never-saved import gets "not found"; the test doubles roll back on failure
B. Separate calls with best-effort cleanup
X. Other (please specify)

[Answer]: A. One database transaction through a unit-of-work port (orchestrator-selected: the stories require all-or-nothing; locking the sections row stops a concurrent guide edit being lost)

## Q3. How are the monthly count and the spend estimate kept honest? (domain design R-03, R-04)

A. Starting an import reserves the count with one atomic check-and-reserve per account and month before extraction, released on any refusal; the import and its usage record are created together; a reading that timed out after the AI request was sent is charged a conservative worst-case cost (the call's maximum tokens) and does not count towards the 5
B. Check, then reserve, in two steps
X. Other (please specify)

[Answer]: A. Atomic check-and-reserve, created together, worst-case charge for a lost reading (orchestrator-selected: "two starts at 4 of 5, exactly one accepted" needs one atomic step; charging the worst case keeps the $20 pause safe when a server dies mid-call)

## Q4. Small contract points (contract R-02, R-04, R-05; domain design R-05)

A. Every read of an import's state applies the 10-minute timeout first; upload plus extraction must finish within 30 seconds on the server, or it fails as unreadable; `RATE_LIMITED` is documented on the import routes; the import record owns the current attempt's timestamps and the usage record owns outcomes and cost
B. Leave them to NFR design
X. Other (please specify)

[Answer]: A. (orchestrator-selected: each closes a reviewer finding with the smallest rule; 30 seconds sits safely under the 60-second load balancer limit)

## Q5. What counts as a code, and what do surrounding words look like?

A. A detection catalogue of made-up examples covering door codes, keypad codes, lockbox codes, alarm codes and Wi-Fi passwords in common phrasings ("door code 4821", "keypad: 4821#", "lockbox 0912", "alarm 1234", "Wi-Fi password: …", "pw: …"); surrounding words are up to five words either side taken from the text with codes removed, never containing any character run of a code; a Wi-Fi network name is not a code
B. Let the AI service find codes
X. Other (please specify)

[Answer]: A. A detection catalogue of made-up examples, five surrounding words from the redacted text, network names not codes (orchestrator-selected: codes must be removed before anything reaches the AI service, so detection cannot rely on it; the catalogue gives the tests an oracle and grows from the trial)

## Q6. Remaining carried decisions

A. Keep 403 for another owner's import (approved at contract design); a kept Wi-Fi password with no network name is left out at Save with a notice (refined mockups R-03); a kept code's place in a section is a protected placeholder (refined mockups R-01); an untyped Keep is left out at Save with the warning read out (refined mockups R-02); a deleted import's record keeps its count
B. Revisit them
X. Other (please specify)

[Answer]: A. (orchestrator-selected: each was approved at an earlier gate as an assumption; this file records them for the design)

## Added on 2026-12-26: what the reading trial and the code reviews changed

The build phase was restarted from functional design so that the design matches the product before the official code review. Q1 to Q6 stand, except where Q7 to Q10 below say otherwise. As before, every answer was **selected by the orchestrator, not chosen by you**, with its reason. The trial's results are in `../code-generation/code-summary.md`, "Reading trial results".

## Q7. What changes in how codes are found? (changes Q5; rules BR2.2 to BR2.6 and BR2.14)

A. The rules describe the wider detection now in the code: a code is found further from its word, before it, in lists and groups, in a later sentence that says to enter it, and in more wordings; an alarm code named beside a door is an alarm code. Never taken for a code unless straight after the word: page numbers, ranges, sizes. Never at all: dates, times, prices and "about 35". When in doubt a value is still removed
B. Keep the approved rules and narrow the code to match them
X. Other (please specify)

[Answer]: A. The rules describe the wider detection now in the code (orchestrator-selected: the approved three-word window missed real wordings, and a miss sends a code to the AI service; the exclusions come from false alarms in three printed web guides, and every real code in the trial was still found)

## Q8. What changes in how the AI service's reply is read? (rules BR3.1, BR3.3 to BR3.5, BR3.8 and BR2.14)

A. Six rules are added: a town alone is not an address and goes to "Didn't fit anywhere"; smoking allowed only outside counts as not allowed; an item that fits nowhere is accepted as plain text as well as in the agreed form; the network name takes the guide's own mixed-case spelling over a heading in capitals; a Wi-Fi password placeholder is never shown as a door, lock, gate or alarm code, and is reported to the host as not placed; our own instructions, if they come back, are dropped. Where each section came from is worked out by the product, not asked of the AI service. The home's description and amenities are kept, and what a web page prints around the guide is left out
B. Rely on the instructions to the AI service for these
X. Other (please specify)

[Answer]: A. Six rules are added. The product's own code checks all but the smoking one, which is an instruction to the AI service that the host can correct on the review page (orchestrator-selected: in the trial an instruction alone did not stop a town being used as the address or a Wi-Fi password being written as the door code)

## Q9. Which limits and money rules does the design take from the code reviews? (changes Q3 and Q4; rules BR1.6, BR3.9, BR3.10, BR4.8, BR6.11, BR8.4 and BR8.6)

A. As built: a PDF is read in a separate process with its own memory limit; text over 45,000 characters after codes are removed is refused before any charge, and its place in the month's count is given back; a call may take 4 minutes, and none starts with under 4 and a half minutes left of the 10; at most 3 charged attempts per import and 10 failed charged attempts per account and month; a call the AI service refused, or that never reached it, ends up costing nothing, while a lost one keeps its worst-case charge; starting and retrying are also limited to 10 at once per account, then one a minute
B. Go back to the approved values
X. Other (please specify)

[Answer]: A. As built (orchestrator-selected: the approved values cut long guides off, let one account reach the monthly pause, and used up a host's tries during an outage)

## Q10. What does the design say about large guides and about finishing the trial? (rules BR1.1, BR1.5, BR11.2 and BR11.4)

A. The intake limits stay at 10 MB and 25 pages for now, and the choice to raise them or to ask hosts for only the house pages is recorded as open, to be settled by you before release. The trial's time mark becomes 4 minutes a guide. The trial is recorded as not finished: two public samples and your judgement are still to come. Copies of real guides are searched for every name, contact and signature, not only the ones on a swap list, before they are sent
B. Raise the limits now
X. Other (please specify)

[Answer]: A. Keep the limits, record the choice as open (orchestrator-selected: all three of your printed web guides are over the page limit, but higher limits also change memory, time and cost, which belongs to the quality and infrastructure steps; nothing in the code has to change for the review)

## Consolidated Summary Confirmation

Here is what I understood. All ten answers were selected by me on your instruction. Q1 to Q6 are the ones you confirmed in October; Q7 to Q10 are new.

**Unchanged**

- **Attempt numbers** keep a late reply after a retry from writing or being charged.
- **Save** is one database transaction across five stores, locks the guide's sections while appending, and lets exactly one of two simultaneous saves through.
- **Counting:** one atomic reserve per account and month before extraction; a lost reading is charged the worst case and not counted.
- **Contract details:** timeout applied on every read; 30-second server limit on upload and extraction; rate-limit errors documented; one owner per timestamp.
- **Codes:** a catalogue of made-up formats drives detection; five surrounding words from the redacted text; network names are not codes.
- **Earlier assumptions** recorded as decided.

**New or changed**

- **Finding codes:** more wordings and longer distances are covered; page numbers, ranges, sizes and dates are no longer taken for codes. When in doubt, a value is still removed.
- **Reading the reply:** a town is not an address; smoking only outside means not allowed; a Wi-Fi password is never shown as a door code; the network name keeps the guide's own spelling; the product works out where each section came from.
- **Limits:** 45,000 characters to the AI service; 4 minutes a call; at most 3 charged attempts per import and 10 failed ones per account and month; a refused call costs nothing.
- **Large guides:** the limits stay at 10 MB and 25 pages. Raising them or asking hosts for only the house pages is left open for you to settle before release.
- **The trial** is recorded as not finished: two public samples and your judgement are still to come.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
