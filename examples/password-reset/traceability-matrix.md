# Requirements Traceability Matrix: Password Reset by Email

> Example only. This is the [traceability matrix template](../../QA-Resources/templates/traceability-matrix.md) filled in for the fictional "Aurora Notes" password-reset feature (US-1042). Test cases and run history are in [test-cases.md](test-cases.md); the defect detail is in [bug-report.md](bug-report.md).

## Project/Feature: Password reset by email
- **Related story/epic:** US-1042 / EP-07
- **Author:** QA Lead
- **Last Updated:** 2026-12-16

## Matrix

| Criterion ID | Criterion (short given/when/then) | Story ID | Test case ID(s) | Priority (H/M/L) | Last result (Pass/Fail/Blocked) | Defect ID(s) | Signed off (date/name) |
|--------------|-----------------------------------|----------|-----------------|------------------|--------------------------------|--------------|------------------------|
| AC-01 | Given registered email, request reset → confirmation page + email | US-1042 | TC-01 | H | Pass (2026-12-16, rc4) | - | 2026-12-16 QA Lead |
| AC-02 | Given valid unused link, set new password → saved, link consumed | US-1042 | TC-02, TC-03 | H | Pass (2026-12-16, rc4) | BUG-001 (fixed and verified) | 2026-12-16 QA Lead |
| AC-03 | Given unregistered email → identical confirmation, no email | US-1042 | TC-04 | H | Pass (2026-12-15, rc3) | - | 2026-12-16 QA Lead |
| AC-04 | Given expired/used link → clear error, nothing changes | US-1042 | TC-03, TC-05 | H | Pass (2026-12-16, rc4) | BUG-001 (fixed and verified) | 2026-12-16 QA Lead |
| AC-05 | Given weak/mismatched password → specific error, nothing saved | US-1042 | TC-06, TC-07 | H | Pass (2026-12-15, rc3) | - | 2026-12-16 QA Lead |
| AC-06 | Given completed reset, old password → rejected at login | US-1042 | TC-08 | M | Pass (2026-12-15, rc3) | - | 2026-12-16 QA Lead |

## Coverage summary
- Criteria covered: 6 of 6
- Gaps (criteria with no test cases): none
- Untested criteria: none at sign-off; the deferred MFA-recovery and rate-limiting criteria belong to US-1103 and US-1106, not this matrix

## Notes
- TC-03 failed once on build 2026.12.15-rc3 (BUG-001 - reset link reusable) and passed after the fix on 2026.12.16-rc4
- UAT re-verified AC-01 to AC-05 with business testers on 2026-12-21/22; see [uat-signoff.md](uat-signoff.md) (one Minor defect, UAT-D-001, deferred by agreement)

## Sign-off
| Role | Name | Approved / Date |
|------|------|-----------------|
| QA Lead | QA Lead | 2026-12-16 |
| Product Owner | Product Owner | 2026-12-16 |
