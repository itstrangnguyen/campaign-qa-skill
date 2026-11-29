# Test results

Test set: 7 emails from the Fit & Frisch case study (a fictional Berlin lunch brand), exported from HubSpot. The two transactional emails (sign-up confirmation, order confirmation) were left out: they follow other rules.

Before testing, I fixed the existing issues in the originals (alt texts, imprint, privacy and terms links, a repeated sentence), so each test email holds only the planted errors. The clean versions are in [`tests/round-1/clean`](../tests/round-1/clean).

## Round 1: my errors

- 7 emails, 3 planted errors each: **21 errors**, each matching one check ID
- **3 traps:** things that look wrong but are approved in the brief, e.g. two buttons with different `utm_content` values on purpose
- Answer key: [`tests/round-1/answer-key.csv`](../tests/round-1/answer-key.csv)

| | v1 | v3 / v4 |
|---|---|---|
| Errors caught | 21 of 21 | 21 of 21 |
| Right check and severity | 19 of 21 | 21 of 21 |
| Traps handled correctly | 3 of 3 | 3 of 3 |
| False flags | 1 | 0 |
| Run time (7 emails) | 2 min | 1.5 min |

Round 1 is the easy test: I wrote both the errors and the rules.

## Round 2: blind test

A classmate got the 6 clean emails (FF02, FF08, FF09, two copies each), no checklist, and planted one error per copy. I checked the 6 emails by hand first and timed it. Then I ran the skill on the same files.

| Email | Planted error | Skill (v3) | By hand |
|---|---|---|---|
| FF02_A | Code in the body reads DESK-2062, the button uses DESK-2026 | I1 · Blocker | Found |
| FF02_B | "Order lunch" opens the terms page instead of the menu | I2 · Major | Found |
| FF08_A | Copy tells repeat customers they never ordered | I4 · Major | Found |
| FF08_B | Alt text names the Chestnut bowl under the Beetroot bowl heading | C7 · Minor | Missed |
| FF09_A | Preheader says 30 October, the body says 31 October | D5 · Blocker | Missed |
| FF09_B | `utm_content=ff08` on the FF09 button | A4 · Minor | Missed |

| | Skill | Manual QA |
|---|---|---|
| Errors found | 6 of 6 | 3 of 6 |
| Time | 1.5 min | 20 min |

The three errors missed by hand sit in the code, not in the preview: the hidden preheader, an image's alt text and one UTM tag.

## Fix cycles

| Version | What went wrong | What changed | Result |
|---|---|---|---|
| v1 → v2 | Round 1: the skill made up a "claim" check that isn't in the checklist, filed a wrong UTM value as a brief mismatch, and rated a repeated preheader too high. | Only checks from the checklist. One problem goes to the most specific check, with that check's severity. | Rerun of the 3 emails: all 3 fixed. |
| v2 → v3 | Round 2: no check for copy that contradicts the audience, or for alt text that names the wrong product. 8 extra flags: the made-up imprint (6×) and a subject length judged differently than in round 1 (2×). | Approved body copy column in the brief, compared block by block (I4). New check C7 for alt text. Subject length as a fixed limit (over 60 characters). Placeholder imprint as an approved exception in the brief. | Round 2: 6 of 6 under the right checks, 0 extra flags. Round 1 rerun: 21 of 21, 0 false flags. |
| v3 → v4 | The same 27-character preheader (FF07) was flagged by v1 and v2, but not by v3. | Measure subject, preheader and file size with code. | Rerun: flagged, with "27 characters" in the report. |

Takeaway: rules with a number, like lengths and sizes, belong in code. Rules that need judgment, like "does this copy fit the audience?", stay with the model, backed by a brief to compare against.

## Limits of this test

- A small set of emails, planted errors and a made-up brand. The numbers show the method works on this set. They are not a catch rate for live campaigns.
- The test chats couldn't reach the landing pages, so link checks (A9, A10) were listed as "Not checked".
- Rendering in email clients wasn't tested.
