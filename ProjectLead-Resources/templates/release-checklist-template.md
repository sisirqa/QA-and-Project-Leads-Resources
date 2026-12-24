# Release Checklist Template

> **When to use:** open it at the start of a release cycle and update it as items complete; the "Go / no-go decision" section is final answer material for the release meeting. One copy per release.

## Release: [Version number and feature/theme]
- **Release owner:** [Name]
- **Target date:** [Date]
- **Related test plan:** [Link]
- **UAT sign-off:** [Link to the completed UAT template for this release]

## 1. Quality Gates
- [ ] All [Critical/Major] defects resolved or waived by the Product Owner (list waivers below)
- [ ] Regression test cycle executed and passed; runs recorded in the [traceability matrix](../../QA-Resources/templates/traceability-matrix.md)
- [ ] Performance benchmarks met for key journeys
- [ ] Security checks on changed areas (see the security checklist in [additional resources](../../QA-Resources/templates/additional-resources.md))
- [ ] Accessibility items re-checked if UI changed

**Defect waivers:** [Defect ID, reason, approver - or none]

## 2. Deployment Readiness
- [ ] Release notes drafted and reviewed
- [ ] Database migrations tested on staging copy, with rollback steps
- [ ] Rollback plan written and rehearsed
- [ ] Feature flags configured (default states listed)
- [ ] Monitoring and alerts in place for the changed areas
- [ ] Deployment window scheduled with IT/ops

## 3. Communication
- [ ] Support team briefed on known issues and workarounds
- [ ] Stakeholders notified of scope and date
- [ ] On-call/duty schedule updated for the release day

## 4. Go / No-go Decision
Go decision is made only when: all quality gates pass or have signed waivers, deployment readiness is complete, and communication is done.

| Decision (Go / No-go) | Date | Decided by | Condition(s) |
|-----------------------|------|-----------|--------------|
| | | | [e.g. Go, conditional on D-3 fix tonight] |

## 5. Post-release checks
- [ ] Deployed version verified on production (smoke test checklist)
- [ ] Error rates and key metrics watched for [duration]
- [ ] Lessons captured for the next retrospective

## Notes
- [Anything conditional, links to runbooks, dates]
