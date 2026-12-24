# Test Cases: Password Reset by Email

> Example only. Written following the [test case writing guidelines](../../QA-Resources/guidelines/test-case-writing-guidelines.md) for the fictional "Aurora Notes" password-reset feature (US-1042). Defects go in [bug-report.md](bug-report.md); the UAT round records runs in [uat-signoff.md](uat-signoff.md).

## Story: US-1042 | Build: 2026.12.15-rc3 | Environment: https://staging.example.com
Test accounts prepared: `tessa@example.com` (registered), `ghost@example.com` (never registered).

### TC-01: Request a reset with a registered email (AC-01)
- **Preconditions:** `tessa@example.com` is a registered account
- **Steps:** 1. Open "Forgot password?" 2. Enter `tessa@example.com` 3. Submit
- **Expected result:** Confirmation page shows the neutral message; a reset email with a single-use, 24-hour link arrives at the address
- **Status:** Pass

### TC-02: Set a new password from a valid link (AC-02)
- **Preconditions:** An unused reset link less than 24 hours old for `tessa@example.com`
- **Steps:** 1. Open the link 2. Enter a new valid password and a matching confirmation 3. Submit 4. Log in with the old password 5. Log in with the new password
- **Expected result:** Success page shows; login with the old password fails, login with the new password succeeds
- **Status:** Pass

### TC-03: A used link cannot be reused (AC-02, AC-04)
- **Preconditions:** A link that has already completed a reset for `tessa@example.com`
- **Steps:** 1. Open the used link 2. Try to set another new password
- **Expected result:** "Link no longer valid" error; password remains the last successful one
- **Status:** Pass (run 2) - run 1 failed, see [BUG-001](bug-report.md)

### TC-04: Request a reset with an unregistered email (AC-03)
- **Preconditions:** `ghost@example.com` was never registered
- **Steps:** 1. Open "Forgot password?" 2. Enter `ghost@example.com` 3. Submit
- **Expected result:** The identical confirmation page as TC-01; no email is sent; the response does not state whether the account exists
- **Status:** Pass

### TC-05: Open an expired link (AC-04)
- **Preconditions:** A reset link for `tessa@example.com` generated more than 24 hours earlier (created during TC-01 of test round 1 and kept unused)
- **Steps:** 1. Open the expired link 2. Observe the page
- **Expected result:** Error page explains the link is no longer valid and links to the reset request form; password unchanged
- **Status:** Pass

### TC-06: Weak password is rejected with a specific error (AC-05)
- **Preconditions:** An unused, unexpired reset link for `tessa@example.com`
- **Steps:** 1. Open the link 2. Enter `short` in both fields 3. Submit
- **Expected result:** Inline error "Password must be at least 10 characters"; nothing is saved; the link still works for a later valid attempt
- **Status:** Pass

### TC-07: Mismatched confirmation is rejected (AC-05)
- **Preconditions:** An unused, unexpired reset link for `tessa@example.com`
- **Steps:** 1. Open the link 2. Enter a valid new password in the first field and a different value in the confirmation 3. Submit
- **Expected result:** Inline error "Passwords do not match"; nothing is saved; the link still works
- **Status:** Pass

### TC-08: Previous password is rejected after reset (AC-06)
- **Preconditions:** TC-02 completed successfully, so the old password is superseded
- **Steps:** 1. Go to the login page 2. Enter `tessa@example.com` and the pre-reset password 3. Submit
- **Expected result:** Standard "Invalid credentials" error; no new password set
- **Status:** Pass

## Traceability: criteria to test cases
| Criterion | Test cases | Verdict |
|-----------|------------|---------|
| AC-01 | TC-01 | Covered |
| AC-02 | TC-02, TC-03 | Covered |
| AC-03 | TC-04 | Covered |
| AC-04 | TC-03, TC-05 | Covered |
| AC-05 | TC-06, TC-07 | Covered |
| AC-06 | TC-08 | Covered |

Every criterion has at least one test case.

## Run summary
| Date | Build | Runs | Passed | Failed | Result |
|------|-------|------|--------|--------|--------|
| 2026-12-15 | 2026.12.15-rc3 | 8 | 7 | 1 | TC-03 failed - BUG-001 |
| 2026-12-16 | 2026.12.16-rc4 | 9 (3 re-checks) | 9 | 0 | BUG-001 verified fixed |
