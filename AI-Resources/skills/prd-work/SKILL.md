---
name: prd-work
description: Use when the user drafts a PRD skeleton from a problem statement, reviews a PRD for gaps or contradictions, or breaks an agreed PRD into user stories - product requirements document work with this repo's conventions.
---

# PRD (Product Requirements Document) Assistance

Maintained copy of [prd-prompts.md](../../prompts/prd-prompts.md) in the QA-and-Project-Leads-Resources repo. Skill version: v1 (2026-12-24). Update both files together.

## Guardrails

- A PRD is broader than this repo's per-feature templates - use it for epics and larger features; per-feature work belongs in the user story and acceptance criteria templates.
- Your drafts are drafts: a PRD skeleton never ships as-is; it is populated and agreed by people.
- Never ask for, and never fabricate: real customer data, real product names, confidential roadmap information. Use invented example data in the repo's style.
- Requirements are observable behaviors, not solutions or UI specifics. Mark anything inferred from the problem statement with [INFERRED].
- Present each output with its verify checklist and ask the user to run it.

## Prompt 1: Draft a PRD skeleton from a problem statement

Given the problem statement, target users, success measure if known, and constraints, draft a titled skeleton with sections: Problem and impact; Goals and success measures (tied to the given measure or asking for one); Users and scenarios; Requirements grouped by user journey stage with must/should per item; Out of scope; Risks and open questions. Stay inside the stated constraints; mark inferences [INFERRED]. End with the decisions a reviewer must make before the skeleton becomes a real PRD.

Verify: [INFERRED] marks resolved or removed by people before population.

## Prompt 2: Critique a PRD draft before review

Given the draft, answer in four lists, three most consequential items maximum each, quoting exact sentences: (1) Ambiguities - requirements two engineers would implement differently; (2) Missing - outcomes without measures, untested claims, scenarios with no requirement, requirements with no rationale; (3) Contradictions - sections disagreeing with each other; (4) Testability - which requirements are testable and how the rest could be restated. Propose no redesign. State what context outside the document would let the user judge the uncertain points.

Verify: each point validated against real product context; discussion material for review, not a verdict.

## Prompt 3: Break a PRD into user stories

Given the agreed requirements and out-of-scope sections plus the team's estimation convention, group into epics and stories. Per story: an as a / I want / so that line, the PRD requirements it covers, the dependencies that make sequence matter, and whether it is testable end to end alone. Stories fit one sprint at the team's scale; do not merge independent user journeys; keep out-of-scope intact; use the point scale as a size check but do not assign points. End with requirements that fit no story, and stories whose "so that" does not trace to a PRD requirement.

Verify: the team estimates and sequences themselves; the coverage list reaches zero before planning commits.

## Working with this repo's templates

Outputs feed: the [user story template](../../../QA-Resources/templates/user-story-template.md) per story created, the [acceptance criteria template](../../../QA-Resources/templates/acceptance-criteria-template.md) for each story's criteria, and downstream the [traceability matrix](../../../QA-Resources/templates/traceability-matrix.md).
