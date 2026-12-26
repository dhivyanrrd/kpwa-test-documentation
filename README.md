> **Project moved** · [Open the current KPWA manual testing repository](https://github.com/dhivyanrrd/kpwa-manual-testing). The new register includes UI-02, UI-03 and UI-06. This repository preserves the earlier 69 findings.

# KPWA – Test Documentation

Manual testing documentation for the **Karnataka Paravar Welfare Association (KPWA) community web portal**, tested in a local environment before launch.

> This repository contains **test documentation only** (scenarios, bug reports and a closure report). It does not contain the application's source code.

## Summary

| Item | Count |
|---|---|
| Test scenarios designed | 126 |
| Items reported | 69 |
| Defects | 60 |
| Improvement points | 9 |
| High severity | 2 |
| Medium severity | 57 |
| Low severity | 10 |

**Main finding:** 55 of the 69 reported items are input-validation gaps (fields accepting special characters, or date / number fields with no restriction).

**High severity items:**
- No email is sent when an admin approves or rejects a registration.
- The Contribution form generates a UPI QR code for amounts above the UPI transaction limit.

## Files

| File | What it contains |
|---|---|
| [`KPWA_Test_Scenarios.xlsx`](KPWA_Test_Scenarios.xlsx) | 126 test scenarios by module and type, with a summary sheet |
| [`KPWA_Bug_Report.xlsx`](KPWA_Bug_Report.xlsx) | 69 reported items with steps, expected / actual result, severity, status and a summary chart |
| [`KPWA_Test_Closure_Report.pdf`](KPWA_Test_Closure_Report.pdf) | Scope, results, key findings, recommendations and exit criteria |
| `screenshots/` | Coming Soon |

## Modules covered

Registration · Email OTP login · Dashboard and navigation · Volunteer form · Header and footer · User profile · Matrimonial · Careers & Placements · Scholarship · Education Loans · Student / Marriage / Family Counselling · Contribution (UPI QR) · Repository

## Approach

- Manual black-box testing: functional, UI, positive / negative, navigation and input validation
- Test scenarios written per module; every defect logged with steps to reproduce, expected result and actual result
- Defect severity: **High** (breaks a key flow or payment), **Medium** (validation or navigation issue), **Low** (cosmetic or improvement)

## Tools

Microsoft Excel · Manual testing techniques · Screenshots as evidence

## Author

**Dhivyan R** – QA Tester, Bengaluru
[LinkedIn](https://www.linkedin.com/in/dhivyan-rd/) · [GitHub](https://github.com/dhivyanrrd)
