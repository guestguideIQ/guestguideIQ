# Units Generation — Questions

Context: the component catalogue (`../domain-design/components.md`, 25 components across the backend, the owner app and the marketing site), the decision log, the requirements and the stories. A unit is a piece of work that is built, tested and merged on its own.

On 2026-10-17 you asked me to proceed on documented assumptions, so every answer below was **selected by the orchestrator, not chosen by you**, with its reason. The consolidated summary at the end is where you confirm or change them.

## Q1. How are the components grouped into units?

A. Four units, one per repo and kind of work:
- **u1-import-api** (service, `guestguideiq-app`): the whole backend guide-import area, the onboarding, guide and logging changes, the first-published date, and the infrastructure and deploy-check changes in the same repo (Bedrock permission, budget alert, retention check)
- **u2-import-design-system** (library, `guestguideiq-frontend`): the file picker, the step progress list and the extensions to existing primitives
- **u3-import-wizard** (ui, `guestguideiq-frontend`): the six screens and dialogs, the status hook, the API client upload branch, and the content source step change
- **u4-privacy-policy** (ui, marketing site): the privacy policy page
B. One unit per component
C. Two units: backend and frontend
X. Other (please specify)

[Answer]: A. Four units, one per repo and kind of work (orchestrator-selected: each unit merges through one repo's pull-request checks; the design-system pieces are shared building blocks the wizard depends on, matching the places-filters split; the privacy page has its own repo and release gate)

## Q2. Where does the reading trial sit?

A. Inside u1, as its first piece: a script in the backend repo that runs the code removal, text extraction and AI reading modules on the trial guides; trial guides and results holding real details stay out of the repository
B. Its own unit
X. Other (please specify)

[Answer]: A. Inside u1, as its first piece (orchestrator-selected: the trial uses u1's own modules, so a separate unit would duplicate them; the stories say to plan it with the walking skeleton)

## Q3. In what order are the units built?

A. u1 first (trial, then the backend), u2 alongside u1, u3 once u1's API contract and u2 exist, u4 any time before release; the release waits for all four
B. All in parallel
X. Other (please specify)

[Answer]: A. u1 first (trial, then the backend), u2 alongside u1, u3 once u1's API contract and u2 exist, u4 any time before release; the release waits for all four (orchestrator-selected: risk-first order from scope; the wizard cannot be tested end to end without the API)

## Consolidated Summary Confirmation

Here is what I understood. All three answers were selected by me on your instruction:

- **Four units:** u1-import-api (backend, infrastructure and checks), u2-import-design-system (new and extended shared components), u3-import-wizard (owner-app screens and API client), u4-privacy-policy (marketing site page).
- **The reading trial** is u1's first piece, as a script; real trial data stays out of the repo.
- **Order:** u1 first, u2 alongside, u3 after both, u4 any time before release; the release waits for all four.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
