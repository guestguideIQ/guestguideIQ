# User Flow: Guide Import Wizard

Screen IDs (S1–S6) match `wireframes.md`. Sources: `rough-mockups-questions.md` Q1–Q7 and the scope document.

## Core Flow (happy path)

```mermaid
flowchart TD
  P[Onboarding: property name] --> S1[S1 Content source]
  S1 -- Start from scratch --> CR[Onboarding: content review]
  S1 -- Import my existing guide --> S2[S2 Choose PDF or listing text]
  S1 -- Continue checking draft --> RES{Where did they stop?}
  S2 -- Read my guide --> S3[S3 Reading your guide]
  S3 -- cannot read / limit reached --> S4[S4 Cannot read]
  S4 -- Try another / paste text --> S2
  S4 -- Start from scratch --> CR
  S3 -- codes found --> S5[S5 Check codes]
  S3 -- no codes --> S6[S6 Check what we read]
  S5 --> S6
  RES --> S3
  RES --> S5
  RES --> S6
  S6 -- Start again --> S2
  S6 -- Delete draft --> S1
  S6 -- Save to my guide --> CR
  CR --> C[Onboarding: confirm / Finish setup]
```

Text version: after naming the property, the host reaches the content source step (S1) and picks "Import my existing guide". They choose a PDF or listing text (S2) and press Read. While it is read (S3) they can stay or leave; the draft keeps their place. If it cannot be read, S4 explains why and offers another file, pasted text or starting from scratch. If codes were found they decide Keep or Discard for each (S5). They check and edit everything on one page (S6) and press Save, and onboarding continues to choosing recommended places and finishing, as today.

## Information Architecture

```
Onboarding (h1 "Set up your property")
|- Property name                       (existing)
|- Content source                      (changed)
|   |- S1 Choose: import or scratch, or resume a draft
|   |- S2 Import your guide            (PDF | listing text, how we handle it)
|   |- S3 Reading your guide
|   |- S4 We couldn't read this guide
|   |- S5 Check codes and passwords
|   '- S6 Check what we read
|        |- Arriving | Wi-Fi | House rules | Your contact
|        |- Guide sections (incl. local tips)
|        |- Not placed
|        '- Original text (aside)
|- Content review: recommended places  (existing)
'- Confirm: Finish setup               (existing)
```

## What Is Saved Where

| Item on S6 | Saved to | Source |
|---|---|---|
| Address, check-in, check-out, Wi-Fi network, house rules, contact | The property details (same fields as the Property details screen) | Q3; `PropertyDetailsForm.tsx` |
| Kept Wi-Fi password | Property Wi-Fi details | Q7 |
| Guide sections, including local tips | The guide's sections, as in the guide editor | Q3; scope Q7 |
| Kept door or alarm code | Back into the section it came from | Q7 |
| Discarded codes, "Not placed" items left alone | Nothing | Q4 |

## Assumptions & Open Questions

- The onboarding step machine stays forward-only on the server; the import screens are client-side states inside the content source step, so no new server step is needed. For design to confirm. [assumption]
- Cancel on S3 stops the reading and deletes the draft. [assumption]
