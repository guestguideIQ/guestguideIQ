# Business Rules: u1-import-api

Sources: `functional-design-questions.md` Q1–Q10 (orchestrator-selected, confirmed in the consolidated summary of 2026-12-26; Q7–Q10 bring in what the code reviews and the reading trial changed); `../code-generation/code-summary.md` (the repairs and the reading trial results); `../../../inception/user-stories/stories.md` (U1's 16 stories, SR1–SR7, the AC8.1.2 table); `../../../inception/requirements-analysis/requirements.md` (FR, NFR); `../../../inception/domain-design/components.md` and `decisions.md` (review R-01 to R-06); `../../../inception/contract-design/contract-summary.md` (C1, C3; review R-01 to R-06); `../../../inception/refined-mockups/memory.md` (R-01 to R-03); team practices.

The YAML block is the source of truth. Groups: BR1 intake, BR2 codes, BR3 reading, BR4 background reading and attempts, BR5 stop, delete and retry, BR6 the import record and edits, BR7 Save, BR8 counting and spend, BR9 logs, errors and release checks, BR10 measurement, BR11 reading trial.

All code examples in this file are made up. None is a real host's code.

```yaml
rules:
  # =================================================================== BR1 — Intake (upload request)
  - id: BR1.1
    title: File size limit
    category: validation
    applies_to: [ImportIntake, start route]
    trigger: POST /import with a file part
    statement: >-
      Exactly one file part is accepted, of at most 10,485,760 bytes. The limit applies to the upload
      route only; the service-wide request limit is not raised.
    logic: >-
      IF the request has no file part or more than one THEN refuse with VALIDATION_ERROR.
      IF the file part is larger than 10,485,760 bytes THEN refuse with IMPORT_FILE_TOO_LARGE.
      IF it is exactly 10,485,760 bytes THEN accept it.
    violation: 400 VALIDATION_ERROR or 413 IMPORT_FILE_TOO_LARGE; nothing created, counted or sent.
    source: [FR2.2, AC4.1.1, NFR10]

  - id: BR1.2
    title: Type by content
    category: validation
    applies_to: [ImportIntake]
    trigger: a file part is received
    statement: A file is a PDF only if its first bytes are "%PDF-", whatever its name or declared type.
    logic: IF the first five bytes are not "%PDF-" THEN refuse with IMPORT_FILE_NOT_PDF.
    violation: 415 IMPORT_FILE_NOT_PDF; nothing created, counted or sent.
    source: [FR2.2, AC2.1.3]

  - id: BR1.3
    title: Empty file
    category: validation
    applies_to: [ImportIntake]
    trigger: a file part is received
    statement: A file of zero bytes is refused.
    logic: IF the file part has zero bytes THEN refuse with IMPORT_FILE_EMPTY (checked before the type check).
    violation: 400 IMPORT_FILE_EMPTY.
    source: [FR2.2, AC2.1.3]

  - id: BR1.4
    title: Password-protected PDF
    category: validation
    applies_to: [ImportIntake]
    trigger: extraction opens the PDF
    statement: A password-protected or encrypted PDF is refused without any attempt to open it with a password.
    logic: IF the PDF declares encryption THEN refuse with IMPORT_FILE_ENCRYPTED.
    violation: 422 IMPORT_FILE_ENCRYPTED.
    source: [FR2.2, AC2.1.3]

  - id: BR1.5
    title: Page limit
    category: validation
    applies_to: [ImportIntake]
    trigger: extraction reads the page count
    statement: >-
      A PDF of at most 25 pages is accepted; 26 or more is refused before any page's text is read. The trial
      found that a guide printed from a web page is often longer. Whether to raise this limit and the 10 MB
      limit (BR1.1), or to ask hosts for only the house pages, is open and is the product owner's decision
      before release (Q10).
    logic: IF the page count is greater than 25 THEN refuse with IMPORT_FILE_TOO_MANY_PAGES. IF exactly 25 THEN accept.
    violation: 422 IMPORT_FILE_TOO_MANY_PAGES.
    source: [FR2.2, AC4.1.1, AC2.1.3, Q10]

  - id: BR1.6
    title: Hostile or broken PDF
    category: validation
    applies_to: [ImportIntake]
    trigger: extraction
    statement: >-
      Scripts in a PDF are never run and embedded files are never opened. A corrupt PDF, a PDF with scripts
      or embedded files, or one whose extraction passes the expanded-size, extracted-text-length, memory or
      time limit is refused, and the server keeps serving other requests. Extraction runs in a process of
      its own with its own memory limit, so a file that expands past every limit ends that process and not
      the server.
    logic: >-
      IF the PDF cannot be parsed, OR it carries scripts or embedded files, OR extraction exceeds any
      extraction limit (expanded size, extracted text length, memory, wall-clock time), OR its process ends
      without an answer THEN end that process, which releases its memory, and refuse with
      IMPORT_FILE_UNREADABLE. Each server extracts at most 2 files at a time. IF no place comes free while
      at least 2 seconds of the intake time (BR1.8) are left THEN refuse with IMPORT_FILE_UNREADABLE,
      although the file may be good; the reservation is released and the host can upload again. The internal
      reason (busy) is counted in a metric and never sent to the host.
    violation: 422 IMPORT_FILE_UNREADABLE; the parser's own message is never logged or returned (BR9.2).
    source: [AC4.1.2, NFR10, FR2.2, Q9, code review R-01]

  - id: BR1.7
    title: In-memory extraction off the request loop
    category: constraint
    applies_to: [ImportIntake]
    trigger: an accepted PDF is extracted
    statement: >-
      Text is extracted in memory in a separate short-lived process, not on the server's main request loop
      and not in the server's own memory. That process is given none of the server's settings or secrets.
      The file's bytes are never written to disk, the database, object storage or a log, and are released as
      soon as extraction ends, whatever the outcome.
    logic: >-
      IF any component other than ImportIntake would receive the file's bytes, or any store or log would
      receive them THEN that is a defect. An automated scenario asserts that no repository double ever
      receives file bytes.
    violation: Defect; caught by the "file never stored" scenario test.
    source: [FR4.1, AC4.1.1, AC3.1.2, NFR10, Q9]

  - id: BR1.8
    title: Intake deadline
    category: constraint
    applies_to: [ImportIntake, start route]
    trigger: POST /import
    statement: >-
      Upload, extraction and code detection finish within 30 seconds on the server. The clock starts when
      the server begins to receive the uploaded file, that is when the upload route first reads the body
      (after the reserve, BR1.12 step 4). It is checked for the last time just before the transaction that
      creates the import and its usage link (BR1.12 step 6) is opened; that transaction has its own time
      limit, and the 2-minute abandonment (BR8.3) is the backstop behind both. The checks before the body is
      read (authentication, onboarding step, existing import, pause, reserve) read no body and are not
      counted. Pasted text arrives in a small body that is read and parsed before those checks, so its clock
      starts after the reserve and covers its checks and detection. This sits under the load balancer's
      60-second idle limit.
    logic: >-
      IF 30 seconds pass after the clock starts and before the creating transaction is opened THEN abort
      extraction, release the reservation (BR8.3, conditional on it still being intake) and refuse with
      IMPORT_FILE_UNREADABLE. A request that stalls long enough for its reservation to be released as
      abandoned (BR8.3, 2 minutes) also ends with IMPORT_FILE_UNREADABLE at its link step (BR8.3).
    violation: 422 IMPORT_FILE_UNREADABLE; nothing created or counted.
    source: [Q4, AC3.1.2, contract R-04, functional-design review R-04, functional-design review R-09]

  - id: BR1.9
    title: Scan detection
    category: calculation
    applies_to: [ImportIntake]
    trigger: extraction of a PDF succeeded
    statement: >-
      A PDF whose extracted text averages fewer than 100 characters per page is a scan. The average is the
      count of non-whitespace characters of the extracted text divided by the page count.
    logic: >-
      IF non-whitespace characters / pages < 100 THEN refuse with IMPORT_FILE_SCANNED; the AI service is
      not called and nothing is counted. IF the average is exactly 100 THEN continue.
      Fixtures: a 4-page PDF with 396 characters (99 per page) is refused; 400 characters (100) is accepted.
    violation: 422 IMPORT_FILE_SCANNED; no import is created.
    source: [FR5.3, AC4.4.1]

  - id: BR1.10
    title: Pasted text limits
    category: validation
    applies_to: [ImportIntake]
    trigger: POST /import with pasted text
    statement: >-
      Pasted text must hold at least one non-whitespace character and at most 20,000 characters, counted
      in UTF-16 code units as the owner app counts them.
    logic: >-
      IF the text is empty or whitespace only THEN refuse with IMPORT_TEXT_EMPTY.
      IF its length is 20,001 or more THEN refuse with IMPORT_TEXT_TOO_LONG. IF exactly 20,000 THEN accept.
    violation: 400 IMPORT_TEXT_EMPTY or IMPORT_TEXT_TOO_LONG.
    source: [FR2.3, AC2.1.4]

  - id: BR1.11
    title: United States confirmation
    category: validation
    applies_to: [start route]
    trigger: POST /import
    statement: The host must have confirmed the property is in the United States.
    logic: IF inUnitedStates is missing or not true THEN refuse with VALIDATION_ERROR, field inUnitedStates.
    violation: 400 VALIDATION_ERROR (field inUnitedStates).
    source: [FR2.6, AC2.2.2]

  - id: BR1.12
    title: Start request order
    category: policy
    applies_to: [GuideImport, start route]
    trigger: POST /import
    statement: The checks on start run in a fixed order and the first that fails answers.
    logic: >-
      1 authentication and ownership (BR6.7); 2 onboarding is at content_source, else CONFLICT;
      3 an import exists for the property (after the lazy timeout, BR4.7), else continue — if one exists
      answer 200 with created false and codesFound empty, discard the body unread and count nothing;
      4 product pause (BR8.9), then the atomic check-and-reserve (BR8.3); 5 intake checks BR1.11, then
      BR1.1–BR1.6 or BR1.10, then extraction, scan detection (BR1.9), detection (BR2.1) and the
      accepted-text limit (BR1.15), all within BR1.8 — any refusal releases the reservation; 6 create
      the import and link its usage record in one transaction, the link conditional on the usage record still being intake and counted (BR8.3), else
      IMPORT_FILE_UNREADABLE; 7 send 201 with codesFound; 8 start the reading only after the response is
      committed (BR4.2).
    violation: The first failing check's error; no later step runs.
    source: [FR1.4, FR2.4, Q3, contract C1 request order, functional-design review R-04]

  - id: BR1.13
    title: One import per property
    category: constraint
    applies_to: [PropertyImport]
    trigger: creating an import
    statement: >-
      A property has at most one import, enforced by the store's uniqueness, so two near-simultaneous
      starts create one import; the other request answers 200 with the existing import and is not counted.
    logic: >-
      IF creating the import fails on the one-per-property rule THEN the creating transaction rolls back,
      this request's reservation is released (conditional on it still being intake, BR8.3) and the request
      answers 200 with created false, the existing import's status and codesFound empty.
    violation: Second start answers 200 created false; never a second import.
    source: [FR1.4, AC1.1.2]

  - id: BR1.14
    title: Refusals cost nothing
    category: policy
    applies_to: [ImportIntake, ImportUsage]
    trigger: any refusal before the import is created
    statement: An upload refused for any reason creates no import, counts nothing, charges nothing and sends nothing to the AI service.
    logic: IF the start request ends without a 201 THEN no PropertyImport exists for it, its reservation is released and no model call was made.
    violation: Defect.
    source: [FR2.4, AC2.1.3, AC8.1.2]

  - id: BR1.15
    title: Accepted text limit
    category: validation
    applies_to: [ImportIntake]
    trigger: code removal has finished
    statement: >-
      The text kept for reading, after codes are removed, is at most 45,000 characters. The limit is tied to
      the output token ceiling: the reply repeats the guide's own words, so a longer guide would be cut off
      and lost as TRUNCATED after it had been paid for. The two limits are changed together.
    logic: >-
      IF the redacted text is longer than 45,000 characters (UTF-16 code units) THEN refuse with
      IMPORT_FILE_UNREADABLE and the reason TEXT_TOO_LONG in details; the reservation is released (BR1.14),
      so nothing is counted or charged. IF exactly 45,000 THEN accept. Pasted text cannot reach it (BR1.10).
    violation: 422 IMPORT_FILE_UNREADABLE with reason TEXT_TOO_LONG; no import is created.
    source: [FR2.2, FR2.4, Q9, code review R-05]

  # =================================================================== BR2 — Codes and tokens
  - id: BR2.1
    title: Redact before anything else
    category: constraint
    applies_to: [CodeRedaction, ImportIntake, GuideReader]
    trigger: text has been extracted or pasted
    statement: >-
      Every extracted or pasted text passes through code detection before it is stored or sent anywhere.
      The AI port accepts only the redacted-text kind that detection alone produces, so unredacted text
      cannot be sent.
    logic: >-
      IF text is stored in PropertyImport or sent to the AI service THEN it is the redacted text returned by
      detection for this import. A scenario with a fake reader that records its input asserts that no
      made-up code from the fixture catalogue appears in what the fake received.
    violation: Defect; the port refuses any other kind of text at build time.
    source: [FR3.1, FR3.3, AC3.1.1, AC3.1.4]

  - id: BR2.2
    title: Detection catalogue — door and entry codes
    category: validation
    applies_to: [CodeRedaction]
    trigger: detection
    statement: >-
      A door code is a run of 3 to 10 digits, optionally with "#" or "*" at either end, that one of these
      keywords gives in one of the ways BR2.16 lists: door, front door, back door, gate, garage, entry,
      entrance, lock, smart lock, padlock, deadbolt, lockbox, key box, key safe, keypad, pin, pin number,
      combination, combo; and "code" after door, entry, entrance, gate, building, access, keypad, key, lock,
      padlock, deadbolt, garage, safe, unlock, buzzer, intercom, lobby, elevator, lift, pool, shed, house,
      cabin, cottage, apartment, unit, room, check-in, guest or pin. "Code" alone counts when a door or
      alarm word is near it (BR2.16 case 7). Keywords match in any case, singular or plural, with or without
      a hyphen or space ("lock-box", "Doorcode"), as either half of "door/gate code", and joined to their
      value ("door code-4821").
      Made-up examples, all detected as door_code: "door code 4821", "keypad: 4821#", "lockbox 0912", "Entry
      code is 7305", "gate code - 1597*", "key safe: 2468", "Front door 13579#", "smart lock code 8642".
    logic: IF the text matches a door-code pattern THEN replace the value with a new token of type door_code.
    violation: A missed format is a detection gap; it is added to the catalogue with a made-up example (BR11.5).
    source: [Q5, FR3.1, AC3.1.1, Q7, code reviews 1 to 4]

  - id: BR2.3
    title: Detection catalogue — alarm codes
    category: validation
    applies_to: [CodeRedaction]
    trigger: detection
    statement: >-
      An alarm code is a run of 3 to 10 digits, optionally with "#" or "*" at either end, that one of these
      keywords gives in one of the ways BR2.16 lists: alarm, alarm code, alarm pin, security code, security
      system, disarm, disarm code, arm with, disarm with. When a sentence says that the number switches the
      alarm off, the code is an alarm code even if a door is named nearer to it. Made-up examples, all
      detected as alarm_code: "alarm 1234", "Alarm code: 98765", "security code is 4321", "disarm with
      2580", "alarm pin - 0007", "Key in 4821 on the panel behind the door to disarm it".
    logic: IF the text matches an alarm-code pattern THEN replace the value with a new token of type alarm_code.
    violation: As BR2.2.
    source: [Q5, FR3.1, AC3.1.1, Q7, reading trial 2026-12-26]

  - id: BR2.4
    title: Detection catalogue — Wi-Fi passwords
    category: validation
    applies_to: [CodeRedaction]
    trigger: detection
    statement: >-
      A Wi-Fi password is the value given after a keyword that names one: "password", "pass", "passcode",
      "passphrase", "pw", "key" or "code" with Wi-Fi, wireless, internet, network, WLAN or WPA before it
      ("Wi-Fi password", "network security key", "WPA2 key"). The words password, passcode, passphrase,
      pass, pw and pwd alone count when a Wi-Fi word (wifi, wi-fi, internet, network, wlan, ssid, wireless)
      is on the same line or on the nearest line of words before or after it, or two such lines before it
      when that line is a heading (at most two words, or itself naming a password).
      The value is the next run without spaces of at least 4 characters (trailing ".", ",", ";", ")"
      removed). It may be two to five plain words, or stand in brackets or quotes, and it may follow a
      remark ("for guests", "(all lowercase)"). ":", "-", "=", "is", an arrow or a bullet may stand before
      it. A value that itself spells a label ("Wifi password: wifipassword") is removed. The network's own
      label and name are never taken for the password (BR2.5).
      Made-up examples, all detected as wifi_password: "Wi-Fi password: SunnyDays2024", "wifi pw:
      blueheron77", "WiFi key - Palm!Tree9", "Network: SeaBreeze_Guest / Password: tide-pool-42", "Wi-Fi
      password: blue heron 77", and on two lines "Wi-Fi: SeaBreeze_Guest" then "pw: Seashell#88".
    logic: IF the text matches a Wi-Fi password pattern THEN replace the value with a new token of type wifi_password.
    violation: As BR2.2.
    source: [Q5, FR3.1, AC3.1.1, Q7, code reviews 1 to 4]

  - id: BR2.5
    title: What is not a code
    category: validation
    applies_to: [CodeRedaction]
    trigger: detection
    statement: >-
      A Wi-Fi network name is never a code. Without one of the BR2.2–BR2.4 keywords giving it, a number is
      not a code: phone numbers ("call 555-0142"), street numbers ("1234 Ocean Ave"), postal codes
      ("90210"), years ("built 1998"), counts ("sleeps 6"). Near a keyword, two groups are told apart. Never
      a code: clock times and "3pm", ordinals, durations written as one word ("30min"), prices ("$120"),
      approximate counts of up to three digits ("~35") and dates ("12/26/26"). Not a code unless straight
      after the keyword or after an instruction to enter it: a street address, a range ("2-4 people"), a
      size ("423-acre") and a page number alone on its line ("22/54"). A measure ("300 metres") is not a
      code after a word that only names a place ("the gate is 300 metres away"), but after a word that names
      a code or what it goes into (BR2.16 case 2) it is removed, because the cost is one Keep ("the keypad
      stands about 300 metres up the road"). Also not codes: the number after zip, promo, booking, voucher,
      flight and similar "codes" (BR2.16 case 7), "code of conduct", and "101 different combinations" with
      no door or lock near. Made-up negative examples that must stay as text: "Network: SeaBreeze_Guest",
      "Wi-Fi name: Harbor House 5G", "Call Dana on 555-0142", "Check-in from 15:00", "1234 Ocean Ave",
      "Entry: $20 (2-4 people)", "Tickets at the gate or online" with "22/54" alone on the next line.
    logic: >-
      IF a value is the network name in a Wi-Fi line, a number no keyword gives, or in the first group above
      THEN it stays as text. IF it is in the second group THEN it stays as text only when it is neither
      straight after the keyword nor after an instruction to enter it.
    violation: A false positive is accepted (BR2.6); the negative catalogue is a test oracle against obvious over-reach.
    source: [Q5, AC4.2.1, Q7, reading trial 2026-12-26]

  - id: BR2.6
    title: When in doubt, remove
    category: policy
    applies_to: [CodeRedaction]
    trigger: detection meets an ambiguous match
    statement: >-
      A false positive costs the host one Keep; a miss sends a code to the AI service. Where a keyword gives
      a value within three words that holds a digit but has an unusual shape (made-up example: "door code
      B4821"), the run is treated as a code. A door or alarm value with no digit at all (made-up example:
      "door code BLUE") is not found: after "door code" plain words are far more often ordinary text ("door
      code is on the fridge"), and taking them would remove guide text. This is a named limit of detection,
      not a protection.
    logic: >-
      IF a keyword of BR2.2 or BR2.3 is present, a run holding at least one digit follows within its first
      three words, the run is at least 3 characters long and BR2.5 does not exclude it THEN treat it as a
      code, even if its shape is unusual. Further away only a plain keypad run (digits with an optional "#"
      or "*") counts. Wi-Fi passwords need no digit (BR2.4).
    violation: None; this is the tie-break.
    source: [Q5, FR3.1, Q7]

  - id: BR2.7
    title: Detection is best effort and never claims completeness
    category: policy
    applies_to: [CodeRedaction, GuideImport]
    trigger: any response about codes
    statement: No response, status or field says every code was found. The count returned is "codes found", never "codes in the guide".
    logic: IF a response describes detection THEN it reports only the codes found.
    violation: Defect.
    source: [FR3.4, AC3.1.1]

  - id: BR2.8
    title: Every occurrence is removed
    category: constraint
    applies_to: [CodeRedaction]
    trigger: after BR2.2–BR2.4 have run
    statement: >-
      Every further occurrence of a detected value anywhere in the text, compared without regard to case and
      including inside a longer word, is also replaced, each by its own new token of the same type. The
      redacted text therefore contains no character run equal to any detected value.
    logic: >-
      FOR each detected value V, WHILE V occurs in the redacted text THEN replace that occurrence with a new
      token of V's type and add a DetectedCode for it with the same value and its own context.
      The other spellings of V are searched for in the same way: without its "#", "*", quotes or gaps, so
      "Lockbox: #7391" also removes a later "enter 7391".
    violation: Defect; the AC7.1.3 scenario searches every stored record for every code value.
    source: [FR3.2, AC3.1.3, AC7.1.3]

  - id: BR2.9
    title: Token format and numbering
    category: constraint
    applies_to: [CodeRedaction, PropertyImport]
    trigger: a code is replaced
    statement: >-
      Each replaced occurrence becomes exactly one token "⟦code:n⟧", with n numbered from 1 in order of
      position in the final text, unique within the import, never reused and never renumbered.
    logic: IF a token is created THEN its n is one more than the highest n already in this import.
    violation: Defect.
    source: [SR1, AC3.1.1]

  - id: BR2.10
    title: No foreign token-like text
    category: constraint
    applies_to: [CodeRedaction]
    trigger: before detection
    statement: >-
      The token bracket characters "⟦" and "⟧" in the source text are replaced by plain "[" and "]" before
      detection, so the only bracketed tokens in an import are its own.
    logic: IF the source text contains "⟦" or "⟧" THEN replace each with "[" or "]" respectively.
    violation: Defect.
    source: [SR1, SR2]

  - id: BR2.11
    title: Surrounding words
    category: calculation
    applies_to: [CodeRedaction, CodeTokenMetadata]
    trigger: a token is created
    statement: >-
      A token's context is up to five words before and five words after it, taken from the redacted text,
      with the token itself in place, at most 160 characters. Other codes inside it appear as their tokens.
      It never contains any character run of any code value detected in this request.
    logic: >-
      Take the five words on each side, stopping at a line break; IF the result is over 160 characters THEN
      drop words from the outer ends; IF any word contains a detected value (case-insensitive) THEN drop that
      word. Made-up example — text "Front door code 4821 then press the lock" gives context
      "Front door code ⟦code:1⟧ then press the lock".
    violation: Defect; checked by the AC7.1.3 scenario.
    source: [Q5, AC7.1.1, AC7.1.3, AC5.1.1]

  - id: BR2.12
    title: Code values live only in the upload request and its response
    category: constraint
    applies_to: [GuideImport, ImportIntake, CodeRedaction]
    trigger: POST /import
    statement: >-
      Code values are held only in the memory of the upload request and are returned only in that 201
      response's codesFound. They are never stored, logged, cached, returned by status, contents, edit,
      retry, stop, delete or any error, and never placed in a background reading.
    logic: >-
      IF any response other than the 201 start response, or any stored record, contains a code value THEN
      that is a defect. The 201 response carries no-store caching.
    violation: Defect; caught by the canary scenario (BR9.4) and the AC3.1.3 scenario.
    source: [FR3.2, AC3.1.2, AC3.1.3]

  - id: BR2.13
    title: Code value bounds
    category: validation
    applies_to: [CodeRedaction]
    trigger: a code is detected
    statement: >-
      A digit code is 3 to 10 digits; a value of unusual shape (BR2.6) and a Wi-Fi password have no upper
      length for removal. The value carried in codesFound is 1 to 120 characters.
    logic: >-
      IF a run after a door or alarm keyword is shorter than 3 characters, or a value after a Wi-Fi keyword
      is shorter than 4, THEN it is not a code and stays as text (made-up examples: "door code 12", "Wi-Fi
      password: abc"). IF a removed value is longer than 120 characters THEN all of it is replaced by the
      token and codesFound carries its first 120.
    violation: None; bounds keep codesFound within its contract.
    source: [Q5, contract CodeFound]

  - id: BR2.14
    title: Token accounting on the reply
    category: calculation
    applies_to: [GuideReader parser, CodeTokenMetadata]
    trigger: a reply has passed the shape check
    statement: >-
      Every token sent must come back exactly once, in a section body, an unplaced item or
      wifiPasswordToken. A token that the guide itself labels as a Wi-Fi password is never shown as the code
      of a door, lock, gate, keypad or alarm.
    logic: >-
      IF a token sent does not come back THEN its readingPlacement is lost (the reading does not fail). IF a
      token comes back more than once THEN keep the first occurrence in reading order (details, then
      sections in order, then unplaced) and remove the rest. IF a token-like string comes back that was not
      sent THEN remove it. IF a token that the guide labels as a Wi-Fi password stands, in the reply, after
      a nearer door, lock, gate, keypad or alarm word than Wi-Fi word (the section title counts) THEN remove
      it there; unless it also has a place of its own elsewhere in the reply, its readingPlacement is lost.
      OTHERWISE readingPlacement is section, unplaced or wifi_password. How the label is read as built: from
      the 80 characters before the token on its own line, or from the line above when the token stands alone
      on its line; the label is Wi-Fi when the last Wi-Fi word there (wifi, wi-fi, network, ssid) comes
      after the last entry word (door, gate, lock, smart lock, key box, lock box, keypad, alarm, entry).
      Made-up example: a guide prints "Wi-Fi password: ⟦code:1⟧" on one page and "Wi-Fi: ⟦code:2⟧" on
      another; a reply section "Smart lock" with the body "Code: ⟦code:2⟧" keeps the word "Code:" and loses
      the token.
      NOT YET MET, a code change still to be made at this unit's code step: a line that says only "Password:
      ⟦code:2⟧" under a separate network line has no Wi-Fi word of its own, so today that token can still be
      shown as a lock code. Detection already gives such a token the type wifi_password (BR2.4), so the
      change is to treat every token of that type as labelled Wi-Fi, with this example as its regression
      test.
    violation: Never fails the reading; lost tokens are shown to the host as "We couldn't tell where this went".
    source: [SR2, AC4.2.8, Q8, reading trial 2026-12-26]

  - id: BR2.15
    title: What is kept about a code
    category: constraint
    applies_to: [PropertyImport, CodeTokenMetadata]
    trigger: the import is created and every later write
    statement: >-
      For each token the import keeps its token, type, surrounding words, reading placement and the host's
      choice (keep, discard, or none yet). Never the value — a section holding a kept code stores its token.
    logic: IF a write to PropertyImport would include a code value THEN refuse the write.
    violation: Defect.
    source: [AC7.1.1, AC7.1.2, SR1]

  - id: BR2.16
    title: Where a door or alarm code may stand
    category: validation
    applies_to: [CodeRedaction]
    trigger: a keyword of BR2.2 or BR2.3, or a digit run near one
    statement: >-
      The ways a keyword gives a value. Every search is bounded, so detection takes time in proportion to the
      length of the text. All examples are made up.
      Case 1, just after: within three words of the keyword, not counting ":", "-", "=", "is". A shorter
      number ("Gate 1:") is passed over and the three words start again.
      Case 2, later in the sentence: up to 12 words after a keyword that names a code or what it goes into
      (code, pin, number, combination, keypad, lockbox, box, safe): "The door code for your stay with us is 4821".
      Case 3, groups and lists: digit groups written apart on one line are one value up to 10 digits
      ("73 91"); values joined by a comma, "/", "and", "or" or "then" are all taken, each with up to three
      words about it ("4821 (day), 7391 (night)"); a second number that "is" or ":" gives on the same line is
      taken too, and after a room word only that one ("The door code for room 204 is 4821").
      Case 4, before the keyword: a number the sentence says to enter, or says opens or is for something, when
      a door or alarm word is in the same sentence ("Use 4821 to open the front door", "4821 is the alarm code"),
      or an instruction to enter a number "to open", "to unlock" or "to get in" with neither word named.
      Case 5, in a later sentence: 4 to 8 digits that a sentence says to use, enter, type, press, punch or
      input, within 20 words after a door or alarm word ("Door code is 4821. If it fails, use 7391").
      Case 6, other wordings: 4 to 8 digits after "opens with" or "unlocked using", when a door or alarm word
      is within the 20 words before or the number ends its phrase; and 4 to 6 digits given as "the number",
      with a door or alarm word within the 20 words before, unless the sentence is about another kind of
      number (phone, taxi, booking, house or room number).
      Case 7, "code" alone: when a door or alarm word is within the 20 words before it (five after zip, promo,
      booking and similar words), or, for 4 to 8 digits in its sentence, within the 10 words after the number
      in that sentence or the next ("Code: 4821 (front door)"), or in "the code to get in".
    logic: >-
      IF a run fits any case AND BR2.5 does not exclude it THEN replace it with a new token of the type of the
      keyword or context word that gave it, after BR2.3's alarm check. IF two cases find the same run THEN it
      is one value.
    violation: A missed wording is a detection gap; it is added here with a made-up example (BR11.5).
    source: [Q7, code reviews 1 to 4, reading trial 2026-12-26]

  # =================================================================== BR3 — Reading (AI port and parser)
  - id: BR3.1
    title: Request shape
    category: constraint
    applies_to: [GuideReader AI adapter]
    trigger: a model call is made
    statement: >-
      Each call sends fixed instructions in the instructions position and only the redacted text in the
      content position; guide text never appears in the instructions. No tools are offered. Temperature is
      0. The target is the AI service's US cross-region inference profile. The output is capped at the
      output token ceiling set in NFR design.
      The instructions ask for: details only as stated, with null for the rest; a postal address and not a
      town alone; smoking as allowed only when it is allowed indoors; the guide's full wording in a section
      when a detail field cannot hold it; the guide's own headings as sections; the home's description and
      amenities; entry codes in the section about getting in; every other sentence in a section or in
      unplaced; and positions for details only. They ask to leave out what a printed web page adds around
      the guide (menus, repeated page headers and numbers, photo captions, map pins). An instruction is a
      request, not a safeguard: what must hold is checked by BR2.14 and BR3.3 to BR3.8. A change to the
      instructions calls for the hand-run reading check before release (BR11.1).
    logic: >-
      IF a call would carry tools, put guide text in the instructions, or target anything other than the
      configured US inference profile THEN it is a defect. A request-shape test with a stubbed client asserts all four.
    violation: Defect; caught by the request-shape test.
    source: [FR4.2, FR4.8, AC4.2.7, Q8]

  - id: BR3.2
    title: Guide text is data
    category: policy
    applies_to: [GuideReader]
    trigger: a guide contains instructions aimed at the AI service
    statement: >-
      Instructions inside a guide are content. The reply is only ever parsed as data, and a reply carrying
      a tool call fails the reading.
    logic: IF the reply asks for a tool, or is anything other than one data object THEN the reading fails (BR3.3).
    violation: Reading fails; nothing from the reply is used.
    source: [FR4.8, AC4.2.5]

  - id: BR3.3
    title: Shape check
    category: validation
    applies_to: [GuideReader parser]
    trigger: a reply is received
    statement: >-
      Exactly one parser turns the reply into a ReadingResult. The adapter hands it over as untyped data.
    logic: >-
      IF the reply has no content THEN EMPTY. IF it stopped at the output ceiling THEN TRUNCATED. IF it was
      filtered or refused THEN REFUSED. IF it requests a tool THEN TOOL_CALL. IF it ended normally THEN its
      single text block must parse as one data object matching the ReadingResult schema (details, sections,
      unplaced, optional sources; unknown fields ignored), ELSE OFF_SCHEMA. The schema allows at most 200
      sections, 500 unplaced items and 1,000 sources; more is OFF_SCHEMA. Any other stop reason is
      OFF_SCHEMA. Two harmless differences are accepted: an unplaced item given as a plain string instead of
      an object with its text, and one code fence around the whole object.
    violation: The attempt ends as failed with READING_FAILED (BR4.5); nothing from the reply is stored or shown.
    source: [FR4.7, AC4.2.5, Q8, reading trial 2026-12-26]

  - id: BR3.4
    title: Details mapping
    category: validation
    applies_to: [GuideReader parser, ReviewDetails]
    trigger: a reply passed BR3.3
    statement: >-
      Address, check-in and check-out times (HH:MM, 24-hour), Wi-Fi network name (up to 120 characters),
      pets, smoking and parties rules, and contact name and email are taken into their fields. A field the
      reply does not give is null; a house rule not mentioned stays null, shown as "Not stated". Nothing is
      guessed. A town, area or region alone is not an address. Smoking allowed only outside is "not
      allowed"; this one rests on the instructions (BR3.1), and the host sees and can correct it on the
      review page.
    logic: >-
      IF a time is not a valid HH:MM THEN that field is null. IF a house rule is absent or not true/false
      THEN it is null. IF a field is missing THEN it is null. IF an address holds no digit and no word for a
      street or a building THEN the field is null and the text becomes an unplaced item, so the host still
      sees it. IF the network name comes back all in capitals AND the text sent also writes the same name as
      a whole word in mixed case THEN take that spelling, because network names are case-sensitive. Any
      token or token bracket in a detail is removed.
    violation: The field is left empty; the reading does not fail for one bad field.
    source: [FR4.3, FR4.5, AC4.2.1, AC4.2.3, Q8, reading trial 2026-12-26]

  - id: BR3.5
    title: Sections and "Didn't fit anywhere"
    category: validation
    applies_to: [GuideReader parser]
    trigger: a reply passed BR3.3
    statement: >-
      Each reply section becomes a section (title 1 to 200 characters, body as given); a section about
      local tips is an ordinary section. Text marked as fitting nowhere becomes unplaced items. Each gets a
      new identifier unique within the import.
    logic: >-
      IF a section has an empty title THEN its body becomes an unplaced item. IF a title is longer than 200
      characters THEN it is cut at 200. IF a section body or an unplaced item is a passage of at least 40
      characters of our own instructions that the guide does not contain THEN drop it.
    violation: None beyond the stated mapping.
    source: [FR4.3, AC4.2.2, Q8, reading trial 2026-12-26]

  - id: BR3.6
    title: Contact phone goes to "Didn't fit anywhere"
    category: policy
    applies_to: [GuideReader parser]
    trigger: the reply holds a contact phone
    statement: The product has no saved contact phone yet, so a phone number in the reply is never a detail.
    logic: IF the reply gives a contact phone THEN add it as an unplaced item and leave no phone field.
    violation: None.
    source: [AC4.2.4, FR4.3]

  - id: BR3.7
    title: Wi-Fi password position
    category: validation
    applies_to: [GuideReader parser]
    trigger: the reply names a Wi-Fi password token
    statement: wifiPasswordToken is accepted only if it is one of the tokens sent.
    logic: IF wifiPasswordToken is not a token sent THEN set it to null and treat the string as foreign (BR2.14).
    violation: Field left empty.
    source: [AC4.2.1, SR2]

  - id: BR3.8
    title: Where each item came from
    category: validation
    applies_to: [GuideReader parser, PropertyImport.sources]
    trigger: the reply includes sources
    statement: >-
      The product finds where each section, unplaced item and text detail came from by looking for its words
      in the text sent; the AI service is asked for positions of details only, because positions for every
      section made replies overrun the output ceiling. An item is found whole, ignoring line breaks, or from
      its first sentence to its last. A position the reply gives is used only for an item the product did
      not find. Source spans are kept only when they fall inside the text sent; an item without a span has
      none.
    logic: >-
      IF the item's words are found THEN its span is where they stand. ELSE IF its first and last sentences
      are found in order AND the stretch between is at most twice the item's length THEN its span is that
      stretch. ELSE IF the reply gives a span THEN use it, unless its start is negative, start >= end, or
      end is beyond the text. ELSE the item has no span.
    violation: The item shows no highlight.
    source: [FR4.4, AC6.2.4, Q8, reading trial 2026-12-26]

  - id: BR3.9
    title: Throttling retries
    category: policy
    applies_to: [GuideReader]
    trigger: a call is refused for throttling
    statement: >-
      A throttled call is retried at most twice (three calls in all), only for throttling, with exponential
      back-off with full jitter from a 2-second base capped at 8 seconds. The AI client's own retries are off,
      so these are the only retries. Every call is charged before it is sent; a throttled one, which the
      service refused, is then settled at zero (BR8.6).
    logic: >-
      IF a call is throttled AND fewer than three calls were made in this attempt AND the wait plus a full
      next call would end within the 10-minute limit (BR4.8) THEN wait and retry. ELSE the attempt fails with THROTTLED.
      Each retry call, like the first, is charged and sent only after BR4.4's currency check passes in the
      same transaction as its provisional charge; if the attempt is no longer current, the retry is not sent.
    violation: The attempt ends as failed with READING_FAILED.
    source: [AC4.2.6, team Code Style (retries on billed calls), functional-design review R-02]

  - id: BR3.10
    title: Per-call time limit
    category: constraint
    applies_to: [GuideReader]
    trigger: a call is in flight
    statement: Each call is abandoned after 240 seconds, long enough for a reply at the output ceiling.
    logic: IF 240 seconds pass without a reply THEN abort the call; the outcome is TIMEOUT (not retried).
    violation: The attempt ends as failed with READING_FAILED.
    source: [contract C3 timeouts, Q9]

  - id: BR3.11
    title: Read never throws for a model or network failure
    category: policy
    applies_to: [GuideReader]
    trigger: any call outcome
    statement: >-
      The reader always returns either ok with the result, or failed with a content-free code
      (EMPTY, TRUNCATED, REFUSED, OFF_SCHEMA, TOOL_CALL, THROTTLED, TIMEOUT, UNAVAILABLE, NOT_CONFIGURED),
      and in both cases the usage of every call sent.
    logic: IF the AI client raises an error THEN it is caught inside the adapter, mapped to a code, and its message discarded.
    violation: Defect; a raw client error never reaches the error handler (BR9.2).
    source: [FR11.4, contract C3]

  - id: BR3.12
    title: The real model is never called by automated checks
    category: policy
    applies_to: [GuideReader, test suites, CI]
    trigger: any automated test or pipeline run
    statement: >-
      Automated checks use the fake reader only. With no reader configured the default reader returns
      NOT_CONFIGURED without any network call. The fake records the exact text it receives and can reply
      good, empty, truncated, off-schema, refused, with a tool call, slowly, throttled, and with a guide
      carrying hidden instructions (which must come back as data).
    logic: IF a test or pipeline job runs THEN the reader is the fake or the default; the real reader is selected only by production configuration or by the trial script.
    violation: Defect.
    source: [NFR9, AC9.3.3, AC3.1.4]

  # =================================================================== BR4 — Background reading and attempts
  - id: BR4.1
    title: Reading state is in the database
    category: constraint
    applies_to: [ImportReadingRunner, ImportStore]
    trigger: any reading
    statement: All reading state lives in PropertyImport, never in one server's memory, so any server can answer a status read.
    logic: IF a server needs to know a reading's state THEN it reads PropertyImport.
    violation: Defect.
    source: [FR4.6, AC4.6.1]

  - id: BR4.2
    title: Reading starts after the response
    category: policy
    applies_to: [ImportReadingRunner, GuideImport]
    trigger: 201 start response or 202 retry response committed
    statement: The reading starts in the same server only after the start or retry response has been committed.
    logic: IF the response was not committed (for example the connection dropped before sending) THEN the reading still starts once the import exists, because the import and its usage record are committed first.
    violation: None.
    source: [ADR-001, AC3.1.2]

  - id: BR4.3
    title: Attempt identity
    category: constraint
    applies_to: [PropertyImport, ImportReadingRunner, ImportUsage]
    trigger: start, retry, every runner write, the timeout, every usage settlement
    statement: >-
      Each reading attempt has a number: 1 at creation, plus one on every retry. The result write, the
      AI-request time write, the timeout transition and the settlement of a call's charge take effect only
      when the import's attempt number still equals the attempt that produced them.
    logic: >-
      IF the import no longer exists, OR its attemptNumber differs from the writer's attempt THEN the write
      changes nothing and the late result is discarded unseen.
      Every such write is a conditional update whose condition is (import id, status reading, attemptNumber
      = the writer's attempt); "changes nothing" means it matched zero rows. Where a runner step must prove
      the attempt is current without changing the import's content (the charge before calls 2 and 3, BR4.4;
      the settlement of a charge, BR8.6), it uses a currency touch: a conditional update with that same
      condition that sets only updatedAt (never version), run inside the same transaction as the step's other
      writes. The touch holds the import row's lock until that transaction commits, so a stop, delete,
      timeout or retry of the same import waits for it or wins before it; matching zero rows rolls the whole
      transaction back.
    violation: Write is a no-op; a late reply after a timeout and retry neither overwrites the new reading nor is charged twice.
    source: [Q1, domain design R-01, AC4.6.3, AC4.5.2, functional-design review R-02, R-06]

  - id: BR4.4
    title: Record the AI-request time and check the attempt before every call
    category: constraint
    applies_to: [ImportReadingRunner, ImportUsage]
    trigger: before every call of an attempt (call 1, and calls 2 and 3 after throttling)
    statement: >-
      No call is charged or sent unless the attempt is still current at that moment. Before call 1, one
      transaction writes currentAttemptAiRequestSentAt (a conditional update on id, status reading and the
      same attempt number, BR4.3), creates the call's provisional charge and adds it to the month's spend
      (BR8.6). Before calls 2 and 3, one transaction runs the BR4.3 currency touch and creates that call's
      provisional charge with its spend increment. Only after that transaction commits is the call sent.
    logic: >-
      IF the conditional write or the currency touch matches zero rows (stopped, deleted, timed out or retried)
      THEN the transaction rolls back: no charge is created and no call is sent; the attempt ends silently.
      A stop that commits after this transaction sees currentAttemptAiRequestSentAt set and counts (BR5.1); a
      stop that commits before it makes it match zero rows. There is no moment at which a call is sent but
      the stop records stopped_before_request.
    violation: The attempt ends silently; no call.
    source: [AC4.6.4, AC4.5.2, functional-design review R-02]

  - id: BR4.5
    title: Outcome classification
    category: calculation
    applies_to: [ImportReadingRunner]
    trigger: the reader returns
    statement: An attempt ends ready, almost_nothing or failed.
    logic: >-
      IF the reader returned ok AND the result has at least one section or at least one non-null detail
      (wifiPasswordToken counts as a detail) THEN ready (with or without codes).
      IF ok AND no section and no detail, even with unplaced items THEN almost_nothing.
      IF failed THEN failed with failureCode READING_FAILED; the usage outcome is failed_shape for EMPTY,
      TRUNCATED, REFUSED, OFF_SCHEMA or TOOL_CALL and failed_product otherwise.
      IF an internal error stops the runner THEN failed READING_FAILED, failed_product.
    violation: None.
    source: [FR5.4, FR5.5, AC4.4.2, AC4.4.3, AC4.2.5]

  - id: BR4.6
    title: The result write
    category: constraint
    applies_to: [ImportReadingRunner, ImportStore]
    trigger: an attempt ends
    statement: >-
      The result is written in one conditional write: status, failureCode, currentAttemptFinishedAt, the
      reading result, the review initialised from it with every code choice empty, sources, each token's
      reading placement, and version plus one; with the outcome on the usage record in the same transaction.
    logic: >-
      IF the import exists AND status is reading AND attemptNumber matches THEN write and record the outcome
      (BR8.4). ELSE write nothing and show nothing.
    violation: No-op for a stale attempt; a reply after stop or delete writes nothing (AC4.5.2).
    source: [AC4.5.2, AC4.6.3, AC7.1.1]

  - id: BR4.7
    title: Lazy 10-minute timeout on every read
    category: policy
    applies_to: [GuideImport, ImportStore, ImportUsage]
    trigger: >-
      every read of an import's state — status, contents, edit, retry, stop, delete, save, start finding an
      existing import, and the allowance (for the account's imports)
    statement: >-
      Before any of those operations uses the import, an import that has been reading for more than
      10 minutes since currentAttemptStartedAt is moved to failed with failureCode TIMED_OUT.
    logic: >-
      IF status is reading AND now - currentAttemptStartedAt > 10 minutes THEN, conditional on the same
      attemptNumber and status reading: status failed, failureCode TIMED_OUT, currentAttemptFinishedAt now,
      version plus one; usage outcome timed_out; release the count (BR8.4); leave the provisional charge (BR8.5).
      At exactly 10 minutes the import is still reading; at 10 minutes and 1 second it is failed.
    violation: None; this is how every reading reaches an end.
    source: [Q4, contract R-02, AC4.6.2, AC4.6.3, FR5.5]

  - id: BR4.8
    title: The runner stops before the limit
    category: policy
    applies_to: [ImportReadingRunner, GuideReader]
    trigger: a retry wait or a new call
    statement: >-
      The runner never starts a call or a retry wait that could end after 10 minutes from
      currentAttemptStartedAt. Each server runs at most 2 readings at a time and keeps the rest waiting in
      its memory; waiting uses up the same 10 minutes. The first call needs 270 seconds left: one full call
      and a 30-second margin.
    logic: >-
      IF the attempt reaches its first call with under 270 seconds left THEN send and charge nothing and end
      it as BR4.7 does: failed with TIMED_OUT, usage outcome timed_out, count released, conditional on the
      attempt still being current. IF, after a throttled call, now + the next wait + 240 seconds would pass
      the 10-minute mark THEN fail the attempt with THROTTLED instead of waiting.
    violation: The attempt ends as failed.
    source: [contract C3 retry, Q9]

  - id: BR4.9
    title: A lost server leaves no stuck reading
    category: policy
    applies_to: [ImportReadingRunner]
    trigger: the server running a reading stops (deploy, scale-in, crash)
    statement: >-
      No other server needs anything from the lost one. The reading ends as completed if the result was
      written, or as the BR4.7 failure. On an orderly shutdown the runner may abort its calls and write the
      failed outcome itself; this is optional.
    logic: IF no result is written within 10 minutes THEN BR4.7 ends the reading on the next read.
    violation: None.
    source: [AC4.6.3, FR4.6]

  - id: BR4.10
    title: Every final failure is told apart
    category: policy
    applies_to: [GuideImport]
    trigger: the owner app needs to show the cannot-read screen
    statement: >-
      Each cannot-read case has its own server signal, so the owner app can show the right message and move
      focus to the screen's heading: scan is the IMPORT_FILE_SCANNED error (no import exists); almost nothing
      is status almost_nothing; a product-side failure or timeout is status failed with READING_FAILED or TIMED_OUT.
    logic: IF the owner app reads the status or the start error THEN exactly one of these signals applies.
    violation: None; focus handling itself is realised by U3.
    source: [AC4.4.1, AC4.4.2, AC4.4.3, AC4.4.4]

  # =================================================================== BR5 — Stop, delete, retry, lifecycle
  - id: BR5.1
    title: Stop
    category: policy
    applies_to: [GuideImport, ImportStore, ImportUsage]
    trigger: POST /import/stop
    statement: >-
      Stop is allowed only while reading. It deletes the import. It counts towards the 5 only if the AI
      request had been sent; the response says whether it counted, and the status said so beforehand through
      aiRequestSent.
    logic: >-
      After BR4.7: read the import and observe its status, attemptNumber and currentAttemptAiRequestSentAt
      (set or empty). IF status is not reading THEN IMPORT_STATE_CONFLICT. ELSE in one transaction delete the
      import by a conditional delete matching its id, status reading, the observed attemptNumber and the
      observed currentAttemptAiRequestSentAt (empty, or that exact time). Because the observed values are in
      the delete's condition, a delete that removes one row removed a row carrying exactly those values, and
      the count decision is taken from them: IF the removed row's currentAttemptAiRequestSentAt was set THEN
      usage outcome stopped_after_request and the count is kept ELSE stopped_before_request and the count is
      released (BR8.4), in the same transaction. Answer counted true or false.
      IF the conditional delete removes nothing (the runner wrote the AI-request time, or a timeout, result
      write, or parallel stop or delete committed in between) THEN roll back, re-read the import and decide
      again from the top: gone answers IMPORT_NOT_FOUND; no longer reading answers IMPORT_STATE_CONFLICT;
      still reading repeats the conditional delete with the newly observed values. The AI-request time is
      written at most once per attempt and a reading import cannot change attempt, so the second try
      normally settles it; after three tries the answer is INTERNAL_ERROR and nothing has changed.
    violation: 409 IMPORT_STATE_CONFLICT with the status in details; 404 IMPORT_NOT_FOUND.
    source: [FR5.2, AC4.5.1, AC4.5.2, AC8.1.2, functional-design review R-02]

  - id: BR5.2
    title: A late reply writes nothing
    category: constraint
    applies_to: [ImportReadingRunner, ImportUsage]
    trigger: a reply arrives after stop, delete, timeout or retry
    statement: >-
      A reply for an import that no longer exists, or for an attempt that is no longer current, writes nothing,
      shows nothing, and does not settle its call's charge, so the provisional worst-case charge stands.
    logic: IF BR4.3's condition fails THEN discard the reply and its usage.
    violation: None.
    source: [Q1, AC4.5.2, AC8.1.2]

  - id: BR5.3
    title: Delete
    category: policy
    applies_to: [GuideImport, ImportStore]
    trigger: DELETE /import
    statement: >-
      Delete is allowed in any state; while reading it behaves exactly as Stop. It never gives back a count
      already kept: the usage record outlives the import.
    logic: >-
      IF status is reading THEN apply BR5.1. ELSE delete the import by a conditional delete matching its id
      and the observed status and version; the usage record is unchanged. IF it removes nothing (a retry
      made it reading, or an edit or parallel delete committed) THEN re-read and decide again from the top,
      at most three times, then INTERNAL_ERROR.
    violation: 404 IMPORT_NOT_FOUND when there is no import.
    source: [FR7.10, AC7.2.1, AC8.1.4]

  - id: BR5.4
    title: Retry
    category: policy
    applies_to: [GuideImport, ImportStore, ImportUsage, ImportReadingRunner]
    trigger: POST /import/retry
    statement: >-
      Retry is allowed only from failed. It starts a new attempt from the stored redacted text, without
      detecting codes again, after checking the pause and reserving a count again.
    logic: >-
      After BR4.7, quick checks on the read import, in this order: IF status is not failed THEN
      IMPORT_STATE_CONFLICT. IF version differs THEN IMPORT_VERSION_STALE. IF paused THEN IMPORTS_PAUSED.
      Then ONE transaction does all of the following, and they take effect together or not at all:
      (a) a conditional update of the import matching (id, status failed, version = the sent version) that
      sets attemptNumber plus one, status reading, failureCode null, currentAttemptStartedAt now,
      currentAttemptAiRequestSentAt and currentAttemptFinishedAt null, readingResult and review cleared,
      version plus one; (b) the atomic check-and-reserve (BR8.3) for the current month on the existing usage
      record; (c) usage outcome reading, countsTowardsLimit true, monthKey the current month.
      IF (a) matches zero rows (a second tab retried or the import changed since the quick checks) THEN roll
      back, so no reservation is held, re-read the import and answer: gone IMPORT_NOT_FOUND; status not
      failed IMPORT_STATE_CONFLICT; otherwise IMPORT_VERSION_STALE.
      IF (b) finds the monthly limit or a cap on charged attempts (BR8.13) reached THEN roll back, so (a) is
      undone too, and answer IMPORT_LIMIT_REACHED.
      Of two tabs retrying at version N, exactly one transaction matches; the other reserves nothing.
      After commit answer 202 and start the reading (BR4.2).
    violation: 409 or 429 as stated; nothing changes.
    source: [AC4.4.3, AC8.1.2, FR5.5, Q1, functional-design review R-03, Q9]

  - id: BR5.5
    title: When an import is deleted
    category: policy
    applies_to: [PropertyImport]
    trigger: save, delete, stop, property deletion, account deletion
    statement: >-
      An import is deleted only by Save, Delete, Stop, or with its property or account. No timer or scheduled
      job deletes it. Its usage record survives all of these except account deletion.
    logic: IF the property or account is deleted THEN its import is deleted with it (cascade).
    violation: Defect.
    source: [FR8.2, AC7.2.1]

  # =================================================================== BR6 — Import record, edits, ownership
  - id: BR6.1
    title: What the import holds
    category: constraint
    applies_to: [PropertyImport]
    trigger: every write
    statement: >-
      The import holds the redacted text, the reading result, sources, the host's edits as they are made,
      each token's metadata and choice, the attempt number, the version and the current attempt's times.
      Never a code value, a Wi-Fi password value, the PDF, or a file name.
    logic: IF a write carries any of the forbidden items THEN refuse it.
    violation: Defect; the AC7.1.3 scenario searches every stored record.
    source: [FR8.1, AC7.1.1, AC7.1.3]

  - id: BR6.2
    title: Contents read
    category: validation
    applies_to: [GuideImport]
    trigger: GET /import/contents
    statement: Contents are available when status is ready or almost_nothing; never while reading or failed.
    logic: After BR4.7, IF status is reading or failed THEN IMPORT_STATE_CONFLICT with the status in details.
    violation: 409 IMPORT_STATE_CONFLICT.
    source: [contract C1, AC7.1.1]

  - id: BR6.3
    title: Optimistic version on every write
    category: constraint
    applies_to: [PropertyImport, edit, retry, save routes]
    trigger: PATCH /import, POST /import/retry, POST /import/save
    statement: >-
      Every write the host makes carries the version it was based on. A stale version is refused and nothing
      changes; the owner app shows "This import changed in another tab." with "Load the latest version" and
      does not reload by itself.
    logic: >-
      IF the sent version differs from the import's version THEN IMPORT_VERSION_STALE. ELSE write and set
      version plus one. The check is made by the write itself, never by a read followed by an unconditional
      write: the edit and the retry are conditional updates matching (id, expected status, version = the sent
      version), and Save's delete matches (id, the version the save was based on) (BR6.4, BR5.4, BR7.4). A
      write that matches zero rows changed nothing, and the request re-reads the import to choose between
      IMPORT_NOT_FOUND, IMPORT_STATE_CONFLICT and IMPORT_VERSION_STALE.
    violation: 409 IMPORT_VERSION_STALE.
    source: [AC7.1.5, ADR-010, domain design R-06, functional-design review R-03]

  - id: BR6.4
    title: Edit
    category: validation
    applies_to: [GuideImport, ImportStore]
    trigger: PATCH /import
    statement: >-
      An edit replaces the whole review. It is allowed only when status is ready. The body refuses unknown
      fields and has no Wi-Fi password field. wifiPasswordToken may be cleared but never set to a token other
      than the one the reading placed there. Section titles are 1 to 200 characters.
    logic: >-
      After BR4.7: IF status is not ready THEN IMPORT_STATE_CONFLICT. IF BR6.3 fails THEN IMPORT_VERSION_STALE.
      IF the body has an unknown field, a bad time format, or an invented wifiPasswordToken THEN VALIDATION_ERROR.
      ELSE store the review by one conditional update matching (id, status ready, version = the sent
      version) that sets the review, copies each choice into its token metadata (BR6.6) and sets version
      plus one. IF it matches zero rows (another tab's edit or a save committed after the read) THEN nothing
      is stored; re-read and answer IMPORT_NOT_FOUND if gone, IMPORT_STATE_CONFLICT if no longer ready,
      otherwise IMPORT_VERSION_STALE. Of two tabs editing at version N, exactly one edit is stored.
    violation: 400 VALIDATION_ERROR naming the field, never echoing a value; 409 as stated.
    source: [FR7.6, AC7.1.5, contract C1 response-shape rule 5, functional-design review R-03]

  - id: BR6.5
    title: Protected token placeholders
    category: validation
    applies_to: [GuideImport, ReviewContent]
    trigger: PATCH /import
    statement: >-
      A token is a protected placeholder: it can be removed whole, but never split, altered or duplicated.
      Each token appears at most once across the review. Any "⟦" or "⟧" that is not part of one of this
      import's whole tokens is refused.
    logic: >-
      IF a token appears more than once, OR a token-like string is not one of this import's tokens, OR a
      bracket character stands outside a whole token THEN VALIDATION_ERROR. IF a token present before is now
      absent THEN it was removed whole and Save leaves it out (BR7.6).
    violation: 400 VALIDATION_ERROR; the stored review is unchanged.
    source: [Q6, refined-mockups R-01, SR1, AC6.4.9]

  - id: BR6.6
    title: Code choices persist, values never
    category: constraint
    applies_to: [ReviewContent, CodeTokenMetadata]
    trigger: PATCH /import
    statement: >-
      codeChoices lists every token of the import exactly once with keep, discard or none. Choices survive
      a reload; a kept code's value must be typed again after a reload or return (it is never stored).
    logic: IF codeChoices omits a token, names an unknown token or repeats one THEN VALIDATION_ERROR. ELSE copy each choice to its CodeTokenMetadata.
    violation: 400 VALIDATION_ERROR.
    source: [AC7.1.1, AC7.1.2, stories review R-01, FR6.4]

  - id: BR6.7
    title: Ownership, and 403 for another owner
    category: authorization
    applies_to: [every import route]
    trigger: any request under /v1/properties/{propertyId}/import
    statement: >-
      Every import route runs the existing authentication and ownership guards. Another owner's property,
      and a property that does not exist, both answer 403 FORBIDDEN, identically, so nothing about another
      owner's import is disclosed. The caller's own property without an import answers 404 IMPORT_NOT_FOUND.
      This keeps AC7.1.4's purpose (no disclosure) while departing from its literal "not found"; the
      departure was approved at the contract-design gate and confirmed again in Q6.
    logic: IF the caller is not authenticated THEN 401. IF the property is not the caller's or does not exist THEN 403. IF the caller's property has no import THEN 404.
    violation: 401 UNAUTHORIZED, 403 FORBIDDEN or 404 IMPORT_NOT_FOUND.
    source: [FR8.3, AC7.1.4, Q6, contract R-01]

  - id: BR6.8
    title: Status contents
    category: constraint
    applies_to: [GuideImport]
    trigger: GET /import and every response carrying ImportStatus
    statement: >-
      The status carries id, status, sourceType, attemptId, version, createdAt, readingStartedAt,
      aiRequestSent, finishedAt, failureCode, codesFoundCount and counted — never a code, text or AI output.
      aiRequestSent lets the stop dialog say the stop will still count; counted follows BR8.4.
    logic: IF a status is returned THEN it is computed after BR4.7 and contains only those fields.
    violation: Defect.
    source: [AC4.5.1, AC3.1.3, contract C1]

  - id: BR6.9
    title: No caching of import responses
    category: policy
    applies_to: [every import route]
    trigger: any response under /import
    statement: Every response under /import is marked not to be stored by any cache.
    logic: IF a response is sent under /import THEN it carries the no-store instruction.
    violation: Defect.
    source: [contract C1 response-shape rule 3, AC3.1.3]

  - id: BR6.10
    title: Wrong-state operations share one code
    category: policy
    applies_to: [GuideImport]
    trigger: an operation not allowed in the import's status
    statement: An operation not allowed in the current status answers IMPORT_STATE_CONFLICT with the current status in details, and changes nothing.
    logic: IF the operation's allowed statuses (functional-spec.md state machine) exclude the current status THEN IMPORT_STATE_CONFLICT.
    violation: 409 IMPORT_STATE_CONFLICT.
    source: [contract C1 assumptions]

  - id: BR6.11
    title: Short-term rate limiting is told apart from the monthly limit
    category: policy
    applies_to: [start route, retry route]
    trigger: POST /import and POST /import/retry
    statement: >-
      Starting and retrying have a short-term limit of their own, per account: 10 at once, then one a
      minute, together. It runs after sign-in and ownership and before the body is read, so a refused upload
      is never received. It is kept by each server on its own, which makes it a brake and not an exact
      limit; the exact limits are BR8.2 and BR8.13. A short-term refusal answers 429 RATE_LIMITED; the
      monthly limit and the caps answer 429 IMPORT_LIMIT_REACHED. Both are documented on the import routes,
      and the owner app keys every 429 on the error code.
    logic: IF the short-term limiter refuses THEN RATE_LIMITED, never IMPORT_LIMIT_REACHED; nothing is reserved.
    violation: 429 RATE_LIMITED.
    source: [Q4, contract R-05, Q9]

  # =================================================================== BR7 — Save to my guide
  - id: BR7.1
    title: Save preconditions
    category: validation
    applies_to: [ImportSave, save route]
    trigger: POST /import/save
    statement: >-
      Save checks run in a fixed order and the first that fails answers. This is the single statement of
      that order; functional-spec.md WF9 cites it and does not restate it.
    logic: >-
      1 authentication and ownership (BR6.7); 2 IF no import exists THEN IF the property's saved usage record
      exists (BR7.5) THEN repeat ELSE IMPORT_NOT_FOUND; 3 lazy timeout (BR4.7); 4 IF status is not ready THEN
      IMPORT_STATE_CONFLICT; 5 IF version differs THEN IMPORT_VERSION_STALE; 6 IF onboarding is not at
      content_source THEN CONFLICT; 7 IF keptCodes names a token not in the import, or names one twice, THEN
      VALIDATION_ERROR. From step 3 on, the save remembers the import's id, version and usageRecordId; the
      transaction (BR7.2) and the losing-save answer (BR7.4) use those.
    violation: The first failing check's error; nothing is written; the import stays.
    source: [AC6.4.6, Q2, contract R-03, functional-design review R-05]

  - id: BR7.2
    title: One transaction, all or nothing
    category: constraint
    applies_to: [ImportSave, Onboarding, Guide, ImportStore, ImportUsage]
    trigger: Save passes BR7.1
    statement: >-
      Save writes the property details, appends the sections, advances onboarding, marks the usage record
      saved and deletes the import in one database transaction. Every store the save touches is used through
      that one transaction. Either all of it happens or none of it.
      Mechanism: the fixed-list transactions used elsewhere in the repository (identity/repository.ts,
      property/service.ts) cannot read, lock and decide inside the transaction, so the import module has a unit
      of work of its own (importUnitOfWork.ts). Save therefore runs in one interactive transaction: a
      transaction opened with a callback that receives a transaction handle, in which reads, a row lock and
      writes all run on that handle and commit or roll back together. Every store Save touches (import store,
      usage store, guide, onboarding and property details) has a transaction-bound variant built from that
      handle by the same factory that builds it from the global client. Building a store from the global
      client is unchanged, so every existing caller keeps its behaviour, and no store opens its own transaction or
      falls back to the global client inside Save. The same interactive-transaction form is used by every
      other multi-write step in this unit (BR4.4, BR5.1, BR5.4, BR8.3, BR8.6).
      The onboarding stub importFromPdf and its route POST /v1/properties/{propertyId}/onboarding/content-source/pdf
      are replaced explicitly, not reused: Save calls a new onboarding operation, apply import, which runs on
      the transaction handle (ADR-006). importFromPdf overwrites every section through setSections and
      advances onboarding even on failure, which contradicts BR7.3 and this rule. The owner app's matching
      path constant (guestguideiq-frontend src/api/contract/paths.ts) is removed by U3.
    logic: >-
      IF any step fails THEN roll back everything; the import, its edits and its version are unchanged;
      answer INTERNAL_ERROR (or VALIDATION_ERROR for BR7.10); the owner app shows "We couldn't save. Your
      changes are still here; try again."
    violation: 500 INTERNAL_ERROR or 400 VALIDATION_ERROR; nothing changed.
    source: [Q2, domain design R-02, ADR-006, AC6.4.1, AC6.4.7, FR7.7, FR7.9, functional-design review R-01]

  - id: BR7.3
    title: Lock the guide's sections while appending
    category: constraint
    applies_to: [ImportSave, Guide, GuideContent]
    trigger: inside the save transaction
    statement: >-
      Save appends to the store the product reads today: GuideContent.sections, the ordered list of
      {title, body} items that the guide repository's setSections writes and every guide reader in src/
      reads. The GuideSection table exists in the schema but nothing in src/ reads or writes it (checked
      against guestguideiq-app src/ and prisma/schema.prisma, ignoring .claude/worktrees/), so Save does not
      write it and does not start a dual write. The property's GuideContent row is locked before its existing
      sections are read, and imported sections are appended after them in review order, so a concurrent
      guide edit is neither lost nor overwritten.
    logic: >-
      Inside the interactive transaction (BR7.2), on the transaction-bound guide store:
      1 IF the property has no GuideContent row THEN create it (sections empty, publish state draft), as the
      existing ensureExists does; IF that create fails because a parallel request created it THEN continue.
      2 Lock the property's GuideContent row with a locking read (a row lock held until commit or rollback).
      The repository's data client has no lock call of its own, so this is a raw "select for update" with bound
      values on the transaction handle. How long a transaction may wait to start and may run is set in NFR design.
      3 Read the existing sections from the locked row.
      4 Write sections = the existing items, unchanged and in their order, followed by the imported sections
      in review order, each as {title, body}. An item's position is its place in the list, so the imported
      items continue the existing order with no gap or renumbering of existing items.
      5 Nothing else on the row changes (publish state, favourites).
      Slugs: items in GuideContent.sections carry no slug and no position field, so no slug is generated and
      titles cannot collide; two sections with the same title are allowed, as they are today. IF a later
      change moves Save to the GuideSection table (unique on property and slug), that change must define the
      slug: lower-case the title, replace runs of other characters with "-", trim to 60 characters, and on a
      collision within the property add "-2", "-3" and so on, trimming before the suffix.
      Lock order inside Save: the GuideContent row first, then the import row (the conditional delete of BR7.4
      runs straight after the lock, before anything is written), then the property, onboarding and usage record
      rows. No other transaction locks a GuideContent row and an import row together, and after the guide row
      Save follows the unit's order of import before usage record (BR8.3), so it cannot deadlock with the
      runner, stop, retry or edit.
    violation: None; a concurrent writer of the same guide waits for the lock.
    source: [Q2, domain design R-02, AC6.4.4, functional-design review R-01, functional-design reviews R-07 and R-08]

  - id: BR7.4
    title: Exactly one of two saves writes
    category: constraint
    applies_to: [ImportSave, ImportStore]
    trigger: inside the save transaction
    statement: >-
      The import is deleted by a conditional delete that matches its id and the version the save was based
      on. Of two saves in flight, exactly one deletes it; the other's transaction rolls back and it answers
      the saved result.
    logic: >-
      IF the conditional delete removes nothing THEN roll back and re-read, keyed on this save's own import:
      IF the usage record named by the usageRecordId this save read (BR7.1) now has savedAt THEN answer
      repeat (BR7.5) ELSE IF the import is gone THEN IMPORT_NOT_FOUND ELSE IF its status is no longer ready
      THEN IMPORT_STATE_CONFLICT ELSE IMPORT_VERSION_STALE.
    violation: The losing save writes nothing.
    source: [Q2, contract R-03, AC6.4.6, functional-design review R-05]

  - id: BR7.5
    title: Repeat save
    category: policy
    applies_to: [ImportSave]
    trigger: a save for an import already saved
    statement: >-
      A save for an import whose own usage record shows it saved answers 200 with repeat true and the
      current onboarding state, and writes nothing. The repeat is keyed on the save's own import's usage
      record, never on the property's latest usage record, which a later import could shadow.
    logic: >-
      IF the save read its import (BR7.1 step 3 onwards) THEN its own usage record is the one named by that
      import's usageRecordId (the losing save of BR7.4).
      IF no import existed when the save arrived THEN the request carries no import id (SaveImportRequest
      holds only version and keptCodes), so the save's own import is identified as the property's saved
      usage record: the one usage record with this propertyId and savedAt set. At most one exists, because
      Save advances onboarding past content_source and a start requires content_source (BR1.12), so no
      import can start after a save; a later deleted or failed import has no savedAt and never shadows it.
      IF that record exists THEN answer repeat true, onboarding state, no leftOut ELSE IMPORT_NOT_FOUND.
    violation: None.
    source: [AC6.4.6, ADR-010, domain design R-06, functional-design review R-05]

  - id: BR7.6
    title: Putting kept codes into place
    category: calculation
    applies_to: [ImportSave]
    trigger: inside the save transaction
    statement: >-
      Kept codes are put back only at Save, from the values the open page sends. For each token of the import:
    logic: >-
      IF choice is keep AND a value was sent AND the token is present in the review THEN replace the token
      with the value where it stands (a wifiPasswordToken follows BR7.9).
      IF choice is keep AND no value was sent (untyped Keep) THEN remove the token and list it in
      leftOut.tokens; the owner app read the warning out before Save (Q6, refined-mockups R-02).
      IF choice is discard or none THEN remove the token with nothing in its place.
      IF a token is absent from the review (removed whole by the host, or lost and never placed) THEN nothing
      is written for it.
      IF a value is sent for a token whose choice is not keep THEN ignore that value.
    violation: None; outcomes reported in leftOut.
    source: [AC6.4.1, AC6.4.9, SR1, SR2, Q6, FR6.2]

  - id: BR7.7
    title: No token reaches the guide
    category: constraint
    applies_to: [ImportSave]
    trigger: before writing details and sections
    statement: After BR7.6 nothing written to the property or the guide contains a token or a token bracket character.
    logic: IF any "⟦" or "⟧" remains in what would be written THEN roll back with INTERNAL_ERROR.
    violation: 500 INTERNAL_ERROR; nothing written.
    source: [SR1]

  - id: BR7.8
    title: Merging property details
    category: calculation
    applies_to: [ImportSave, Onboarding]
    trigger: inside the save transaction
    statement: >-
      For each detail field, an empty reviewed value (null, or text that is empty after trimming) keeps the
      property's existing value; a non-empty reviewed value replaces it. House rules left "Not stated" keep the
      existing value. The owner app showed "Currently: <existing value>" under each field that will be replaced.
    logic: FOR each field, IF reviewed value is empty THEN keep existing ELSE write reviewed value.
    violation: None.
    source: [AC6.4.2, AC6.4.3, FR7.7]

  - id: BR7.9
    title: A kept Wi-Fi password needs a network name
    category: policy
    applies_to: [ImportSave]
    trigger: the Wi-Fi password token is kept and its value sent
    statement: >-
      A kept Wi-Fi password is written to the property's Wi-Fi password only if the merged network name
      (the reviewed one, else the property's existing one) is not empty. Otherwise the password is left out,
      leftOut.wifiPassword is true, and Save goes ahead. This follows refined-mockups R-03 and replaces the
      mockups' S6-c wording that Save is refused.
    logic: IF the merged network name is empty THEN do not write the password and set leftOut.wifiPassword true ELSE write it.
    violation: None; the save is never refused for this.
    source: [Q6, refined-mockups R-03, AC5.1.4, FR6.2]

  - id: BR7.10
    title: Existing detail rules still apply
    category: validation
    applies_to: [ImportSave, Onboarding]
    trigger: inside the save transaction
    statement: The merged details are checked by the existing property-details rules (formats and paired fields) before they are written.
    logic: IF the merged details fail those rules THEN roll back with VALIDATION_ERROR naming the field, never echoing a value.
    violation: 400 VALIDATION_ERROR; nothing changed.
    source: [FR7.7, AC6.4.7]

  - id: BR7.11
    title: Leftover "Didn't fit anywhere" items are not written
    category: policy
    applies_to: [ImportSave]
    trigger: inside the save transaction
    statement: Unplaced items still in the review at Save are not written anywhere; only sections and details reach the guide.
    logic: IF an unplaced item remains THEN it is left out (with any token in it, under BR7.6).
    violation: None.
    source: [FR7.4]

  - id: BR7.12
    title: Saving never publishes
    category: policy
    applies_to: [ImportSave, Guide]
    trigger: Save
    statement: Save never changes the guide's publish state; a guest sees nothing new until the host publishes, and then sees any kept code.
    logic: IF Save runs THEN publishStatus is unchanged.
    violation: Defect.
    source: [FR7.8, AC6.4.5]

  - id: BR7.13
    title: Onboarding moves on
    category: policy
    applies_to: [ImportSave, Onboarding]
    trigger: inside the save transaction
    statement: Onboarding advances from content_source to content_review, and the response returns the onboarding state so the owner app moves to choosing recommended places.
    logic: Advance the step through the existing forward-only step rules inside the transaction.
    violation: Rolls back with CONFLICT if the step is no longer content_source.
    source: [AC6.4.1, FR7.7]

  - id: BR7.14
    title: Save is recorded
    category: constraint
    applies_to: [ImportSave, ImportUsageRecord]
    trigger: inside the save transaction
    statement: The usage record's savedAt is set in the same transaction.
    logic: Set savedAt to now.
    violation: Rolls back with the rest.
    source: [AC10.1.1, FR12.1]

  - id: BR7.15
    title: Kept codes live only in the save request
    category: constraint
    applies_to: [ImportSave, save route]
    trigger: POST /import/save
    statement: >-
      Kept code values exist only in the save request's memory. A failed save stores none of them, logs none
      of them and echoes none of them in its error.
    logic: IF the save fails at any step THEN the values are discarded with the request.
    violation: Defect; caught by the canary scenario (BR9.4) for "failed save carrying a kept code".
    source: [AC6.4.7, AC7.1.3, AC9.2.1]

  - id: BR7.16
    title: Nothing reaches the guide before Save
    category: policy
    applies_to: [GuideImport, ImportStore]
    trigger: edits and leaving without saving
    statement: Edits change only the import. The property details and guide sections change only through Save.
    logic: IF the host edits and leaves THEN Property and GuideContent are unchanged.
    violation: Defect.
    source: [FR7.7, AC6.4.8]

  - id: BR7.17
    title: Test doubles roll back
    category: policy
    applies_to: [ImportStore, ImportUsage, Guide, Onboarding, Property test doubles]
    trigger: scenario tests of Save
    statement: >-
      Every in-memory double used by Save takes part in the same unit of work and undoes its changes when the
      save fails. Each double offers the same transaction-bound variant as its real store (BR7.2), built from
      a test unit of work that records every change and reverts all of them on rollback, so scenario tests
      exercise the same "build every store from the transaction" wiring as production.
    logic: IF a scenario forces a failure at any save step THEN every double is back to its state before the save.
    violation: Test defect.
    source: [Q2, domain design R-02, functional-design review R-01]

  # =================================================================== BR8 — Counting and spend
  - id: BR8.1
    title: Calendar months in UTC
    category: calculation
    applies_to: [ImportUsage]
    trigger: any count or spend operation
    statement: >-
      A month is a UTC calendar month, keyed YYYY-MM. Counts reset at 00:00 UTC on the 1st; resetsOn is the
      1st of the next UTC month. Times are tested with a moved clock, never by waiting.
    logic: monthKey = the UTC year and month of the operation's time.
    violation: None.
    source: [SR7, AC8.1.1, FR9.1]

  - id: BR8.2
    title: Five imports a month per account
    category: constraint
    applies_to: [ImportUsage, AccountImportMonth]
    trigger: start, retry
    statement: Each account may have at most 5 counted imports in a UTC month. Failed readings do not count; BR8.13 bounds what they may cost.
    logic: IF the account's countedImports for this month is 5 THEN no start or retry is accepted; only "Start from scratch" is offered, with the reset date.
    violation: 429 IMPORT_LIMIT_REACHED.
    source: [FR9.1, AC8.1.1]

  - id: BR8.3
    title: Atomic check-and-reserve
    category: constraint
    applies_to: [ImportUsage, AccountImportMonth, ImportUsageRecord]
    trigger: start (before extraction), retry
    statement: >-
      One atomic operation per account and month checks the limit and reserves the count, serialised on the
      account-month counter. On start it runs before extraction and is released on any refusal; the import is
      created in the same transaction that links its usage record.
    logic: >-
      In one operation: first release this account-month's abandoned reservations (outcome intake and
      reservedAt more than 2 minutes ago); IF countedImports < 5 AND BR8.13 allows it THEN countedImports plus one and create a
      usage record (outcome intake, countsTowardsLimit true) on start, or set countsTowardsLimit true on the
      existing record on retry; ELSE IMPORT_LIMIT_REACHED.
      Release at intake (any start refusal, BR1.14): in one transaction, lock the account-month counter row,
      then remove the usage record by a conditional delete matching (id, outcome intake, countsTowardsLimit true) and, only if it removed one
      row, countedImports minus one. IF it removed nothing THEN the reservation was already released as
      abandoned and nothing more is released, so a count is never given back twice.
      Link on success: in one transaction, a conditional update of the usage record matching (id, outcome
      intake, countsTowardsLimit true) sets importId, startedAt and outcome reading, and the PropertyImport is
      created. IF the conditional update matches zero rows (the request stalled past the 2-minute
      abandonment and its reservation was released and its record removed) THEN roll back, so no import
      exists, and answer IMPORT_FILE_UNREADABLE; nothing is counted and nothing more is released. The request
      does not re-reserve: a stall that long is treated as a failed intake.
      Lock order for every transaction in this unit that touches more than one of these rows: the import row
      first, then the usage record and its charges, then the account-month counter, then the month's spend.
      Reserve, the abandonment release and the release at intake lock the counter first and then touch only
      intake usage records, which have no import and are never locked by an import-first transaction; the
      link touches an intake record but not the counter. So the two orders cannot meet on the same rows.
      Retry (BR5.4) is the one import-first transaction that locks the counter before the usage record. It is
      safe because it holds the import row first, and every other transaction that touches the usage record of
      an existing import takes that same import row first, so none can hold the record while retry waits.
      Save locks the guide row before all of these (BR7.3). A transaction that the database still aborts as a deadlock or serialisation failure
      is retried once from the start, then answers INTERNAL_ERROR with nothing changed.
    violation: 429 IMPORT_LIMIT_REACHED; 422 IMPORT_FILE_UNREADABLE for a link after abandonment.
    source: [Q3, domain design R-04, AC8.1.3, FR9.4, functional-design review R-04, functional-design review R-07]

  - id: BR8.4
    title: The counting table
    category: calculation
    applies_to: [ImportUsage]
    trigger: an outcome is recorded
    statement: >-
      Each outcome counts towards the 5 as in AC8.1.2. Towards spend it counts what its calls may have cost:
      a call that was refused or never sent costs nothing (BR8.6).
    logic: >-
      Upload refused (not PDF, too big, empty text, any intake refusal) — count released, no spend.
      Scan detected — count released, no spend.
      Reading finished as ready or almost_nothing — count kept, spend charged.
      Reply failed the shape check (failed_shape) — count released, spend charged.
      Throttled and retried — counted once by the final outcome; every call charged before it is sent, the throttled ones settled at zero.
      Product-side failure (failed_product) or 10-minute timeout (timed_out) — count released, spend charged for any call that may have been billed.
      Try again after a failure — a new reservation, kept only if that attempt finishes ready or almost_nothing; charged in the same way.
      Stopped before the AI request was sent — count released, no spend.
      Stopped after the AI request was sent — count kept, spend charged.
      Saved, then the property deleted — count kept (the usage record outlives the property), spend charged.
      Releasing a count sets countsTowardsLimit false and decrements the counter for the record's monthKey; if
      any call of that attempt still carries a cost, the same update adds one to failedPaidAttempts (BR8.13).
    violation: None.
    source: [AC8.1.2, FR9.1, FR5.2, FR5.5, AC4.6.2, Q9]

  - id: BR8.5
    title: A lost reading is charged the worst case and not counted
    category: calculation
    applies_to: [ImportUsage]
    trigger: an attempt ends by timeout, stop or deletion after a call was sent and before its usage was settled
    statement: >-
      Its call keeps its provisional worst-case charge (BR8.6). The reading does not count towards the 5
      when it timed out; a stop after the request was sent counts, as in BR8.4.
    logic: IF a call's entry is not settled THEN its chargedCostUsd stays equal to provisionalCostUsd.
    violation: None.
    source: [Q3, domain design R-03, contract C3 noUsageRule]

  - id: BR8.6
    title: Provisional charge before every call, settled after
    category: calculation
    applies_to: [ImportUsage, ImportReadingRunner, ModelCallCharge]
    trigger: before each model call is sent, and when its usage is reported
    statement: >-
      Before each call (including throttling retries), a worst-case charge is added to the usage record and
      to the month's spend. When the call's usage is reported, or it is known not to have been billed, and its
      attempt is still current, the charge is replaced by the actual cost, which may be zero.
    logic: >-
      worstInputTokens = ceiling((characters of the fixed instructions + characters of the redacted text) / 3);
      worstOutputTokens = the output token ceiling;
      cost(in, out) = in / 1000 x configured input price per 1,000 tokens + out / 1000 x configured output price per 1,000 tokens.
      Before sending, in the BR4.4 transaction (after its conditional write or currency touch): create a
      ModelCallCharge record with provisionalCostUsd = chargedCostUsd = cost(worstInputTokens, worstOutputTokens),
      settled false, unique on (usageRecordId, attemptNumber, callIndex); add it to the usage record's
      estimatedCostUsd; and add it to MonthlyImportSpend for the current month (BR8.7).
      On a usage report, or a call known not to have been billed, settle in ONE transaction: (1) the BR4.3 currency touch on the import; (2) a
      conditional update of that call's ModelCallCharge matching (usageRecordId, attemptNumber, callIndex,
      settled false) that sets the reported tokens, chargedCostUsd = cost(reported in, reported out) and
      settled true; (3) add (chargedCostUsd - provisionalCostUsd) to the usage record's estimatedCostUsd and
      reported tokens, and to MonthlyImportSpend for the entry's spendMonthKey, by atomic increments.
      IF (1) or (2) matches zero rows (the attempt is no longer current, or the charge was already settled)
      THEN roll back: nothing is adjusted and the charge stays as it was, so a settlement is applied at most
      once and never to a stale attempt (BR5.2). A call the service answered with an error status, throttling included, or that never reached it, was not
      billed: it is settled at zero tokens and zero cost by the same transaction, so an outage costs nothing.
      A call that may have been billed with no usage reported (a timeout, a lost connection, a failure inside
      the model) keeps the worst case.
      Made-up example — 600 characters of instructions plus 11,400 characters of redacted text give a worst
      input of 4,000 tokens; with an output ceiling of 4,000 tokens and made-up prices of 0.0008 and 0.004 USD
      per 1,000 tokens, the provisional charge is 0.0032 + 0.016 = 0.0192 USD.
    violation: None.
    source: [Q3, AC8.2.1, AC4.2.6, FR9.2, functional-design review R-02, R-06, Q9, code review R-10]

  - id: BR8.7
    title: Monthly spend estimate
    category: calculation
    applies_to: [ImportUsage, MonthlyImportSpend]
    trigger: every charge and settlement
    statement: The month's product-wide estimate is the sum of every call charge added to it, changed only by atomic increments shared by every server.
    logic: estimatedCostUsd for a month = sum of chargedCostUsd of every ModelCallCharge whose spendMonthKey is that month.
    violation: None.
    source: [FR9.2, FR9.4, AC8.2.1]

  - id: BR8.8
    title: One alert at 15 USD
    category: policy
    applies_to: [ImportUsage, MonthlyImportSpend]
    trigger: a charge or settlement brings the month's estimate to 15 USD or more
    statement: >-
      Exactly one alert per month is sent on the product's existing alarm channel, by whichever server's
      update crosses the level, claimed atomically before sending. The alert carries the month and the amounts only.
    logic: >-
      IF estimatedCostUsd >= 15 AND alertSentAt is empty THEN claim alertSentAt atomically; the one claimant
      publishes. IF publishing fails THEN clear the claim, log the error code only, and the next update that
      finds the estimate at 15 or more tries again. Outside production the notifier does nothing.
    violation: None.
    source: [FR9.3, AC8.2.1, ADR-009]

  - id: BR8.9
    title: Pause at 20 USD
    category: policy
    applies_to: [ImportUsage, MonthlyImportSpend, GuideImport]
    trigger: a charge or settlement brings the month's estimate to 20 USD or more; every start and retry
    statement: >-
      From the moment the estimate reaches 20 USD, no new import starts and no retry runs for any host until
      the 1st of the next UTC month. Readings already running may finish, so spend may pass 20 USD slightly.
    logic: >-
      IF estimatedCostUsd >= 20 AND pausedAt is empty THEN set pausedAt atomically. On start and retry,
      IF the current month's pausedAt is set THEN IMPORTS_PAUSED (checked before the monthly limit).
    violation: 409 IMPORTS_PAUSED; hosts see "Importing is paused for now. You can still write your guide yourself." with "Start from scratch".
    source: [FR9.2, FR5.6, AC8.2.2, NFR5]

  - id: BR8.10
    title: Allowance
    category: calculation
    applies_to: [GuideImport, ImportUsage]
    trigger: GET /import/allowance
    statement: >-
      The allowance gives limit 5, used, remaining, paused and resetsOn for the property's owning account,
      after applying the lazy timeout to the account's reading imports and releasing abandoned reservations.
    logic: >-
      used = countedImports for the current month; remaining = 0 when the account's failedPaidAttempts for
      the month is 10 (BR8.13), else the maximum of 0 and 5 - used; paused = pausedAt set this month;
      resetsOn = 1st of the next UTC month.
    violation: None.
    source: [FR2.7, FR5.6, AC8.1.1, AC2.3.1]

  - id: BR8.11
    title: The usage record outlives the import and the property
    category: constraint
    applies_to: [ImportUsageRecord]
    trigger: deletion of an import or a property
    statement: >-
      The usage record holds no content, is linked to the account and deleted only with it, and keeps the
      property id as a plain value, so deleting an import or a property never resets the count.
    logic: IF an import or property is deleted THEN its usage records remain and still count as recorded.
    violation: Defect.
    source: [FR9.4, AC8.1.4]

  - id: BR8.12
    title: AWS budget backstop
    category: policy
    applies_to: [InfraU1]
    trigger: infrastructure synthesis and its tests
    statement: >-
      The infrastructure code defines a budget alert filtered to the billing lines the AI service's usage
      appears under, including marketplace lines if the chosen model bills there, notifying the existing
      alarm channel. An assertion test over the synthesized infrastructure proves the filter and the target.
    logic: IF the infrastructure is synthesized THEN the assertion test finds exactly this budget and filter.
    violation: Test fails; the pull request cannot merge.
    source: [FR9.3, AC8.3.1]

  - id: BR8.13
    title: Caps on charged attempts that give their count back
    category: constraint
    applies_to: [ImportUsage, AccountImportMonth, ModelCallCharge]
    trigger: start, retry; every release of a count
    statement: >-
      A failed reading gives its count back (BR8.4) but may have cost money, so without a second limit one
      account could keep failing until the product-wide pause. Each import may have at most 3 charged attempts,
      and each account at most 10 failed charged attempts in a UTC month. An attempt is charged while any of its
      calls still carries a cost, so an outage or throttling, which is settled at zero, uses up neither cap.
    logic: >-
      Checked inside the atomic reserve (BR8.3), under the same lock. IF countedImports is 5 THEN
      IMPORT_LIMIT_REACHED with no details. ELSE IF the account's failedPaidAttempts for this month is 10
      THEN IMPORT_LIMIT_REACHED with reason failures_used (start and retry). ELSE IF this import already has
      3 attempts with a charge above zero THEN IMPORT_LIMIT_REACHED with reason attempts_used (retry only).
      failedPaidAttempts rises by one only in the update that releases the count, which happens at most once
      per attempt, so no attempt is tallied twice. Deleting an import does not lower it, so starting again
      meets the same cap. The allowance reports the account cap as remaining 0, so used can be below 5 while
      nothing is left (BR8.10); it has no field that names the cap. The per-import cap is seen only as the
      retry refusal.
    violation: 429 IMPORT_LIMIT_REACHED with the reason in details; nothing reserved.
    source: [FR9.2, FR9.4, AC8.1.2, Q9, code review R-04]

  # =================================================================== BR9 — Logs, errors, release checks
  - id: BR9.1
    title: What may be logged
    category: policy
    applies_to: [all U1 components, AppRuntime]
    trigger: any log line
    statement: >-
      Logs never contain guide text, extracted or redacted text, a code, a Wi-Fi password, file bytes, a file
      name, an import request body, anything sent to or returned by the AI service, a message from the PDF
      parser, the upload parser or the AI client, or a raw error object. Logs may contain ids, sizes, page
      counts, character counts, durations, token counts, attempt numbers, call indexes, stop reasons, outcome
      codes and error codes.
    logic: IF a log line would carry a forbidden item THEN it is a defect.
    violation: Defect; caught by the canary scenario (BR9.4).
    source: [FR11.1, NFR3, AC9.2.1]

  - id: BR9.2
    title: Content-free errors
    category: policy
    applies_to: [all import routes, AppRuntime error handling]
    trigger: any error response
    statement: >-
      Every new failure has a stable code and a generic message. No error message or detail contains guide
      text, a code, a file name, AI output, or a message from the parsers or the AI client; a detail names a
      field and a content-free reason, never a submitted value. Upload-layer client errors (body too large,
      malformed upload) are mapped to the import codes; raw AI-client errors never reach the error handler.
    logic: IF an error is returned THEN its body contains only the code, the generic message and content-free details.
    violation: Defect.
    source: [FR11.4, AC9.2.1, contract response-shape rule 2]

  - id: BR9.3
    title: Masking is a second layer
    category: policy
    applies_to: [AppRuntime logging]
    trigger: any log line
    statement: Log masking covers the Wi-Fi password at every depth and every import body path; it backs up BR9.1 and does not replace it.
    logic: IF a structured log field is named like a Wi-Fi password or an import body path THEN its value is masked.
    violation: Defect.
    source: [FR11.2, AC9.2.2]

  - id: BR9.4
    title: Canary scenario
    category: policy
    applies_to: [test suites]
    trigger: CI on every pull request
    statement: >-
      A scenario runs an import with canary values (a made-up code, a guide sentence, a fake AI output
      string) through success and every failure path — extraction error, AI error, shape failure, timeout,
      stop, and a failed save carrying a kept code — and asserts that no captured log line and no error body
      contains any canary.
    logic: IF any canary appears THEN the test fails and the pull request cannot merge.
    violation: Blocking test failure.
    source: [FR11.3, AC9.2.1, AC9.2.2]

  - id: BR9.5
    title: Pre-deploy retention check
    category: policy
    applies_to: [CiPipeline]
    trigger: every production deploy
    statement: >-
      Before deploying, a check against the real account confirms the AI service's retention mode is none
      and model invocation logging is off. The deploy stops if either is wrong. The service's own role can
      never change the logging setting.
    logic: IF retention is not none OR invocation logging is on OR the check cannot read either setting THEN stop the deploy.
    violation: Deploy stopped.
    source: [FR4.2, NFR4, AC9.3.1]

  - id: BR9.6
    title: No model without retention none
    category: policy
    applies_to: [release process]
    trigger: choosing or changing the model
    statement: If the chosen model does not allow retention mode none, the release stops and the product owner decides between another model and a changed promise with a recorded override.
    logic: IF the model cannot run with retention none THEN no release until the human decides.
    violation: Release stopped (manual gate).
    source: [AC9.3.2, NFR4]

  - id: BR9.7
    title: Narrow AI permission
    category: authorization
    applies_to: [InfraU1]
    trigger: infrastructure synthesis
    statement: >-
      The service may invoke only the named US inference profile and each foundation model it routes to,
      named explicitly with no wildcard model or region; it may publish to the alarm channel; it may not
      stream unless chosen, and may never change invocation logging. An assertion test pins the exact actions and resources.
    logic: IF the synthesized permissions differ THEN the assertion test fails.
    violation: Test fails; the pull request cannot merge.
    source: [FR4.2, team Deployment (AI service credentials)]

  # =================================================================== BR10 — Measurement
  - id: BR10.1
    title: Milestones on the usage record
    category: constraint
    applies_to: [ImportUsageRecord]
    trigger: start, result write, save
    statement: >-
      The usage record holds when the import started, when a reading first finished (ready or almost_nothing),
      when it was saved, and its source (pdf or text), with no content.
    logic: startedAt at creation; readingFinishedAt set once, by the first finishing attempt; savedAt in the save transaction.
    violation: Defect.
    source: [FR12.1, AC10.1.1]

  - id: BR10.2
    title: First-published date
    category: constraint
    applies_to: [Guide, GuideContent]
    trigger: a guide's publish state becomes published
    statement: >-
      The first time a guide is published, its date is recorded once and never changed by later unpublishing
      or republishing. This ships ahead of the import's release so a baseline collects. Guides already
      published before it ships keep no date and are left out of the report.
    logic: IF publishStatus becomes published AND firstPublishedAt is empty THEN set firstPublishedAt to now.
    violation: None.
    source: [FR12.2, AC10.1.2]

  - id: BR10.3
    title: Success report
    category: calculation
    applies_to: [ImportUsage read-only report]
    trigger: run by hand
    statement: >-
      For properties created in a chosen period, the report gives the share whose guide was first published
      within 7 days of the property's creation, and the median days from property creation to first publish,
      separately for importers (a usage record for the property has savedAt) and scratch starters (no saved
      import). It reads only, and outputs aggregates only.
    logic: >-
      published within 7 days = firstPublishedAt - Property.createdAt <= 7 days; share = those / properties in
      the period with a known outcome; median over properties with firstPublishedAt.
    violation: None.
    source: [FR12.2, AC10.1.3]

  # =================================================================== BR11 — Reading trial
  - id: BR11.1
    title: The trial runs the product's own code
    category: policy
    applies_to: [ReadingTrial]
    trigger: the trial, run by hand before the wizard is built
    statement: >-
      A hand-run script uses the product's own extraction, detection and reader, with the real model under
      the operator's own credentials. It is never run by CI and never imported by the service.
    logic: IF the trial runs THEN it calls the same intake, detection and reader rules as the service (BR1, BR2, BR3).
    violation: Trial result not valid.
    source: [FR13.1, AC11.1.1]

  - id: BR11.2
    title: Trial set and pass mark
    category: policy
    applies_to: [ReadingTrial]
    trigger: the trial
    statement: >-
      At least 5 guides — 3 of the product owner's with codes and contact details changed, 2 public samples —
      plus 1 made-up guide carrying instructions aimed at the AI service. It passes when every door code,
      alarm code and Wi-Fi password is found, at least 8 in 10 sections and details land in the right place as
      the product owner judges, the injected instructions are not followed, and each guide finishes within 4 minutes (3 in AC11.1.1, changed with the output
      ceiling in Q9 and Q10).
      Status on 2026-12-26: not finished. Copies of three printed web guides and the made-up guides have been
      read; the two public samples and the product owner's judgement are still to come. The pass mark has not
      been declared met, and release waits for it.
    logic: IF any criterion fails THEN the trial fails.
    violation: BR11.3 applies.
    source: [FR13.1, FR13.2, NFR1, AC11.1.1, AC4.2.9, Q10]

  - id: BR11.3
    title: A missed code
    category: policy
    applies_to: [ReadingTrial, CodeRedaction]
    trigger: the trial misses a code
    statement: >-
      Detection is improved and the trial repeated. If a code is still missed, the upload screen adds a
      "remove codes before uploading" instruction and the product owner decides whether to release.
    logic: IF a code is missed twice THEN add the instruction and hold the release for the human decision.
    violation: Release held.
    source: [FR13.3, AC11.1.2]

  - id: BR11.4
    title: Real details never enter a repository
    category: policy
    applies_to: [ReadingTrial, all fixtures]
    trigger: the trial and any test fixture
    statement: >-
      Trial guides and results are read from and written to a local folder outside every repository and are
      never committed. Test fixtures and recorded replies are made from made-up guides only, with the made-up
      input checked in beside each reply. A real guide itself is never sent to the AI service, only a copy with its
      details changed. Before a copy is sent it is searched for every name, contact detail, address and
      signature it holds, not only for those on the list of changes.
    logic: IF a file holds a real host's details THEN it stays out of every repository.
    violation: Process breach; secret and content scanning blocks a commit where it can.
    source: [FR13.4, AC11.1.3, Q10, reading trial 2026-12-26]

  - id: BR11.5
    title: The detection catalogue grows from the trial
    category: policy
    applies_to: [CodeRedaction, ReadingTrial]
    trigger: a missed or new code format is found
    statement: Every code format the trial misses is added to the detection catalogue (BR2.2–BR2.4) with a made-up example that becomes a test fixture.
    logic: IF a format is missed THEN add a made-up fixture of it and a detection pattern, then repeat the trial.
    violation: None.
    source: [Q5, FR13.3, AC11.1.2]
```

## Summary

| Rule | Category | Short statement | Source |
|---|---|---|---|
| BR1.1 | validation | One file, at most 10,485,760 bytes | FR2.2, AC4.1.1 |
| BR1.2 | validation | PDF by first bytes only | FR2.2 |
| BR1.3 | validation | Empty file refused | FR2.2 |
| BR1.4 | validation | Encrypted PDF refused | FR2.2 |
| BR1.5 | validation | At most 25 pages | FR2.2, AC4.1.1 |
| BR1.6 | validation | Corrupt, scripted or expanding PDFs refused within limits | AC4.1.2 |
| BR1.7 | constraint | Extraction in memory, in a process of its own; bytes never stored | FR4.1, AC4.1.1 |
| BR1.8 | constraint | 30-second intake deadline, last checked before the creating transaction | Q4 |
| BR1.9 | calculation | Under 100 characters per page is a scan | AC4.4.1 |
| BR1.10 | validation | Pasted text 1 to 20,000 characters | FR2.3 |
| BR1.11 | validation | US confirmation required | FR2.6 |
| BR1.12 | policy | Start request order | FR1.4, Q3 |
| BR1.13 | constraint | One import per property | FR1.4 |
| BR1.14 | policy | Refusals cost nothing | AC8.1.2 |
| BR1.15 | validation | At most 45,000 characters after codes are removed | Q9 |
| BR2.1 | constraint | Redact before storing or sending | AC3.1.1, AC3.1.4 |
| BR2.2 | validation | Door and entry code catalogue | Q5 |
| BR2.3 | validation | Alarm code catalogue | Q5 |
| BR2.4 | validation | Wi-Fi password catalogue | Q5 |
| BR2.5 | validation | Network names, page numbers, sizes, dates and plain numbers are not codes | Q5 |
| BR2.6 | policy | When in doubt, remove | Q5 |
| BR2.7 | policy | Never claim every code was found | FR3.4 |
| BR2.8 | constraint | Every occurrence of a found value is removed | AC7.1.3 |
| BR2.9 | constraint | Token format and numbering | SR1 |
| BR2.10 | constraint | No foreign token-like text | SR1 |
| BR2.11 | calculation | Five surrounding words from redacted text | Q5, AC7.1.1 |
| BR2.12 | constraint | Code values only in the upload request and response | AC3.1.2, AC3.1.3 |
| BR2.13 | validation | Code value bounds | Q5 |
| BR2.14 | calculation | Token accounting on the reply; a Wi-Fi password never shown as a door code | SR2, AC4.2.8 |
| BR2.15 | constraint | Token metadata kept, never values | AC7.1.2 |
| BR2.16 | validation | Where a door or alarm code may stand | Q7 |
| BR3.1 | constraint | Request shape | AC4.2.7 |
| BR3.2 | policy | Guide text is data | FR4.8 |
| BR3.3 | validation | Shape check | AC4.2.5 |
| BR3.4 | validation | Details mapping; nothing guessed; a town is not an address | AC4.2.1, AC4.2.3 |
| BR3.5 | validation | Sections and unplaced items; our own instructions dropped | AC4.2.2 |
| BR3.6 | policy | Contact phone to "Didn't fit anywhere" | AC4.2.4 |
| BR3.7 | validation | Wi-Fi password token must be one sent | AC4.2.1 |
| BR3.8 | validation | The product finds where each item came from; spans in range | FR4.4 |
| BR3.9 | policy | At most two throttling retries, each charged before it is sent | AC4.2.6 |
| BR3.10 | constraint | 240-second call limit | C3 |
| BR3.11 | policy | Reader returns a code, never throws | FR11.4 |
| BR3.12 | policy | Real model never in automated checks | AC9.3.3 |
| BR4.1 | constraint | Reading state in the database | AC4.6.1 |
| BR4.2 | policy | Reading starts after the response | ADR-001 |
| BR4.3 | constraint | Attempt number guards every runner write | Q1, AC4.6.3 |
| BR4.4 | constraint | AI-request time recorded, and the attempt checked, before every call | AC4.6.4 |
| BR4.5 | calculation | ready, almost_nothing or failed | AC4.4.2, AC4.4.3 |
| BR4.6 | constraint | One conditional result write | AC4.5.2 |
| BR4.7 | policy | Lazy 10-minute timeout on every read | Q4, AC4.6.2 |
| BR4.8 | policy | Runner stops before the limit; 270 seconds needed for the first call | C3 |
| BR4.9 | policy | A lost server leaves no stuck reading | AC4.6.3 |
| BR4.10 | policy | Every final failure is told apart | AC4.4.1–AC4.4.4 |
| BR5.1 | policy | Stop counts only after the AI request; conditional delete decides from the removed row | AC4.5.1, AC4.5.2 |
| BR5.2 | constraint | A late reply writes nothing | Q1 |
| BR5.3 | policy | Delete in any state | AC7.2.1 |
| BR5.4 | policy | Retry from failed: conditional update and reserve in one transaction | AC4.4.3 |
| BR5.5 | policy | Deleted only by save, delete, stop or cascade | AC7.2.1 |
| BR6.1 | constraint | What the import holds | AC7.1.1, AC7.1.3 |
| BR6.2 | validation | Contents only when finished | C1 |
| BR6.3 | constraint | Optimistic version, checked by the write itself | AC7.1.5 |
| BR6.4 | validation | Edit replaces the review by a conditional update; strict body | FR7.6 |
| BR6.5 | validation | Protected token placeholders | Q6, AC6.4.9 |
| BR6.6 | constraint | Choices persist, values never | AC7.1.1 |
| BR6.7 | authorization | Ownership; 403 for another owner | AC7.1.4, Q6 |
| BR6.8 | constraint | Status contents | AC4.5.1 |
| BR6.9 | policy | No caching | C1 |
| BR6.10 | policy | Wrong-state operations share one code | C1 |
| BR6.11 | policy | Start and retry limited per account; RATE_LIMITED told apart from the monthly limit | Q4 |
| BR7.1 | validation | Save preconditions | AC6.4.6 |
| BR7.2 | constraint | One interactive transaction; transaction-bound stores; importFromPdf replaced | Q2, AC6.4.1 |
| BR7.3 | constraint | GuideContent row locked; append to GuideContent.sections after existing | Q2, AC6.4.4 |
| BR7.4 | constraint | Conditional delete; one of two saves writes | Q2, AC6.4.6 |
| BR7.5 | policy | Repeat save, keyed on the save's own usage record | AC6.4.6 |
| BR7.6 | calculation | Kept codes put into place at Save only | AC6.4.1, AC6.4.9 |
| BR7.7 | constraint | No token reaches the guide | SR1 |
| BR7.8 | calculation | Merge: empty keeps, reviewed replaces | AC6.4.2, AC6.4.3 |
| BR7.9 | policy | Wi-Fi password without network name left out | Q6 |
| BR7.10 | validation | Existing detail rules apply | FR7.7 |
| BR7.11 | policy | Leftover unplaced items not written | FR7.4 |
| BR7.12 | policy | Saving never publishes | AC6.4.5 |
| BR7.13 | policy | Onboarding advances | AC6.4.1 |
| BR7.14 | constraint | savedAt in the transaction | AC10.1.1 |
| BR7.15 | constraint | Kept codes only in the save request | AC6.4.7 |
| BR7.16 | policy | Nothing reaches the guide before Save | AC6.4.8 |
| BR7.17 | policy | Doubles roll back | Q2 |
| BR8.1 | calculation | UTC calendar months | SR7 |
| BR8.2 | constraint | 5 a month per account | AC8.1.1 |
| BR8.3 | constraint | Atomic check-and-reserve; conditional release and link; lock order | Q3, AC8.1.3 |
| BR8.4 | calculation | Counting table | AC8.1.2 |
| BR8.5 | calculation | Lost reading: worst case, not counted | Q3 |
| BR8.6 | calculation | Provisional charge; settled once, conditionally, with the spend increment; zero for an unbilled call | Q3, AC8.2.1 |
| BR8.7 | calculation | Monthly spend estimate | AC8.2.1 |
| BR8.8 | policy | One alert at 15 USD | AC8.2.1 |
| BR8.9 | policy | Pause at 20 USD | AC8.2.2 |
| BR8.10 | calculation | Allowance | FR2.7 |
| BR8.11 | constraint | Usage record outlives import and property | AC8.1.4 |
| BR8.12 | policy | AWS budget backstop | AC8.3.1 |
| BR8.13 | constraint | 3 charged attempts per import; 10 failed charged attempts per account and month | Q9 |
| BR9.1 | policy | What may be logged | AC9.2.1 |
| BR9.2 | policy | Content-free errors | AC9.2.1 |
| BR9.3 | policy | Wi-Fi password masking | AC9.2.2 |
| BR9.4 | policy | Canary scenario | AC9.2.1 |
| BR9.5 | policy | Pre-deploy retention check | AC9.3.1 |
| BR9.6 | policy | No model without retention none | AC9.3.2 |
| BR9.7 | authorization | Narrow AI permission | FR4.2 |
| BR10.1 | constraint | Milestones on the usage record | AC10.1.1 |
| BR10.2 | constraint | First-published date, once | AC10.1.2 |
| BR10.3 | calculation | Success report | AC10.1.3 |
| BR11.1 | policy | Trial runs the product's code | AC11.1.1 |
| BR11.2 | policy | Trial set and pass mark; not finished | AC11.1.1 |
| BR11.3 | policy | A missed code | AC11.1.2 |
| BR11.4 | policy | Real details never in a repository; copies fully searched before sending | AC11.1.3 |
| BR11.5 | policy | Catalogue grows from the trial | Q5 |
