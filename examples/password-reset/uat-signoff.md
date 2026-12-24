# UAT Sign-off: Password Reset by Email

> Example only. This is the [UAT template](../../QA-Resources/templates/uat-template.md) filled in for the fictional "Aurora Notes" password-reset feature (US-1042). Builds on the system-testing run in [test-cases.md](test-cases.md).

## Project Name: Aurora Notes 3.4
**Version:** 2026.12.18-rc5 (release candidate)
**Last Updated:** 2026-12-22
**UAT Lead:** QA Lead

## 1. Objectives
Confirm the password-reset flow behaves as agreed with realistic accounts and email delivery before release: users can recover access themselves, and the flow leaks no account information.

## 2. Scope
- **In Scope:** Reset request, reset email link, setting a new password, login with the new password, invalid and expired links
- **Out of Scope:** MFA recovery (different story), rate limiting (deferred), API endpoints (covered by [api-test-template](../../QA-Resources/templates/api-test-template.md) runs in system testing)

## 3. Participants
| Name | Role | Business Area | Availability |
|------|------|---------------|--------------|
| Sam Rivera | Primary tester | Support operations | 2026-12-21 to 2026-12-22, 2h/day |
| Lee Chen | Reviewer | Account security | 2026-12-21 to 2026-12-22, 1h/day |

## 4. UAT Environment
- **Environment URL / Access:** Staging, same address users will use; accounts issued by IT
- **Test Data:** Two registered accounts (`tessa@example.com`, `noah@example.com`), one never-registered address (`ghost@example.com`), inbox access for both registered accounts
- **Known Limitations:** Email delivery can lag up to 2 minutes; one expired link was pre-prepared and kept from system testing

## 5. Test Cases
### Password Reset

#### TC-UAT-01: Recover access end to end (AC-01, AC-02)
**Related Requirement:** US-1042
**Given:** A registered account whose password Sam does not have
**Steps:**
1. Request a reset for `tessa@example.com`
2. Open the emailed link and read the copy as a user, not a tester
3. Set a new password and log in with it
4. Try logging in with the previous password

**Expected Result:** Sam recovers the account in minutes without support; the email copy is clear; login works only with the new password.

| Run | Date | Tester | Actual Result | Status (Pass/Fail/Blocked) | Notes |
|-----|------|--------|---------------|----------------------------|-------|
| 1 | 2026-12-21 | Sam Rivera | Matches expected; copy read well | Pass | Email took ~40s to arrive |

#### TC-UAT-02: Unregistered email does not reveal accounts (AC-03)
**Related Requirement:** US-1042
**Given:** The reset form open with `ghost@example.com` typed in
**Steps:**
1. Submit the form
2. Compare the response with the response for a registered address from TC-UAT-01
3. Check the shared inbox used for testing

**Expected Result:** Identical confirmation message; no email; no wording hint that the address is unknown.

| Run | Date | Tester | Actual Result | Status (Pass/Fail/Blocked) | Notes |
|-----|------|--------|---------------|----------------------------|-------|
| 1 | 2026-12-21 | Lee Chen | Pages identical | Pass | - |

#### TC-UAT-03: Expired link is handled clearly (AC-04)
**Related Requirement:** US-1042
**Given:** The pre-prepared, expired reset link
**Steps:**
1. Open the link
2. Try to reach the success path from the error page

**Expected Result:** Clear error page with a link back to the reset request form; no password change possible.

| Run | Date | Tester | Actual Result | Status (Pass/Fail/Blocked) | Notes |
|-----|------|--------|---------------|----------------------------|-------|
| 1 | 2026-12-22 | Sam Rivera | Error page clear and helpful | Pass | - |

#### TC-UAT-04: Invalid form entries are handled clearly (AC-05)
**Related Requirement:** US-1042
**Given:** A fresh, unused reset link for `noah@example.com`
**Steps:**
1. Submit a too-short password and observe the message
2. Submit a mismatched confirmation and observe the message
3. Retry with a valid password

**Expected Result:** Each invalid attempt names the exact problem; the link still works; the valid retry succeeds.

| Run | Date | Tester | Actual Result | Status (Pass/Fail/Blocked) | Notes |
|-----|------|--------|---------------|----------------------------|-------|
| 1 | 2026-12-22 | Lee Chen | Messages precise; retry succeeded | Pass | - |

## 6. Defects Found During UAT
| Defect ID | Related TC | Severity (Critical/Major/Minor/Trivial) | Description | Reported By | Status |
|-----------|------------|------------------------------------------|-------------|--------|
| UAT-D-001 | TC-UAT-01 | Minor | Success page does not tell users to update the password on their phone or other devices; agreed copy tweak scheduled for 3.5 | Sam Rivera | Deferred (agreed fix in 3.5) |

## 7. Entry and Exit Criteria
**Entry criteria (UAT starts when):**
- [x] The feature is complete in the test environment
- [x] Test data is prepared
- [x] Testers have access and accounts
- [x] Critical defects from system testing are resolved (see [BUG-001](bug-report.md), closed 2026-12-16)

**Exit criteria (UAT passes when):**
- [x] All planned test cases executed (4 of 4)
- [x] All pass, or failures have agreed workarounds (none failed)
- [x] No unresolved Critical or Major defects (only one Minor, deferred by agreement)
- [x] Business sign-off recorded below

## 8. Sign-off
By signing below, the participating stakeholders confirm the feature meets the agreed acceptance criteria and is approved for release.

| Name | Role | Signature | Date |
|------|------|-----------|------|
| Sam Rivera | Primary tester | S. Rivera | 2026-12-22 |
| Lee Chen | Reviewer | L. Chen | 2026-12-22 |
| QA Lead | UAT Lead | QA Lead | 2026-12-22 |

---
## Notes
- Deliver the acceptance criteria [acceptance-criteria.md](acceptance-criteria.md) to UAT testers before the round; they found the given/when/then list easy to follow
- Next round: prepare the expired-link test data earlier in the cycle (it waited on a 24-hour clock this time)
