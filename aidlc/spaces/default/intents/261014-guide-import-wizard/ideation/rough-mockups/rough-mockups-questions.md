# Rough Mockups — Questions

Context: the intent statement, the scope document and backlog (`../scope-definition/`). What exists today, read from the owner app (`guestguideiq-frontend/src/owner/guide/OnboardingFlow.tsx`, `src/owner/property/PropertyDetailsForm.tsx`):

- Onboarding has four steps, held by the server and forward-only: **property name**, **content source** ("How would you like to start your guide?", with one button, "Start from scratch"), **content review** (choose recommended places, then "Looks right"), and **confirm** ("Finish setup").
- Property details are edited on their own screen in fieldsets: Arriving (check-in and check-out), Wi-Fi, House rules (pets, smoking, parties, each a choice), and Your contact.
- Guide sections are edited in the guide editor as numbered title-and-body pairs.

Not asked, because already settled: accessibility follows the owner app's existing practice (WCAG 2.2 AA, keyboard and screen reader); brand and components come from the existing design system.

## Q1. Where does the import sit in onboarding?

A. On the content source step, as a second choice beside "Start from scratch": "Import my existing guide". The upload, the wait and the review all happen inside that step, before content review
B. As its own screen before the property name step, so imported details fill in the name too
C. Not yet defined
X. Other (please specify)

[Answer]: A. On the content source step, as a second choice beside "Start from scratch": "Import my existing guide". The upload, the wait and the review all happen inside that step, before content review

## Q2. What does the host see while the guide is being read?

Reading runs in the background and may take a minute or more.

A. A progress screen they can stay on; if they leave, the draft is there when they come back to onboarding
B. A progress screen only, and they must wait
C. They are told it is reading and can carry on with other setup, with a notice when it is ready
X. Other (please specify)

[Answer]: A. A progress screen they can stay on; if they leave, the draft is there when they come back to onboarding

## Q3. How is the review screen laid out?

A. One page in groups, in the order of the property details screen: Arriving, Wi-Fi, House rules, Your contact, then Guide sections, then anything not placed
B. Several short pages, one group at a time, with Back and Next
C. Not yet defined
X. Other (please specify)

[Answer]: A. One page in groups, in the order of the property details screen: Arriving, Wi-Fi, House rules, Your contact, then Guide sections, then anything not placed

## Q4. How are detected door codes, alarm codes and Wi-Fi passwords confirmed?

None reaches the AI service or the draft, and the host confirms each one.

A. A short step of their own, before the review: each found code shown with a few words around it, and Keep or Discard for each
B. Inside the review, beside the field it belongs to, each marked as needing a decision
X. Other (please specify)

[Answer]: A. A short step of their own, before the review: each found code shown with a few words around it, and Keep or Discard for each

## Q5. How is the full text of the original guide shown?

The scope says the full text is shown so the host can check what was read.

A. A collapsible "Original text" panel on the review page, with the part each item came from highlighted when the host selects it
B. A plain collapsible "Original text" panel, without highlighting
C. Each item shows the sentence it came from underneath it
X. Other (please specify)

[Answer]: A. A collapsible "Original text" panel on the review page, with the part each item came from highlighted when the host selects it

## Q6. Which devices must the wizard work on?

A. Desktop first, and fully usable on a phone
B. Desktop only for the first release
C. Phone first
X. Other (please specify)

[Answer]: A. Desktop first, and fully usable on a phone

## Q7. Follow-up to Q4: where does a code go when the host chooses Keep?

A Wi-Fi password has a field (Wi-Fi, on the property details screen). Door and alarm codes have no field anywhere: today they could only be typed into a guide section, which guests see. Codes are taken out of the text before it is read, so a kept code has to be put somewhere on purpose.

A. A kept Wi-Fi password goes into the Wi-Fi field. A kept door or alarm code goes back into the guide section it came from, where it was in the original guide, and the review page marks that section as containing a code
B. A kept Wi-Fi password goes into the Wi-Fi field. Door and alarm codes are never imported: the step lists them so the host knows they were found and removed, and tells them where to add one by hand if they want guests to have it
C. Not yet defined
X. Other (please specify)

[Answer]: A. A kept Wi-Fi password goes into the Wi-Fi field. A kept door or alarm code goes back into the guide section it came from, where it was in the original guide, and the review page marks that section as containing a code

## Consolidated Summary Confirmation

Here is what I understood:

- **Where it sits:** on onboarding's content source step, as "Import my existing guide" beside "Start from scratch". Upload, waiting, code check and review all happen inside that step; afterwards onboarding carries on to content review (recommended places) and confirm as today.
- **Waiting:** a progress screen the host can stay on; if they leave, the draft is waiting when they come back to onboarding.
- **Codes:** a short step of their own before the review. Each found code is shown with a few words around it, with Keep or Discard. A kept Wi-Fi password goes into the Wi-Fi field; a kept door or alarm code goes back into the guide section it came from, and the review marks that section as containing a code.
- **Review:** one page in groups, in the property details order: Arriving (address, check-in, check-out), Wi-Fi, House rules, Your contact, then guide sections (including any local tips as an ordinary section), then anything not placed. Every item editable; nothing saved until the host confirms.
- **Original text:** a collapsible panel on the review page; selecting an item highlights the part of the original it came from.
- **Devices:** desktop first, fully usable on a phone.
- **Not asked, already settled:** WCAG 2.2 AA with keyboard and screen reader, and the existing design system.

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
