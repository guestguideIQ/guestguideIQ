# Feasibility & Constraints — Questions

Context: the intent statement (`../intent-capture/intent-statement.md`) and the market research (`../market-research/`). The tech stack, the AWS services in use and the existing systems this must work with are read from the code and recorded in the artifacts rather than asked here. These questions cover only what the code cannot answer.

## Q1. Where are the hosts who will use this, for privacy-law purposes?

Uploaded guides can hold door codes, host phone numbers and email addresses. Which privacy laws apply depends on where hosts and their guests are.

A. United States only, for now
B. United States, plus hosts or guests in the EU or UK
C. Not yet defined
X. Other (please specify)

[Answer]: A. United States only, for now

## Q2. Which AI service may the product use for reading guides?

The backend has no live AI service yet. Market research recommended a model reached through Amazon Bedrock, inside the AWS account the product already runs in, set to keep nothing.

A. Amazon Bedrock, in the existing AWS account
B. Any provider, chosen on quality and price in the design stages
C. Not yet defined
X. Other (please specify)

[Answer]: A. Amazon Bedrock, in the existing AWS account

## Q3. Is there a spending limit for the AI service?

Market research estimated under 5 cents per guide read.

A. Up to about $20 a month, with an alert before it is reached
B. Up to about $100 a month, with an alert before it is reached
C. No fixed cap, but an alert at a set amount
D. Not yet defined
X. Other (please specify)

[Answer]: A. Up to about $20 a month, with an alert before it is reached

## Q4. Should scanned (image-only) PDFs work in the first release?

Reading a scanned PDF means sending the whole file, door codes included, to the AI service. A text-based PDF can have codes removed first.

A. Yes, using the fallback that sends the whole file
B. No: text-based PDFs only at first; a scanned PDF gets a clear message and the manual route
C. Not yet defined
X. Other (please specify)

[Answer]: B. No: text-based PDFs only at first; a scanned PDF gets a clear message and the manual route

## Q5. What is the largest guide the wizard should accept?

A. Up to 25 pages and 10 MB
B. Up to 100 pages and 30 MB
C. Not yet defined
X. Other (please specify)

[Answer]: A. Up to 25 pages and 10 MB

## Q6. What is kept while the host works through the wizard?

The decision to discard the uploaded PDF did not cover pasted text, or what is read out of either source before the host confirms it.

A. Nothing is stored except what the host confirms; anything unconfirmed is lost if they leave the wizard
B. The read results are kept as a draft until the host finishes or abandons the wizard, with detected codes left out of the draft
C. Not yet defined
X. Other (please specify)

[Answer]: B. The read results are kept as a draft until the host finishes or abandons the wizard, with detected codes left out of the draft

## Q7. Is there a deadline?

A. No deadline
B. Yes (please give the date and what it is for)
C. Not yet defined
X. Other (please specify)

[Answer]: A. No deadline

## Q8. Is anything else competing for the same time, or blocking this?

The staging-environment work from another session is still open in the frontend repository.

A. Nothing blocks this
B. The staging environment should land first
C. Not yet defined
X. Other (please specify)

[Answer]: A. Nothing blocks this

## Q9. Follow-up to Q6: how long is an unfinished draft kept?

Q6 keeps the read results as a draft until the host finishes or abandons the wizard. A host who simply stops partway never says they have abandoned it, so the draft needs a time after which it is deleted.

A. 7 days after the host last worked on it
B. 30 days after the host last worked on it
C. Until the host finishes, starts again, or deletes it, with no time limit
D. Not yet defined
X. Other (please specify)

[Answer]: C. Until the host finishes, starts again, or deletes it, with no time limit

## Consolidated Summary Confirmation

- Hosts are in the United States only, for now, so US privacy rules apply and EU or UK rules are out of scope for this release [Q1]
- The AI service is Amazon Bedrock, in the existing AWS account [Q2]
- Spending on the AI service is capped at about $20 a month, with an alert before the cap is reached [Q3]
- First release reads text-based PDFs only; a scanned PDF gets a clear message and the manual route [Q4]
- The largest guide accepted is 25 pages and 10 MB [Q5]
- Read results are kept as a draft until the host finishes, starts again or deletes it; there is no time limit. Detected door codes, alarm codes and Wi-Fi passwords are never in the draft [Q6, Q9, Q10]
- Reading stays in US regions only [Q11]
- No deadline, and nothing blocks the work itself [Q7, Q8]
- For the release, the staging rule is overridden as it was for the places filters: deployed by hand with your approval, accepting that production is the first real environment this code meets [Q12]

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct

## Q10. Follow-up from the compliance review: does a Wi-Fi password count as a "code" for the draft?

Q6 leaves detected codes out of the draft. Intent capture listed door codes, alarm codes and Wi-Fi passwords together for per-item confirmation, but Q6 did not say whether a Wi-Fi password is left out of the draft too.

A. Yes: door codes, alarm codes and Wi-Fi passwords are all left out of the draft
B. No: only door and alarm codes are left out; a Wi-Fi password may be kept in the draft
C. Not yet defined
X. Other (please specify)

[Answer]: A. Yes: door codes, alarm codes and Wi-Fi passwords are all left out of the draft

## Q11. Follow-up from the platform review: must the reading stay inside the US?

Q1 said where hosts are, not where their content is processed. Bedrock can be limited to US regions, or allowed to route requests worldwide.

A. Yes: processing stays in US regions only
B. No: worldwide routing is acceptable
C. Not yet defined
X. Other (please specify)

[Answer]: A. Yes: processing stays in US regions only

## Q12. Follow-up from the compliance review: the staging rule

Your project rules say: "never deploy without first passing through staging and receiving manual approval". No staging environment exists for the frontend yet, so a release of this feature cannot meet that rule today. Q8 said nothing blocks this work; this asks how the release itself should be treated.

A. Keep the rule: this feature is not released to production until the staging environment exists
B. Override it for this release, as was done for the places filters: deploy by hand with manual approval, accepting that the first place this code meets real infrastructure is production
C. Decide later, before the release stage
X. Other (please specify)

[Answer]: B. Override it for this release, as was done for the places filters: deploy by hand with manual approval, accepting that the first place this code meets real infrastructure is production
