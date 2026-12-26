# Intent Capture & Framing — Questions

## Sources

- [desc] Initial description: "A wizard that creates a property guide from an existing Airbnb or Vrbo listing URL, or from an uploaded PDF of an existing property guide."
- [scope] Workflow-selected scope: `feature`.

## Q1. What problem is this solving for a host?

Today a host builds a guide by hand in the owner app. The onboarding wizard already has a "start from a PDF" step, but nothing reads a PDF: the step only accepts sections that something else has already extracted, and the owner app does not offer it.

A. Building a guide from scratch takes too long, so hosts give up partway through
B. Hosts already have this information written down elsewhere and don't want to type it twice
C. Both A and B
D. Not yet defined
X. Other (please specify)

[Answer]: C. Both A and B

## Q2. Which hosts is this for?

A. New hosts setting up their first property in the app
B. Existing hosts adding another property
C. Existing hosts who want to refresh a guide they already have
D. All of the above
E. Not yet defined
X. Other (please specify)

[Answer]: D. All of the above

## Q3. What would tell you this feature worked?

A. More hosts finish onboarding with a published guide
B. Hosts reach a published guide faster
C. Fewer hosts need help setting up their guide
D. A and B
E. Not yet defined
X. Other (please specify)

[Answer]: D. A and B

## Q4. What is prompting this now?

A. Hosts are asking for it, or dropping out at the content step
B. It's needed to sign up hosts who already have guides or listings elsewhere
C. A competitor offers something similar
D. Not identified
X. Other (please specify)

[Answer]: B. It's needed to sign up hosts who already have guides or listings elsewhere

## Q5. Who has a stake in this, besides the hosts using it?

A. Only you, as the product owner and builder
B. You, plus a partner or early hosts who will try it
C. Not identified
X. Other (please specify)

[Answer]: A. Only you, as the product owner and builder

## Q6. Who decides what is in and out of scope?

A. You decide alone
B. You decide, with input from hosts or a partner
C. Not yet defined
X. Other (please specify)

[Answer]: A. You decide alone

## Q7. Does anyone need regular progress updates on this?

A. No, the approval steps in this workflow are enough
B. Yes (please say who and how often)
C. Not applicable
X. Other (please specify)

[Answer]: A. No, the approval steps in this workflow are enough

## Q8. The workflow chose the `feature` scope: the full lifecycle, including market research and design. Is that right?

A. Yes, `feature` is the right boundary for this
B. No, this is smaller: a lighter scope would do
C. No, this is bigger: it belongs inside a larger product change
D. Not yet defined
X. Other (please specify)

[Answer]: A. Yes, `feature` is the right boundary for this

## Q9. How should the Airbnb or Vrbo link work?

Both Airbnb's and Vrbo's terms restrict automated collection of their listing pages, and both block it in practice. Reading a listing page from its link may not be permitted, and would break whenever they change their pages.

A. Read the listing page from the link anyway, accepting the terms and reliability risk
B. Drop the link route; offer PDF upload and pasting the listing's text instead
C. Keep a link field, but only to store it and pre-fill the property name; content comes from PDF or pasted text
D. Decide after market research looks at how comparable tools handle it
E. Not yet defined
X. Other (please specify)

[Answer]: B. Drop the link route; offer PDF upload and pasting the listing's text instead

## Q10. What should the wizard fill in from the source?

The app already stores, per property: check-in and check-out times, Wi-Fi network and password, house rules (pets, smoking, parties, quiet hours), host contact details, the address, and free-text guide sections.

A. Free-text guide sections only, as the existing PDF step does
B. Guide sections plus the structured property details listed above
C. B, plus any local recommendations in the source, matched to the place catalogue
D. Not yet defined
X. Other (please specify)

[Answer]: C. B, plus any local recommendations in the source, matched to the place catalogue

## Q11. Host guides often contain door codes, alarm codes and Wi-Fi passwords. How should those be handled?

A. Import them like anything else; the host reviews everything before it's saved
B. Detect them, flag them for the host, and never fill them in without the host confirming each one
C. Never import them; the host types them in by hand
D. Not yet defined
X. Other (please specify)

[Answer]: B. Detect them, flag them for the host, and never fill them in without the host confirming each one

## Q12. Where does the wizard live?

A. Inside the existing onboarding wizard, as its content step (new properties only)
B. A separate entry point in the guide editor, for any property at any time
C. Both
D. Not yet defined
X. Other (please specify)

[Answer]: C. Both

## Q13. Follow-up to Q10: a recommendation in the source that is not in the place catalogue

Q10 brings in local recommendations matched to the catalogue. Some will not match: a host's favourite taqueria may not be among the catalogue's places. Hosts can already add places of their own in the recommendations panel.

A. Add it as one of the host's own places, for the host to review before guests see it
B. Leave it out, and show the host a list of what could not be matched
C. Not yet defined
X. Other (please specify)

[Answer]: A. Add it as one of the host's own places, for the host to review before guests see it

## Q14. Follow-up to Q12: importing into a guide that already has content

Q12 makes the wizard available for existing guides too. Those already have sections and details the host wrote.

A. Add imported sections alongside the existing ones; never overwrite anything
B. Replace the existing guide with the imported one, after the host confirms
C. Show each imported item next to what's there, and the host chooses per item
D. Not yet defined
X. Other (please specify)

[Answer]: C. Show each imported item next to what's there, and the host chooses per item

## Q15. Follow-up to Q11: what happens to the uploaded PDF afterwards

The PDF may hold door codes and other private details, and Q11 treats those carefully.

A. Discard it as soon as its content has been read
B. Keep it privately so the host can re-run the import later
C. Not yet defined
X. Other (please specify)

[Answer]: A. Discard it as soon as its content has been read

## Consolidated Summary Confirmation

- Problem: building a guide from scratch takes too long, and hosts already have this information written elsewhere [Q1]
- For all hosts: new hosts, hosts adding a property, and hosts refreshing an existing guide [Q2]
- Success: more hosts finish with a published guide, and they get there faster [Q3]
- Trigger: needed to sign up hosts who already have guides or listings elsewhere [Q4]
- Stakeholders and decisions: just you; you decide scope; the approval steps are the only reporting needed [Q5, Q6, Q7]
- Plan size: the full `feature` lifecycle is right [Q8]
- No reading of Airbnb or Vrbo listing pages from a link. Sources are an uploaded PDF, or the listing's text pasted in by the host [Q9]
- The wizard fills in guide sections, the property's details (check-in and check-out times, Wi-Fi, house rules, host contact, address), and local recommendations matched to the place catalogue [Q10]
- A recommendation with no match in the catalogue becomes one of the host's own places, for the host to review before guests see it [Q13]
- Door codes, alarm codes and Wi-Fi passwords are detected and flagged; none is filled in until the host confirms it [Q11]
- The uploaded PDF is discarded as soon as its content has been read [Q15]
- Available both inside onboarding and from the guide editor for any property [Q12]
- On a guide that already has content, each imported item is shown beside what's there, and the host chooses per item; nothing is overwritten without that choice [Q14]

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct

## Assumption Confirmation

The artifacts carry three assumptions:

1. No target values are set for the two success measures, and no baseline is recorded for either today. Whether one can be measured depends on what the app records about onboarding and publishing, which has not been checked.
2. How a PDF's content and pasted listing text are read into sections, details and recommendations is not yet decided, and is left to later stages.
3. Guests are not listed as stakeholders, because the answers named none beyond you, though they will see the guides this produces.

A. Accept assumptions
B. Convert to follow-up questions

[Answer]: A. Accept assumptions
