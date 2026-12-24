# Test Case

> **When to use:** one copy per test case, written before the test runs. Follows the structure in the [test case writing guidelines](../guidelines/test-case-writing-guidelines.md) - delete this note when you fill it in.

## Test case: [Short name]
- **Test Case ID:** TC-[Number or short code]
- **Related requirement:** [Story/ticket ID - the acceptance criterion it verifies, e.g. AC-03]
- **Priority:** [High/Medium/Low]
- **Type:** [Functional/Negative/Edge/Integration/Regression]
- **Author:** [Name]
- **Status:** [Draft/Ready/Executed]

## Preconditions
- [State the system must be in before starting, including any test data]
- [Access or permissions needed]

## Steps
| # | Step | Expected result |
|---|------|-----------------|
| 1 | [Action] | [What you observe after it] |
| 2 | [Action] | [What you observe after it] |

## Final expected result
[The overall outcome that makes this test a pass]

## Postconditions
- [State to restore, or data to clean up, after the run]

## Run record
| Date | Build/version | Tester | Actual result | Status (Pass/Fail/Blocked) |
|------|---------------|--------|---------------|-----------------------------|
| | | | | |

## Notes
- [Environment differences, known flakiness, links to related test cases or defects]

## Tips
- One test case, one purpose: if the expected results differ, it is two test cases.
- Steps should be exact values ("enter 12 characters"), not "enter an invalid value".
- Link every test to an acceptance criterion so coverage can be traced (see the [traceability matrix template](traceability-matrix.md)).
