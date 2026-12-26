# Scope Definition — Questions

Context: the intent statement (`../intent-capture/intent-statement.md`), the market research (`../market-research/`) and the feasibility assessment, constraint register and RAID log (`../feasibility/`). Feasibility already settled that there is no deadline and nothing blocks the work, so this file does not ask about deadlines again.

The capabilities on the table, as proto-units:

- **C1. Upload and read a PDF**: text-based, up to 25 pages and 10 MB, held in memory and discarded; a scanned PDF gets a message and the manual route
- **C2. Paste listing text**
- **C3. Find codes and passwords**: removed before anything goes to the AI service; the host confirms each one
- **C4. AI reading into sections and property details**: Bedrock, US regions, keeps nothing, running in the background
- **C5. Review screen**: every item editable, full text shown, nothing saved until the host confirms
- **C6. Import into a guide that already has content**: each item beside what is there, the host chooses per item; offered from the guide editor
- **C7. Recommendations**: matched to the place catalogue; unmatched ones become the host's own places for review
- **C8. Drafts**: one per property, resumable, deletable, deleted with the property or account
- **C9. Spend guardrails**: a usage counter and per-host import limit in the product, and a budget alert
- **C10. Onboarding integration**: the wizard as onboarding's "content source" step
- **C11. Privacy policy and upload-screen wording**
- **C12. Keeping secrets and guide text out of logs**

## Q1. What is the smallest release that delivers value?

A. New hosts in onboarding: PDF and pasted text, read into sections and property details with review, plus code handling, drafts, spend guardrails, logging and the privacy policy (C1–C5, C8–C12). Existing-guide import and recommendations come later
B. Everything, C1–C12, in one release
C. Narrower still: PDF only, in onboarding, with no pasted text yet (C1, C3–C5, C8–C12)
D. Not yet defined
X. Other (please specify)

[Answer]: A. New hosts in onboarding: PDF and pasted text, read into sections and property details with review, plus code handling, drafts, spend guardrails, logging and the privacy policy (C1–C5, C8–C12). Existing-guide import and recommendations come later

## Q2. How important is matching recommendations to the place catalogue (C7)?

Market research found it a likely differentiator, but mainly for PDF guides, since listing text rarely holds recommendations.

A. Must have in the first release
B. Should have: right after the first release
C. Could have: later, if hosts ask
D. Not yet defined
X. Other (please specify)

[Answer]: B. Should have: right after the first release

## Q3. How important is importing into a guide that already has content (C6), from the guide editor?

Market research found no guidebook product doing this; it serves existing hosts refreshing a guide.

A. Must have in the first release
B. Should have: right after the first release
C. Could have: later, if hosts ask
D. Not yet defined
X. Other (please specify)

[Answer]: B. Should have: right after the first release

## Q4. How should the work be ordered?

A. Risk first: trial the reading and the code detection on a few real guides before building the wizard around them
B. Value first: build the wizard end to end, then tune the reading
C. Dependency first: upload handling, the AI service and spend guardrails, then the wizard
D. Not yet defined
X. Other (please specify)

[Answer]: A. Risk first: trial the reading and the code detection on a few real guides before building the wizard around them

## Q5. Is the privacy policy (C11) part of this work?

The product has none today, and one is needed before this launches.

A. Yes: part of this work, and the release waits for it
B. A separate piece of work, but this feature does not launch until it exists
C. Not yet defined
X. Other (please specify)

[Answer]: A. Yes: part of this work, and the release waits for it

## Q6. Where do the real guides for the trial come from?

Reading quality and code detection have not been tested on any real guide.

A. You supply a few real host guides, with codes and contact details changed
B. Use publicly available sample house guides
C. Both
D. Not yet defined
X. Other (please specify)

[Answer]: C. Both

## Q7. Follow-up to Q1 and Q2: recommendations found in a PDF in the first release

Q1 leaves catalogue matching (C7) out of the first release, and Q2 puts it right after. But many PDF guides have a "local tips" page, and the first release will still read it.

A. Bring them in as an ordinary guide section of text, which the host can edit; matching to the catalogue comes with C7
B. Leave them out of the import until C7 exists
C. Not yet defined
X. Other (please specify)

[Answer]: A. Bring them in as an ordinary guide section of text, which the host can edit; matching to the catalogue comes with C7

## Consolidated Summary Confirmation

Here is what I understood:

- **First release (Must have):** new hosts in onboarding can upload a text-based PDF guide or paste their listing text; it is read into guide sections and property details, which the host reviews and edits before anything is saved. It includes finding door codes, alarm codes and Wi-Fi passwords (removed before the AI service, confirmed one by one), resumable drafts, spend guardrails, keeping secrets and guide text out of logs, and the privacy policy with the upload-screen wording (C1–C5, C8–C12).
- **Recommendations in a PDF, first release:** brought in as an ordinary text section the host can edit; no matching to the place catalogue yet.
- **Should have, right after the first release:** matching recommendations to the place catalogue (C7) and importing into a guide that already has content, from the guide editor (C6).
- **Order:** risk first. A trial of the reading and the code detection on real guides comes before the wizard is built around them.
- **Trial guides:** a few real host guides from you, with codes and contact details changed, plus publicly available sample guides.
- **Privacy policy:** part of this work; the release waits for it.
- **No deadline**, as feasibility recorded.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
