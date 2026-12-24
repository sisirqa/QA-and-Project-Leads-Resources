# Team Playbook: One Feature, Requirement to Release

> **When to use:** read once when a team starts working with these templates, then follow chapter by chapter during your first cycle. It narrates one complete pass through the repo's templates using the same fictional example as the `examples/` folder - the "Aurora Notes" password-reset feature (US-1042) - so everything shown here exists somewhere in this repo, and the links are to real instances.

## The cycle at a glance

| Stage | What happens | Template that carries it | Worked instance |
|-------|--------------|--------------------------|-----------------|
| Before the project | Charter and first risks | [Risk register](../ProjectLead-Resources/templates/risk-register-template.md) | EP-07 register seeded 2026-11-20 |
| Planning | Sprint goal, story selection | [Sprint planning](../ProjectLead-Resources/templates/sprint-planning-template.md) | Sprint 12 planned 2026-12-04 |
| Writing the feature | Story and criteria agreed before dev | [User story](../QA-Resources/templates/user-story-template.md), [acceptance criteria](../QA-Resources/templates/acceptance-criteria-template.md) | US-1042 |
| Testing as you build | Cases from criteria | [Test cases](../QA-Resources/templates/test-case-template.md) | TC-01 to TC-08 |
| When something breaks | Report, fix, verify | [Bug report](../QA-Resources/templates/bug-report-template.md) | BUG-001 |
| Proving coverage | Criteria to cases, live | [Traceability matrix](../QA-Resources/templates/traceability-matrix.md) | Filled matrix |
| Reporting out | Weekly one-pager | [Status report](../ProjectLead-Resources/templates/status-report-template.md) | Mondays 2026-12-07, 12-14 |
| Acceptance | Business testers run the flow | [UAT template](../QA-Resources/templates/uat-template.md) | Signed off 2026-12-22 |
| Shipping | Gates, decision, notes | [Release checklist](../ProjectLead-Resources/templates/release-checklist-template.md) | 3.4 release |
| Learning | Actions that survive | [Retrospective](../ProjectLead-Resources/templates/retrospective-template.md) | Sprint 12 retro |

The team: one product owner, one project lead (who is also QA lead on a team this size), three developers, two testers. If your team differs, keep the sequence and adjust who attends each step.

---

## 1. Before the project

**What happens.** The lead opens the project with one conversation: what problem, for whom, what would make this worth doing. Same day, a first pass at the [risk register](../ProjectLead-Resources/templates/risk-register-template.md) gets risks on paper as *facts to check* ("key test resource shared with two teams"), not worries. Each risk gets a named owner and a review date, because a risk that has neither is not being managed.

On Aurora Notes' account-self-service epic (EP-07), the register seeded 2026-11-20 with eight risks; three survived the team's "so what" review. "Email delivery provider latency" stayed High - it shaped the whole feature, you will see it again below.

**What good looks like:** under ten risks, each with an owner, each re-scored at every subsequent sprint end.
**The usual pitfall:** the register is written once, buried, and read again at the incident. If no risk changed level at the last three retros, either the register is dead or nothing was learned - investigate which.

## 2. Planning the sprint

**What happens.** On planning day the lead fills in the [sprint planning template](../ProjectLead-Resources/templates/sprint-planning-template.md) *as the team talks*, not after. The sprint goal is one sentence - Sprint 12's was "users recover access themselves without a support ticket." Candidate stories come from the backlog with points; the lead stops at ~80% of capacity to leave room for reality. Carry-over stories start first, confirmed out loud.

US-1042 went into Sprint 12 (2026-12-07 to 2026-12-18) at 3 points, alongside the MFA-recovery story that was deliberately *not* pulled in - out of scope is a planning decision, not just a document line.

**What good looks like:** the goal sentence survives contact with mid-sprint trouble; two weeks later the team can say whether it landed.
**The usual pitfall:** planning produces a list, not a goal. If nobody can name the sprint goal a week in, that list version is what you had.

## 3. Writing the feature

**What happens.** Development does not start until two documents exist and are agreed:

1. The [user story](../QA-Resources/templates/user-story-template.md) states the problem, value, and *out of scope* items - US-1042 names MFA recovery (US-1103) and rate limiting (US-1106) explicitly, which is what later let the team reject out-of-scope work without a debate.
2. The [acceptance criteria](../QA-Resources/templates/acceptance-criteria-template.md) turn the story into given/when/then criteria covering happy paths, negatives, errors, permissions, and state transitions - and get signed by product, dev, and QA *before* development starts.

The story's "Notes for QA" section pre-loads the tester: which edge cases matter, what data and permissions they will need (two active accounts, one never-registered address), and known constraints (24-hour link expiry - which meant an expired test link had to be planned days ahead).

**What good looks like:** a criterion is testable without follow-up questions - two readers would write the same test for it.
**The usual pitfall:** criteria written after development starts. By then the implementation has decided half the behavior, and the document becomes a description, not an agreement.

## 4. Testing as you build

**What happens.** Testers write [test cases](../QA-Resources/templates/test-case-template.md) against the signed criteria - one purpose per case, exact values in steps ("enter `short` in both fields," never "enter an invalid value"), and a run record with build number per run. Drafted cases for the six criteria on US-1042 grew to TC-01 through TC-08 on review; TC-07 (mismatched confirmation) exists only because the coverage check found a hole.

The repo's [test case writing guidelines](../QA-Resources/guidelines/test-case-writing-guidelines.md) hold the standards the cases must pass.

**What good looks like:** cases are written while development runs, so the first build has something to run *against*, and results go into the run tables with dates and builds.
**The usual pitfall:** cases written during test execution the week before release - when they are written to describe what the build already does.

## 5. When something breaks

**What happens.** A case fails; a [bug report](../QA-Resources/templates/bug-report-template.md) goes in the same session, while context is fresh. The template carries the fields that decide severity, priority, and impact - and each field is filled from evidence: exact steps, build number, logs.

On 2026-12-15, run 1 of TC-03 failed on build `2026.12.15-rc3`: the reset link could be reused after a successful password change. The reporter recorded it (BUG-001, Priority High, Severity Major), the developer traced it to a missing token-consumption check, and the fix landed in `rc4` the next day and was *verified before the bug was closed* - closed by QA, not the fixer.

**What good looks like:** a stranger can reproduce the issue from the report alone, first try.
**The usual pitfall:** severity set by how annoyed the reporter is. Major means "undermines the release commitment" (link reuse did), not "the person who found it is upset."

## 6. Proving coverage

**What happens.** The [traceability matrix](../QA-Resources/templates/traceability-matrix.md) maps every criterion to the cases covering it, and it is updated *during* the cycle - result columns filled as runs happen, the defect column noting which bug blocked which row. At US-1042 sign-off the matrix showed 6 of 6 criteria covered, BUG-001 against AC-02 and AC-04, and by implication no criterion riding on hope.

**What good looks like:** an outsider can read the matrix and know exactly where testing stopped - because "untested criteria" is an honest cell, not an empty one.
**The usual pitfall:** the matrix is reconstructed the night before release. A matrix written from memory after the fact is a report, not traceability.

## 7. Reporting out

**What happens.** Same day each week, the lead sends a one-page [status report](../ProjectLead-Resources/templates/status-report-template.md): headline with an honest status word, progress vs plan, risks with what the reader owes them, decisions with deadlines. The 2026-12-14 Aurora report said "at risk" - BUG-001 had eaten two days of the window - and asked the department head for a decision on the beta date. Two tables and a sentence; nobody reads more.

**What good looks like:** "at risk" appears *before* the commitment is missed, with the specific ask attached.
**The usual pitfall:** the tone-smoothing report - risks mentioned with soft words and no ask, discovered weeks later by the reader on their own schedule. AI drafts tend toward exactly this; see the [AI working guidelines](../AI-Resources/guidelines/ai-working-guidelines.md) before letting one write this file.

## 8. Acceptance

**What happens.** The feature is complete on staging; now business testers run it as users. The [UAT template](../QA-Resources/templates/uat-template.md) plans the round: entry criteria checked before testers are called in (feature complete, test data ready, access granted, critical system-test defects resolved), business-language cases like "Recover access end to end," a defect table for what they find, and exit criteria checked before sign-off.

The Aurora round ran 2026-12-21/22 with a support-operations primary tester and a security reviewer. They found one Minor defect - the success page said nothing about other devices - which was *deferred by agreement*, with the agreement recorded in the template. That is the exit criteria doing their job: not zero defects, but no unresolved Critical or Major ones.

**What good looks like:** testers receive the signed acceptance criteria beforehand; the round confirms an agreement instead of discovering the requirements.
**The usual pitfall:** calling testers in while a critical defect is open - their first hour is spent blocked, and their next invite gets harder to fill.

## 9. Shipping

**What happens.** The [release checklist](../ProjectLead-Resources/templates/release-checklist-template.md) opens at the start of the release cycle and updates as the gates pass: quality (defects closed or *waived with an approver*), deployment readiness (rollback rehearsed, migrations tested on a staging copy), communication (support briefed, stakeholders notified). The go/no-go decision names its conditions.

For Aurora Notes 3.4 the decision was Go on 2026-12-22 with sign-off recorded, one Minor deferred to 3.5, UAT and smoke runs referenced from the checklist itself. Post-release, the smoke checklist guards the deployed version while metrics are watched.

**What good looks like:** every "no" on the checklist has either a waiver with a name next to it, or the date slips.
**The usual pitfall:** the checklist as evidence-free theater - boxes ticked by the same person in one sitting on release day, proving nothing about the build.

## 10. Learning

**What happens.** Last sprint day, the [retrospective template](../ProjectLead-Resources/templates/retrospective-template.md) runs the session - and it starts by checking last sprint's actions, so past retros have consequences. Two to three actions, each with an owner and a date, beat ten without either. Items repeated a third sprint running leave as a risk-register entry or an escalation, not as another action.

Sprint 12's retro (2026-12-18) pulled two actions from a pattern everyone already knew: prepare the expired-link test data earlier in the cycle (the 24-hour clock had cost a day of waiting), and deliver acceptance criteria to UAT testers the day before the round. Both had owners and both were checked at the next sprint's follow-up table.

**What good looks like:** the *same* team members can name last sprint's actions without looking.
**The usual pitfall:** "we should communicate better" as an action. If the action cannot fail visibly, it is not an action - it is a poster.

## 11. Where AI fits in this loop

At three points the cycle generates copy-paste work AI handles well: first-pass test ideas from criteria (chapter 4), weekly status drafts from board data (chapter 7), and retro question prep (chapter 10). The repo's [AI working guidelines](../AI-Resources/guidelines/ai-working-guidelines.md) set the rules - drafts stay drafts, humans own sign-off, invented data only - and the [prompt library](../AI-Resources/prompts/qa-prompts.md) holds ready prompts for exactly these spots, each with a "verify before trusting" checklist. If you want to see the distance between the draft and the kept version on a real case, the [AI-assisted test-case example](../examples/ai-assisted-password-reset/prompt.md) shows it honestly.

**What good looks like:** AI shortens the first draft; the reviewer still signs the final.
**The usual pitfall:** the AI's fluent sentences carrying invented scope (an MFA case nobody asked for) into a signed document uncaught.

---

## If you adopt only one chapter

Adopt **3** - the story-and-criteria agreement before development. Practically everything else in this playbook gets easier from there: test cases have a target, the matrix has rows, UAT confirms an agreement instead of finding one, and release has evidence. The templates are here; the habit is the part you have to bring.
