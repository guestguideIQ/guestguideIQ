# Initiative Brief: Guide Import Wizard

One page combining the approved Ideation work. Sources: `../intent-capture/intent-statement.md`, `../intent-capture/stakeholder-map.md`, `../market-research/competitive-analysis.md`, `../feasibility/feasibility-assessment.md`, `../feasibility/constraint-register.md`, `../scope-definition/scope-document.md`, `../scope-definition/intent-backlog.md`, `../team-formation/team-assessment.md`, `../rough-mockups/wireframes.md`, and `approval-handoff-questions.md`.

## Intent and Problem

Hosts who already have a property guide, as a PDF or as the text of their Airbnb or Vrbo listing, must type it all into GuestGuideIQ again. That slows sign-up and puts off hosts who already have guides elsewhere. The wizard reads their existing guide into a draft they check and save. Success: more hosts who start onboarding finish with a published guide, and they get there faster; targets are not yet set. (Intent statement)

## Market Validation

No guidebook competitor surveyed imports from a PDF today; Touch Stay lists PDF import as coming soon. Careful handling of door codes and passwords, and matching recommendations to the local place catalogue, are the likely differentiators. Reading text with an AI service costs under about 5 cents a guide (estimate). Automated reading of listing pages is prohibited by both platforms, so hosts paste their own text instead. (Market research)

## Feasibility and Risk Highlights

Feasible on the current stack with new pieces: upload handling, background reading, and the product's first live AI service (Amazon Bedrock, US regions, keeps nothing). Top risks: a code is missed and reaches guests (R1); reading quality is untested (R2); drafts keep guide text indefinitely (R3); scanned guides cannot be read (R4); spend runs past about $20 a month (R5); released without staging, by your deliberate decision (R10). (Feasibility, RAID log)

## Scope Boundary

First release: new hosts in onboarding import a text-based PDF (up to 25 pages, 10 MB) or pasted listing text; codes are found, removed before reading and confirmed one by one; the host reviews and edits everything before saving; resumable drafts; spend guardrails; secrets kept out of logs; a privacy policy, which the release waits for. Local tips come in as an ordinary section. Right after: catalogue matching (C7) and import into an existing guide from the editor (C6). Out: scanned PDFs, fetching listing links, hosts outside the US. (Scope document)

## Concept Visuals

Six screens inside onboarding's content source step: choose import or scratch (S1), choose PDF or text (S2), reading (S3), cannot read (S4), check codes (S5), check what we read (S6), with an Original text panel. Approved with eight open review findings, carried into Inception. (Wireframes)

## Team Plan

You and Claude only; you decide, approve, do the AWS setup and approve the privacy policy, with most of your working time until it ships. No legal review of the privacy policy, recorded as a risk. (Team assessment)

## Go/No-Go Recommendation

**Go.** Start with the trial of reading and code detection on real and sample guides (backlog item 1), since both are untested and everything else depends on them. If the trial falls short, return to scope before building the wizard.

## Assumptions & Open Questions

- The Approval & Handoff answers were selected by the orchestrator on your instruction and confirmed by you in the consolidated summary. [assumption]
- Carried into Inception: the eight mockup review findings, the trial pass mark, the monthly import limit, how a host's country is known, the success-metric targets, and the fallback if code detection is not reliable enough. [assumption]
