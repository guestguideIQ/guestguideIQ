# Requirements Analysis — Questions

Context: the intent statement, scope document and backlog, the approved mockups with their eight open review findings, the feasibility constraint register, the team practices affirmed on 2026-10-17, and the code knowledge bases for both repos.

On 2026-10-17 you asked me to proceed on documented assumptions instead of asking at every step. Every answer below is therefore **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. How many imports may a host run?

A. 5 imports per account per calendar month, plus a product-wide stop: once the month's estimated AI spend reaches $20, imports pause for everyone until the 1st, with an alert to you at $15
B. 3 imports per property per month, no product-wide stop
C. No per-host limit; only the product-wide stop
X. Other (please specify)

[Answer]: A. 5 imports per account per calendar month, plus a product-wide stop: once the month's estimated AI spend reaches $20, imports pause for everyone until the 1st, with an alert to you at $15 (orchestrator-selected: at the market-research estimate of under 5 cents a guide, $20 covers about 400 imports, so 5 per host never blocks a genuine host, while the product-wide stop enforces the cap that AWS cannot; the $15 alert gives notice before the cap)

## Q2. How does the product know a host is in the United States?

A. The import screen asks the host to confirm "My property is in the United States"; without it, the import is not offered
B. From the property's address, once it is located on a map
C. From the host's sign-up details
X. Other (please specify)

[Answer]: A. The import screen asks the host to confirm "My property is in the United States"; without it, the import is not offered (orchestrator-selected: most properties have no located address yet and sign-up records no country, so a self-declaration is the only signal available today)

## Q3. What must the reading trial show before the wizard is built?

A. On at least 5 guides (3 of yours with details changed and 2 public samples): every door code, alarm code and Wi-Fi password is found, and at least 8 in 10 sections and property details land in the right place, as you judge them
B. Only that reading works; code detection is checked later
X. Other (please specify)

[Answer]: A. On at least 5 guides (3 of yours with details changed and 2 public samples): every door code, alarm code and Wi-Fi password is found, and at least 8 in 10 sections and property details land in the right place, as you judge them (orchestrator-selected: a missed code is the highest-impact risk, R1, so its bar is all of them; reading only has to make reviewing quicker than typing, so it has a lower bar)

## Q4. What if the trial misses a code?

A. Improve detection and repeat the trial; if it still misses one, the upload screen also asks hosts to remove codes before uploading, and you decide whether to release
B. Release anyway, relying on the review screen's warning
X. Other (please specify)

[Answer]: A. Improve detection and repeat the trial; if it still misses one, the upload screen also asks hosts to remove codes before uploading, and you decide whether to release (orchestrator-selected: keeps the decision with you and does not ship a known miss silently)

## Q5. What targets for the two success measures?

A. Measured from the product's own records: of hosts who start onboarding, the share who publish a guide within 7 days rises by 10 percentage points within 3 months of release; and hosts who import publish in half the median time of hosts who start from scratch. The current share is measured before release as the baseline
B. No targets; watch the numbers
X. Other (please specify)

[Answer]: A. Measured from the product's own records: of hosts who start onboarding, the share who publish a guide within 7 days rises by 10 percentage points within 3 months of release; and hosts who import publish in half the median time of hosts who start from scratch. The current share is measured before release as the baseline (orchestrator-selected: requirements must be measurable; both can be read from data the product already keeps plus an import record)

## Q6. What does a draft keep?

A. The text read from the guide, with codes removed, and the structured results and the host's edits; never the PDF and never a code. Kept until the host saves, deletes it, or deletes the property or account
B. Only the structured results; the Original text panel is not available after leaving
X. Other (please specify)

[Answer]: A. The text read from the guide, with codes removed, and the structured results and the host's edits; never the PDF and never a code. Kept until the host saves, deletes it, or deletes the property or account (orchestrator-selected: the Original text panel after resume needs the text; feasibility left this for design and the no-time-limit retention is your D-F8 decision)

## Q7. How are the eight mockup review findings resolved?

A. As proposed at the Rough Mockups gate: resume returns to the code check and a kept code is typed in again; a message and next step for every missing situation; confirmation before every delete; the US note and imports left on the upload screen; best-effort wording about code detection; focus and screen-reader notes; plain labels; build detail moved to design
B. Leave them for design
X. Other (please specify)

[Answer]: A. As proposed at the Rough Mockups gate: resume returns to the code check and a kept code is typed in again; a message and next step for every missing situation; confirmation before every delete; the US note and imports left on the upload screen; best-effort wording about code detection; focus and screen-reader notes; plain labels; build detail moved to design (orchestrator-selected: you approved the mockups with these fixes described, and requirements are where they become testable)

## Q8. Limits on pasted text, and when is a PDF "a scan"?

A. Pasted text up to 20,000 characters. A PDF counts as a scan when it yields under 100 characters of text per page on average. A result counts as "almost nothing" when it has no section and no property detail
B. Leave the limits to design
X. Other (please specify)

[Answer]: A. Pasted text up to 20,000 characters. A PDF counts as a scan when it yields under 100 characters of text per page on average. A result counts as "almost nothing" when it has no section and no property detail (orchestrator-selected: a long listing description is a few thousand characters, so 20,000 is generous; the thresholds make the S4 messages testable and can be tuned in the trial)

## Q9. Where does imported content go when saved?

A. Into the same places the guide editor and property details screen already save to, so it behaves exactly like content the host typed; the guide is not published by the import
B. Into a new store
X. Other (please specify)

[Answer]: A. Into the same places the guide editor and property details screen already save to, so it behaves exactly like content the host typed; the guide is not published by the import (orchestrator-selected: the code scan found one live section store and that saving sections changes what guests see on a published guide; onboarding guides are unpublished, and the import must not publish)

## Consolidated Summary Confirmation

Here is what I understood. All nine answers were selected by me on your instruction:

- **Limits:** 5 imports per account per month; all imports pause when the month's estimated AI spend reaches $20, with an alert to you at $15. Pasted text up to 20,000 characters.
- **US only:** the host confirms "My property is in the United States" before importing.
- **Trial bar:** on at least 5 guides, every code found and at least 8 in 10 items placed right; a miss means improve and repeat, then a "remove codes first" instruction and your decision.
- **Targets:** publish-within-7-days share up 10 points within 3 months; importers publish in half the time of scratch starters; baseline measured before release.
- **Drafts** keep the read text (codes removed), results and edits; never the PDF or a code.
- **Mockup findings** R-01 to R-08 resolved as proposed at the Rough Mockups gate.
- **Saving** writes to the existing guide and property stores and never publishes.
- **Scan and thin-result thresholds** as in Q8, tunable in the trial.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
