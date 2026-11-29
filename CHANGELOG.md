# Changelog

## v4 · 28 Nov 2026

- Measure subject and preheader length and HTML size with code, never by eye. The measured number appears in the issue.
- Length rules (D2, D3) apply even when the brief approves the same text.

## v3 · 28 Nov 2026

- New brief column: approved body copy. I4 compares the email's text with it, block by block.
- New check C7: alt text that describes another image or product than its block.
- D2 is a fixed limit: subjects over 60 characters only.
- E2 also catches placeholder imprint values, unless the brief approves them.

## v2 · 28 Nov 2026

- Use only the check IDs in the checklist.
- One problem, one issue, under the most specific check with that check's severity.
- Group F (claims) reports nothing while it has no rules.
- A wrong UTM value is A4, a missing one A3, even when the URL also differs from the brief.
- Batch mode: several emails and one brief sheet per run, matched by email ID. One Excel report with Summary and Issues tabs.

## v1 · 27 Nov 2026

- First version: checklist (links, personalization, images, subject and preheader, consent and legal, technical, brief match), severities, hard rules and report format.
