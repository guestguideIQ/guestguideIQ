# Wireframes: Guide Import Wizard

Low-fidelity wireframes for the first release (scope `C1`–`C5`, `C8`–`C12`). Sources: `rough-mockups-questions.md` (Q1–Q7, confirmed in the consolidated summary), the intent statement, the scope document and backlog, and the current owner app (`src/owner/guide/OnboardingFlow.tsx`, `src/owner/property/PropertyDetailsForm.tsx`). Every screen sits inside onboarding's existing **content source** step (Q1), under the existing `<h1>Set up your property</h1>`, so each screen's own title is an `h2`. Desktop first; every layout collapses to one column on a phone (Q6).

## S1. Content source step (changed)

```
+--------------------------------------------------------------+
| Set up your property                                    (h1) |
|                                                              |
| How would you like to start your guide?                      |
|                                                              |
|  +---------------------------+  +--------------------------+ |
|  | Import my existing guide  |  | Start from scratch       | |
|  | Upload a PDF guide or     |  | Write your guide         | |
|  | paste your listing text.  |  | yourself.                | |
|  | We read it and you check  |  |                          | |
|  | everything before saving. |  |                          | |
|  +---------------------------+  +--------------------------+ |
+--------------------------------------------------------------+
```

When a draft exists (Q2), a notice replaces the choice above it:

```
| (i) You started importing a guide on 14 Oct.                 |
|     [Continue checking]  [Start again]  [Delete draft]       |
```

Accessibility: no new heading (the step keeps `h1` from onboarding); inside `main`; keyboard entry is the first choice button. The draft notice is a status region announced on load.

## S2. Choose what to import

```
+--------------------------------------------------------------+
| Import your guide                                       (h2) |
|                                                              |
| What do you have?                                            |
|  (o) A PDF of my guide      ( ) Text from my listing          |
|                                                              |
|  [ PDF ]  +---------------------------------------------+    |
|           |  Drop your PDF here, or [Choose a file]     |    |
|           |  Up to 25 pages and 10 MB.                  |    |
|           +---------------------------------------------+    |
|                                                              |
|  [ Text ] +---------------------------------------------+    |
|           | Paste the description from your Airbnb or   |    |
|           | Vrbo listing                                |    |
|           +---------------------------------------------+    |
|                                                              |
|  How we handle your guide                                    |
|  - Door codes, alarm codes and Wi-Fi passwords are found     |
|    and taken out before anything is read. You decide what    |
|    happens to each one.                                      |
|  - The rest is read by an AI service on Amazon Web Services  |
|    in the US, which keeps nothing.                           |
|  - Your PDF is discarded as soon as it has been read.        |
|  - What was read is kept as a draft until you finish,        |
|    start again or delete it.  [Privacy policy]               |
|                                                              |
|  [Read my guide]                     [Back]                  |
+--------------------------------------------------------------+
```

The PDF/Text switch is a radiogroup, not a tablist (project rule: the guide's tabs are the only tablist). The "How we handle your guide" wording is a draft for C11 and must match what the product actually does (C-R4).

Accessibility: `h2` "Import your guide"; inside `main`; keyboard entry is the radiogroup. The file control is a real button with the drop area as an enhancement; the size limit is part of its description.

## S3. Reading your guide

```
+--------------------------------------------------------------+
| Reading your guide                                      (h2) |
|                                                              |
|  [=========>                    ]                            |
|  Finding codes and passwords... done                         |
|  Reading sections and details...                             |
|                                                              |
|  This can take a minute or two. You can leave this page:     |
|  your draft will be here when you come back to setup.        |
|                                                              |
|  [Cancel]                                                    |
+--------------------------------------------------------------+
```

Accessibility: `h2` "Reading your guide"; inside `main`; keyboard entry is Cancel. Progress is a polite live region announcing each stage, not every tick.

## S4. Cannot read this guide

One screen, with the message chosen by what went wrong:

```
+--------------------------------------------------------------+
| We couldn't read this guide                             (h2) |
|                                                              |
|  This PDF looks like a scan, so it has no text we can read.  |
|  (or: It is over 25 pages / 10 MB.)                          |
|  (or: You've used this month's imports for this account.)    |
|  (or: Something went wrong on our side. Try again.)          |
|                                                              |
|  [Try another file]   [Paste listing text]                   |
|  [Start from scratch instead]                                |
+--------------------------------------------------------------+
```

Accessibility: `h2` receives focus when the screen appears; inside `main`; keyboard entry is the heading, then the first action.

## S5. Check codes and passwords (Q4)

```
+--------------------------------------------------------------+
| Check codes and passwords                               (h2) |
|                                                              |
| We found 3 things that look like codes. They were taken out  |
| before your guide was read. Choose what happens to each.     |
|                                                              |
|  Wi-Fi password                                              |
|  "...network BeachHouse, password ******** ..."  [Show]      |
|   (o) Keep: goes into your Wi-Fi details   ( ) Discard       |
|                                                              |
|  Door code                                                   |
|  "...the front door keypad code is **** ..."     [Show]      |
|   ( ) Keep: goes back into "Getting in"    ( ) Discard       |
|       Guests with your link will see it.                     |
|                                                              |
|  Alarm code                                                  |
|  "...alarm panel by the garage, code **** ..."   [Show]      |
|   ( ) Keep: goes back into "Arrival"       ( ) Discard       |
|                                                              |
|  [Continue to review]   (enabled once each has a choice)     |
+--------------------------------------------------------------+
```

When nothing was found, this screen is skipped and the review says "We found no codes or passwords."

Accessibility: `h2` "Check codes and passwords"; inside `main`; each code is a fieldset with a legend and a radiogroup; keyboard entry is the first radiogroup. Values are masked until Show is pressed.

## S6. Check what we read (Q3, Q5)

```
+--------------------------------------------------------------+
| Check what we read                                      (h2) |
| Change anything. Nothing is saved until you press Save.      |
|                                        [v Original text]     |
|                                                              |
|  Arriving                                               (h3) |
|   Address        [12 Ocean Ave, Cannon Beach, OR      ]      |
|   Check-in time  [16:00]     Check-out time [11:00]          |
|  Wi-Fi                                                  (h3) |
|   Network [BeachHouse]   Password [from codes step]          |
|  House rules                                            (h3) |
|   Pets     ( ) Allowed  (o) Not allowed  ( ) Not stated      |
|   Smoking  ...           Parties ...                         |
|  Your contact                                           (h3) |
|   [Name] [Phone] [Email]                                     |
|  Guide sections                                         (h3) |
|   1 [Getting in        ] [contains a code]   [Remove]        |
|     [body .............................................]     |
|   2 [Local tips        ]                     [Remove]        |
|     [body .............................................]     |
|  Not placed                                             (h3) |
|   "Parking passes are in the kitchen drawer"                 |
|     [Add to a section v]   [Discard]                         |
|                                                              |
|  [Save to my guide]   [Start again]   [Delete draft]         |
+--------------------------------------------------------------+
| Original text (collapsible; side panel on desktop,          |
| below the form on a phone). Selecting a field highlights    |
| the passage it came from. Removed codes show as [removed].  |
+--------------------------------------------------------------+
```

Fields the reading could not fill are left empty, never guessed; anything the guide already has is not shown here in the first release, because import into an existing guide (C6) comes later. Saving moves onboarding on to content review (recommended places) as today.

Accessibility: `h2` "Check what we read" with `h3` per group; form inside `main`, original text in an `aside` landmark; keyboard entry is the first field. "Contains a code" is text, not colour only. Highlighting also moves focus to the passage.

## Assumptions & Open Questions

- Selecting a field highlights its source passage (Q5A) only if the reading returns where each item came from; if it cannot, the panel falls back to plain text (Q5B). For design to confirm. [assumption]
- A host who leaves during the code check or review resumes at the same screen. [assumption]
- The import limit message (S4) is the product side of the spend guardrail (C9); the exact limit is for requirements. [assumption]
- "Start again" discards the draft and returns to S2; "Delete draft" discards it and returns to S1. [assumption]
- Imported addresses are saved as text only; locating the property on a map stays a separate step, as today. [assumption]
- A kept door or alarm code is placed back where it appeared, in the section built from that part of the guide; if that part became "Not placed", the code goes with it. [assumption]

## Review

**Verdict:** NOT-READY
**Reviewer:** aidlc-product-lead-agent
**Iteration:** 1

The wireframes follow Q1–Q7 closely. Placement in the content source step, the stay-or-leave progress screen, the separate code check, the one-page review, the Original text panel and the phone layout all trace to confirmed answers. Every screen has an accessibility note, and the PDF/Text switch correctly avoids a second tablist. They are NOT-READY on four Major findings. The resume behaviour contradicts the "no codes in a draft" constraint. Several states a host will hit are missing. The destructive actions have no confirmation. The US-only and spend-limit rules are not shown anywhere a host can see them.

### Findings

**R-01 (Major).** Location: `wireframes.md`, S5, S6 and Assumptions ("A host who leaves during the code check or review resumes at the same screen"); `user-flow.md`, Core Flow node RES.
Issue: C-T6 and C3 say a detected code is never in a draft. A host resuming at S5 must see each code with its surrounding words and press Show. A host resuming at S6 must still have their Keep decisions, and the Original text panel must still show `[removed]` markers. Kept door and alarm codes must also be held somewhere between S5 and Save. Nothing says where the codes or the decisions live. As written, resuming at S5 or S6 either contradicts the constraint or loses the codes.
Required action: State the resume rule in host terms. For example, a draft resumes at the reading result and the host repeats the code check, or a code never survives leaving the page. Then show what S1's draft notice and S5 look like after a resume. Mark the choice as a design question if it is not settled.
Status: New

**R-02 (Major).** Location: `wireframes.md`, S2 to S6 (missing states); `user-flow.md`, Core Flow.
Issue: Several states a host will hit have no screen or message: upload fails or the connection drops; the reading fails after the host left S3 (S1's draft notice only offers "Continue checking"); the result is empty or very thin; the PDF is password-protected or is not a PDF; the pasted text is empty or too long; Save fails; the host leaves S6 with unsaved edits; the draft is still being read when the host returns to S1.
Required action: Add these states to S2, S3, S4 and S6, or list them in Assumptions & Open Questions. Give each a one-line host message and a next action.
Status: New

**R-03 (Major).** Location: `wireframes.md`, S1 draft notice, S3 Cancel, S6 `[Start again] [Delete draft]`; Assumptions ("Cancel on S3 stops the reading and deletes the draft").
Issue: Three controls discard the host's work with no confirmation or consequence text: Cancel, Start again and Delete draft. "Start again" and "Delete draft" sit side by side on S6 and differ only in where they land. Cancel on S3 sits next to the promise that the draft will be there if the host leaves, which is easy to misread. When a draft exists, S1 "replaces the choice", so the host cannot pick Start from scratch without deleting the draft. Nothing says this is deliberate.
Required action: Add a confirmation line for each discard. State plainly what Cancel keeps and what it deletes. Decide whether Start from scratch stays available beside the draft notice.
Status: New

**R-04 (Major).** Location: `wireframes.md`, S2 and S4; scope C9, C-R1.
Issue: Two scope rules never reach the screens. The US-only rule has no wording on S2 and no refusal state for other hosts. The spend limit appears only as an S4 variant. S4 offers "Try another file" and "Paste listing text" on the limit message, but neither can work until the limit resets. Only Start from scratch applies. Scope C9 also calls for a usage counter, but S2 shows no remaining imports.
Required action: Show the remaining imports on S2, or record that it is deliberately hidden. Give the limit variant its own actions, with Start from scratch only. State how a non-US host is told, or mark it as an open question for requirements.
Status: New

**R-05 (Major).** Location: `wireframes.md`, S2 "How we handle your guide"; S5; S6.
Issue: S2 says codes "are found and taken out before anything is read", and S5 says "They were taken out". Constraint C-R4 requires the wording to match what the product does, and the scope's assumptions list code detection as untried. A host could read these lines as a guarantee. Nothing on S6 asks the host to check the text for a code the detection missed. The draft wording also gives no retention period for the AI service.
Required action: Reword S2 and S5 so detection is described as best effort. Add a line on S6 asking the host to look for codes we missed. Keep the "draft wording for C11" flag.
Status: New

**R-06 (Minor).** Location: `wireframes.md`, S3, S5 and S6 accessibility notes.
Issue: S3 names Cancel as the keyboard entry, which skips the heading and status. S6 says highlighting "moves focus to the passage", which pulls focus out of the field the host is editing. S5 gives no focus rule when the screen first appears, unlike S4. Show on masked codes needs a note on what a screen reader announces, so a code is not read aloud by accident.
Required action: Set focus on the heading for S3 and S5. Make S6 highlighting follow the field without moving focus, or announce it. Add the Show announcement behaviour.
Status: New

**R-07 (Minor).** Location: `wireframes.md`, S5 and S6 labels; `user-flow.md`, Assumptions.
Issue: "Not placed", "Contains a code" and "Not stated" are unexplained. The "Not stated" option for house rules is not marked as coming from the existing form. Only the door code warns that guests will see it; the alarm code, which also goes into a guide section, does not.
Required action: Add plain-language labels or a one-line explanation. Mark "Not stated" as an assumption or drop it. Give the alarm code the same guest-visibility warning as the door code.
Status: New

**R-08 (Minor).** Location: `user-flow.md`, Assumptions ("The onboarding step machine stays forward-only on the server…"); `wireframes.md`, S2 and S3.
Issue: Design-level detail has crept into ideation artifacts: the server step machine and client-side screen states, "real button with the drop area as an enhancement", and "polite live region announcing each stage, not every tick".
Required action: Move these to design notes, or keep only the host-visible behaviour (for example, "leaving and returning resumes the import").
Status: New
