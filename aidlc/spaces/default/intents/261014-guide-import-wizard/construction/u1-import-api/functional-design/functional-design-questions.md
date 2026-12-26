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

## Consolidated Summary Confirmation

Here is what I understood. All six answers were selected by me on your instruction:

- **Attempt numbers** keep a late reply after a retry from writing or being charged.
- **Save** is one database transaction across five stores, locks the guide's sections while appending, and lets exactly one of two simultaneous saves through.
- **Counting:** one atomic reserve per account and month before extraction; a lost reading is charged the worst case and not counted.
- **Contract details:** timeout applied on every read; 30-second server limit on upload and extraction; rate-limit errors documented; one owner per timestamp.
- **Codes:** a catalogue of made-up formats drives detection; five surrounding words from the redacted text; network names are not codes.
- **Earlier assumptions** recorded as decided.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
