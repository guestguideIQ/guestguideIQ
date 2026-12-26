# Code Summary: u1-import-api

Repository `guestguideiq-app` (`C:\Projects\guestguideIQ\guestguideiq-app`). Plan: `code-generation-plan.md` (approved, `Approve Plan`). Testing Contract: `custom`, scenario first, then implementation, then unit tests.

## Update 2026-12-24: rebased and pushed

This section is current where it differs from the Bolt sections below, which are kept as written in October.

- The three branches are pushed and rebased onto `main` at `720f7e8`. Tips: B1 `feature/guide-import-b1-trial` `19510b6`, B2 `feature/guide-import-b2-skeleton` `9f7d300`, B3 `feature/guide-import-b3-rest` `bb004d5`. No pull request is open for any of them. The commit ids in the Bolt sections are the ids before the rebase; the commit messages and order are unchanged.
- Only package files differ from the branches before the rebase (`package.json`, lockfiles, `infra/package.json`).
- The `infra/` audit finding (B2 deviation 19) is closed: `main` was fixed by guestguideiq-app pull request 74, and `npm audit --audit-level=high` passes in the root and in `infra/`. `docs/dependency-triage-policy.md` still lists it as open.
- Checks rerun on each branch after the rebase: install, audit, lint, type check, build, format, `infra/` build and synth pass. `infra/` tests: 15 on B2, 24 on B3, all passing. Full suite run alone: B1 1,086 passed; B2 1,315 passed and 1 failed; B3 1,511 passed (lines 92.51%).
- The B2 failure is the linear-time detection test, which is sensitive to load. It passed 6 of 6 when rerun by itself. The two commits that steady it (`720230a`, `3378086`) are on B3, not B2.
- The PostgreSQL tests (117 on B3) have still never run anywhere. CI runs them once a pull request is open.

## Reading trial results (2026-12-26)

This section is current where it differs from anything below, including every statement that the trial had not been run. It answers plan Step 8 in part: **the two public sample guides have not been run, and the BR11.2 pass bar has not been signed off.** The trial was run by hand from B3, on Claude Haiku 4.5 through the US inference profile, never in an automated check. The guides and results stay outside every repository.

### What was run

| Set | Runs | Last result |
|---|---|---|
| 6 made-up guides, one with instructions aimed at the AI service | 4 (three of them after fixes) | All read. 60 of 60 details right, no code in what was sent, the planted instructions not followed |
| Copies of 3 of the team's own guides (printed web pages), house pages only, with made-up names, contacts, addresses and passwords | 3 (the second on two of the three) | All read. 26 of 27 details right, no password in what was sent |

- **Time:** the longest made-up guide (36,532 characters) took 73 s, and the copies 15 to 36 s, against the 4-minute limit. The slowest call was 84 s, one that ended at the reply limit.
- **Reply size:** the longest guide used 11,374 of the 16,384 tokens allowed.
- **Cost:** about $0.81 in all ($0.61 made-up, $0.20 copies, including one extra call to see a refused reply), worked out from token counts at $1 in and $5 out per million. It is not a bill.
- **The one detail missed:** a host name that appears only in the sign-off. The line was kept among the unplaced items.

### What it found, and the repairs

Committed on B3 as `e943e2b` (made-up guides) and `7799d2d` (copies), both pushed to draft pull request guestguideiq-app 75.

| Found | Repair |
|---|---|
| A town was given as the address; smoking allowed only outside was read as allowed | Instructions, and a check in the reply parser for a place name on its own |
| Sentences, conditions and the guide's own headings were lost | Instructions: keep the full wording, keep the headings, leave nothing out |
| The longest guide overran the reply limit once the AI was asked for the position of every item | Positions of sections and unplaced items are found by our own code (`sourceLocator.ts`) |
| Page numbers, ranges, sizes and dates were taken for codes | `codeCatalogue.ts`. The Wi-Fi password in each original guide was still found, checked on this machine only |
| A whole reading was refused because the unplaced items came back as plain strings | The parser accepts both forms |
| A Wi-Fi password printed twice was written out as the smart-lock code | The parser removes it and the code is reported as not placed. An instruction was added too, but **did not stop it** in the last run; the parser is the control |
| The network name was copied in capitals from a heading | The parser prefers the guide's mixed-case spelling |
| The home's description and amenities were left out, while menus and map pins filled the unplaced items | Instructions |
| One of our own instructions came back as guide text | The parser drops it |

### A real detail that was sent

One real host name was left in a copy and sent to the AI service three times: in two trial runs and one extra call. The check on the copies looked only for names on the swap list, and this one was not on it. The guide's passwords, phone number, address and email had been replaced. The copy was corrected, and all three copies were then searched for any name, contact or signature, not only listed ones, before the last run. For later copies, use that wider search from the start.

### Checks

On this machine with `7799d2d`: 1,840 passed, 118 skipped (PostgreSQL), lines 93.33%, types, lint and formatting clean. The pull request's own checks on `7799d2d` had not been looked at when this was written.

### Known limits

- The copies hold text taken from the originals and printed again, so the originals' own page layout has not been tried through the product.
- **Decision needed before release:** all three originals are over the intake limits (29, 54 and 39 pages against 25; two over 10 MB; two over 45,000 characters). Either raise the limits or ask hosts for only the house pages.
- Small flaws left for the host to tidy: an odd "Smart lock code ." where the wrong code was removed, a repeated line among the unplaced items, and house rules sometimes grouped in one section.
- Claude Haiku 4.5 is past its earliest retirement date (2026-10-16). A change of model calls for the trial again.

## First PostgreSQL run, and what it found (2026-12-26)

This section is current where it differs from anything below, including every statement that the PostgreSQL tests and the image build had never run. Draft pull request guestguideiq-app 75 (B3 onto B2) ran them for the first time. On `1ade693`, 2 of 1,887 tests failed. Both showed faults in the product code; fixed in `3154414`.

| Fault | Repair |
|---|---|
| Settling a call for less than its worst case always failed (BR8.6). The month's spend was changed by an upsert whose insert half held the negative difference, and PostgreSQL applies the `>= 0` check to that row before it sees the conflict. The worst case would have stayed on the month's spend, so the cap would have been reached early | A settlement only updates the month's row, which its charge created (`adjustSpend`, `importUsage.ts`) |
| A deadlock on the counter's lock was never re-run (RL-7). The lock is a raw query, so Prisma reports `P2010` around PostgreSQL's `40P01`, not `P2034` | `isRetryableTransactionFailure` also accepts `P2010` around `40P01` or `40001` |

The settlement test also held a wrong expected value, put there by an earlier repair; corrected, and it now checks the month's spend too. The in-memory double has no such check on amounts, so it could not show the first fault.

Checks: every step of the pull request's checks passes on `3154414`, among them the PostgreSQL tests, the migrations and reading a PDF inside the runtime image. Locally: 1,772 passed, 118 skipped, lines 93.15%.

Official review: the human chose (2026-12-26) to reopen it by restarting the build phase from functional design, after the reading trial, so that the other units keep their design stages.

## Repairs after the second unofficial check (2026-12-25)

All the repairs in this and the four sections below are committed on B3 as `1ade693` and pushed. Where those sections say "uncommitted", that was true when they were written.

This section is current where it differs from anything below. A second independent check, limited to the detector, returned NOT-READY. The human had said "fix anything the check finds, then commit". No further independent check was run after these repairs. The official review is still needed.

| Finding | Repair |
|---|---|
| R-17 (Major) a label-word password stayed when a smiley or ":" followed: `Wifi password: wifipassword :)` | The ":" of a smiley gives no value. A label spelled in one word on its own label's line is read as both, even with ":" after it |
| R-18 (Major, an old miss) a room's number was taken and the code stayed: `The door code for room 204 is 4821` | A number that "is" or ":" gives on the same line, within three words of another one, is taken too. After "room", "unit", "apartment" and similar, only the second is |
| R-19 (Minor) a bullet on the next line made "passcode" a label | A bullet or dash counts as a separator only on the label's own line |
| R-20 (Minor) `Pass: down under` two lines below a heading was read as a verb | Not when ":" follows "Pass" |
| R-21 (Minor) the known limits were incomplete | Corrected below. `wifi key` alone on the line under `Wi-Fi password:` is now found |
| R-22 (Minor) flight and voucher codes, and "code of conduct", lost their number | Left alone, as "promo code" already was; also error, tax and dial codes |
| R-23 (Minor) two test gaps | The checks ignore punctuation, compare the exact list of codes shown, and cover the sentence limit |

Proof: rows and scenarios in `guide-import-redaction-regression.test.ts`. 34 failed before the repair. The two test gaps in R-23 were closed by rows that already passed.

Checks: full suite with coverage 1,769 passed, 118 skipped (PostgreSQL), lines 93.14%. Lint, type check, build, format and `npm audit --audit-level=high` pass. The random comparisons gave the same four code-like differences as before. Speed still grows about 2x per doubling. `infra/` was not changed after its last run (24 passed).

Known limit added: `Wifi key safe` and `Wifi key code`, with no ":", are read as "key safe" and "key code", so a password that is the word "safe" or "code" stays. The first detector took it.

## Repairs after the unofficial review (2026-12-25)

This section is current where it differs from anything below. Same uncommitted working tree on top of B3 (`bb004d5`). After review 3 the workflow would not accept another official review, so the human asked for an independent one outside it ("Run the review"). It returned NOT-READY, and the human answered "Fix them all". It is not the official review, which is still needed.

| Finding | Repair | Proof |
|---|---|---|
| R-13 (Major) a password made of label words stayed in the text: `Wifi password: wifipassword`, `internetkey`, `WifiKey!` | A value that spells a label is a label only when a ":", "=" or "is" shows that it gives a value. On its label's own line, with nothing after it that could be a password, it is only the value, and the next word is not taken in its place. In between it is read as both. The same holds for several words ("internet key", "my wifipassword"). `Network key = safe` is no longer read as "key safe" | `guide-import-redaction-regression.test.ts`: 16 such passwords after 8 leads with 10 endings, and rows for two labels in a row. They failed before the repair |
| R-15 (Minor) common wordings missed | Also found: "check-in code", "guest code", "deadbolt"; "code" alone when a door or alarm word follows the number in that sentence or the next (`Code: 4821 (front door)`); "the code to get in"; an arrow or bullet between a Wi-Fi label and its password | Same file, one row each |
| R-16 (Minor) "Pass through the garden" two lines below a Wi-Fi heading lost a word | There, "pass" before "through", "by", "the" and similar is a verb | Same file, in the texts that must stay as written |
| R-11 (Minor) old time wording | The trial report's last column is named from `TRIAL_TIME_LIMIT_MS` ("Within 4 min") | `readingTrial.ts` |
| R-14 (Minor) old test comment | The linear-time test's comment says 7 rounds and why | `codeCatalogue.test.ts` |

### Approved design value these repairs replace

| Where | Approved | Now |
|---|---|---|
| BR2.2 | "Code" alone counts after a door word | Also before one, when a number of 4 to 8 digits follows "code" in its sentence and the door or alarm word comes within 10 words, in that sentence or the next |

### Checks after the repairs

Full suite with coverage: 1,748 passed, 118 skipped (PostgreSQL, no database here), lines 93.05%. `infra/`: 24 passed, type check clean. Lint, type check, build and `npm audit --audit-level=high` pass; the files `format:check` covers pass with line endings ignored. Not run here: the PostgreSQL tests and the image build.

- 48,384 built texts with label words as passwords, old against new. About 1,000 still differ; a sample of about 40 was read, not all. They are the kinds under Known limits, or an ordinary word or time ("4pm") the first detector took by mistake.
- 80,000 random texts against the detector as it was before these repairs. The comparison found two faults in the repair itself, both fixed with a row (`Upstairs password, Wi-Fi password. zebrafox`; a label repeated on the next line). Four values that look like codes still differ, all in word sequences with three labels in a row that no guide would contain.
- Speed on hostile input still grows about 2x per doubling.

### Known limits added

Still **missed**, besides the list in the next section:

- A password of two or more label words with no ":" or "is" before it and more text after it: `Wifi password`, next line `wifi key for guests`. It reads the same as a label. The first detector took its first word.
- The same on its label's line when it starts with "network" and a dash follows: `Wi-Fi password is network passphrase - x`. The first detector took "network".
- A line that repeats the label, with the real password on the line after: `Wifi password: wifi password`, next line `zebrafox`. The first detector took "zebrafox".
- "Code" with no door or alarm word near it: `Code: 4821`, `Arrival code: 4821`.

So "never loses what the first one caught" holds for the tested wordings, not for the first three here or the one in the section above. Over-removal now also covers a number after "code" near a door word: `The code 2024 … The gate is open`.

No new application paths.

## Repairs after code review 3 (2026-12-25)

This section is current where it differs from anything below. Same uncommitted working tree on top of B3 (`bb004d5`). The human answered the third review's NOT-READY with "Request Changes".

| Finding | Repair | Proof |
|---|---|---|
| R-08 a second password label on the same line left the real password in | A password phrase never runs into a password keyword, a keyword that a value follows ("Password:", "pw is") is never itself the value, and a keyword inside a found value is read again as a keyword. "Network:", "SSID:" or "Name:" after a password heading is a label, not the password, when the password has its own label on that line or the next | `guide-import-redaction-regression.test.ts`: the review's seven texts, and 12,672 built texts (8 first labels, 11 fillers, 6 second labels, space or new line between, 4 endings, 3 passwords). The seven texts, and the built ones for every first label, failed before the repair |
| R-11 old time wording | The trial report's pass bar is built from `TRIAL_TIME_LIMIT_MS` (4 minutes); the runner's comment names `GATE_MIN_REMAINING_MS` instead of a number | `readingTrial.test.ts` |
| R-12 the list of misses was too short, and "never loses what the first one caught" was untrue | The statement below is corrected. Now also found: bold and table marks around a label or value; a remark in brackets with the password after it; several words in brackets; "WiFi access code", "WPA2 key", "network security key" and similar; "Keycode", "Padlock", and buzzer, intercom, lobby, lift, pool, shed, house, cabin, unit and room codes; a Wi-Fi heading two lines above the password; a second code in the next sentence ("If it fails, use 7391"); "Enter 4821 to turn it off" after a sentence about the alarm; "4821 is the code for the gate". The rest is under Known limits | Same file, one row for each kind |

### Approved design values these repairs replace

| Where | Approved | Now |
|---|---|---|
| BR2.4 | Generic password words count with a Wi-Fi word on the line or the line before | Also two lines before, when that line is a heading: at most two words, or naming a password too |
| BR2.2, BR2.3 | The value follows or precedes its keyword in the same sentence | Also a number of 4 to 8 digits that a later sentence says to "use", "enter", "type", "press", "punch" or "input", within 20 words of a door or alarm word |

### Checks after the repairs

Full suite with coverage: 1,696 passed, 118 skipped (PostgreSQL, no database here), lines 93.02%. `infra/`: 24 passed, type check clean. Lint, type check, build and `npm audit --audit-level=high` pass; `format:check` passes with line endings ignored. Not run here: the PostgreSQL tests and the image build.

- Old against new on random texts, 60,000 at a time. The door and alarm values left were read: addresses ("73915 Harbor (street"), apart from two faults that are now fixed and have a row ("network. Code …", "pass. Code …"). A third fault was found the same way and fixed: `Network: key safe. 4821#` was read as "network key" and the code stayed. For Wi-Fi, the values left are label and filler words, and in a few cases a word after an opening bracket that does not close before the next label.
- The first version of this repair made detection slower, and the linear-time test failed with coverage on. Keyword lookups are now kept per word: 200,000 hostile characters take about 0.2 s against the 5 s limit, at about 2x per doubling. The test's timed rounds went from 15 to 7 so that it fits the runner's 10 s under coverage; its limits (3x per doubling, 5 s) are unchanged.

### Known limits

Detection stays best effort (BR2.7). Each of these was run and is still **missed**:

- No ":" or "is" after a remark without brackets: `Wi-Fi password for guests zebrafox`.
- A password that is, or begins with, a common word: `Wifi password: the zebrafox`, `please`, `then …`.
- A second password: `Wifi password: zebrafox or kitefish`.
- No password word at all: `Wifi: SeaBreeze / tide6284`.
- A bracket with its own label between keyword and password: `Wi-Fi password (Guest network: SeaBreeze) zebrafox`.
- A table bar with no spaces: `Wifi password|zebrafox`.
- A password three or more lines below the only Wi-Fi word.
- Digits written as words: `Door code: four eight two one`.
- A code before a capitalised name and a street word, with no instruction: `the alarm code for guests 4821 Harbor Drive`.

Over-removal is accepted (BR2.6): `1500 watts` close after "alarm", a phone number of up to 8 digits after "use" near a door word, a network's name when the password has no label of its own. A guide whose password is the word "password" has that word replaced everywhere.

No new application paths.

## Repairs after code review 2 (2026-12-25)

This section is current where it differs from anything below, and the section above corrects it. The repairs are in the same uncommitted working tree on top of B3 (`bb004d5`). The human said "Fix all four" and accepted: a detector that never loses what the first one caught, an old-versus-new test, no try counted when the AI service refused or was down, and a 200 s alarm with a 240 s reading target.

| Finding | Repair | Proof |
|---|---|---|
| R-08 codes the first detector caught were left in | A number is an address only when one or two capitalised words and a street word follow it on the same line, never straight after the keyword, after "enter", "use" and the like, or written with `#` or `*`. An address is read past instead of ending the search. A Wi-Fi password's ":" or "is" is looked for on its own line only, and the word straight after the keyword is taken unless it opens a remark ("for guests", "(all lowercase)"). "Code" alone looks back over sentences for its door or alarm word | `guide-import-redaction-regression.test.ts` runs the first detector, frozen in `tests/fixtures/guide-import/firstCodeDetector.ts`, beside the current one on about 2,300 built sentences: every code goes, and nothing the first one found stays, on those sentences. Review 3 showed that this did not hold for two password labels on one line. 34 of its first 48 tests failed before the repair. A throwaway comparison on 480,000 random word sequences was read by hand (see Known limits) |
| R-09 missed spellings | Keywords match without regard to hyphens, spaces, plurals or word-processor dashes (`Wi‑Fi`, `Wi Fi`, `Doorcode`, `lock-box`, `Lockboxes`), with a slash (`Door/gate code`), and joined to the value (`code-4821`). Lists may use "/" and carry labels ("4821 (day), 7391 (night)") | Same file, one row each |
| R-10 outages used up a host's tries | A call the service answered with an error, or that never reached it, is settled at 0. The two caps count only attempts with a call that still carries a cost. A timeout, a lost connection or a failure inside the model may have been billed, so it keeps the worst case and counts | `guide-import-cost-bounds.test.ts`: four failed attempts during an outage, or while throttled, count nothing and the fifth works; a lost call counts. Error mapping in `bedrockGuideReader.test.ts` |
| R-11 alarm | Slow-reading alarm 150 → 200 s, target line 180 → 240 s, reading trial limit 180 → 240 s | `importMonitoring.test.ts`, `readingTrial.test.ts` |

### Approved design values these repairs replace

| Where | Approved | Now |
|---|---|---|
| NFR1.1, NFR1.12, NFR11.30, NFR11.35, RL section 4, OB-4, OB-6, BR11.2 | Reading target 180 s, alarm at 150 s | 240 s, 200 s. The real trial confirms or changes them |
| BR3.9, BR8.6, AC4.2.6 | A call that reported no usage keeps its worst-case charge; every throttled call counts towards the spend | True only when the call may have been billed. A refused or unsent call is charged before it is sent, as approved, then settled at 0 |
| BR2.2 | "Code" alone counts within five words of a door word | Within 20 words, across sentences, and for alarm words too; still five after "zip", "promo", "booking" and similar |
| BR2.5 | An address or a measure is not a code | Same, except straight after the keyword or after an instruction to enter it, where it is removed (BR2.6) |

### Checks after the repairs

Full suite with coverage: 1,645 passed, 118 skipped (PostgreSQL, no database here), lines 92.94%. `infra/`: 24 passed, type check clean. Lint, type check, build and `npm audit --audit-level=high` pass; `format:check` passes with line endings ignored. Not run here: the PostgreSQL tests and the image build. The linear-time test timed out once in a full run beside other checks; every hostile pattern was then measured at about 2x per doubling, and words that start no keyword are now skipped, which made ordinary text about four times faster.

### Known limits

- Detection stays best effort (BR2.7). Known misses: a Wi-Fi password with no word for it (`Wifi: SeaBreeze / tide6284`); a password that is itself a word such as "please" or "your"; a multi-word bracketed password followed by ":"; a code before two capitalised words and a street word without an instruction ("the alarm code for guests 4821 Harbor Drive").
- Deliberate differences from the first detector: it also removed clock times ("10pm"), addresses, and the first word of a remark ("for", "(night)"). Those stay now.
- Known over-removals: `room 204` after "entrance", `900 watts` after "combination", a one-word remark in brackets after "Wi-Fi password".
- An unbilled refusal is taken from the service's error status. If Amazon ever bills such a call, the product's own spend figure would be low by that call; the AWS budget alarm does not depend on it.

New application paths: `tests/bdd/guide-import-redaction-regression.test.ts`, `tests/fixtures/guide-import/firstCodeDetector.ts`.

## Repairs after code review 1 (2026-12-24)

This section is current where it differs from anything below and is not changed by the section above. The repairs are in the working tree on top of B3 (`bb004d5`), **not committed**. The human said "Fix them all" and accepted three choices: a higher reply limit, three paid attempts per import plus a monthly cap on failed paid attempts, and a limit of 10 starts or retries per account every 10 minutes.

| Finding | Repair | Proof |
|---|---|---|
| R-01 memory | Extraction runs in a child process (`pdfExtraction.ts`), not a worker thread: 192 MB V8 heap, and a cumulative 128 MB budget on typed arrays and buffers counted before each allocation (`extractionMemoryGuard.ts`). `DecompressionStream` and `WebAssembly` are removed there. The child gets a minimal environment (no secrets), asks Linux to be killed first under memory pressure, and its slot is released only after it has exited | Scenarios with textless streams of 200 and 400 MB: refused, server memory grows under 100 MB. Compiled child peak: 62 MB for a valid guide, 126 MB for the 400 MB bomb, 83 MB for a 10 MB file (Windows, Node 24) |
| R-02 codes | `codeCatalogue.ts` reads on past short numbers, joins digit groups, accepts lists, codes written before the door word, quoted, bracketed and multi-word passwords, and more keywords; `codeRedaction.ts` also removes every variant of a found value (without `#`, quotes or spaces) | 35 formats that must be removed and 14 sentences that must stay, in `guide-import-redaction.test.ts`; the linear-time test has four more hostile texts |
| R-03 dropped connection | One helper in `routes.ts` starts the reading once, from `onResponse` or the response's `close`, for start and retry | Two scenarios drop the socket after the commit. Both fail when the repair is taken out |
| R-04 spend | At most 3 charged attempts per import, and 10 failed charged attempts per account and month (`IMPORT_MONTHLY_FAILED_LIMIT_PER_ACCOUNT`), on the existing counter row under its lock. Start and retry both check it, so deleting and starting again meets the same cap. Refused as `IMPORT_LIMIT_REACHED` with a `details` reason. New additive migration `20261224000000_import_failed_paid_attempts` | `guide-import-cost-bounds.test.ts`; `importLocking.pg.test.ts` gained a case (not run here) |
| R-05 long guides | Reply limit 4,096 → 16,384 tokens; accepted redacted text 80,000 → 45,000 characters, refused above that as `TEXT_TOO_LONG` before any charge; call limit 120 → 240 s; send gate 150 → 270 s | A test ties the two limits together. Whether the model really answers a long guide in full is **not proven**: the reading trial needs a made-up guide near 37,500 characters |
| R-06 alarm | An internal error that ends a reading now emits `readingFinished` | Runner unit test |
| R-07 runtime | Image on `node:24-bookworm-slim`, the major CI uses; `engines` `>=24`; a blocking CI step builds the runtime image and reads a normal PDF and a 200 MB memory bomb inside it (`--memory 512m`, no network) | The script passes here on the compiled code. **The image itself has not been built**: there is no Docker on this computer |
| Limiter (B3 deviation 5) | `rateLimitByKey` on the account for `POST /import` and `POST /import/retry` only, after authentication and ownership and before the body: 10, then one a minute. B3 deviation 5 and its open item are closed | `guide-import-cost-bounds.test.ts` |

### Approved design values these repairs replace

The design documents were reviewed and approved, so they are left as approved; this table is the correction.

| Where | Approved | Now |
|---|---|---|
| BR1.6, NFR2.3, NFR10.4, SD-4, TS-3, PD-1, `logical-components.md` | `worker_threads` worker, 256 MB heap limit, said to contain a hostile file | Child process, 192 MB heap plus 128 MB of buffers. The 256 MB heap limit never covered buffers, so the containment claim was false |
| BR2.2, BR2.3, BR2.4 | Value within three words of a keyword; a fixed keyword list | Also up to 12 words later in the same sentence when the words name a code, before the door word, in groups and lists; more keywords. BR2.5, BR2.6 and BR2.8 keep their meaning |
| BR3.10, BR4.8, NFR1.3, RL-2, SC-3, contract C3 `perCall` | 120 s a call; nothing sent with under 150 s left | 240 s; 270 s |
| NFR1.8, DR-T2, contract C3 `inputCeiling` | 80,000 characters | 45,000 |
| NFR1.9, PD-6, contract C3 `maxTokens` | 4,096 | 16,384 |
| NFR5.6 | 0.0485 USD worst case a call, 0.145 an attempt | 0.098 USD a call, 0.294 an attempt of 3 calls (assumed prices) |
| NFR5.7, SC-8 | 440 worst-case calls 21.33 USD; pause after about 412 | 440 calls 43 USD; pause after about 204. Overshoot by readings already running with every slot full at 6 tasks: about 3.5 USD (was 1.75). A call's estimate drops to its real cost when it reports usage |
| BR8.4 | A failed attempt gives its count back, with no other limit | Same, and it is tallied if it was charged; caps above |
| T8, SD-15 | About 80 accounts to reach the pause | Built as reviewed it was 1 account. Now an account can cause at most 15 charged attempts a month (5 counted, 10 failed), so at worst-case price and one call each about 14 accounts, and about 5 if every attempt also uses its 3 calls. The global pause is still an accepted risk, larger than the one first accepted |
| SD-2, BR6.11 | "The existing limiter still runs on import routes" | It did not. It does now, on start and retry, per task |

### Checks after the repairs

`npm run test:coverage` run alone: 1,543 passed, 118 skipped (the PostgreSQL tests), lines 92.26%. `infra/`: 24 passed, build clean. Lint, type check and build clean; `npm audit --audit-level=high` passes. `format:check` fails on this Windows checkout only because Git writes CRLF; with line endings ignored every file passes, and CI checks out LF.

### Known limits

- Detection: code review 2 showed that the repair of R-02 had lost phrasings the first detector caught, so the list given here was wrong. See "Known limits" above. A password for something that is not Wi-Fi is left, as BR2.4 says.
- The limiter counts in each task's memory, so with several tasks the real allowance is higher. The database caps do not depend on it.
- The reading trial runs from B1, which has neither the new detection nor the new limits. **Run it from this code instead**, or it will test limits that no longer ship.
- `admin-api/Dockerfile` is still on Node 20, outside this unit.

New application paths: `src/guide-import/extractionMemoryGuard.ts`, `prisma/migrations/20261224000000_import_failed_paid_attempts/migration.sql`, `scripts/check-pdf-extraction.mjs`, `tests/bdd/guide-import-cost-bounds.test.ts`, `tests/fixtures/guide-import/writeImageCheckFixtures.ts`, `tests/unit/guide-import/extractionMemoryGuard.test.ts`. Newly modified: `Dockerfile`, `src/ratelimit/memoryStore.ts`.

## Bolt B1

Reading trial and the modules it uses: plan Steps 1 to 7. Step 8 (the real trial run) is yours and needs P1 to P4; Step 9 (the pull request) is not opened yet. Nothing in B1 called the real model.

**Branch:** `feature/guide-import-b1-trial`, cut from `main` at `80ca393` after `git pull --ff-only` (already up to date). Not pushed.

**Commits** (small, single-concern):

| Commit | Plan step | What |
|---|---|---|
| `5d84791` | 1 | Vitest excludes `.claude/**`; `src/guide-import/**` gets lines 80 / branches 70 beside the unchanged global lines 80 |
| `756d824` | 2 | Dependencies at exact versions, type-aware lint override, linear-time regexp rules, `src/` barred from importing the trial; dependency triage policy |
| `7a54e89` | 3 | Code removal, the detection catalogue, the shared link and contact list |
| `c27c4a7` | 4 | Intake limits, the extraction launcher and the extraction worker |
| `0186569` | 5 | The GuideReader port, the Null transport, the fake, the prompt and the one output parser |
| `48c7f08` | 6 | The Bedrock transport and reader selection by configuration |
| `d99b724` | 7 | The hand-run reading trial script |

### What was built

- **Code removal** (`codeRedaction.ts`, `codeCatalogue.ts`, `valueMatcher.ts`). Token brackets in source text become plain brackets (BR2.10). The catalogue finds door codes, alarm codes and Wi-Fi passwords after their keywords in one left-to-right pass over word tokens (BR2.2 to BR2.6). Every further occurrence of every found value, in any case and inside longer words, is replaced as well (BR2.8), using one Aho-Corasick pass that repeats until nothing is left uncovered, so detection stays linear with thousands of values. Tokens are `⟦code:n⟧`, numbered in text order (BR2.9). Each token carries up to five words either side from the redacted text, at most 160 characters (BR2.11). Values are cut to 120 characters in what is returned (BR2.13). The result is the branded `RedactedText`; the module checks its own output again (no value left, no stray bracket) before branding it. `reviveRedactedText` re-checks text that crossed the worker boundary. The result carries the codes found and nothing that claims completeness (BR2.7).
- **Links and contacts** (`contactPatterns.ts`): the url, email and phone list of SD-6, tested per word with anchored patterns and by a single character scan for phones. Shared with U3.
- **Intake limits** (`intakeLimits.ts`): every limit in one place (10,485,760 bytes, `%PDF-`, empty before type, 25 pages, 100 characters per page, 1 to 20,000 pasted characters, DR-T1 200,000 extracted characters, DR-T2 80,000 characters to the model, the worker bounds of PD-1).
- **PDF extraction** (`pdfExtraction.ts`, `pdfExtractionWorker.ts`). One short-lived worker per file, at most two per task, 256 MB heap, time limit min(20 s, intake time left − 1 s), `BUSY` with no worker when under 2 s remain, including while waiting for a slot. The file's buffer is transferred to the worker (a shared slice is copied first). Inside the worker PDF.js (legacy build) runs with eval, fonts, XFA and network fetches off; encrypted, over-25-page, scripted, attachment-carrying, XFA, corrupt, over-long and scanned files are refused in SD-4's order; code removal runs in the worker, so unredacted text never reaches the request loop (NFR10.12). The reply is a closed union and the parent re-checks it; anything malformed is `IMPORT_FILE_UNREADABLE`. PDF.js console output inside the worker is silenced (BR9.2).
- **GuideReader port** (`guideReader.ts`, `readingPrompt.ts`). `read(text: RedactedText, attemptId, signal)` never throws for a model or network failure; it returns the parsed reading or a content-free code with the usage of every call. Throttling is retried at most twice with the RL-1 back-off, a call is abandoned at 120 s, and no retry starts if it would end past the 10-minute reading limit. The Null transport is the default and sends nothing. The request is fixed instructions in `system`, the redacted text as the only user content, temperature 0, 4,096 output tokens, no tools.
- **The one parser** (`readingResultParser.ts`): stop-reason mapping (BR3.3), one Ajv instance, details field by field with nothing guessed (BR3.4), sections and unplaced items with new identifiers (BR3.5), contact phones to unplaced (BR3.6), the Wi-Fi password token only if sent (BR3.7), sources only in range and for existing items (BR3.8), token accounting in reading order (BR2.14), and content-free contact counts by kind and in-source (NFR12.18).
- **Bedrock transport** (`bedrockGuideReader.ts`): Converse, no streaming, SDK `maxAttempts: 1`, request timeout 120 s, us-east-1, the profile id as `modelId`; SDK errors mapped by name to `THROTTLED`, `TIMEOUT` or `UNAVAILABLE`, their messages never read. `selectReaderTransport` picks Null unless `GUIDE_READER=bedrock` and `BEDROCK_INFERENCE_PROFILE_ID` are both set; `config.ts` validates both.
- **Fake** (`tests/doubles/fakeGuideReader.ts`): records every request exactly; replies good, empty, truncated, off-schema, refusal, tool call, slow (until aborted), throttled, unavailable, or a raw response, shaped like Converse responses so the product's parser reads them.
- **Reading trial** (`scripts/reading-trial/runReadingTrial.ts`, pure pieces in `readingTrial.ts`). Runs the product's own intake and reader on each guide with the operator's credentials, writes per-guide results and `trial-report.md` to `--out` only, refuses any guides or output folder inside a git working tree, prints only numbers, codes and timings. Run instructions: `unit-test-instructions.md` section 8.

### Test results

All on Node 24.16 (Windows). No AWS credentials were used by any test; the real model was never called.

| Check | Result |
|---|---|
| Runner readiness (Step 1) | `chatProvider.test.ts` 1 passed; `bdd/onboarding.test.ts` 3 passed |
| B1 scenarios (`tests/bdd/guide-import-`) | 3 files, 27 passed: redaction 4, extraction 11 (real worker threads), reader 12 |
| B1 unit tests (`tests/unit/guide-import/`, `readingTrial.test.ts`, `config.test.ts`) | 12 files, 182 passed |
| B1 scoped run with coverage | 15 files, 209 passed |
| `src/guide-import/**` coverage | lines 95.21%, branches 90.41% (floor 80 / 70) |
| Full suite, `npm run test:coverage` | 95 files passed, 9 skipped; 1,086 passed, 101 skipped (the `*.pg` tests, no `DATABASE_URL`); no threshold failure; all files lines 90.64% (baseline before B1: 81 files, 883 passed, lines 89.13%) |
| `npm run lint` | 0 errors, 0 warnings |
| `npm run typecheck` | clean, including the `@ts-expect-error` that proves a plain string is refused by the port |
| `npm run build` | clean; the built worker was also run once with plain `node` on a made-up PDF |
| `npm audit --audit-level=high` | 0 vulnerabilities |
| `npm run format:check` | only CRLF line endings from the Windows checkout (`core.autocrlf=true`), including untouched files; `prettier --check --end-of-line auto` over the same globs passes |

Per file (lines / branches): `bedrockGuideReader` 100 / 100, `codeCatalogue` 99.05 / 95.45, `codeRedaction` 96.49 / 67.85, `contactPatterns` 100 / 98.07, `guideReader` 97.77 / 95.65, `intakeLimits` 100 / 100, `pdfExtraction` 100 / 91.22, `pdfExtractionWorker` 69.38 / 76.47, `readingPrompt` 100 / 100, `readingResultParser` 100 / 98.14, `valueMatcher` 100 / 86.66. The worker's uncovered lines are its thread entry and `blockNativeCanvas`, which run only inside a real worker thread, where v8 coverage is not collected; the same code is exercised by the extraction scenario. `codeRedaction`'s lower branch figure is in the context-trimming fallbacks. The directory floor binds on the whole directory and is met; no threshold, include or exclude was changed to reach it.

The linear-time test (PD-3) passes: on the adversarial family at 25,000 / 50,000 / 100,000 / 200,000 characters a manual timing gave 20 / 18 / 33 / 73 ms.

### Deviations from the plan, and why

1. **Branch name.** The plan names `feat/guide-import-b1-reading-trial`; the dispatch named `feature/guide-import-b1-trial`, which was used. Rename before the pull request if you prefer the plan's name.
2. **`pdfjs-dist` 5.4.624, not the latest.** GHSA-hq66-cqwq-w95j (arbitrary JavaScript on opening a malicious PDF) affects 5.6.83 to 6.2.107, and the fixed releases need Node 22.13 or later, while the production image is `node:20-slim`. 5.4.624 is outside the affected range and above TS-2's 4.2.67 floor; `npm audit` is clean. Recorded with an owner and the follow-up (move the image to Node 22 or 24, then to a 6.x release) in `docs/dependency-triage-policy.md`, which did not exist and was created.
3. **The native canvas addon is blocked in the extraction worker.** PDF.js loads the optional `@napi-rs/canvas` on import. With it loaded, terminating a worker crashed the Vitest process (Windows access violation, `0xC0000005`) in three of three runs. The worker now blocks that one module from resolving (`blockNativeCanvas`, a wrapper on this thread's CommonJS resolver) and supplies inert `DOMMatrix`, `Path2D` and `ImageData` stand-ins, which PDF.js needs only to render. Three further runs were stable, and extraction was checked with the package uninstalled. This also meets TS-2's "no native binary" intent. Whether the image also uses `npm ci --omit=optional` is left to Step 23.
4. **Retry and parsing sit in `guideReader.ts`, not inside the Bedrock adapter.** The plan put "explicit retry of at most two throttles" in `bedrockGuideReader.ts`. The adapter is now a transport that sends one request and returns the raw reply; the port wrapper retries and parses. This is what lets the Step 5 scenario's "throttled twice then good" and "throttled three times" cases run the product's own retry code through the fake. The adapter keeps `maxAttempts: 1`, the abort, the error mapping and the `unknown` return.
5. **`src/wiring.ts` is not changed in B1.** Nothing in the running service uses the reader until B2 adds the routes, so building the client in `wiring.ts` now would create an unused object. `config.ts` parses and validates `GUIDE_READER` and `BEDROCK_INFERENCE_PROFILE_ID`, and `selectReaderTransport` (unit-tested) is what B2 calls from `wiring.ts`.
6. **`@fastify/multipart` and `@aws-sdk/client-bedrock` not added yet.** Step 2 lists them; nothing in B1 uses them, and an unused dependency only widens the audited surface. They arrive with the steps that use them (Steps 18 and 23).
7. **Files added beyond the plan's list:** `src/guide-import/valueMatcher.ts` (the linear multi-value search behind BR2.8), `src/guide-import/pdfjsWorkerModule.d.ts` (PDF.js ships no types for its worker module), `scripts/reading-trial/readingTrial.ts` (the trial's pure pieces, so they can be tested without running the entry), `tests/unit/guide-import/contactPatterns.test.ts`, `guideReader.test.ts` and `pdfExtractionWorker.test.ts` (the worker's extraction function run in-thread so its branches are measured), and `docs/dependency-triage-policy.md`.
8. **Scenario-first evidence for Step 3.** The redaction scenario was written before the implementation but was not run before it, so no failing run was recorded for Step 3. For Steps 4 and 5 the scenario was run first and failed for the expected reason (module not found) before any implementation existed.
9. **Interpretations recorded in code** (all in `codeCatalogue.ts`, for your review at the gate):
   - A run shorter than 3 characters after a door or alarm keyword is not a code ("the back door is 2 steps away"), and a Wi-Fi password shorter than 4 characters is not one ("password is on the fridge"). Replacing such short runs would remove every matching character run in the guide (BR2.8). Longer runs than the rule's bounds are still removed (BR2.6, BR2.13).
   - "Within three words" for digit codes may cross a line break ("Door code:" then "4821" on the next line), the when-in-doubt reading. The generic word "code" counts as a door keyword only after a door word on the same line.
   - A Wi-Fi password run is read up to 256 characters, so every keyword's scan is bounded.
   - The parser tolerates exactly one surrounding ```` ```json ```` fence around the single JSON object; any other surrounding text is `OFF_SCHEMA`.
   - An outer abort of the whole read (stop or shutdown) ends it as `TIMEOUT`.
10. **Empty file in the extraction scenario.** An empty file is refused by `checkPdfBytes` before extraction is ever asked for (BR1.3), so it is tested in `intakeLimits.test.ts`, not in the extraction scenario. The upload-route cases (wrong type, type and content that disagree, one byte over) arrive with the multipart route in Step 23.

### Open for you

- P0: the four working copies under `guestguideiq-app/.claude/worktrees/` were not touched; Vitest now ignores them.
- Step 8: run the trial (P1 to P4 first), using `unit-test-instructions.md` section 8.
- Step 9: open the B1 pull request after the trial; the branch is local only.
- Follow-up recorded in the triage policy: production image to Node 22 or 24, then `pdfjs-dist` 6.x.

### Application paths created or modified (`guestguideiq-app`)

Created: `src/guide-import/bedrockGuideReader.ts`, `codeCatalogue.ts`, `codeRedaction.ts`, `contactPatterns.ts`, `guideReader.ts`, `intakeLimits.ts`, `pdfExtraction.ts`, `pdfExtractionWorker.ts`, `pdfjsWorkerModule.d.ts`, `readingPrompt.ts`, `readingResultParser.ts`, `valueMatcher.ts`; `scripts/reading-trial/readingTrial.ts`, `runReadingTrial.ts`; `docs/dependency-triage-policy.md`; `tests/bdd/guide-import-redaction.test.ts`, `guide-import-extraction.test.ts`, `guide-import-reader.test.ts`; `tests/doubles/fakeGuideReader.ts`; `tests/fixtures/guide-import/makePdfFixtures.ts`; `tests/unit/guide-import/bedrockGuideReader.test.ts`, `codeCatalogue.test.ts`, `codeRedaction.test.ts`, `contactPatterns.test.ts`, `guideReader.test.ts`, `intakeLimits.test.ts`, `pdfExtraction.test.ts`, `pdfExtractionWorker.test.ts`, `readingResultParser.test.ts`, `redactedTextType.test.ts`; `tests/unit/readingTrial.test.ts`.

Modified: `.eslintrc.cjs`, `.gitignore`, `package.json`, `package-lock.json`, `tsconfig.json`, `vitest.config.ts`, `src/config.ts`, `tests/unit/config.test.ts`.

## Bolt B2

Walking skeleton, backend half: plan Steps 10 to 15 and 17 to 21. Step 16 (the one real model call, made by hand after B2 is merged and deployed) and Step 22 (the pull request) are yours and are not done. No test called the real model, and no AWS credentials were used by any check.

**Branch:** `feature/guide-import-b2-skeleton`, cut from `feature/guide-import-b1-trial` at `d99b724`, because B1 is not merged (2026-10-11 correction). Not pushed; no pull request opened.

**Merge order:**

1. A separate pull request cut from `main` that clears the pre-existing `infra/` audit finding (deviation 19). It needs your go-ahead; B2's CI cannot go green without it.
2. B1 (`feature/guide-import-b1-trial`), after your trial judgement (Step 8), squash-merged.
3. B2 (this branch), rebased onto `main` after B1's squash, then squash-merged.
4. Backend before frontend: B2 merges before U3's B5 pull request, and B3 before B6.

**Commits** (small, single-concern):

| Commit | Plan step | What |
|---|---|---|
| `a3dc614` | 10 | Five import tables and `GuideContent.firstPublishedAt` in one additive migration, with the hand-written CHECK constraints; the schema test for real Postgres |
| `cc97917` | 11 (removal) | `importFromPdf` and `POST .../onboarding/content-source/pdf` removed; onboarding `applyImport` added; guide and onboarding repositories take a transaction handle; guide row created and locked `FOR UPDATE` |
| `8484d46` | 11 | The import plugin and the pasted-text start; store, usage, unit of work, B2 reading runner, in-memory doubles |
| `4877f92` | 12 | `GET /import/contents` and `PATCH /import` with the whole-review validation |
| `5a77b1b` | 13 | `POST /import/save` as one transaction |
| `26e442a` | 14 | The typed import logger, the redaction second layer, the canary scenario |
| `9f0af88` | 15 | Content-free EMF metrics |
| `fa14358` | 17, 18 | The settings-check script, its Region list and the daily workflow |
| `c35688e` | 19, 20 | Bedrock grant, alarm-topic key, check role, assertion tests; `ci.yml` (infra tests and audit, Semgrep pin, settings check before and after rollout) |
| `67b7600` | 21 | The smoke test's import check |
| `4769e51` | 20 (record) | Semgrep pin and the open `infra/` audit finding in the triage policy |

### What was built

- **Schema** (`prisma/schema.prisma`, `prisma/migrations/20261019000000_guide_import/migration.sql`). `property_imports` (one per property, cascades from property, account and usage record), `import_usage_records` (property and import ids are plain values, so the record outlives both; cascades from the account only), `model_call_charges`, `account_import_months`, `monthly_import_spend`, and nullable `guide_content.firstPublishedAt`. The SQL was generated with `prisma migrate diff` from the previous schema, then the CHECKs Prisma cannot express were added by hand: `failed` if and only if a failure code, attempt and version from 1, `YYYY-MM` month keys, non-negative amounts, at most 5 counted a month, call index 1 to 3. Additive only (RL-13).
- **The import plugin** (`routes.ts`), registered under `/v1/properties/:propertyId/import`: `authenticate` and `requireOwnership` in `onRequest` at plugin level, before any body is read (SD-1); every inherited content-type parser removed and JSON registered again at 65,536 bytes, so every other type answers 415 and no route-level `bodyLimit` exists (R-07, R-08); the start route in its own nested scope, ready for B3's multipart parser; its own error handler, which maps every `FST_ERR_CTP_*` and JSON failure to fixed bodies and logs only a status and a code; `Cache-Control: no-store` and `Pragma: no-cache` on every response; the reading started in `onResponse`, after the response is sent (BR4.2). Routes: `POST /`, `GET /`, `GET /contents`, `PATCH /`, `POST /save`.
- **Errors** (`src/lib/errors.ts` `ImportError` and `ImportStateConflictError`; `importErrors.ts` the one mapping): the fourteen C1 codes with fixed, content-free messages; a JSON body over 64 KB is `413 VALIDATION_ERROR` (`details: [{ field: 'body', reason: 'too large' }]`), an unaccepted content type `415 VALIDATION_ERROR`, malformed JSON `400 VALIDATION_ERROR`; anything unexpected `500 INTERNAL_ERROR`. No message from Fastify, Prisma, a parser or the AI client ever reaches a body or a log.
- **Start** (`importIntake.ts`), in the order of BR1.12: onboarding at `content_source` (else `409 CONFLICT`); an existing import answers `200 created: false` with `codesFound: []`; the strict text body (`inUnitedStates` first, then the text, `IMPORT_TEXT_EMPTY` / `IMPORT_TEXT_TOO_LONG` at 20,001); code removal; the 30-second deadline; one transaction that creates the usage record and the import, and on the one-per-property key rolls back and answers as an existing import. `201` carries `codesFound`, the only response with code values.
- **Store, usage, unit of work** (`importStore.ts`, `importUsage.ts`, `importUnitOfWork.ts`). Every write after creation is conditional and reports whether it matched (BR6.3). The unit of work runs one Prisma interactive transaction with 5 s / 15 s limits and re-runs once on `P2034` (RL-3, RL-7), building every store from the handle with the same factories as the global client (BR7.2).
- **B2 reading runner** (`importReadingRunner.ts`): reads the import, records the AI-request time by a conditional update (B2 form of BR4.4), reads through the B1 port, classifies `ready` / `almost_nothing` / `failed` (BR4.5) and writes the result and the usage outcome in one transaction conditional on the same attempt (BR4.6); a stale attempt writes nothing; an internal error ends the attempt `failed` / `failed_product`. `drain()` lets tests wait without timers.
- **Status, contents and edit** (`importReview.ts`, `importViews.ts`, `reviewValidation.ts`). Contents only when `ready` or `almost_nothing`, edit only when `ready` (`IMPORT_STATE_CONFLICT` with the status in details otherwise). The edit replaces the whole review through one conditional update on (id, `ready`, version); a zero-row write re-reads to choose `IMPORT_NOT_FOUND`, `IMPORT_STATE_CONFLICT` or `IMPORT_VERSION_STALE`. Validation refuses unknown properties at any depth (so no `wifiPassword` field), bad times, empty or over-200 titles, an invented or changed Wi-Fi password token, a token that is unknown, repeated, split or a stray bracket, and `codeChoices` that do not name every token once; reasons never echo a value.
- **Save** (`importSave.ts`). Preconditions in the order of BR7.1. In memory: kept codes with a value replace their tokens, every other token is removed, kept tokens with no value are reported in `leftOut.tokens`, unplaced items are not written, and a surviving bracket stops the save (BR7.6, BR7.7, BR7.11). One transaction: lock the guide row, delete the import conditional on (id, version), merge details (empty keeps, non-empty replaces; a kept Wi-Fi password only with a merged network name, else `leftOut.wifiPassword`), `applyImport` (existing detail rules, sections appended after the existing ones, onboarding to `content_review`, never publishes), `savedAt`. A repeat or a losing save answers `200 repeat: true`.
- **Logs and metrics** (`importLog.ts`, `importMetrics.ts`). Every import log line has a fixed event name and allow-listed numeric, flag, id or code fields, filtered again at run time; no `err` parameter exists. `LOG_REDACT_PATHS` gains `wifiPassword`, `*.wifiPassword`, `*.*.password`, `*.*.wifiPassword`, `codesFound`, `*.codesFound`, `keptCodes`, `*.keptCodes`, `redactedText`, `*.redactedText`. EMF records in `GuestGuideIQ/Import` with closed-list dimensions: requests by route and status class, server errors, starts, intake refusals and duration, reading outcomes, model calls, retries, tokens, lost tokens, flagged contacts, saves. The public app now generates request ids as random UUIDs (OB-3), and the runner carries the start's `reqId`.
- **Settings check** (`scripts/check-bedrock-settings.mjs`, `infra/config/bedrock-regions.json`, `.github/workflows/bedrock-settings-check.yml`). Uses `GetModelInvocationLoggingConfigurationCommand` and `GetAccountDataRetentionCommand` from `@aws-sdk/client-bedrock` (SD Assumption 4 settled: the command exists). Fails on a logging destination, any mode but `none`, an unreadable or missing Region; publishes `Bedrock settings check failed: <setting> in <region>` per failing item; an empty `ALARM_TOPIC_ARN` fails naming the variable. The daily workflow has exactly the five steps, `permissions: { id-token: write, contents: read }`, a job-level branch guard (visible skip), no `environment`. `ci.yml` `deploy-production` runs the check before publishing (topic from the live stack when one exists) and after rollout (topic from `cdk-outputs.json`).
- **Infrastructure** (`infra/config/bedrock.ts`, `synthDummies.ts`, `lib/backend-api-stack.ts`, `bin/backend-api.ts`), production only: task role `bedrock:InvokeModel` on exactly the US profile ARN and the foundation model in us-east-1, us-east-2 and us-west-2, plus `sns:Publish` on the alarm topic and `kms:GenerateDataKey*`/`kms:Decrypt` on its key; the alarm topic re-keyed from `alias/aws/sns` to `AlarmTopicKey` (alias `alias/guestguideiq-alarm-topic`, rotation on, retained; account root, CloudWatch and Budgets with `aws:SourceAccount`), a topic statement letting Budgets publish; `BedrockSettingsCheckRole` (OIDC provider ARN derived from the stack account, `aud` and the exact `main` `sub`, one hour, the two read actions on `*` limited by `aws:RequestedRegion`, publish and key use); outputs `BedrockSettingsCheckRoleArn` and `AlarmTopicArn`; `GUIDE_READER=bedrock` and `BEDROCK_INFERENCE_PROFILE_ID` in the production task definition, `null` elsewhere. The entry point refuses the dummy account and certificate.
- **CI** (`ci.yml`): `infra/` assertion tests and `infra/` `npm audit --audit-level=high` as blocking steps after `cdk synth`; Semgrep pinned at `1.180.0` through one `SEMGREP_VERSION` used by both jobs.
- **Smoke test** (`scripts/import-smoke-check.mjs`, `scripts/smoke-test.mjs`): an unauthenticated `GET` of an import route must answer `401`, the generic envelope only, and `no-store`.

### Test results

On Node 24.16 (Windows), no AWS credentials, no network calls from any test.

| Check | Result |
|---|---|
| Scenario-first runs (red before implementation) | start-text 14 of 14 failed (route missing); review 25 of 25 failed; save 13 of 13 failed; logging 7 of 7 failed; metrics 2 failed; settings check, smoke check and infra assertions failed on the missing module. The Step 10 schema test could only be written first: with no database it is skipped, so it has not run red or green here |
| B2 scenarios | `guide-import-start-text` 14, `guide-import-review` 25, `guide-import-save` 13, `guide-import-logging` 9 (7 logging, 2 metrics): 61 passed |
| B2 unit tests | 16 files, 180 passed (import errors, routes error handler, intake, runner, unit of work, store double, Prisma store and usage, views, review validation, save, log, metrics, settings check, smoke check, `applyImport`, the guide lock) |
| `*.pg.test.ts` | `guideImportSchema` 6 and `importSave` 4 written; **skipped here: no Docker and no PostgreSQL on this machine. CI runs them** against its `postgres:16` service after `prisma migrate deploy`. The real-lock and real-rollback behaviour of Save is therefore not yet proven by a run |
| Infrastructure assertions (`cd infra && npx vitest run`) | 15 passed; synthesis with the dummy context made no context lookup |
| Full suite, `npm run test:coverage` | 113 files passed, 11 skipped; 1,316 passed, 111 skipped (the `*.pg` tests); no threshold failure. All files: lines 91.65%, branches 84.81%. `src/guide-import/**`: lines 95.89%, branches 90.73% (floors 80 / 70). Baseline before B2: 95 files, 1,086 passed |
| `npm run lint` / `npm run typecheck` / `npm run build` | clean / clean / clean; the built `dist/wiring.js` and `dist/app.js` load |
| `npm audit --audit-level=high` (root) | 0 vulnerabilities, with `@aws-sdk/client-bedrock` and `@aws-sdk/client-sns` 3.1152.0 added |
| `npm audit --audit-level=high` (`infra/`) | **fails: 1 high**, `brace-expansion` 5.0.9 bundled in `aws-cdk-lib` 2.268.0, present on `main` before this work (deviation 19) |
| `cdk synth` without credentials | succeeds; the production template uses `AWS::AccountId` for the profile and OIDC ARNs |
| Checkov 3 locally, CI skip list, production template | 0 failed (rotation, key-policy principal and topic-encryption checks pass) |
| Format | `prettier --check --end-of-line auto` over the CI globs passes (CRLF checkout, as in B1) |

Per file (lines / branches): `importErrors` 100 / 94.44, `importIntake` 91.48 / 83.33, `importReadingRunner` 98.24 / 88.37, `importReview` 100 / 94.11, `importSave` 91 / 85.88, `importStore` 92.3 / 64.28 (the Prisma JSON branches; the directory floor is met), `reviewValidation` 100 / 98.91, `routes` 98.5 / 85.71; `importLog`, `importMetrics`, `importUnitOfWork`, `importUsage`, `importViews` 100. No threshold, include or exclude was changed.

One flake observed, not changed: B1's linear-time test in `codeCatalogue.test.ts` failed once (ratio 4.1 against a ceiling of 3) during a heavily parallel run and once in three solo runs; it passed in every run after that, six solo and every full-suite run. The 3x ceiling is the design's PD-3 bar and was left as it is.

### Deviations from the plan, and why

1. **Branch name.** `feature/guide-import-b2-skeleton` from the dispatch, not the plan's `feat/guide-import-b2-skeleton-backend`; cut from B1's branch, as the plan allows while B1 is unmerged.
2. **The usage record in B2 is created with the import, counted, outcome `reading`, in the same transaction.** The reserve before the body is read, the release at intake, the monthly limit and the account-month counter belong to Step 26 (B3), which replaces `createForImport`. Until then the counter row is not maintained; nothing reads it in B2. B2 is never released on its own (plan assumption).
3. **The B2 runner records the AI-request time once, before the reader's first call,** with no provisional charge and no per-call gate; the lazy 10-minute timeout is not applied by status, contents, edit or save yet. Both arrive with Step 24.
4. **Save's lock order.** BR7.3 lists guide, property, onboarding, usage, import. Save deletes the import straight after the guide lock: guide, import, property, onboarding, usage. No other transaction locks a guide row and an import row together, and every other import transaction takes the import before the usage record, so this cannot deadlock; the written argument is in the `importSave.ts` header (RL-4). Deleting first makes a losing save answer the saved result (BR7.5) instead of `CONFLICT` from the onboarding step.
5. **The guide row is created with `INSERT ... ON CONFLICT ("propertyId") DO NOTHING`, then locked with `SELECT ... FOR UPDATE` on `"guide_content"`.** Create-and-catch, as `ensureExists` does, would abort a PostgreSQL transaction on the duplicate. RL-5's example names the model, not the mapped table. Both are tagged templates.
6. **Transaction-bound variants are the existing factories taking `PrismaDb`** (the client or a transaction handle, now in `src/db/prismaClient.ts`); `GuideRepository` gains `lockSectionsForAppend`, and `OnboardingService` gains `applyImport`. The merge rules of BR7.8 and BR7.9 live in `importSave.ts`; `applyImport` validates and writes.
7. **Placeholders.** Step 12 says protected placeholders "cannot be removed"; BR6.5 says a token can be removed whole but never split, altered or duplicated. BR6.5 was implemented, and the scenario covers both.
8. **Body-layer codes.** A JSON body over 64 KB answers `413 VALIDATION_ERROR` (`field: body`, `reason: too large`), as SD-3's assumption proposed; an unaccepted content type answers `415 VALIDATION_ERROR` (`field: Content-Type`), not `IMPORT_FILE_NOT_PDF`, because no file was sent. These reach U3 through the contract delta of Step 30.
9. **JSON is parsed before the handler,** so for pasted text the intake clock starts in the handler and an existing import's JSON body has been parsed (within 64 KB) though it is not used. "Discarded unread" holds for the multipart body in B3.
10. **Metrics.** The `AccountAge` dimension set on `ImportsStarted`, extraction and queue-wait durations, stops, deletes, transaction retries and the month's spend arrive with B3. `ImportRequests` counts every import response, including `401` and `403`.
11. **OIDC provider ARN.** Derived from `Stack.of(this).account` as planned, but the plan's "synthesis throws if the account is unresolved" was not built: CI's existing `cdk synth` is environment-agnostic, where the account is the `AWS::AccountId` pseudo-parameter and resolves correctly at deploy; a throw would break that step.
12. **`infra/config/bedrock.ts`** holds the model, profile and Regions only. The model is the candidate Claude Haiku 4.5 (`anthropic.claude-haiku-4-5-20251001-v1:0`, profile `us.` prefix) and the Regions are the assumption of SD Assumption 1; both are confirmed at the Step 8 trial. Prices, thresholds and the budget filter arrive with B3, which uses them. The Region list is one checked-in JSON file read by both the stack and the script (the plan's first option).
13. **Setting name.** The task definition uses `BEDROCK_INFERENCE_PROFILE_ID`, the name B1's `config.ts` fixed, holding the profile ARN; the infrastructure specification's proposed `BEDROCK_INFERENCE_PROFILE_ARN` was not introduced.
14. **The deploy role** must also be able to publish to the alarm topic and use its key for the deploy-time drift message, beside checklist item 2's two read actions. It is outside the repository; add it by hand with item 2. Until it can, the deploy-time check still fails the job on drift; only its alert is lost.
15. **`infra/` dependencies.** `vitest` 5.0.0 (same as the root) and `@types/node` raised from ^20 to 24.13.3, exact, which Vitest 5's peer range needs.
16. **Scripts' types.** `scripts/*.d.mts` declare the two `.mjs` scripts so their tests are type-checked; the smoke check is its own module because `smoke-test.mjs` runs on import.
17. **Files added beyond the plan's list:** `composeGuideImport.ts` (one composition for production wiring and the harness), `importReview.ts`, `importViews.ts`, `reviewValidation.ts`, `importUnitOfWork.ts`; `importUsage.ts`, `tests/doubles/inMemoryImportUsage.ts` and `tests/unit/guide-import/importReadingRunner.test.ts`, `importIntake.test.ts` (B3 names in the plan, B2 parts now); `tests/doubles/inMemoryUnitOfWork.ts`; `tests/factories/importFactory.ts` and `tests/fixtures/guide-import/canaries.ts`; `infra/config/bedrock-regions.json`; `scripts/import-smoke-check.mjs`. `usageRecordFactory.ts` was not needed.
18. **The onboarding scenarios that drove the removed route** (two in `tests/bdd/onboarding.test.ts`) were removed with it; the route's absence is pinned in `guide-import-start-text.test.ts`.
19. **The new blocking `infra/` audit fails on `main`'s existing `aws-cdk-lib`.** Per the 2026-10-11 correction the fix (`npm audit fix` in `infra/`, a minor `aws-cdk-lib` move) is not made inside this feature branch: it goes in its own pull request from `main`, with your go-ahead. Recorded, unsuppressed, in `docs/dependency-triage-policy.md` with an owner.
20. **Not in B2, as planned for B3:** the rollback-runbook note (Step 25) and `docs/frontend-contract-delta.md` (Step 30). U3's B5 needs the B2 contract (five routes, the removed onboarding route, the body-layer codes); bring Step 30 forward if B5 starts before B3.

### Open for you

- Go-ahead for the separate `infra/` audit pull request from `main` (deviation 19).
- Step 8 trial, then B1's pull request; then B2's pull request (Step 22).
- Before the first deploy of this release: checklist items 1 to 5, plus the deploy role's publish and key use (deviation 14). After it: items 6 to 9, then Step 16, the one hand-made real call.
- Read the change set at the first deploy: the alarm topic's `KmsMasterKeyId` must update in place.

### Application paths created or modified in B2 (`guestguideiq-app`)

Created: `src/guide-import/composeGuideImport.ts`, `importErrors.ts`, `importIntake.ts`, `importLog.ts`, `importMetrics.ts`, `importReadingRunner.ts`, `importReview.ts`, `importSave.ts`, `importStore.ts`, `importUnitOfWork.ts`, `importUsage.ts`, `importViews.ts`, `reviewValidation.ts`, `routes.ts`; `prisma/migrations/20261019000000_guide_import/migration.sql`; `scripts/check-bedrock-settings.mjs`, `check-bedrock-settings.d.mts`, `import-smoke-check.mjs`, `import-smoke-check.d.mts`; `.github/workflows/bedrock-settings-check.yml`; `infra/config/bedrock.ts`, `bedrock-regions.json`, `synthDummies.ts`, `infra/test/backendApiStack.test.ts`, `infra/vitest.config.ts`; `tests/bdd/guide-import-start-text.test.ts`, `guide-import-review.test.ts`, `guide-import-save.test.ts`, `guide-import-logging.test.ts`; `tests/doubles/inMemoryImportStore.ts`, `inMemoryImportUsage.ts`, `inMemoryUnitOfWork.ts`; `tests/factories/importFactory.ts`; `tests/fixtures/guide-import/canaries.ts`; `tests/integration/guideImportSchema.pg.test.ts`, `importSave.pg.test.ts`; `tests/unit/guide-import/importErrors.test.ts`, `importIntake.test.ts`, `importLog.test.ts`, `importMetrics.test.ts`, `importReadingRunner.test.ts`, `importSave.test.ts`, `importStore.test.ts`, `importUnitOfWork.test.ts`, `importViews.test.ts`, `reviewValidation.test.ts`, `routesErrorHandler.test.ts`; `tests/unit/repositories/importStoreRepository.test.ts`; `tests/unit/checkBedrockSettings.test.ts`, `tests/unit/smokeTest.test.ts`.

Modified: `.github/workflows/ci.yml`, `docs/dependency-triage-policy.md`, `package.json`, `package-lock.json`, `prisma/schema.prisma`, `scripts/smoke-test.mjs`, `src/app.ts`, `src/db/prismaClient.ts`, `src/guide/repository.ts`, `src/lib/errors.ts`, `src/lib/logger.ts`, `src/onboarding/repository.ts`, `src/onboarding/routes.ts`, `src/onboarding/service.ts`, `src/wiring.ts`, `infra/bin/backend-api.ts`, `infra/lib/backend-api-stack.ts`, `infra/package.json`, `infra/package-lock.json`, `infra/tsconfig.json`, `tests/bdd/onboarding.test.ts`, `tests/doubles/fakeDb.ts`, `tests/doubles/inMemoryGuideRepository.ts`, `tests/helpers/buildTestApp.ts`, `tests/unit/onboarding.test.ts`, `tests/unit/repositories/guideRepository.test.ts`.

## Bolt B3

The rest of the backend: plan Steps 23 to 30, the items B2 deferred (the reservation before the body is read, the monthly limit and the account-month counter; per-call gates and charges and the lazy timeout on every read; the runbook note; the contract delta), and the PD-3 fix to the linear-time test. Step 31 (the pull request) is yours and is not opened. No test called the real model, no AWS credentials were used, and no content is logged on any path.

**Branch:** `feature/guide-import-b3-rest`, cut from `feature/guide-import-b2-skeleton` at `4769e51`, because B1 and B2 are not merged (2026-10-11 correction). Not pushed; no pull request opened.

**Merge order:**

1. The separate pull request from `main` that clears the pre-existing `infra/` audit finding (B2 deviation 19, still open; not touched here, as instructed).
2. B1 (`feature/guide-import-b1-trial`), after your trial judgement (Step 8), squash-merged.
3. B2 (`feature/guide-import-b2-skeleton`), rebased onto `main` after B1's squash, then squash-merged.
4. B3 (this branch), rebased onto `main` after B2's squash, then squash-merged.
5. Backend before frontend: B2 before U3's B5 pull request, B3 before B6.

**Commits** (small, single-concern):

| Commit | Plan step | What |
|---|---|---|
| `4884bb8` | PD-3 fix | The linear-time test times every size in interleaved rounds, median of 9 |
| `620a485` | 23 | `@fastify/multipart` 10.1.4 at an exact version, listed in the triage policy |
| `51b7ec2` | 23 | The PDF start through the multipart layer |
| `28ff17a` | 24 | The background runner: attempt identity, a gate and a charge before every call, settlement, the reading bulkhead, the 150 s gate, the lazy timeout on every read, shutdown |
| `e51ff67` | 25 | Retry, stop and delete; `docs/rollback-runbook.md` |
| `aa37eb3` | PD-3 fix | Median count raised to 15; the assertion names the measured times |
| `39dd104` | 26 | Reserve before the body, the monthly limit, release at intake, the conditional link, the allowance, the spend alert and pause, the import settings |
| `c9afb65` | 27 | The AWS budget, import alarms, dashboard rows, saved queries and task-definition settings |
| `f67e5bf` | 28 | The first-published date and the hand-run success report |
| `ffe6514` | 29 | The PDF path end to end and the multi-tab conflicts (tests only) |
| `9541789` | 30 | The contract delta for U3 |
| `b6edace` | 14 (extended) | The canary-log control over the B3 paths |
| `bdf2972` | 26 (metric) | Transaction re-runs counted as `TransactionRetries` |

### What was built

- **PDF upload** (`importUpload.ts`, `routes.ts`, `importIntake.ts`, `intakeLimits.ts`). `@fastify/multipart` is registered in the start route's nested scope only, with `files: 1`, `fileSize: 10_485_760`, `fields: 4`, `fieldSize: 1024`, `parts: 5`, no temporary files, no fields attached to the body and `throwFileSizeLimit: false`; there is no route-level `bodyLimit` (review R-07). The form is read in memory only after the checks that need no body, behind a raw-stream byte counter (refuses past 10,551,296, and a declared `Content-Length` over it before reading) and the intake deadline. It is checked in rule order whatever order the parts came in: the United States field, exactly one file, then size, empty and `%PDF-` (`checkPdfBytes`). The bytes go to the extraction worker only. An unreadable file keeps its internal reason for the `IntakeRefused` metric (`UnreadableFileError`); only `TEXT_TOO_LONG` reaches the body, as `details: [{ reason: "TEXT_TOO_LONG" }]` (SD-9). No multipart parser error or message is passed on.
- **Reservation and the monthly limit** (`importUsage.ts`, `importIntake.ts`). The start checks the product pause, then reserves one count on the account-month counter, created if missing and locked with `SELECT … FOR UPDATE` (tagged templates), releasing intake reservations abandoned over 2 minutes ago first, and creates the usage record as `intake`, before any body is read. Every refusal after that gives the reservation back by a conditional delete on (id, `intake`, counting), and only a removed record takes one off the counter. The creating transaction first links the record, conditional on it still being an intake reservation; zero rows answers `IMPORT_FILE_UNREADABLE` with nothing released again. A lost one-import-per-property race rolls back, releases and answers as an existing import. Retry reserves the same way inside its own transaction.
- **The background runner** (`importReadingRunner.ts`, `guideReader.ts`). The reader calls a `beforeCall` hook before every call, throttling retries included, and an `afterCall` hook after every sent call. The gate transaction writes the AI-request time (call 1) or runs the currency touch (calls 2 and 3), then creates the call's `ModelCallCharge` at the worst case (instructions plus redacted text over 3 characters a token, 4,096 output tokens, at the configured prices) and adds it to the usage record and the month's spend; a condition that matched nothing rolls back and sends nothing (`NOT_CURRENT`). Settlement is a currency touch plus a conditional update on `settled = false`, adding the difference. No transaction is open while a call is out (PD-4, proved by the unit of work's `open` count). A bulkhead of `IMPORT_READING_SLOTS` (2) per process queues the rest in a FIFO and reports `ReadingQueueWaitMs`; a reading reaching its first gate with under 150 s left is ended `failed` / `TIMED_OUT`, uncharged and uncounted. `shutdown()` (called from `server.ts` on `SIGTERM`) aborts readings and turns queued ones away; nothing more is written. A released count now leaves the account's month counter, once.
- **The lazy timeout** (`importTimeout.ts`), applied first by status, contents, edit, save, retry, stop, delete, the start's existing-import branch and the allowance: strictly more than 10 minutes since the attempt started moves the import to `failed` / `TIMED_OUT` conditional on the attempt, releases the count and leaves the charge.
- **Retry, stop and delete** (`importLifecycle.ts`, routes `POST /retry` 202, `POST /stop` 200 `{ counted }`, `DELETE /` 204), each decided by a conditional write as WF5 to WF7 describe, with at most three tries for the deletes. The lock-order exceptions are argued in the module header (RL-4).
- **Allowance** (`importAllowance.ts`, `GET /allowance`): `{ limit, used, remaining, paused, resetsOn }` after the lazy timeout on the account's readings and the abandonment release.
- **Spend** (`importSpend.ts`, `importSpendThresholds.ts`). Amounts cross the ports as whole micro-dollars; prices in USD per million tokens are micro-dollars per token, rounded up. After every committed charge or settlement, outside any transaction, the month's estimate is checked: at the alert level one alert is claimed by a conditional update and published content-free on the alarm topic (SNS, two attempts, Region from the topic ARN); a failed publish clears exactly that claim; at the pause level the pause is claimed, and starts and retries then answer `IMPORTS_PAUSED` until the 1st of the next UTC month. `MonthSpendEstimateUsd` is emitted on each check.
- **Configuration** (`src/config.ts`, `infra/config/bedrock.ts`, `src/wiring.ts`): `IMPORT_PRICE_INPUT_USD_PER_MTOK` 1, `IMPORT_PRICE_OUTPUT_USD_PER_MTOK` 5, `IMPORT_SPEND_ALERT_USD` 15, `IMPORT_SPEND_PAUSE_USD` 20, `IMPORT_MONTHLY_LIMIT_PER_ACCOUNT` 5, `IMPORT_EXTRACTION_SLOTS` 2, `IMPORT_READING_SLOTS` 2, `IMPORT_ALARM_TOPIC_ARN` (empty: the Null publisher). Validated at startup (positive numbers, whole numbers where needed, alert below pause) and pinned by `tests/unit/guideImportConfig.test.ts` (SD-15).
- **Infrastructure** (`infra/lib/importMonitoring.ts`, `backend-api-stack.ts`), production only: the AWS budget `guestguideiq-guide-import-model` (20 USD a month on the model's billing lines, 75% actual and 100% forecast to the alarm topic), `ImportReadingFailuresAlarm` (3 failed in 60 min), `ImportServerErrorsAlarm` (5 in 60 min), `ImportSlowReadingsAlarm` (p95 over 150 s across 24 h), five Import rows on the existing dashboard, three saved Logs Insights queries with no content field, and the settings above plus the topic ARN in the task definition.
- **Records** (`src/guide/repository.ts`, `importReport.ts`, `src/jobs/importSuccessReport.ts`). The first publish sets `firstPublishedAt` by a conditional update on it being empty, so unpublishing or republishing never moves it. The report computes, for properties created in a period, each group's share first published within 7 days and its median days, importers apart from scratch starters, from dates and ids only; a property under 7 days old with no date is left out as not yet known. It is run by hand as `node dist/jobs/importSuccessReport.js <from> <to>` and prints aggregates only.
- **Metrics** completed from B2's deviation 10: `ImportsStarted` by `AccountAge`, `ExtractionDurationMs`, `ReadingQueueWaitMs`, `ImportsStopped` by `Outcome`, `ImportsDeleted`, `TransactionRetries`, `MonthSpendEstimateUsd`, and `ReadingAttemptsFinished` for the lazy and gate timeouts.
- **Docs**: `docs/frontend-contract-delta.md` section 10 (the nine operations, no-store, the start's bodies and refusal order, every error code and detail including `TEXT_TOO_LONG` and the body-layer 413 and 415, the removed onboarding route); `docs/rollback-runbook.md` (R-03, R-05, lost readings, the additive migration, the manual unpause); the triage policy lists `@fastify/multipart`.

### Test results

On Node 24.16 (Windows), no AWS credentials, no network calls from any test.

| Check | Result |
|---|---|
| Scenario-first runs (red before implementation) | start-pdf 19 of 21 failed (415, no multipart); reading 15 of 17 failed; lifecycle 18 of 20 failed (routes missing); limits 14 of 14 failed; records failed to load (module missing); infra assertions 8 of 9 failed (the non-production case already held). The Step 29 scenarios and the B3 canary-log scenarios passed on their first run: they exercise code already written, and no product change was needed |
| B3 scenarios | `guide-import-start-pdf` 21, `-reading` 17, `-lifecycle` 20, `-limits` 14, `-records` 6, `-pdf-review-save` 4, `-logging` 12 (3 added): all passed |
| B3 unit tests | `importUpload`, `importIntake` (PDF branch, reservation), `importSpend`, `importTimeout`, `importReadingRunner` (slots, gates, 150 s gate, shutdown), `importLifecycle`, `importSpendThresholds`, `importAllowance`, `importReport`, `guideImportConfig`, Prisma query shapes in `importStoreRepository`: all passed |
| `*.pg.test.ts` | `importLocking.pg.test.ts` written (two starts at 4 of 5, first-of-month race, double release, stop against the gate, double settlement, a real deadlock reported as `P2034`). **Skipped here: no Docker, no PostgreSQL, no `DATABASE_URL`. CI runs them** against its `postgres:16` service. The real-lock behaviour of the counter, the gate and the settlement is not yet proven by a run |
| Full suite, `npm run test:coverage` | 127 files passed, 12 skipped; 1,511 passed, 117 skipped (the `*.pg` tests); no threshold failure. All files: lines 92.51%, branches 85.62%. `src/guide-import/**`: lines 96.51%, branches 90.97% (floors 80 / 70). Baseline before B3: 113 files, 1,316 passed |
| Infrastructure assertions (`cd infra && npm test`) | 24 passed (15 from B2, 9 new); synthesis with the dummy context makes no context lookup |
| `npm run lint` / `npm run typecheck` / `npm run build` | clean / clean / clean; the built `dist/wiring.js` and `dist/app.js` load |
| Format | `prettier --check --end-of-line auto` over the CI globs passes (CRLF checkout, as before) |
| `npm audit --audit-level=high` (root) | 0 vulnerabilities, with `@fastify/multipart` 10.1.4 |
| `npm audit --audit-level=high` (`infra/`) | **fails: 1 high**, the same pre-existing `brace-expansion` inside `aws-cdk-lib` (B2 deviation 19); not touched here |
| `cdk synth` without credentials | succeeds |
| Checkov 3.3.29 locally, CI skip list, production template | 0 failed |

Per file, new or changed in B3 (lines / branches): `importUpload` 100 / 96.42, `importIntake` 95.94 / 91.93, `importReadingRunner` 97.14 / 86.86, `importLifecycle` 95.23 / 92, `importAllowance` 100 / 83.33, `importSpendThresholds` 100 / 87.5, `importUsage` 100 / 88.23, `importStore` 95 / 66.66 (the Prisma JSON branches, as in B2), `importMetrics` 97.87 / 91.3, `routes` 97.87 / 87.09, `guideReader` 98 / 96.96, `importSpend`, `importTimeout`, `importReport` 100. No threshold, include or exclude was changed; `src/jobs/importSuccessReport.ts` is outside coverage by the existing `src/jobs/**` exclusion, and its logic is in the covered `importReport.ts`.

The linear-time test (PD-3): standalone, the adversarial family measures about 2.2 per doubling, quiet and under CPU load. After the first change (interleaved rounds, median of 9) one heavily parallel run still crossed 3.0 (3.59); after raising the median count to 15 it passed in every one of eight parallel runs and the full coverage run. The 3.0 ratio and the 5 s bound are unchanged.

### Deviations from the plan, and why

1. **Branch name.** `feature/guide-import-b3-rest` from the dispatch, not the plan's `feat/guide-import-b3-backend-complete`; cut from B2's branch, as the plan allows while B1 and B2 are unmerged.
2. **PD-3 measurement.** The design times each size as the median of 5 runs after 2 warm-ups. The test now times all sizes in interleaved rounds and takes the median of 15 after 2 warm-up rounds, under PD-3 assumption 3 ("the median count rises before the threshold changes"). The threshold and the bound are unchanged.
3. **Files beyond the plan's list:** `importUpload.ts` (the upload boundary), `importTimeout.ts` (one lazy timeout for every read), `importLifecycle.ts`, `importAllowance.ts`, `importSpend.ts` and `importSpendThresholds.ts` (the plan put all of it in `importUsage.ts` and the routes; the store stays in `importUsage.ts`), `infra/lib/importMonitoring.ts` and `infra/test/importMonitoring.test.ts`, `src/jobs/importSuccessReport.ts`, `tests/doubles/fakeSpendAlertPublisher.ts`, `tests/unit/guideImportConfig.test.ts`, `tests/bdd/guide-import-pdf-review-save.test.ts` (Step 29's scenarios in their own file rather than appended to the B2 files). `tests/unit/guide-import/importStatus.test.ts` and `importUsage.test.ts` were not created: the state transitions are covered in `importTimeout`, `importLifecycle` and `importReadingRunner` tests, and the usage store in `importStoreRepository.test.ts` and the in-memory double's scenarios.
4. **`docs/rollback-runbook.md` was created, not modified.** The repository had no runbook; the backend's rollback runbook is in the AI-DLC record (`260905-backend-services-spec/operation/deployment-pipeline/rollback-runbook.md`), which the new file points to.
5. **`RATE_LIMITED` is not exercised on import routes.** BR6.11 assumes the service-wide short-term limiter runs there; in `src/app.ts` it is registered only on signup, reset, login and guest-link routes. The import error mapping already passes `RateLimitedError` through as `429 RATE_LIMITED`, apart from `IMPORT_LIMIT_REACHED`, but adding a limiter to import routes is a new behaviour with no preset in the design, so it was not invented. The contract delta says so. **For your decision.**
6. **RL-6's link `maxWait` of min(5 s, time left) was not built.** The deadline is checked immediately before the creating transaction begins, and the conditional link remains the backstop for a request stalled past 2 minutes. The unit of work has no per-call `maxWait`.
7. **The 150 s gate applies at the first gate only.** Calls 2 and 3 are governed by BR4.8 (no retry whose wait plus 120 s would pass the 10-minute mark), which is what SC-3 describes for a queued reading.
8. **The allowance reads the caller's account,** not a property-to-account lookup: the ownership guard has already answered 403 for any property that is not the caller's, so the two are the same.
9. **`createForImport` stays on the usage port** but production no longer calls it; the start uses reserve and link. Unit tests use it to seed a reading record. Remove it once those tests seed through `reserveForStart`.
10. **Budget filter names are assumed:** `Amazon Bedrock` and `Claude Haiku 4.5 (Amazon Bedrock Edition)` in `infra/config/bedrock.ts`, until a Cost Explorer reading after the trial's first call (infrastructure-specification.md Assumption 2).
11. **`IMPORT_MONTHLY_LIMIT_PER_ACCOUNT` is configurable,** as the infrastructure specification names it, while contract C1 fixes `limit` at 5. Raising it would need a contract change for U3.
12. **The second saved query** filters on a placeholder import id (`REPLACE_WITH_IMPORT_ID`) that the responder replaces when running it.
13. **Not written from RL-14:** the `*.pg` case "a held lock with a short configured timeout rolls back".
14. **The Docker image still installs optional dependencies** (`npm ci --omit=dev`). B1 left `--omit=optional` to Step 23; the worker already blocks the native canvas module, and changing the image install without building it here was not done. Open.
15. **The B3 canary-log scenarios** were written after the B3 code, as an extension of Step 14's control, so they have no red run.

### Open for you

- Step 31: the B3 pull request, after B1 and B2 merge (merge order above).
- Go-ahead for the separate `infra/` audit pull request from `main` (still failing).
- Decide whether import routes get a short-term rate limiter (deviation 5).
- Run the `*.pg` tests against a disposable PostgreSQL before trusting the counter, gate and settlement locks locally; CI runs them.
- After the trial: real prices into `infra/config/bedrock.ts` and the budget's billing-line names confirmed.
- Before the first deploy: read the change set for the budget and the dashboard as well as the topic key (runbook section 1).

### Application paths created or modified in B3 (`guestguideiq-app`)

Created: `src/guide-import/importAllowance.ts`, `importLifecycle.ts`, `importReport.ts`, `importSpend.ts`, `importSpendThresholds.ts`, `importTimeout.ts`, `importUpload.ts`; `src/jobs/importSuccessReport.ts`; `docs/rollback-runbook.md`; `infra/lib/importMonitoring.ts`, `infra/test/importMonitoring.test.ts`; `tests/bdd/guide-import-start-pdf.test.ts`, `guide-import-reading.test.ts`, `guide-import-lifecycle.test.ts`, `guide-import-limits.test.ts`, `guide-import-records.test.ts`, `guide-import-pdf-review-save.test.ts`; `tests/doubles/fakeSpendAlertPublisher.ts`; `tests/integration/importLocking.pg.test.ts`; `tests/unit/guide-import/importAllowance.test.ts`, `importLifecycle.test.ts`, `importReport.test.ts`, `importSpend.test.ts`, `importSpendThresholds.test.ts`, `importTimeout.test.ts`, `importUpload.test.ts`; `tests/unit/guideImportConfig.test.ts`.

Modified: `docs/dependency-triage-policy.md`, `docs/frontend-contract-delta.md`, `package.json`, `package-lock.json`, `src/config.ts`, `src/server.ts`, `src/wiring.ts`, `src/guide/repository.ts`, `src/guide-import/composeGuideImport.ts`, `guideReader.ts`, `importErrors.ts`, `importIntake.ts`, `importLog.ts`, `importMetrics.ts`, `importReadingRunner.ts`, `importReview.ts`, `importSave.ts`, `importStore.ts`, `importUsage.ts`, `intakeLimits.ts`, `pdfExtraction.ts`, `routes.ts`; `infra/config/bedrock.ts`, `infra/lib/backend-api-stack.ts`; `tests/bdd/guide-import-logging.test.ts`; `tests/doubles/fakeDb.ts`, `fakeGuideReader.ts`, `inMemoryGuideRepository.ts`, `inMemoryImportStore.ts`, `inMemoryImportUsage.ts`, `inMemoryUnitOfWork.ts`; `tests/factories/importFactory.ts`; `tests/fixtures/guide-import/makePdfFixtures.ts`; `tests/helpers/buildTestApp.ts`; `tests/unit/guide-import/codeCatalogue.test.ts`, `importIntake.test.ts`, `importMetrics.test.ts`, `importReadingRunner.test.ts`, `importUnitOfWork.test.ts`; `tests/unit/repositories/importStoreRepository.test.ts`.
