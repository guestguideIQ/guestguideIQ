# Mockups: Guide Import Wizard

Mid-fidelity mockups for every screen, state and confirmation dialog of the first release. They refine the approved wireframes (`../../ideation/rough-mockups/wireframes.md`, S1–S6) and follow the stories where the two differ (Q5). Sources:

- `refined-mockups-questions.md` Q1–Q5, confirmed in the consolidated summary (orchestrator-selected on the human's instruction).
- `../user-stories/stories.md`: stories US1.1–US11.1, Shared Rules SR1–SR7, the Integration Decisions table and review findings R-01 to R-06. The stories are the authoritative source for behaviour and copy.
- `../requirements-analysis/requirements.md` (FR1–FR13, NFR6, NFR7) and `../practices-discovery/team-practices.md`.
- The current owner app: `guestguideiq-frontend/src/owner/guide/OnboardingFlow.tsx` (the content source step and the forward-only step machine), `src/owner/property/PropertyDetailsForm.tsx` (the Arriving, Wifi, House rules and Your contact groups, and the "Not stated" / "Allowed" / "Not allowed" choices) and `src/design-system/` (the primitives named below).

## How to read these mockups

- **Copy.** Text in quotes followed by a story criterion, for example "Import your guide" [AC2.1.1], is the exact text from the stories and is what a test asserts (SR6). Text marked **(proposed)** is new wording written at this stage, because no story or wireframe gives it; it needs your approval at the gate and is listed under Assumptions & Open Questions.
- **Layout.** The boxes show the desktop layout at 768px and wider. A phone layout (under 768px) is drawn wherever it differs; everywhere else the same content stacks in one column in the order shown (Q4, SR4).
- **Context.** Every screen sits inside onboarding's content source step, under the existing `h1` "Set up your property", inside the owner app's `main` landmark. Each screen's own title is therefore an `h2`. Dialogs render their title as an `h2` (the existing Dialog primitive does this).
- **Symbols.** `[Button]` is a button; `(o)` / `( )` is a chosen / not chosen radio; `[x]` / `[ ]` is a ticked / unticked checkbox; `[field.....]` is a text field; `[[Chip]]` is a chip; `(!)`, `(i)`, `(x)` are the warning, information and error banners, which always carry an icon and a text label, never colour alone.
- **Dates.** US hosts only in this release, so dates are written "October 14". The reset date is the 1st of the next month in UTC (SR7).

---

## S1. How would you like to start your guide?

**Heading:** `h2` "How would you like to start your guide?" (today this line is a paragraph in `OnboardingFlow.tsx`; it becomes the step's heading so focus has somewhere to land).
**Landmarks:** inside `main`; no new landmark.
**Focus on arrival:** on a full page load, normal browser order (the step is part of onboarding). When the host arrives from inside the wizard (Back from S2, after "Delete this import", after confirming "Delete and start from scratch" from S4), focus moves to the `h2`.

### S1-a. No import (default)

```
+--------------------------------------------------------------------+
| Set up your property                                          (h1) |
|                                                                    |
| How would you like to start your guide?                       (h2) |
|                                                                    |
|  +------------------------------+  +-----------------------------+ |
|  | [Import my existing guide]   |  | [Start from scratch]        | |
|  | Upload a PDF of your guide   |  | Write your guide yourself.  | |
|  | or paste your listing text.  |  |                             | |
|  | We read it and you check     |  |                             | |
|  | everything before saving.    |  |                             | |
|  +------------------------------+  +-----------------------------+ |
+--------------------------------------------------------------------+
```

"Import my existing guide" sits beside "Start from scratch" [AC1.1.1]. Each card is a heading-less container holding one real button (the card's title) and a line of visible description; the button is the only target, so the description is not part of its name. Phone: the two cards stack, import first.

### S1-b. An import exists and is ready to check

```
+--------------------------------------------------------------------+
| How would you like to start your guide?                       (h2) |
|                                                                    |
| (i) You started importing a guide on October 14.     (proposed)    |
|     [Continue checking]   [Delete this import]                     |
|                                                                    |
|  +------------------------------+  +-----------------------------+ |
|  | [Import my existing guide]   |  | [Start from scratch]        | |
|  | ...                          |  | ...                         | |
|  +------------------------------+  +-----------------------------+ |
+--------------------------------------------------------------------+
```

- The notice shows the import's date with "Continue checking" and "Delete this import" [AC1.2.1, SR5]. It is announced when the step opens [AC1.2.5].
- "Continue checking" opens S5-b (code re-entry) when the reading found codes, otherwise S6, with the host's earlier edits [AC1.2.2].
- "Delete this import" opens dialog D3 [AC1.2.1, SR3].
- "Import my existing guide" opens the existing import exactly as "Continue checking" does; pressing it twice quickly still opens one import [AC1.1.2].
- "Start from scratch" opens dialog D1 [AC1.3.1].
- Both cards stay on screen beside the notice, so an abandoned import never traps the host (US1.3).

### S1-c. An import is still being read

```
| (i) We're still reading the guide you started on October 14. (proposed) |
|     [See progress]                                                      |
```

"See progress" opens S3 [AC1.2.3]. "Start from scratch" still opens D1.

### S1-d. Reading failed while the host was away

```
| (!) We couldn't finish reading the guide you started on October 14.     |
|     (proposed)                                                          |
|     [Try again]   [Delete this import]                                  |
```

"Try again" follows the AC4.3.5 rules: when the import still holds the text that was read, reading re-runs and S3 opens; otherwise S2-h opens [AC1.2.4]. "Delete this import" opens D3.

### S1-e. This month's imports are used up

```
|  +----------------------------------+  +-------------------------+ |
|  | [Import my existing guide]       |  | [Start from scratch]    | |
|  |  (not available)                 |  | Write your guide        | |
|  | You've used your 5 imports for   |  | yourself.               | |
|  | this month. You can import again |  |                         | |
|  | on November 1.      (proposed)   |  |                         | |
|  +----------------------------------+  +-------------------------+ |
```

The import button stays focusable but does nothing when pressed, and the reason is its programmatic description as well as visible text, so a keyboard or screen-reader user can find out why [AC1.1.3, AC8.1.1]. Only "Start from scratch" is offered.

### S1-f. Importing is paused product-wide

```
|  | [Import my existing guide]       |
|  |  (not available)                 |
|  | Importing is paused for now. You can still write your guide      |
|  | yourself.                                                         |
|  | You can import again on November 1.          (proposed)           |
```

"Importing is paused for now. You can still write your guide yourself." [AC8.2.2] with the reset date [AC1.1.3]. Same behaviour as S1-e.

---

## S2. Import your guide

**Heading:** `h2` "Import your guide" [AC2.1.1]. `h3` "How we handle your guide".
**Landmarks:** inside `main`; no new landmark.
**Focus on arrival:** the `h2` [AC2.1.1]. Exception: arriving from "Try again" when the file must be chosen again puts focus on the file control (S2-h) [AC4.3.5].

### S2-a. PDF chosen, nothing selected yet (desktop)

```
+--------------------------------------------------------------------+
| Import your guide                                             (h2) |
| You have 3 of 5 imports left this month.              [AC2.3.1]    |
|                                                                    |
| What do you have?                                                  |
|  (o) A PDF of my guide         ( ) Text from my listing            |
|                                                                    |
|  Your guide PDF                                                    |
|  Up to 25 pages and 10 MB.                                         |
|  +--------------------------------------------------------------+  |
|  |   Drop your PDF here, or  [Choose a file]                    |  |
|  +--------------------------------------------------------------+  |
|                                                                    |
| Where your property is                                             |
|  [ ] My property is in the United States                           |
|  Importing is only for properties in the United States for now.    |
|  You can start from scratch.   [Start from scratch]                |
|                                                                    |
| How we handle your guide                                      (h3) |
|  - We look for door codes, alarm codes and Wi-Fi passwords and     |
|    take out the ones we find before anything is read. We may       |
|    miss some.                                                      |
|  - The rest is read by an AI service on Amazon Web Services in     |
|    the US, which does not keep it.                                 |
|  - Your PDF is discarded as soon as it has been read.              |
|  - What we read is kept as your import until you save it to your   |
|    guide or delete it.                                             |
|  [Privacy policy]                                                  |
|                                                                    |
|  [Read my guide]                                   [Back]          |
+--------------------------------------------------------------------+
```

- "A PDF of my guide" / "Text from my listing" is a single-choice radio group, not a set of tabs [AC2.1.1; project rule: the guide's tabs are the only tablist].
- The file picker (new component) shows "Choose a file"; on desktop it also accepts a dropped file [AC2.1.2]. "Up to 25 pages and 10 MB." is its description.
- The "How we handle your guide" bullets follow AC2.2.1's five points; their wording is **(proposed)** and must match the published privacy policy (US9.1). No screen says every code was found [AC2.2.1].
- The not-in-the-US line and its "Start from scratch" are always shown, because the product cannot know where the property is before the host says so [AC2.2.3]. "Start from scratch" here behaves as on S1.
- "Back" returns to S1.

### S2-a phone (375px)

```
+-------------------------------+
| Import your guide        (h2) |
| You have 3 of 5 imports left  |
| this month.                   |
|                               |
| What do you have?             |
|  (o) A PDF of my guide        |
|  ( ) Text from my listing     |
|                               |
| Your guide PDF                |
| Up to 25 pages and 10 MB.     |
| [Choose a file]               |
|                               |
| Where your property is        |
|  [ ] My property is in the    |
|      United States            |
| Importing is only for ...     |
| [Start from scratch]          |
|                               |
| How we handle your guide (h3) |
|  - ...                        |
| [Privacy policy]              |
|                               |
| [Read my guide]               |
| [Back]                        |
+-------------------------------+
```

On a touch device the drop area is not drawn; the control says "Choose a file" only [AC2.1.2]. Buttons stack full width. No sideways scrolling [SR4].

### S2-b. PDF chosen and accepted

```
|  Your guide PDF                                                    |
|  Up to 25 pages and 10 MB.                                         |
|  +--------------------------------------------------------------+  |
|  |  beach-house-guide.pdf  (2.4 MB)                             |  |
|  |  [Choose a different file]   [Remove]                        |  |
|  +--------------------------------------------------------------+  |
```

Choosing a file announces its name once (for example "beach-house-guide.pdf chosen") **(proposed)**. "Remove" returns to S2-a and puts focus on "Choose a file".

### S2-c. Text from my listing

```
| What do you have?                                                  |
|  ( ) A PDF of my guide         (o) Text from my listing            |
|                                                                    |
|  Paste your listing text                          (proposed label) |
|  Up to 20,000 characters                              [AC2.1.2]    |
|  +--------------------------------------------------------------+  |
|  | Welcome to the Beach House! Check-in is from 4pm...          |  |
|  |                                                              |  |
|  +--------------------------------------------------------------+  |
|  2,140 of 20,000 characters                          (proposed)    |
```

The running count is visible text under the box and is not a live region, so it is not read out on every keystroke [AC2.1.2]. Switching source keeps what was entered in the other source until the host presses "Read my guide" **(proposed)**.

### S2-d. Refusals beside the control

Each refusal appears under the control it concerns, is announced once, is linked to the control as its error, and sends nothing to the AI service [AC2.1.3, AC2.1.4]. The stories point to "the wireframe S2 table's text" for messages they do not quote (SR6), but the wireframes contain no such table, so all of the following wording is **(proposed)** and needs your approval:

| Case | Message beside the control (proposed) | Story |
|---|---|---|
| Not a PDF by its content, whatever its name | "This file isn't a PDF. Choose a PDF of your guide." | AC2.1.3 |
| Empty file | "This file is empty. Choose another file." | AC2.1.3 |
| Corrupt, or stopped by the extraction limits (scripts, embedded files, built to expand) | "We couldn't open this PDF. Try another file, or paste your listing text." | AC2.1.3, AC4.1.2 |
| Password-protected | "This PDF is protected by a password. Remove the password and try again, or paste your listing text." | AC2.1.3 |
| Over 25 pages (26 or more) | "This PDF has more than 25 pages. Choose a shorter file, or paste your listing text." | AC2.1.3 |
| Over 10 MB (10 MB plus one byte or more) | "This file is larger than 10 MB. Choose a smaller file." | AC2.1.3 |
| Pasted text empty | "Paste your listing text first." | AC2.1.4 |
| Pasted text 20,001 characters or more | "This is over 20,000 characters. Shorten it to 20,000 or fewer." | AC2.1.4 |

```
|  Your guide PDF                                                    |
|  Up to 25 pages and 10 MB.                                         |
|  +--------------------------------------------------------------+  |
|  |  long-guide.pdf  (3.1 MB)                                    |  |
|  |  [Choose a different file]   [Remove]                        |  |
|  +--------------------------------------------------------------+  |
|  (x) This PDF has more than 25 pages. Choose a shorter file, or    |
|      paste your listing text.                                      |
```

Some refusals can only be found after the file is uploaded (page count, password, corrupt content). They appear in the same place, after the upload state, and nothing is counted.

### S2-e. US box not ticked

```
| Where your property is                                             |
|  [ ] My property is in the United States                           |
|  (x) Tick this to continue                            [AC2.2.2]    |
```

"Read my guide" stays enabled. Pressing it with the box unticked sends nothing and moves focus to the box, which now carries "Tick this to continue" as its error [AC2.2.2]. When there are several problems, focus goes to the first one in reading order (source control first, then the box).

### S2-f. Uploading

```
|  [Read my guide  (spinner)]                        [Back]          |
|  Uploading your guide…                                [AC2.1.5]    |
```

The button keeps its label, shows a busy state and ignores a second press [AC2.1.5]. "Uploading your guide…" is shown under it and announced once. The source, file and box are not editable during the upload. On success S3 opens.

### S2-g. Upload failed or the connection dropped

```
| (x) Your guide didn't upload. Check your connection and try again. |
|  [Read my guide]                                   [Back]          |
```

Shown only after the page has re-checked that no import was created [AC2.1.6]; if one was created, S3 opens instead. Nothing is counted. The file stays chosen, so pressing "Read my guide" again retries.

### S2-h. Choose the file again (after "Try again")

```
| Import your guide                                             (h2) |
| (i) Choose your file again. We don't keep it.         [AC4.3.5]    |
|                                                                    |
| What do you have?                                                  |
|  (o) A PDF of my guide         ( ) Text from my listing            |
|  Your guide PDF                                                    |
|  +--------------------------------------------------------------+  |
|  |   Drop your PDF here, or  [Choose a file]   <- focus         |  |
|  +--------------------------------------------------------------+  |
```

The source type the host used is already chosen and focus is on the file control [AC4.3.5]. For pasted text, the text box takes focus.

### S2-i. Limit reached or importing paused while on this screen

```
| (!) Importing is paused for now. You can still write your guide    |
|     yourself.                                         [AC8.2.2]    |
|     You can import again on November 1.               (proposed)   |
|     [Start from scratch]                                           |
|  [Read my guide]  (not available)                  [Back]          |
```

If the limit is reached (for example from another tab) or imports pause while the host is on S2, the message appears beside "Read my guide", which stays focusable but does nothing and carries the reason as its description; only "Start from scratch" is offered [AC8.1.1, AC8.2.2]. For the limit, the S1-e wording is used.

---

## S3. Reading your guide

**Heading:** `h2` "Reading your guide".
**Landmarks:** inside `main`; no new landmark.
**Focus on arrival:** the `h2` [AC4.3.1].

### S3-a. Reading

```
+--------------------------------------------------------------------+
| Reading your guide                                            (h2) |
|                                                                    |
|  1. Finding codes and passwords                      Done  (check) |
|  2. Reading sections and details          In progress  (spinner)   |
|                                                                    |
|  This can take a minute or two. You can leave this page: your      |
|  import will be here when you come back to setup.     (proposed)   |
|                                                                    |
|  [Stop and delete]                                                 |
+--------------------------------------------------------------------+
```

- The step progress list (new component) shows "Finding codes and passwords" as done straight away, because detection finishes inside the upload [AC4.3.1, AC3.1.2]. Each step's state is written as a word ("Done", "In progress", "Not started"), not shown by colour or icon alone.
- When "Reading sections and details" finishes, that is announced once [AC4.3.1], and the next screen opens: S5-a when codes were found, otherwise S6.
- There is no percentage bar: the product does not know how far through a reading it is.
- "Stop and delete" opens dialog D2 [AC4.5.1].

### S3-b. Taking longer than 3 minutes

```
|  2. Reading sections and details          In progress  (spinner)   |
|                                                                    |
| (i) This is taking longer than usual. You can leave and come back. |
|                                                       [AC4.3.2]    |
```

Added after 3 minutes and announced once [AC4.3.2]. Focus does not move.

### S3-c. Connection lost while checking progress

```
| (!) We lost the connection. Trying again…             [AC4.3.4]    |
|  2. Reading sections and details          In progress              |
```

The page keeps trying and removes the notice when it reconnects; it stops checking once reading reaches a final state [AC4.3.4]. Focus does not move. The notice is announced once when it appears, not on each retry.

### S3-d. After a reload or a return during reading

Same as S3-a. When reading finishes and codes were found, S5-b (re-entry) opens rather than S5-a, because the codes held by the earlier page are gone [AC4.3.3].

---

## S4. We couldn't read this guide

**Heading:** `h2` "We couldn't read this guide" (from the wireframes).
**Landmarks:** inside `main`; no new landmark.
**Focus on arrival:** the `h2` [AC4.4.4].

### S4-a. Looks like a scan

```
+--------------------------------------------------------------------+
| We couldn't read this guide                                   (h2) |
|                                                                    |
| This PDF looks like a scan, so it has no text we can read.         |
|                                                       [AC4.4.1]    |
|                                                                    |
|  [Try another file]   [Paste listing text]   [Start from scratch]  |
+--------------------------------------------------------------------+
```

The AI service was not called and nothing is counted [AC4.4.1, AC8.1.2]. "Try another file" opens S2 with "A PDF of my guide" chosen and focus on the file control; "Paste listing text" opens S2 with "Text from my listing" chosen and focus on the text box **(proposed focus targets)**.

### S4-b. Almost nothing found

```
+--------------------------------------------------------------------+
| We couldn't read this guide                                   (h2) |
|                                                                    |
| We found almost nothing we could use in this guide.   [AC4.4.2]    |
| This still counted as one of your 5 imports this month.    [Q2]    |
|                                                                    |
|  [Try another file]   [Paste listing text]   [Start from scratch]  |
+--------------------------------------------------------------------+
```

Shown when the result has no section and no property detail, even if it has "Didn't fit anywhere" text [AC4.4.2]. The second line is the Q2 answer: the reading was paid for, so it counts, and the screen says so.

### S4-c. A failure on the product's side

```
+--------------------------------------------------------------------+
| We couldn't read this guide                                   (h2) |
|                                                                    |
| Something went wrong on our side. Your import wasn't counted.      |
|                                                       [AC4.4.3]    |
|                                                                    |
|  [Try again]                                 [Start from scratch]  |
+--------------------------------------------------------------------+
```

Also shown for the 10-minute timeout [AC4.6.2]. "Try again" follows AC4.3.5: reading re-runs (S3) when the import still holds the text read, otherwise S2-h.

**Phone (all S4 variants):** the message wraps; the buttons stack full width in the order shown.

**"Start from scratch" on S4:** when an import still exists (S4-b, S4-c), dialog D1 opens first; when none exists (S4-a), setup continues as from scratch straight away **(proposed)**.

---

## S5. Check codes and passwords

**Heading:** `h2` "Check codes and passwords". Each code is a group named by its type (for example "Door code").
**Landmarks:** inside `main`; no new landmark.
**Focus on arrival:** the `h2` [AC5.1.1].

### S5-a. First pass (codes held by this open page)

```
+--------------------------------------------------------------------+
| Check codes and passwords                                     (h2) |
|                                                                    |
| We found 3 things that look like codes or passwords and took them  |
| out before your guide was read. We may have missed some. Choose    |
| what happens to each.                                 (proposed)   |
|                                                                    |
| +-- Wi-Fi password ----------------------------------------------+ |
| | "...network BeachHouse, password ••••••••  ..."  [Show Wi-Fi   | |
| |                                                    password]   | |
| | What happens to this Wi-Fi password?                           | |
| |  ( ) Keep                                                      | |
| |      Goes into your Wi-Fi details.                (proposed)   | |
| |  ( ) Discard                                                   | |
| +----------------------------------------------------------------+ |
|                                                                    |
| +-- Door code ---------------------------------------------------+ |
| | "...the front door keypad code is ••••  ..."    [Show door     | |
| |                                                    code]       | |
| | What happens to this door code?                                | |
| |  ( ) Keep                                                      | |
| |      Goes back into "Getting in". Guests with your link will   | |
| |      see it.                                                   | |
| |  ( ) Discard                                                   | |
| +----------------------------------------------------------------+ |
|                                                                    |
| +-- Alarm code --------------------------------------------------+ |
| | "...alarm panel by the garage, code ••••  ..."  [Show alarm    | |
| |                                                    code]       | |
| | What happens to this alarm code?                               | |
| |  ( ) Keep                                                      | |
| |      Goes back into "Arrival". Guests with your link will see  | |
| |      it.                                                       | |
| |  ( ) Discard                                                   | |
| +----------------------------------------------------------------+ |
|                                                                    |
|  [Continue to review]                                              |
+--------------------------------------------------------------------+
```

- Each code is a group labelled with its type, with a few surrounding words taken from the text with codes removed, and the code hidden [AC5.1.1].
- A screen reader hears "hidden" where the code is, never the code. "Show door code" (or the type) is a toggle with a pressed state; after Show the code is readable when the host moves to it, but it is never announced on its own [AC5.1.2].
- Neither Keep nor Discard is chosen in advance [AC5.1.3].
- "Guests with your link will see it." is part of Keep's description for door and alarm codes, so it is seen and heard before the choice is made [AC5.1.5, FR6.3]. The section name in "Goes back into …" is the section the code's place was read into (SR1). When that place ended up under "Didn't fit anywhere", the description reads "Goes under "Didn't fit anywhere". Guests with your link will see it if you add it to a section." **(proposed)**.
- A code whose place the reading lost (SR2) shows, in place of the surrounding words, "We couldn't tell where this went" [SR2]; Keep's description then reads "Goes under "Didn't fit anywhere"." **(proposed)**.

### S5-a after Show

```
| +-- Door code ---------------------------------------------------+ |
| | "...the front door keypad code is 4821 ..."   [Show door code] | |
| |                                                (pressed)       | |
```

The button keeps its name "Show door code" and reports its pressed state [AC5.1.2]. Pressing it again hides the code.

### S5-a with an unanswered code

```
|  [Continue to review]                                              |
|                                                                    |
| +-- Alarm code --------------------------------------------------+ |
| | (x) Choose Keep or Discard                            [AC5.1.3]| |
| | What happens to this alarm code?                               | |
| |  ( ) Keep ...                                                  | |
| |  ( ) Discard                                                   | |
```

"Continue to review" stays enabled. Pressing it with a code unanswered moves focus to the first unanswered group with "Choose Keep or Discard" as its error [AC5.1.3].

### S5-b. Re-entry after a reload or a return (Q1)

```
+--------------------------------------------------------------------+
| Check codes and passwords                                     (h2) |
|                                                                    |
| (i) For your security we don't keep codes while you're away. Type  |
|     a code in if you want to keep it, or choose Discard.           |
|                                                       [AC5.2.1]    |
|                                                                    |
| +-- Wi-Fi password ----------------------------------------------+ |
| | "...network BeachHouse, password [removed] ..."                | |
| | What happens to this Wi-Fi password?                           | |
| |  ( ) Keep                                                      | |
| |  (o) Discard            <- your earlier choice, kept (Q1)      | |
| +----------------------------------------------------------------+ |
|                                                                    |
| +-- Door code ---------------------------------------------------+ |
| | "...the front door keypad code is [removed] ..."               | |
| | What happens to this door code?                                | |
| |  (o) Keep               <- your earlier choice                 | |
| |      Goes back into "Getting in". Guests with your link will   | |
| |      see it.                                                   | |
| |  ( ) Discard                                                   | |
| |                                                                | |
| |   Type the door code                              (proposed)   | |
| |   You chose to keep this. Type it again to keep it.(proposed)  | |
| |   [••••••••••••          ]   [Show typed door code]            | |
| +----------------------------------------------------------------+ |
|                                                                    |
| +-- Alarm code --------------------------------------------------+ |
| | "...alarm panel by the garage, code [removed] ..."             | |
| | What happens to this alarm code?                               | |
| |  ( ) Keep                                                      | |
| |  ( ) Discard            <- not answered before                 | |
| +----------------------------------------------------------------+ |
|                                                                    |
|  [Continue to review]                                              |
+--------------------------------------------------------------------+
```

- Each code shows its type and surrounding words without the code, under the AC5.2.1 notice [AC5.2.1]. There is nothing to Show, because the page no longer has the code; the surrounding words show "[removed]" where it was **(proposed: re-uses the Original text marker)**.
- **What survives (Q1):** a Discard choice is kept and shown chosen. A Keep choice is shown chosen, but its code must be typed again. A code never answered has neither chosen.
- Choosing Keep reveals the typed field. It is masked, has its own Show toggle, is not offered for autofill, accepts paste, and is never written to browser storage [AC5.2.2].
- A typed and kept code is treated as in S5-a; choosing Discard removes its chip from the review [AC5.2.3].
- Asking again is the security exception to WCAG 3.3.7 Redundant Entry [AC5.2.4].
- A Keep with nothing typed is allowed past "Continue to review": its chip stays a placeholder on the review until the code is typed or Discard is chosen (Q1; see S6-e).

### S5 phone

The groups stack; the Show toggle drops under the surrounding words; Keep and Discard stack, each row the full width as its target. Nothing scrolls sideways.

---

## S6. Check what we read

**Heading:** `h2` "Check what we read". `h3` for each group, in order: Arriving, Wi-Fi, House rules, Your contact, Guide sections, Didn't fit anywhere [AC6.1.1]. `h3` "Original text" inside the side panel.
**Landmarks:** the form in `main`; the Original text panel in an `aside` named "Original text".
**Focus on arrival:** the `h2` [AC6.1.1].

### S6-a. Desktop (768px and wider): form with the Original text side column

```
+---------------------------------------------------+------------------------------+
| Check what we read                           (h2) | aside: Original text         |
|                                                   |                              |
| Your changes are kept as your import. Nothing     | [v Original text]       (h3) |
| goes into your guide until you press Save to my   |                              |
| guide.                                 [AC6.1.2]  | Welcome to the Beach House!  |
| (!) Check the sections for any code or password   | The address is               |
|     you don't want guests to see. We may have     | ##12 Ocean Ave, Cannon       |
|     missed some.                     (proposed)   | Beach, OR##                  |
|                                                   | Check-in is from 4pm and     |
| Arriving                                     (h3) | check-out by 11am. The       |
|  Address                                          | front door keypad code is    |
|  Matching text highlighted in Original text       | [removed].                   |
|  [12 Ocean Ave, Cannon Beach, OR      ] <- focus  | Wi-Fi: BeachHouse, password  |
|  Check-in time     [16:00]                        | [removed].                   |
|  Check-out time    [11:00]                        | ...                          |
|                                                   |                              |
| Wi-Fi                                        (h3) | (## = highlighted passage    |
|  Network name      [BeachHouse         ]          |  for the focused field)      |
|  Password          [h7Lp-2291          ]          |                              |
|  Guests with the link can see this.               |                              |
|                                                   |                              |
| House rules                                  (h3) |                              |
|  Pets     ( ) Not stated (o) Allowed ( ) Not allowed                              |
|  Smoking  ( ) Not stated ( ) Allowed (o) Not allowed                              |
|  Parties  (o) Not stated ( ) Allowed ( ) Not allowed                              |
|                                                   |                              |
| Your contact                                 (h3) |                              |
|  Your name         [Dana Reyes         ]          |                              |
|  Your email        [dana@example.com   ]          |                              |
|                                                   |                              |
| Guide sections                               (h3) |                              |
|  Section 1 title   [Getting in         ]          |                              |
|  Includes a door code you chose to keep. Guests   |                              |
|  see it.                               [AC6.1.3]  |                              |
|  Section 1 text                                   |                              |
|  [The front door keypad code is [door code].   ]  |                              |
|  [Turn the handle up to lock.                  ]  |                              |
|  Codes in this section                            |                              |
|   [[ (check) Door code you chose to keep ]]       |                              |
|  [Remove section]                                 |                              |
|                                                   |                              |
|  Section 2 title   [Local tips         ]          |                              |
|  Section 2 text    [The bakery on 2nd ...]        |                              |
|  [Remove section]                                 |                              |
|                                                   |                              |
| Didn't fit anywhere                          (h3) |                              |
|  Things we read but couldn't match to a detail    |                              |
|  or section                            [AC6.3.1]  |                              |
|  Item 1 of 2                                      |                              |
|  [Parking passes are in the kitchen drawer.   ]   |                              |
|  [Add to a section]   [Leave out]                 |                              |
|  Item 2 of 2                                      |                              |
|  [Call Sam on 503-555-0142 for the hot tub.   ]   |                              |
|  [Add to a section]   [Leave out]                 |                              |
|                                                   |                              |
|  [Save to my guide]          [Delete this import] |                              |
+---------------------------------------------------+------------------------------+
```

- Groups follow the property details screen's order and every item is editable [AC6.1.1]. The house-rule choices reuse the property details screen's labels: "Not stated", "Allowed", "Not allowed"; an unmentioned rule stays "Not stated" [AC4.2.3].
- "Your contact" has name and email only, as on the property details screen; a contact phone the reading found goes under "Didn't fit anywhere" (item 2 above) [AC4.2.4].
- The side column starts open at this width **(proposed)**. Selecting a field highlights its passage in the panel without moving focus; while the panel is open the field's description says "Matching text highlighted in Original text"; nothing is announced while the panel is closed [AC6.2.2]. Removed codes show as "[removed]" [AC6.2.1].
- The Wi-Fi password field holds a kept password on this open page only; it is never saved into the import (FR7.6).
- There is no sticky Save bar, so nothing ever covers the focused field (WCAG 2.4.11).

### S6-a phone (under 768px): one column, Original text below the form

```
+-------------------------------+
| Check what we read       (h2) |
| Your changes are kept as your |
| import. Nothing goes into     |
| your guide until you press    |
| Save to my guide.             |
| (!) Check the sections ...    |
|                               |
| Arriving                 (h3) |
| Address                       |
| [12 Ocean Ave, Cannon Bea]    |
| [Show where this came from]   |
| Check-in time                 |
| [16:00]                       |
| [Show where this came from]   |
| ...                           |
| [Save to my guide]            |
| [Delete this import]          |
|                               |
| aside                         |
| [> Original text]        (h3) |
|   (collapsed)                 |
+-------------------------------+
```

After "Show where this came from" on Address:

```
| aside                         |
| [v Original text]        (h3) |
| Welcome to the Beach House!   |
| The address is                |
| ##12 Ocean Ave, Cannon##  <-  |
| ##Beach, OR##        focus    |
| [Back to Address]             |
| Check-in is from 4pm ...      |
```

Under 768px each field with a known source has "Show where this came from", which opens the panel, scrolls to and highlights the passage, and offers "Back to Address", which returns focus to the field; the panel starts collapsed [AC6.2.3, Q4]. Focus moves to the highlighted passage so "Back to Address" is the next stop. The page fits at 375px with the original text below the form [AC6.1.4, SR4].

### S6-b. No codes were found

```
| Your changes are kept as your import. Nothing goes into your guide |
| until you press Save to my guide.                                  |
| (i) We found no codes or passwords. We may have missed some, so    |
|     check the sections below.                         [AC5.1.6]    |
```

Replaces the warning line of S6-a; the code check was skipped [AC5.1.6].

### S6-c. Kept Wi-Fi password but no network name

```
| Wi-Fi                                                         (h3) |
|  Network name      [                    ]                          |
|  (x) Add the network name to keep this password       [AC5.1.4]    |
|  Password          [h7Lp-2291           ]                          |
```

Shown as the network field's message when the review opens [AC5.1.4]. Pressing "Save to my guide" while it is still empty moves focus to the field and does not save **(proposed)**.

### S6-d. A value the property already had

```
|  Check-in time     [16:00]                                         |
|  Currently: 15:00                                     [AC6.4.3]    |
```

When both the property and the review have a value, the reviewed value replaces it and "Currently: <existing value>" is shown under the field, as its description [AC6.4.3]. An empty imported field keeps the property's value, and the field shows that value's "Currently:" line with an empty box **(proposed)** [AC6.4.2].

### S6-e. Chips for kept codes

The section text shows the code's place as the bracketed type, for example "[door code]", and a chip row under the text lists each kept code (SR1). The chip is the control; the bracketed text is the place.

```
Kept, code held on this page:
|  Codes in this section                                             |
|   [[ (check) Door code you chose to keep ]]                        |

Left out by the host (chip pressed again, or "[door code]" deleted from the text):
|  Codes in this section                                             |
|   [[ Door code you chose to keep ]]                                |
|  (i) The door code will be left out.                  [AC6.4.9]    |

Placeholder after a reload, Keep chosen but not typed again (Q1):
|  Codes in this section                                             |
|   [[ Door code you chose to keep ]]                                |
|  (!) Not typed in yet, so it will be left out when you save.       |
|      [Type it in the code check]                      (proposed)   |
```

- Pressing a kept chip leaves the code out and shows "The door code will be left out." at that moment [AC6.4.9]; pressing it again keeps it **(proposed: reversible)**. Deleting any part of "[door code]" from the text has the same effect and removes the whole bracketed place at once, so a half-edited place cannot exist (SR1).
- After a reload the chip stays a placeholder until the code is typed in the code check or Discard is chosen there (Q1, AC5.2.3). "Type it in the code check" opens S5-b with focus on that code's group **(proposed)**.
- A section holding a kept code also says in text "Includes a door code you chose to keep. Guests see it." [AC6.1.3].

### S6-f. Didn't fit anywhere: adding an item to a section

Pressing "Add to a section" opens dialog D4. After the item is added, or after "Leave out", focus moves to the next item, or to the "Didn't fit anywhere" heading when none is left [AC6.3.1].

### S6-g. Saving

```
|  [Save to my guide  (spinner)]          [Delete this import]       |
|  Saving to your guide…                                (proposed)   |
```

The button keeps its label and ignores further presses; the status line is announced once. On success, setup moves to "Choose your recommended places" with focus on that step's heading [AC6.4.1]. A repeated save request returns the saved result [AC6.4.6].

### S6-h. Save failed

```
| (x) We couldn't save. Your changes are still here; try again.      |
|                                                       [AC6.4.7]    |
|  [Save to my guide]                     [Delete this import]       |
```

The banner sits directly above the buttons, so it is next in reading order after them; focus stays on "Save to my guide" **(proposed)**. The import stays [AC6.4.7].

### S6-i. Changed in another tab

```
| (!) This import changed in another tab.               [AC7.1.5]    |
|     [Load the latest version]                                      |
```

Shown at the top of the form when a change from this tab is refused because it was based on an older version. The page does not reload on its own; "Load the latest version" reloads the import and moves focus to the `h2` **(proposed focus)** [AC7.1.5]. The host's unsaved typing in this tab is lost only if they choose to load.

---

## Dialogs

Every dialog follows SR3: modal, named by its question (the dialog's `h2`), focus starts on the safe option, Escape chooses the safe option, focus returns to the button that opened it, the destructive option says what it does in its own text, and targets are at least 24×24px (the owner app's buttons are 44px). The safe option comes first in the dialog, so it is first in focus order. Phone: the panel anchors to the bottom of the screen, one column, buttons stacked full width with the safe option on top.

### D1. Start from scratch with an import waiting (US1.3)

```
+----------------------------------------------------+
| Start from scratch?                           (h2) |
|                                                    |
| Your import will be deleted.                       |
|                                                    |
|  [Keep my import]   [Delete and start from scratch]|
+----------------------------------------------------+
```

Copy: "Start from scratch? Your import will be deleted." with "Keep my import" and "Delete and start from scratch" [AC1.3.1]. "Keep my import" deletes nothing and returns to the opener [AC1.3.2]. Confirming deletes the import and setup continues as from scratch [AC1.3.3]. Opened from S1 and from S4-b / S4-c.

### D2. Stop reading (US4.5)

```
+----------------------------------------------------+
| Stop reading and delete this import?          (h2) |
|                                                    |
| Nothing is kept.                                   |
| This still counts as one of your 5 imports this    |
| month.            <- only once the AI service was  |
|                      called                        |
|                                                    |
|  [Keep reading]                 [Stop and delete]  |
+----------------------------------------------------+
```

Copy: "Stop reading and delete this import? Nothing is kept." with "Keep reading" and "Stop and delete"; when the AI service has already been called it adds "This still counts as one of your 5 imports this month." [AC4.5.1]. On confirm the import is deleted and the host returns to S1 with focus on its `h2` **(proposed landing)**; a reply arriving later shows nothing [AC4.5.2]. If reading finishes while the dialog is open, the dialog stays open and the finished state is shown only after "Keep reading" **(proposed)**.

### D3. Delete this import (US6.5, US1.2)

From S6:

```
+----------------------------------------------------+
| Delete this import?                           (h2) |
|                                                    |
| Everything we read is removed, and you go back to  |
| choosing how to start.                             |
|                                                    |
|  [Keep checking]                          [Delete] |
+----------------------------------------------------+
```

Copy: "Delete this import? Everything we read is removed, and you go back to choosing how to start." with "Keep checking" and "Delete" [AC6.5.1]. On Delete the import is removed and S1 opens with focus on its `h2`.

From the S1 notice (S1-b, S1-d), where the host is already on the start step:

```
+----------------------------------------------------+
| Delete this import?                           (h2) |
|                                                    |
| Everything we read is removed.        (proposed)   |
|                                                    |
|  [Keep my import]  (proposed)             [Delete] |
+----------------------------------------------------+
```

AC1.2.1 requires SR3 and SR5 here but gives no copy; "you go back to choosing how to start" and "Keep checking" would be wrong on the start step. After Delete, the notice disappears and focus moves to the S1 `h2`.

### D4. Add to a section (US6.3)

```
+----------------------------------------------------+
| Add this text to which section?   (proposed)  (h2) |
|                                                    |
| "Parking passes are in the kitchen drawer."        |
|                                                    |
| Sections                                           |
|  ( ) Getting in                                    |
|  ( ) Local tips                                    |
|                                                    |
|  [Cancel]                       [Add to section]   |
+----------------------------------------------------+
```

Not a confirmation of a destructive action, but it follows SR3's rules: Cancel is the safe option and is focused first; Escape cancels. The owner app has no drop-down list, so the section choice is a radio group inside the dialog. "Add to section" with no section chosen moves focus to the group with "Choose a section" **(proposed)**. The text is added to the end of the chosen section's text **(proposed)**. Focus then moves as S6-f says, not back to the opener, because the opener has gone [AC6.3.1].

---

## Departures from the wireframes

The mockups follow the stories where they differ from the approved wireframes (Q5, stories review R-05). Items 1 to 7 are the Q5 list; items 8 to 17 are further differences found while drawing these mockups, each traced to a story.

| # | Wireframe | Mockup | Source |
|---|---|---|---|
| 1 | S1 notice and S6 offer "Start again" | Dropped. "Start from scratch" stays beside the notice, behind dialog D1 | Q5; US1.3 |
| 2 | S5 Wi-Fi password has Keep pre-selected | Neither Keep nor Discard is chosen in advance on the first pass | Q5; AC5.1.3 |
| 3 | S6 group "Not placed" | "Didn't fit anywhere", with the line "Things we read but couldn't match to a detail or section" | Q5; AC6.3.1 |
| 4 | "Discard" for leftover text | "Leave out" ("Discard" now means only a code choice) | Q5; AC6.3.1 |
| 5 | S4 variants for size ("over 25 pages / 10 MB") and the monthly limit | Size refusals sit beside the control on S2 (S2-d); the limit and the pause are on the S1 card (S1-e, S1-f) and beside "Read my guide" (S2-i) | Q5; AC2.1.3, AC1.1.3, AC8.1.1 |
| 6 | No location question on S2 | "My property is in the United States" checkbox and the not-in-the-US line | Q5; AC2.2.2, AC2.2.3 |
| 7 | "Draft", "Delete draft" | "Import", "Delete this import" everywhere a host reads it | Q5; SR5 |
| 8 | S3 "Cancel" | "Stop and delete", behind dialog D2 | AC4.5.1 |
| 9 | S3 percentage bar | Step progress list with each step's state in words; no percentage, because the product cannot know one | AC4.3.1 |
| 10 | S5 "Continue to review (enabled once each has a choice)" | Always enabled; pressing it moves focus to the first unanswered code | AC5.1.3 |
| 11 | S6 lead line "Nothing is saved until you press Save" | "Your changes are kept as your import. Nothing goes into your guide until you press Save to my guide." plus the missed-codes warning | AC6.1.2 |
| 12 | S6 "[contains a code]" tag | The sentence "Includes a door code you chose to keep. Guests see it." and a chip for each kept code | AC6.1.3; SR1 |
| 13 | S6 "Highlighting also moves focus to the passage" | Highlighting never moves focus on desktop; on a phone "Show where this came from" moves focus on purpose and "Back to <field>" returns it | AC6.2.2, AC6.2.3 |
| 14 | S6 "Your contact: Name, Phone, Email" | Name and email only; a phone goes under "Didn't fit anywhere" | AC4.2.4 |
| 15 | S2 and S5 say codes "are found and taken out" | Best-effort wording: "We may miss some" | AC2.2.1, FR3.4 |
| 16 | S2 entry is the radio group; S3 entry is Cancel; S5 entry is the first radio group | Focus goes to each screen's heading (except S2-h, which focuses the file control) | AC2.1.1, AC4.3.1, AC5.1.1 |
| 17 | S1 prompt "How would you like to start your guide?" is body text | It becomes the step's `h2`, so focus can land on it | AC6.5.1 (return to the start step) |

## Assumptions & Open Questions

Each item is a decision made while drawing, for your approval at the gate, or a question for a later stage.

- **Refusal messages (S2-d) are proposed.** SR6 points to "the wireframe S2 table's text" for refusal messages the stories do not quote, but the wireframes have no such table. All eight messages are new wording written here. [assumption]
- **Other proposed copy.** The S1 notice lines (S1-b, S1-c, S1-d), the limit line with its date (S1-e), the paused-state date line (S1-f, S2-i), the "How we handle your guide" bullets (must match the published privacy policy, US9.1), the S2 text-box label and running count, the S3 lead line, the S5 lead line and Keep descriptions, the re-entry field label and hint, the S6 missed-codes warning, "Saving to your guide…", the placeholder-chip warning, D3's start-step variant and D4. [assumption]
- **The reset date shown is the UTC date.** For a US host, November 1 in UTC begins on the evening of October 31 local time; showing "November 1" is the simpler, slightly conservative reading. [assumption]
- **The not-in-the-US line is always shown (S2).** The product cannot know where the property is before the host says so, so AC2.2.3's "given my property is not in the US" is met by showing the line to everyone. [assumption]
- **Kept-code chip mechanics (S6-e).** A native text field cannot hold an indivisible chip, and only two new components are in scope (Q3). The mockups show the code's place as the bracketed type "[door code]" inside the text, which disappears as a whole if any part of it is edited, plus a Chip under the text that controls whether the code is kept. Functional design must confirm this can be built without a rich-text editor; if it cannot, the alternative is to keep the place fixed at the end of the sentence it came from. [assumption]
- **Removing a kept chip is reversible.** Pressing the chip again keeps the code. AC6.4.9 only requires the notice. [assumption]
- **An untyped Keep after a reload (Q1, S5-b, S6-e).** Continuing to review with Keep chosen and nothing typed is allowed; the chip stays a placeholder and is left out on Save, with a warning and a way back to the code check. The alternative, blocking "Continue to review" until the code is typed, contradicts Q1's "stays as a placeholder". [assumption]
- **Missing Wi-Fi network name blocks Save (S6-c).** AC5.1.4 says the field is marked "before Save" but not whether Save is refused. The mockups refuse it, so a kept password is never silently dropped. [assumption]
- **What happens to an "almost nothing" import (S4-b).** The stories do not say whether its "Didn't fit anywhere" text can still be reviewed. The mockups offer only the three actions, and "Start from scratch" deletes the import behind D1. Whether "Try another file" from S4-b deletes the old import automatically is for functional design. [open question]
- **Malicious or oversized PDFs (AC4.1.2) use the corrupt-file message on S2**, because extraction finishes inside the upload (AC3.1.2). AC4.1.2 says only "the failure message". [assumption]
- **Remove section on the review has no confirmation.** The stories give it none; it removes content from the import, not the guide. An announcement "Section removed." is proposed. [assumption]
- **Original text panel on desktop starts open.** AC6.2.3 sets only the phone default (collapsed). [assumption]
- **Group name "Wi-Fi" vs "Wifi".** The stories say "Wi-Fi"; the property details screen's legend says "Wifi". The mockups follow the stories; the two screens should match, which is a one-word change to the existing screen outside this intent. [open question]
- **Date format.** "October 14" is assumed to match the owner app's US audience; the existing app's date format should be reused if one exists. [open question]
- **Existing-value display when the imported field is empty (S6-d)** shows the "Currently:" line with an empty box, so the host can see what Save will keep. [assumption]
- **D2 when reading finishes behind it.** The dialog stays open; the next screen appears only after "Keep reading". [assumption]

## Review

**Verdict:** READY
**Reviewer:** aidlc-product-lead-agent
**Iteration:** 1

The mockups cover every story with a screen: S1 to S6, dialogs D1 to D4, and the empty, error, refusal, timeout, limit, paused, reload and two-tab states, with a phone layout wherever it differs. Quoted story copy matches the stories verbatim wherever compared. Q1 to Q5 are applied. The refusal-message gap is real (the wireframes hold no S2 refusal table, so SR6's pointer is empty); the mockups say so and mark all eight messages as proposed. One item contradicts the stories' wording and sits only in the assumptions; the rest are small gaps. None would make a later stage build the wrong thing.

### Findings

**R-01 (Major).** Location: S6-e "Chips for kept codes" and Assumptions ("Kept-code chip mechanics"); interaction-spec.md kept-code place.
Issue: SR1 says a section editor shows a kept code as one indivisible chip; the mockups put an editable bracketed "[door code]" in the section text plus a separate chip row, because a plain text field cannot hold an indivisible chip. This departure from SR1 is not in the Departures list.
Required action: Present it at the gate as an explicit departure from SR1, name the fallback (the place fixed at the end of its sentence), and record which one functional design must build.
Status: New

**R-02 (Minor).** Location: S5-b and S6-e; stories AC5.2.3, AC6.4.9.
Issue: Allowing Continue and Save with Keep chosen but no code typed follows Q1 but adds behaviour the stories lack; Save drops the code unless the host notices the warning.
Required action: Confirm at the gate that an untyped Keep may be saved; if so, state that the warning is read out when Save is pressed.
Status: New

**R-03 (Minor).** Location: S6-c; interaction-spec.md S6-c.
Issue: AC5.1.4 only marks the Wi-Fi network field; the mockups make Save refuse while the network name is empty, a behaviour change marked "(proposed)" only in passing.
Required action: List it at the gate as a behaviour change, or keep AC5.1.4's literal meaning and let Save proceed with the password left out and a notice.
Status: New

**R-04 (Minor).** Location: S4 note ("Start from scratch on S4").
Issue: S4-a goes straight to from scratch with no dialog on the grounds that no import exists, which no upstream document settles.
Required action: Mark it open for functional design: dialog D1 if any import record remains, none if not.
Status: New

**R-05 (Minor).** Location: S6 (no state for AC6.2.4); design-system-mapping.md Q3 note.
Issue: AC6.2.4 (unknown source) is not drawn in S6; and Q3's "two new components" holds only if four extensions to existing primitives and two feature compositions count as reuse.
Required action: Add a one-line S6 state for an unknown source; tell the human Q3 holds only if the extensions are accepted as reuse.
Status: New

**R-06 (Minor).** Location: Departures table and Assumptions & Open Questions.
Issue: There is no single list of behaviours that go beyond the stories, separate from new wording.
Required action: Add a "Where this goes beyond the stories" list, with R-01, R-02, R-03 and the reversible chip first.
Status: New
