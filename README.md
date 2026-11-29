# Campaign QA skill

A Claude skill that checks marketing emails before they go out. You upload the email HTML and a brief sheet. The skill returns one Excel report with every issue, how serious it is and how to fix it.

It never edits or sends anything. A person decides on every fix.

**Case study:** [itstrangnguyen.github.io/projects/campaign-qa](https://itstrangnguyen.github.io/projects/campaign-qa)

| | Result |
|---|---|
| Planted errors caught (final version, 2 test rounds) | 27 of 27 |
| False flags (final version) | 0 |
| Blind test, 6 emails: skill vs. manual QA | 1.5 min vs. 20 min (manual QA found 3 of 6) |

---

## What it checks

42 checks in seven groups. Each check has an ID, so every issue in the report can be traced back to a rule.

| Group | Checks | Examples |
|---|---|---|
| **A** Links | 10 | Empty or `#` links, `http://` instead of `https://`, missing or wrong UTM tags, a button that opens another page than the brief says |
| **B** Personalization | 5 | Tags without a fallback, unclosed tags, test names like "Hi Max" |
| **C** Images | 7 | Missing alt text, alt text that is a file name or names the wrong product, missing width |
| **D** Subject and preheader | 6 | Wrong offer or date, a preheader that repeats the subject, length limits |
| **E** Consent and legal (DE/EU) | 6 | Unsubscribe link, imprint, privacy link, terms link for a voucher |
| **H** Technical | 3 | "Lorem ipsum" left in, HTML over 100 KB (Gmail cuts the email), missing `lang` |
| **I** Brief match | 5 | Code, button link, deadline or body copy that differs from the brief |

Group **F** (claims) is empty on purpose: rules for price, health or finance claims differ by company. Add yours when you tailor the skill.

Each issue gets a severity:

- **Blocker:** don't send. Legal risk, or the email breaks for many recipients.
- **Major:** fix before sending, unless the owner approves.
- **Minor:** fix when possible.

## How it works

1. **Upload** the email files (`.html`) and the brief sheet (`.csv`), then type `/campaign-qa`.
2. **Match:** each email is matched to its brief row by the email ID in the file name (`FF08_B.html` → row `FF08`). If a file matches no row, the skill asks.
3. **List:** a script lists every link, image, personalization tag, the subject, the preheader and the body text, and measures lengths and file size.
4. **Check:** the skill runs the checks against that list and the brief row. Every issue quotes the exact line of code.
5. **Report:** one Excel file with two tabs. *Summary*: one row per email with a verdict ("Not ready to send" or "Ready after review"). *Issues*: every issue with its check ID, location, severity, owner and suggested fix.
6. **Decide:** a person reads the report, fixes the emails and does a test send.

Rules the skill follows:

- Never send, schedule or edit anything.
- Quote the exact line for every issue. No quote, no issue.
- If it can't verify something, list it under "Not checked" instead of guessing.
- One problem, one issue, filed under the most specific check.
- Measure lengths and file size with code, not by eye.
- Don't flag what the brief approves in writing.

## Install

**Claude apps (web, desktop):**

1. Make sure code execution is on in your settings. Skills need it.
2. Zip the `campaign-qa` folder (the one that holds `SKILL.md`), or download `campaign-qa.zip` from this repo.
3. Go to **Customize › Skills**, click **+**, then **Create skill › Upload a skill**, and upload the zip.
4. Turn the skill on.

**Claude Code:** skills you turn on in your Claude settings also load in Claude Code when you sign in with the same account.

See Anthropic's guide: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Use it

1. Fill in the brief sheet: one row per email. Start from [`templates/brief-sheet-template.csv`](templates/brief-sheet-template.csv) or see the filled [example](examples/brief-sheet-example.csv).
2. Name each email file so it contains its email ID, e.g. `FF02.html` or `FF02_v2.html`.
3. Open a new chat, upload the emails and the brief sheet, and type `/campaign-qa`.
4. Download the report and fill the *Status* column (open / fixed / won't fix) as you work through the fixes.

### The brief sheet

The skill can only compare what it has. The more columns you fill, the more it can check. Empty cells move the matching checks to "Not checked".

| Column | Example |
|---|---|
| Email ID | FF02 (must appear in the file name) |
| Campaign ID | back_to_work |
| Platform | HubSpot |
| Market / language | Berlin, Germany / English |
| Email type | promotional / transactional |
| Audience segment | Confirmed sign-ups with no order |
| Consent basis | double opt-in |
| Send date and time | automated workflow |
| Subject | Your free-delivery code is here |
| Preheader | Valid for 14 days on your first order |
| Body copy (approved, blocks separated by /) | Lunch is sorted / Here's your code … / Order lunch |
| Personalization and fallback values | first_name -> "there" |
| Price / discount | Free delivery on the first order |
| Code | DESK-2026 |
| Valid until | 14 days from sign-up |
| CTAs (label -> URL) | Order lunch -> https://… |
| UTM values | utm_source=hubspot / utm_medium=email / utm_campaign=back_to_work |
| Required content blocks | Imprint, privacy policy link, terms link |
| Approved exceptions | Checks to skip and why |
| Approver | Name |

## Tailor it to your team

Edit the **Config** section in [`campaign-qa/SKILL.md`](campaign-qa/SKILL.md):

- Platform (Braze, HubSpot or other)
- Required UTM parameters and the naming rule
- Allowed link domains
- Market (the legal checks assume Germany / EU)
- Claim rules for group F

## Testing

Two rounds on 7 emails from my [Fit & Frisch](https://itstrangnguyen.github.io/projects/fit-frisch) case study, a fictional brand:

- **Round 1:** I planted 21 errors and 3 traps (things that look wrong but are approved in the brief). The test emails, clean originals, briefs and answer key are in [`tests/round-1`](tests/round-1).
- **Round 2 (blind):** a classmate planted 6 errors without seeing the checklist. I checked the emails by hand first and timed it, then ran the skill. These files aren't in this repo.

Each test run started in a new chat, so the skill never saw an answer key. Full results and the three fix cycles: [`docs/test-results.md`](docs/test-results.md). Version history: [`CHANGELOG.md`](CHANGELOG.md).

## What it doesn't check

- How the email looks in Outlook, Gmail or on a phone. Use a test send or a rendering tool.
- Whether links load, unless the chat can reach the web. Otherwise links are listed under "Not checked".
- Settings stored in your email tool, not in the code: fallback values set in the editor, audience lists, consent records.
- Whether a claim is legal. The skill flags; a person decides.

## Repo contents

```
campaign-qa/SKILL.md              the skill
campaign-qa.zip                   the skill, ready to upload
templates/brief-sheet-template.csv
examples/brief-sheet-example.csv  7 filled rows (Fit & Frisch)
examples/report-example.xlsx      a real report from the blind test
tests/round-1/                    test emails, clean originals, briefs, answer key
docs/test-results.md              results and fix cycles
CHANGELOG.md                      v1 to v4
LICENSE                           MIT
```

The test emails are HubSpot exports. Preference-center tokens in the footer links are replaced with `REDACTED`.

## Author

Trang Nguyen, CRM and marketing automation, Berlin. [Portfolio](https://itstrangnguyen.github.io)

## License

[MIT](LICENSE). Use it, change it, share it. Keep the copyright notice.
