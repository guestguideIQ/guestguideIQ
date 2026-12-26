# Feasibility Assessment: Guide Import Wizard

Upstream: the intent statement (`../intent-capture/intent-statement.md`), the market research (`../market-research/`), and the confirmed answers in `feasibility-questions.md` (Q1–Q12). Facts about the existing system were read from the code on 2026-10-13 and say where they come from. The platform engineer and the compliance specialist each reviewed a draft of this assessment; their corrections are folded in and marked where they add something new. The compliance points are a feasibility-level scan, not legal advice.

## Verdict

**Feasible.** Nothing found blocks it. The end of the journey exists today: saving sections and details, and the host's own places. The beginning does not: accepting a file, reading it, and an AI service. That is the main build cost.

Two risks need active design: door codes the detection misses, and keeping AI spend under the cap, which AWS cannot enforce on its own. One gap exists outside this feature but becomes pressing with it: the product has no privacy policy.

## 1. What Already Exists

| Piece | State today | Source |
|---|---|---|
| Onboarding wizard with a "content source" step that offers a PDF route | The step exists in the backend, but only accepts sections that something else has already read. Nothing reads a PDF, and the owner app does not offer the route | `guestguideiq-app/src/onboarding/service.ts`, `routes.ts` |
| Saving guide sections | Exists, in two stores: an older list held on the guide, and a newer per-section table the schema says replaces it | `prisma/schema.prisma`: `GuideContent.sections`, `GuideSection` |
| Saving property details: check-in and check-out times, Wi-Fi, house rules, host contact, address | Exists as fields on the property, with a details form in the owner app | `prisma/schema.prisma`: `Property` |
| The host's own places, for recommendations not in the catalogue | Exists in the recommendations panel | `src/guestcontext`, host place actions in the owner app |
| The local place catalogue | 897 places across 11 localities | Production audit, 2026-10-11 |
| Accepting an uploaded file | **Does not exist.** Requests over 1 MB are refused by default and there is no file-upload handling | `src/app.ts` (no body limit set), `package.json` |
| Long requests | The load balancer drops a request after 60 seconds, the default; reading a 25-page guide may take longer | `infra/lib/backend-api-stack.ts` (idle timeout not set). Platform review |
| Calling an AI service | **Does not exist.** The chat feature has a slot for one, filled by a placeholder | `src/chat/provider.ts`, `src/wiring.ts` |
| Calling AWS services from the backend | **Does not exist.** No AWS SDK in the backend | `package.json` |
| Keeping secrets out of logs | Covers passwords and tokens. Does not cover the Wi-Fi password, guide text or request bodies | `src/lib/logger.ts`. Compliance review |
| A privacy policy | **None found** in the marketing site or the owner app | Compliance review, 2026-10-13 |

## 2. Technical Viability

| Concern | Assessment |
|---|---|
| Reading text-based PDFs | Viable. A free library pulls the text out. Scanned PDFs are out of the first release by your choice [Q4] |
| Reading pasted listing text | Viable: it is already text |
| Accepting the upload | Viable, through the existing service and **into memory only**, so the file never reaches storage and discarding it is automatic [intent Q15]. Needs a 10 MB limit on that route [Q5] and file-upload handling. Storing the file in S3 is possible but makes the discard promise harder to keep (platform review) |
| Time to read a guide | Likely longer than one request may last. The reading may need to run in the background, with the wizard checking back (platform review; unmeasured) |
| Removing codes before anything leaves the product | Viable for both sources, since both are text on our side first. How reliably codes can be spotted is not yet known; see Risks |
| The AI service | Viable: Amazon Bedrock in the existing account [Q2], US regions only [Q11]. Needs: a one-time Anthropic use-case form and Marketplace subscription on first use; permission for the backend service to call one named model through the US inference profile; the account's Bedrock data-retention mode set to `none` in us-east-1; and model invocation logging left off. The `none` setting is account-wide, and makes any model that requires retention unavailable rather than letting it keep data (platform review, against AWS documentation) |
| Turning a guide into sections, details and recommendations | Likely viable; not yet tested on real guides |
| Matching recommendations to the catalogue | Viable in principle; matching quality untested |
| Per-item choice over an existing guide | Viable; well-tested patterns exist elsewhere (market research) |
| Keeping drafts with no time limit [Q9] | Viable; a new place to store drafts is needed |
| Cost | About $20 a month [Q3]. **AWS sets no hard cap on Bedrock**, and billing alerts can arrive up to about a day late. The limit therefore has to be enforced inside the product: count usage on every call, and limit imports per host. An AWS budget alert is the backstop. Third-party models may bill as Marketplace items, so the alert must watch the right billing lines. At under 5 cents a guide on a low-cost model, that is several hundred guides a month (**hypothesis**); a larger model allows far fewer (platform review) |

## 3. Risk Analysis

| Risk | Likelihood | Impact | What reduces it |
|---|---|---|---|
| A door code or password is not spotted | Medium | **High.** It skips the host's per-item confirmation, can be filled into a guide section guests see, and is kept in the draft with no time limit. It reaches AWS's records only if the chosen model requires retention or invocation logging is on; Bedrock does not pass content to the model provider (compliance and platform reviews) | Retention mode `none` and logging off; detection tested on real guides; the review step shows every imported section's full text before anything is saved |
| A detected item is not actually a code | Medium | Low: the host dismisses it | Per-item confirmation |
| The reading misplaces content, for example a restaurant tip filed as a house rule | Medium | Medium: the host fixes it in review | Review before saving; a trial on real guides first |
| AI spend passes the cap | **Medium** | Low to medium | Usage counter and per-host import limit in the product; budget alert as a lagging backstop. Causes include repeated imports by one host and throwaway sign-ups using the public endpoint (platform review) |
| Abandoned drafts keep host contact details and guide text indefinitely [Q9] | High | Low to medium | One draft per property, replaced when the host starts again; a visible delete; drafts deleted with the property or account; retention stated in the privacy policy; codes and Wi-Fi passwords never in the draft [Q6, Q10]. A missed code is still kept; see the first risk. Deleted drafts stay in database backups for up to 30 days (compliance and platform reviews) |
| Guide text holds other people's details: a co-host, a cleaner, a neighbour's phone number | High | Low | These are sent to the AI service and kept in drafts. The host terms should make the host responsible for what they upload (compliance review) |
| Many hosts have scanned guides | Unknown | Medium: the feature does not help them | Clear message and manual route [Q4]; count scanned uploads |
| The import writes to the wrong one of the two section stores | Medium | Medium | Settle in design before building |
| Imports slow the guest app, since the same service serves both | Low | Medium | Background reading; size limit [Q5] (platform review) |

## 4. Decisions on Record

- **The staging rule is overridden for this release, by your decision [Q12].** The rule reads: "never deploy without first passing through staging and receiving manual approval". The frontend has no staging environment, so it cannot be met today. As with the places filters, this feature will be deployed by hand with your approval. **Cost:** production is the first real environment this code meets, covered only by tests, CI and the post-deploy checks.

## 5. Recommendation

Proceed. The design stages should settle, in this order:
1. Which section store the import writes to.
2. How door codes and passwords are spotted, tested on real guides.
3. Whether the reading runs in the background, and how the wizard shows progress.
4. Where drafts are stored, how a host returns to one, and their deletion with the property or account.
5. Bedrock setup: the Anthropic form, a narrow permission through the US inference profile, retention mode `none`, logging off, and request limits checked before a trial.
6. Spend enforcement inside the product, plus the budget alert on the correct billing lines.
7. Keeping request bodies, extracted text and the Wi-Fi password out of logs.
8. The privacy policy and the upload screen's wording, so that every promise is literally true. For example: "we look for codes and passwords and remove the ones we find", not "codes never leave the product".

## Assumptions & Open Questions

- Reading quality and code-detection accuracy have not been tested on any real guide. [assumption]
- The cost per guide is market research's estimate, not a measurement. [assumption]
- Which retention modes the cheaper Claude models allow, the account's actual Bedrock request limits, and whether the Anthropic form is already submitted were not confirmed. [assumption]
- How long a 25-page read takes was not measured. [assumption]
- Comprehensive state privacy laws are probably not triggered at the product's current size; the thresholds were not confirmed. The privacy-policy and truthful-disclosure duties apply now. Not legal advice. [assumption]
