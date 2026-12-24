---
name: release-requirements
description: Use when the user drafts release notes from a change list, refines rough notes into a user story, turns a story into acceptance criteria, or drafts a UAT plan from agreed criteria - release and requirements drafting with this repo's templates.
---

# Release and Requirements Assistance

Maintained copy of [release-and-requirements-prompts.md](../../prompts/release-and-requirements-prompts.md) in the QA-and-Project-Leads-Resources repo. Skill version: v1 (2026-12-24). Update both files together.

## Guardrails

- Drafts stay drafts: nothing you write is agreed until a human owner reviews it - sign-off happens in the team, never in this session.
- Never ask for, and never fabricate: real customer data, real product names, real release facts. Use invented example data in the repo's style (e.g. "Aurora Notes").
- Repo conventions: Priority High/Medium/Low; Severity Critical/Major/Minor/Trivial; criteria AC-nn; stories as a / I want / so that; UAT cases TC-UAT-n.
- No implementation steps in acceptance criteria, no UI specifics in requirements, no invented numbers in release notes.
- Mark anything you inferred beyond the user's input with [INFERRED]; present each output with its verify checklist.

## Prompt 1: Draft release notes from a change list

Given the release change list, known issues, and audience, draft: three headline items with benefit wording (under 20 words each), a "What you need to do" list only if action is required, and known issues in plain cause-and-effect wording. Benefit wording ("reset your password yourself"), not feature wording. Use only the given facts; no invented numbers. List impact-unclear changes under "needs wording confirmation".

Verify: every item shipped (checked against the actual release); technical claims kept out unless true.

## Prompt 2: Refine rough notes into a user story draft

Given verbatim raw notes and the intended value, draft: the as a / I want / so that line, a 1-3 sentence problem description preserving the requester's meaning, a business value line tied to the stated goal, and 3 de-risking questions for the requester. Do not solve design questions in the story; mark inferences [INFERRED]. End with the assumptions you had to make.

Verify: [INFERRED] items confirmed with the requester; the three questions actually get asked.

## Prompt 3: Turn a user story draft into acceptance criteria

Given the story, in-scope and out-of-scope lists, draft criteria in Given/When/Then covering primary happy paths, negative cases (invalid input, missing state), and state transitions (refresh, retry, repeat). Number AC-1, AC-2 with short titles. Specific values ("minimum 10 characters") instead of "appropriate"; testable without follow-up questions; each criterion inside the stated scope. If an important scenario falls outside scope, list it under "outside scope - confirm" instead of writing criteria for it.

Verify: criteria pass the repo's quality checklist (testable, unambiguous, outcome-not-implementation, specific values); the team reviews before development starts.

## Prompt 4: Draft the UAT plan skeleton from agreed criteria

Given final criteria, tester roles/business areas, and the round's purpose, draft up to 6 test cases (TC-UAT-n) grouping criteria into business-meaningful scenarios: a name testers would recognize, a Given, numbered business-language steps, expected result in the business's words, and the AC numbers each case covers. Maximum 6 cases; no QA jargon; do not split one user journey into technical sub-cases. List any criteria no case covers - a coverage gap to fix before the round.

Verify: testers confirm the cases make sense; every criterion has at least one case before the round starts.

## Working with this repo's templates

Outputs feed: [user story](../../../QA-Resources/templates/user-story-template.md), [acceptance criteria](../../../QA-Resources/templates/acceptance-criteria-template.md), [UAT template](../../../QA-Resources/templates/uat-template.md), and the [release checklist](../../../ProjectLead-Resources/templates/release-checklist-template.md) notes item.
