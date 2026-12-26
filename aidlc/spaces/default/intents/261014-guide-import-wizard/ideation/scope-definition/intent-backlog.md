# Intent Backlog: Guide Import Wizard

Proto-units, prioritised with MoSCoW and listed in build order (risk first, Q4). Capability IDs (C1–C12) match `scope-document.md`. Later stages may split or merge these.

## Backlog (MoSCoW, in build order)

| Order | Proto-unit | Capabilities | MoSCoW | Why here | Source |
|---|---|---|---|---|---|
| 1 | Reading trial | C3, C4 (trial only) | Must | Reading quality and code detection are untested (A1, A2); everything else depends on them. Run on real guides you supply, with codes and contact details changed, and on public sample guides | Q4, Q6 |
| 2 | AI connection and spend guardrails | C4, C9 | Must | The backend has no live AI service or AWS SDK (I3); Bedrock access (D1), limits (D4) and the budget alert (D2) need setting up; the cap is enforced in the product | Q1; C-F1 |
| 3 | Upload and text intake | C1, C2 | Must | The backend refuses requests over 1 MB and has no upload handling (I1); the PDF is held in memory and discarded | Q1; C-T3, C-T5 |
| 4 | Code detection and log masking | C3, C12 | Must | Codes must be removed before the AI service sees anything; logs must not hold guide text or the Wi-Fi password (I6) | Q1; C-T7, C-R5 |
| 5 | Background reading and drafts | C4, C8 | Must | A long read can exceed the 60-second load-balancer limit (I2); results wait in a resumable draft | Q1; C-T6 |
| 6 | Review screen and onboarding step | C5, C10 | Must | Where the host edits and confirms; replaces onboarding's unused PDF route (I4). Recommendations come in as an ordinary text section | Q1, Q7 |
| 7 | Privacy policy and upload-screen wording | C11 | Must | None exists today (I5); the release waits for it. Written alongside 2–6 so it matches what the product actually does | Q5; C-R4 |
| 8 | Catalogue matching for recommendations | C7 | Should | Right after the first release | Q2 |
| 9 | Import into an existing guide, from the guide editor | C6 | Should | Right after the first release | Q3 |

## Won't Have (this time)

- Scanned-PDF reading. [C-T2]
- Fetching listing pages from a link. [C-T1]
- Hosts outside the United States. [C-R1]

## Dependencies

- 1 needs the Bedrock access from D1 to run the trial on the real model, and the trial guides from you (D3).
- 3, 4 and 5 depend on 2.
- 6 depends on 3, 4 and 5.
- 7 must be finished before release; its wording depends on the decisions made in 2–6.
- 8 and 9 depend on 6.

## Assumptions & Open Questions

- The trial may run before item 2 is built into the product, using the model directly. [assumption]
- Items 2–5 are ordered by dependency within the risk-first sequence; design stages may reorder them. [assumption]
