# Asha: Acko motor claim voice agent

**Saahil Bathija · MS11461 · Section A · Mesa MRS #4**

**Problem.** People call after an accident or while waiting on a claim. Acko reported 40,444 motor own-damage claims from April to June 2025, about 13,500 a month (Acko General Insurance, Public Disclosure Q1 FY2025-26, Form NL-37).

**Solution.** Asha verifies the caller, registers a claim or gives its status, in English, Hindi or Marathi (Marathi tested for two turns on one call). She passes the call to a person for an injury, a dispute, two failed checks or a tool failure.

**How it works.** Bolna runs the call. Sarvam handles speech in and out, gpt-5.4-mini decides, and three tools read and write claims through the Mesa Sandbox API. Every policy and claim fact comes from a tool.

**Three rules that matter most**
1. Share nothing before verification, and only this caller's own claims.
2. File only after a full read-back and a clear yes. Never file again after a timeout.
3. Never give an amount, an approval or an opinion on fault.

**What testing found.** In Chat, Asha mixed up the caller's date of birth with the accident date and filed a claim for May instead of December. The prompt now works out the date from today and reads back the day, month and year. After the fix, two runs in a row read back the right date.

**Results so far.** 13 of 25 tests pass, in Chat or on a voice call, some after a prompt fix. 12 are not yet run, and the transfer has not been tested live. See `test-log.md`. Reply time: median 1.4 s, worst 1.7 s, over 11 turns on one voice call, timed from the recording.

**Business case (estimate).** About ₹8.9 lakh saved a month if Asha finishes half the calls. It breaks even if a human minute costs ₹11. Workings are in the deck, slide 8.

**In this folder:** `prompt.md`, `tools/`, `test-log.md`

Uses a mock API and mock data. Not affiliated with Acko.
