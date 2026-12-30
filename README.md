# MyeKids360: Manual Testing

Manual testing and test design for MyeKids360, a learning website for children and families.

**Tester:** Ariful Islam Lifat, SQA Tester

## Documents

| Document | What it covers |
|---|---|
| [Bug report](Manual-Testing/BUG_REPORT.md) | 11 defects with steps, expected and actual results |
| [Manual checks](Manual-Testing/MANUAL_CHECKS.md) | Results of the checks done by hand: admin area, trial form and roles |
| [Requirements Traceability Matrix](RTM/MyeKids_RTM.pdf) | 24 requirements (18 functional, 6 non-functional) for the Programmes page, each mapped to a test case and expected result |
| [Test design examples](Test-Design/MyeKids_Test_Design_Examples.pdf) | One worked example for each test design technique |

## Defects by severity

| Severity | Count |
|---|---|
| Major | 2 |
| Minor | 5 |
| Trivial | 4 |
| **Total** | **11** |

Three were checked by hand only (MYK-09, MYK-11, MYK-12). The other eight also have an automated test.

## Techniques used

Boundary value analysis, equivalence partitioning, decision tables, state transition testing, error guessing, and positive and negative test cases.

## Notes

- The RTM was written from the public page before testing, so its test cases are marked "Not executed".
- Tests after login used dedicated test accounts and test children.

## Related project

[MyeKids360 test automation](https://github.com/Lifat007/myekids360-playwright-automation) with Playwright and Python
