# User Acceptance Testing (UAT) Template

## Project Name: [Project Name]
**Version:** [Version Number]
**Last Updated:** [Date]
**UAT Lead:** [Name]

## 1. Objectives
[What this UAT round should confirm. e.g. The feature behaves as agreed with real business data before release.]

## 2. Scope
- **In Scope:** [Features, workflows, or modules to be tested]
- **Out of Scope:** [What will not be tested and why, e.g. covered by regression]

## 3. Participants
| Name | Role | Business Area | Availability |
|------|------|---------------|--------------|
| [Name] | [Primary tester/Reviewer] | [Area] | [e.g. 2h/day, dates] |

## 4. UAT Environment
- **Environment URL / Access:** [Where and how testers log in]
- **Test Data:** [Description of prepared business data, or reference to data set]
- **Known Limitations:** [e.g. reports show dummy data on dates after X]

## 5. Test Cases
### [Feature or Workflow 1, e.g. Password Reset]

#### TC-01: [Test case name]
**Related Requirement:** [Story/ticket ID]
**Given:** [Starting state]
**Steps:**
1. [Step]
2. [Step]
**Expected Result:** [Business-expected outcome]

| Run | Date | Tester | Actual Result | Status (Pass/Fail/Blocked) | Notes |
|-----|------|--------|---------------|----------------------------|-------|
| 1 | | | | | |

#### TC-02: [Test case name]
[Same structure as TC-01]

## 6. Defects Found During UAT
| Defect ID | Related TC | Severity (Critical/Major/Minor/Trivial) | Description | Reported By | Status |
|-----------|------------|----------------------------------|-------------|-------------|--------|
| | | | | | |

## 7. Entry and Exit Criteria
**Entry criteria (UAT starts when):**
- [ ] The feature is complete in the test environment
- [ ] Test data is prepared
- [ ] Testers have access and accounts
- [ ] Critical defects from system testing are resolved

**Exit criteria (UAT passes when):**
- [ ] All planned test cases executed
- [ ] All pass, or failures have agreed workarounds
- [ ] No unresolved Critical or Major defects
- [ ] Business sign-off recorded below

## 8. Sign-off
By signing below, the participating stakeholders confirm the feature meets the agreed acceptance criteria and is approved for release.

| Name | Role | Signature | Date |
|------|------|-----------|------|
| | | | |

---
## Notes
- [Special considerations, lessons learned for the next UAT round]
