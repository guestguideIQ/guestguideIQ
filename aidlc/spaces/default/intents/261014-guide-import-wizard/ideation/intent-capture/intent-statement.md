# Intent Statement: Guide Import Wizard

## Problem Statement

Hosts are asked to build their property guide from scratch, which takes too long, even though most of them already have the same information written down elsewhere. [desc] [Q1]

The wizard creates a property guide from material a host already has, instead of having them type it again. [desc] [Q1]

## Target Customer

All hosts who build a guide in the owner app benefit: [Q2]

| Host | How they benefit | Source |
|---|---|---|
| A new host setting up their first property | Starts from a filled-in guide rather than a blank one | [Q2] |
| An existing host adding another property | Same, for each new property | [Q2] |
| An existing host refreshing a guide they already have | Can bring in an updated document without retyping, choosing what changes | [Q2] [Q14] |

## What the Wizard Does

- **Sources.** The host uploads a PDF of an existing property guide, or pastes the text of their Airbnb or Vrbo listing. The wizard does not read listing pages from a link. [desc] [Q9]
- **What it fills in.** Guide sections; the property's details, meaning check-in and check-out times, Wi-Fi, house rules, host contact details and address; and local recommendations, matched to the place catalogue. [Q10]
- **Unmatched recommendations.** A recommendation with no match in the place catalogue becomes one of the host's own places, which the host reviews before guests see it. [Q13]
- **Sensitive details.** Door codes, alarm codes and Wi-Fi passwords are detected and flagged. None is filled in until the host confirms it. [Q11]
- **The uploaded file.** The PDF is discarded as soon as its content has been read. [Q15]
- **Where it is offered.** Inside the onboarding wizard, and from the guide editor for any property at any time. [Q12]
- **Existing content.** On a guide that already has content, each imported item is shown beside what is there, and the host chooses per item. Nothing is overwritten without that choice. [Q14]

## Success Metrics

| Outcome | How it shows | Source |
|---|---|---|
| More hosts finish onboarding with a published guide | The share of hosts who start onboarding and end it with a published guide goes up | [Q3] |
| Hosts reach a published guide faster | The time from starting a guide to publishing it goes down | [Q3] |

Target values and a baseline for both are not yet set; see Assumptions & Open Questions. [Q3]

## Initiative Trigger

It is needed to sign up hosts who already have guides or listings elsewhere. [Q4]

## Initial Scope Signal

- **Workflow-selected scope:** `feature`, the full lifecycle. [scope]
- **User-confirmed product boundary:** `feature` is the right boundary for this work. [Q8]

## Assumptions & Open Questions

- No target values are set for the two success measures, and no baseline is recorded for either today. Whether one can be measured at all depends on what the app records about onboarding and publishing, which has not been checked. [assumption]
- How a PDF's content and pasted listing text are read into sections, details and recommendations is not yet decided. It is for later stages. [assumption]

## Review

**Verdict:** READY
**Reviewer:** aidlc-product-lead-agent
**Iteration:** 1

This is an advisory pass. Both artifacts are well grounded: every claim I checked carries a tag, the tags support the claims, and no unselected option became a requirement or an exclusion. The findings below are for the human to weigh before approving. None blocks later stages.

### Findings

**R-01 (Major).** Location: intent-statement.md, "What the Wizard Does" > Sources bullet, and Problem Statement.
Issue: The initial description (`[desc]`) proposes creating a guide "from an existing Airbnb or Vrbo listing URL". Q9 dropped that route. The Sources bullet is tagged `[desc] [Q9]` and says only that the wizard "does not read listing pages from a link". A reader never learns that the original idea was changed, why, or that pasted listing text replaces it. The `[desc]` tag also sits on a sentence that contradicts part of the description.
Required action: State plainly that the description's link route was replaced by the host pasting the listing text (Q9). Give the reason the human accepted, namely that reading listing pages from a link may not be permitted and is unreliable. Keep the `[desc]` tag only on the parts the description supports.

**R-02 (Major).** Location: intent-statement.md, "What the Wizard Does" > The uploaded file, and Assumptions & Open Questions.
Issue: Q15 covers only the PDF. Nothing says what happens to pasted listing text, or to the details pulled out of either source, before the host confirms them. Pasted text can hold the same door codes and passwords that Q11 treats as sensitive. The gap is not recorded.
Required action: Add an open question that Q15 does not cover pasted text or extracted content (storage, logging, and whether it is sent to an outside service). Do not invent an answer.

**R-03 (Minor).** Location: intent-statement.md, "What the Wizard Does" > What it fills in.
Issue: Q10 chose local recommendations matched to the place catalogue. Q9 narrowed the sources to a PDF guide or pasted listing text. Listing text rarely contains local recommendations, and a PDF guide often does. The artifact does not say this, so the Q10 and Q9 answers read as if they fit together without friction.
Required action: Note as an open question that recommendation matching may apply mainly to the PDF source. Do not state it as fact.

**R-04 (Minor).** Location: intent-statement.md, Problem Statement, first sentence.
Issue: "most of them already have the same information" says "most", but Q1 B says only that hosts "already have this information written down elsewhere". The quantity is invented. The "from scratch" and "takes too long" wording is tagged `[desc] [Q1]`, but the description does not say it. Q1 option A also says hosts "give up partway through", and that is dropped.
Required action: Remove "most" or say it is unquantified. Re-tag the "from scratch" sentence to `[Q1]` only. Decide whether the give-up-partway point from the chosen "Both A and B" belongs in the problem.

**R-05 (Minor).** Location: intent-statement.md, Success Metrics and Assumptions & Open Questions.
Issue: The two metrics have the right shape (share finishing, time to publish) but no target, no baseline, and no defined start and end events. The artifact records this honestly, which is the correct handling. Note also that nothing measures the quality of imported content, for example wrong details being published, and Q3 did not ask for it.
Required action: Keep the honest note. Add the start and end events for "time to publish" as an open question. Optionally record that import accuracy has no measure, as an open question and not as a requirement.

**R-06 (Minor).** Location: intent-statement.md, "What the Wizard Does" > Sensitive details.
Issue: Q11 says the host confirms "each one". The artifact says "None is filled in until the host confirms it", which is slightly looser. The per-item confirmation is what the human chose.
Required action: Restore the per-item wording.

**R-07 (Minor).** Location: stakeholder-map.md, throughout ("You").
Issue: The map refers to the owner only as "You". A later-stage reader or a non-technical stakeholder cannot tell who that is.
Required action: Name the role once, for example "the product owner and builder (the person approving this workflow)". Keep the existing note that guests are not listed as stakeholders.
