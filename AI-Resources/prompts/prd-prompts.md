# PRD Prompts

> **When to use:** ready-to-copy prompts for writing and reviewing Product Requirements Documents (PRDs), each following the [AI prompt template](../templates/ai-prompt-template.md) format. A PRD is deliberately broader than this repo's per-feature templates: use it when a feature is too big for one user story. Replace bracketed placeholders; keep inputs generic per the [data rules](../guidelines/ai-working-guidelines.md).
>
> This file is the source of truth for the [prd-work skill](../skills/prd-work/SKILL.md), which copies its prompts for AI assistants. Update both together; v1 (2026-12-24).

## Prompt 1: Draft a PRD skeleton from a problem statement

- **Use it when:** an epic or significant feature needs a PRD and there is only a problem statement so far
- **Feeds:** your PRD document; downstream it feeds the [user story template](../../QA-Resources/templates/user-story-template.md) and [acceptance criteria template](../../QA-Resources/templates/acceptance-criteria-template.md) via Prompt 3
- **Inputs you must have:** the problem statement, the target users, and success measure if known

```text
You are acting as a product manager drafting a PRD skeleton.

Context:
- Problem statement (verbatim): [paste, e.g. "New users abandon setup because
  the flow takes more than 15 steps"]
- Target users: [paste, e.g. "newly registered accounts, non-technical"]
- Success measure if known: [paste, e.g. "setup completion rises above 80%"]
- Known constraints: [paste, e.g. "mobile web first; no new backend service
  this quarter"]

Task: Draft a PRD skeleton with these sections and a title:
1. Problem and impact
2. Goals and success measures (tied to my success measure or asking for one)
3. Users and scenarios
4. Requirements (grouped by user journey stage, must/should for each)
5. Out of scope
6. Risks and open questions
Constraints: Requirements are observable behaviors, not solutions or UI
specifics; every section stays inside my stated constraints; mark anything
inferred from the problem statement with [INFERRED].

Check: List the decisions a reviewer must make before this skeleton becomes
a real PRD.
```

**Verify before trusting:** the [INFERRED] marks get resolved or removed; the skeleton is populated by people, not shipped as-is.

## Prompt 2: Critique a PRD draft before review

- **Use it when:** the draft is written and you want the gaps surfaced before the stakeholder review, not during it
- **Feeds:** the PRD's own review process
- **Inputs you must have:** the current PRD draft

```text
You are acting as a critical reviewer of a PRD before its stakeholder
review.

Context - the draft:
[Paste the full PRD draft, generic examples only if sharing outside your
team]

Task: Review the draft and answer in four lists:
1. Ambiguities: requirements two engineers would implement differently
2. Missing: outcomes without measures, untested claims, user scenarios with
   no requirement, requirements with no rationale
3. Contradictions: sections that disagree with each other
4. Testability: which "requirements" are actually testable, and how you
   would phrase restatement of the ones that are not
Constraints: Quote the exact sentences you are commenting on; propose no
redesign; three items maximum per list, the most consequential ones.

Check: State what additional context (not in the document) would let me
judge the things you could not.
```

**Verify before trusting:** each point is validated against the real product context; this is discussion material for review, not a verdict.

## Prompt 3: Break a PRD into user stories

- **Use it when:** the PRD is agreed and delivery planning needs it cut into stories the team can estimate
- **Feeds:** [user story template](../../QA-Resources/templates/user-story-template.md)
- **Inputs you must have:** the final PRD and the team's size conventions

```text
You are acting as a scrum master breaking an agreed PRD into user stories.

Context:
- The agreed PRD requirements section: [paste the requirements and out of
  scope]
- Team size/estimation convention: [paste, e.g. "6 people, single-sprint
  stories, points 1-8"]

Task: Group the requirements into epic(s) and user stories. For each story
give: an As a / I want / so that line, which PRD requirements it covers,
the dependencies that make its sequence matter, and whether it can be
tested end to end on its own.

Constraints: Stories sized small enough to fit one sprint each; do not
merge independent user journeys; keep the PRD's out-of-scope list intact; 
use my point scale as the size check, but do not assign points yourself.

Check: List requirements that fit no story, and stories whose "so that"
does not trace to a PRD requirement.
```

**Verify before trusting:** the team estimates and sequences the stories themselves; check the coverage list reaches zero before planning commits to it.
