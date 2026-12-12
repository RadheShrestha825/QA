# Cash Mate — QA Testing Documentation

This repository/workbook contains the manual QA test cases and bug reports for **Cash Mate**, a mobile personal finance / budgeting application. Testing was performed and compiled by **Radhe Khoju Shrestha**.

## File

- `Cashmate_Testing_-_Radhe_Khoju_Shrestha.xlsx` — the master test case and bug tracking workbook.

## Workbook Structure

The workbook contains 5 sheets:

| Sheet | Purpose |
|---|---|
| `TestCase and BugReport Details` | Summary dashboard: per-module test results and the master bug log for Cash Mate |
| `Sign Up` | Detailed test cases for the sign-up flow (Google sign-up, offline sign-up) |
| `Account Creation` | Detailed test cases for creating Bank, Credit Card, Digital Wallet, and Loan/Mortgage accounts |
| `Income` | Detailed test cases for adding income transactions |
| `Bug report and TestCase Details` | Reference/legacy sheet using an earlier naming convention (`DB-`), kept for comparison |

### Summary sheet columns
The summary table on `TestCase and BugReport Details` lists, per module: the test case ID range and a pass/fail tally.

The bug log below it tracks: `BUG ID`, `MODULE`, `REPORTED BY`, `DATE REPORTED`, `SUMMARY` (scenario / expected / actual output), `SCREENSHOT URL`, `BROWSER/MOBILE`, `STEPS TO REPRODUCE`, `DEFECT PRIORITY`, `ASSIGNED TO DEV`, `STATUS`, `Dev Comment`, `DATE OF FIX`, and `NOTES`.

### Detailed test case sheet columns
Each of `Sign Up`, `Account Creation`, and `Income` follows the same format: `Module`, `Test Case ID`, `Scenario`, `Steps`, `Parameters`, `Expected Result`, `Output`, `Status` (Pass/Fail), and `Priority` (filled in only for failures).

## Test Coverage Summary

| Module | Test Cases | Result |
|---|---|---|
| Sign Up | CM-SU-01 – CM-SU-02 | 1 Passed, 1 Failed |
| Account Creation | CM-AC-01 – CM-AC-05 | 4 Passed, 1 Failed |
| Income | CM-INC-01 – CM-INC-02 | 1 Passed, 1 Failed |

## Open Bugs

| Bug ID | Module | Priority | Status | Summary |
|---|---|---|---|---|
| BUG01-CM-SU-01 | Sign Up | Medium | Open | Google sign-up flow does not continue past account setup — authentication error |
| BUG-02-CM-AC-05 | Account Creation | Medium | Open | Account can be created with a blank/whitespace-only name |
| BUG-02-CM-AC-06 | Income | Medium | Open | Income transaction with invalid (whitespace) title is saved and balance still increases |

## How to Use This Workbook

1. Start on `TestCase and BugReport Details` for a high-level view of pass/fail counts per module and the current bug backlog.
2. Drill into the module-specific sheet (`Sign Up`, `Account Creation`, `Income`) to see exact steps, input parameters, and expected vs. actual results for each test case.
3. Cross-reference a failing test case with its corresponding `Bug ID` in the bug log for reproduction steps and fix status.
4. When a bug is fixed, update `STATUS`, `Dev Comment`, and `DATE OF FIX` in the bug log.

## Notes

- Currency values in test parameters are denominated in NPR (Rs.).
- The `Bug report and TestCase Details` sheet uses an older `DB-` test case naming scheme and appears to belong to a related/earlier testing effort; it's retained here for reference only.
