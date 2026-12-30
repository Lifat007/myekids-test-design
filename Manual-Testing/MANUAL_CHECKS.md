# Manual checks

**Tester:** Ariful Islam Lifat, SQA Tester

Results of the checks done by hand on the live site. IDs such as `IDN-04` refer to the project's software requirements, version 1.0.

## Administrator account, 28 December 2026

Pages were only opened. Nothing was saved and no records were read.

| Check | Result |
|---|---|
| All 14 record lists in the admin area open | Pass |
| Adding consent events, privacy requests, orders, payment attempts, refund requests or audit events by hand is blocked (403) | Pass |
| Studio console, support queue, family review and privacy review open | Pass |
| Teaching studio is closed to the admin (403) | Pass |

## Forms and roles

| Requirement | Check | Result |
|---|---|---|
| PUB-09 | Trial form shows an error message for ages 3 and 18, just outside the allowed range | Pass |
| IDN-04 | Only the administrator gets the form to change roles; other roles see a description | Pass |

## Defects found by hand

| ID | Defect | Severity |
|---|---|---|
| MYK-09 | A certificate can be issued before the course starts | Major |
| MYK-11 | Daycare check-in is accepted outside opening hours | Minor |
| MYK-12 | Admin menu shows wrong plural names | Trivial |

Steps and expected results are in the [bug report](BUG_REPORT.md).
