# Domain Design — Questions

Context: the requirements, stories (with Shared Rules SR1–SR7), refined mockups, team practices, and the code knowledge bases. Facts from the code: the backend has no queue, worker or job table, and its only scheduler runs hourly; production runs 2 to 6 servers; the onboarding step machine is forward-only; sections live in one store (`GuideContent.sections`); the owner app's API client sends only JSON; the chat feature already has a provider port with a placeholder (`ChatProvider` / `resolveChatProvider`).

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. How does background reading run?

A. Inside the existing backend service: the upload request starts the reading as background work in the same server, its state is kept in the database, a reading older than 10 minutes is marked failed when its status is next read, and a server that is replaced mid-reading simply leaves it to time out
B. A separate one-off container task per reading
C. A queue with a dedicated worker service
X. Other (please specify)

[Answer]: A. Inside the existing backend service: the upload request starts the reading as background work in the same server, its state is kept in the database, a reading older than 10 minutes is marked failed when its status is next read, and a server that is replaced mid-reading simply leaves it to time out (orchestrator-selected: no new infrastructure or cost, which suits about 400 imports a month; the stories already define the timeout outcome and that it is not counted; B or C can replace it later behind the same boundary)

## Q2. How is the backend split into building blocks?

A. One new guide-import area with: an intake part (upload limits, text extraction, code detection), a reader behind an AI port with a fake and a Bedrock adapter (following the chat provider pattern), an import store (the import's contents), a usage and spend guard (counts, estimate, pause, alert), and a save step that writes property details and sections in one transaction and advances onboarding; existing property, guide and onboarding modules are called, not changed in shape
B. Spread the work across the existing onboarding, guide and property modules
X. Other (please specify)

[Answer]: A. One new guide-import area with: an intake part (upload limits, text extraction, code detection), a reader behind an AI port with a fake and a Bedrock adapter (following the chat provider pattern), an import store (the import's contents), a usage and spend guard (counts, estimate, pause, alert), and a save step that writes property details and sections in one transaction and advances onboarding; existing property, guide and onboarding modules are called, not changed in shape (orchestrator-selected: keeps the new, risky code in one place with the team's one-module-per-boundary rule, and matches the existing ports-and-adapters layering)

## Q3. What data does the import keep, and who owns it?

A. Two records: the import itself (per property: the text with codes removed, results, sources, edits, code tokens with type and surrounding words, version, status), deleted on save, delete, or property or account deletion; and an import usage record (per account: started, reading finished, saved, source, whether the AI service was called, estimated cost), which outlives the import and the property. Plus a first-published date on the guide
B. One record for both
X. Other (please specify)

[Answer]: A. Two records: the import itself (per property: the text with codes removed, results, sources, edits, code tokens with type and surrounding words, version, status), deleted on save, delete, or property or account deletion; and an import usage record (per account: started, reading finished, saved, source, whether the AI service was called, estimated cost), which outlives the import and the property. Plus a first-published date on the guide (orchestrator-selected: the stories require counts to survive deleting a property, while guide text must not)

## Q4. How is the owner app split?

A. A new guide-import area holding the six screens and the dialogs, a hook that polls reading status and holds found codes in page memory only, and a new upload branch inside the existing API client; two new design-system components (file picker, step progress list) and the agreed extensions to existing ones; onboarding's content source step gains the import choice
B. Put everything inside the onboarding screen file
X. Other (please specify)

[Answer]: A. A new guide-import area holding the six screens and the dialogs, a hook that polls reading status and holds found codes in page memory only, and a new upload branch inside the existing API client; two new design-system components (file picker, step progress list) and the agreed extensions to existing ones; onboarding's content source step gains the import choice (orchestrator-selected: the team rule that only the API client talks to the backend, and the onboarding screen is already the step machine's single owner)

## Q5. Which AI model and PDF reader?

A. The lowest-cost current Claude model on Amazon Bedrock that supports retention mode `none`, called through the US inference profile; a maintained open-source PDF text library run on a worker thread. Exact model and library are confirmed in NFR design against cost, retention and security
B. Decide now
X. Other (please specify)

[Answer]: A. The lowest-cost current Claude model on Amazon Bedrock that supports retention mode `none`, called through the US inference profile; a maintained open-source PDF text library run on a worker thread. Exact model and library are confirmed in NFR design against cost, retention and security (orchestrator-selected: both choices depend on checks that belong to NFR design; the components do not change either way)

## Consolidated Summary Confirmation

Here is what I understood. All five answers were selected by me on your instruction:

- **Background reading** runs inside the existing backend, with state in the database and a 10-minute timeout applied when status is read; no new infrastructure.
- **Backend:** one new guide-import area with intake (limits, extraction, code detection), a reader behind an AI port (fake plus Bedrock), an import store, a usage and spend guard, and a one-transaction save that advances onboarding.
- **Data:** the import (per property, deleted when done) and an import usage record (per account, kept), plus a first-published date on guides.
- **Owner app:** a new guide-import area, a status hook holding codes in page memory only, an upload branch in the API client, two new design-system components, and the import choice on the content source step.
- **Model and PDF library** chosen in NFR design.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
