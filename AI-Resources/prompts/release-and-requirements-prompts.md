# Release and Requirements Prompts

> **When to use:** ready-to-copy prompts around releases and requirement writing, each following the [AI prompt template](../templates/ai-prompt-template.md) format. Replace bracketed placeholders; keep inputs generic per the [data rules](../guidelines/ai-working-guidelines.md).
>
> This file is the source of truth for the [release-requirements skill](../skills/release-requirements/SKILL.md), which copies its prompts for AI assistants. Update both together; v1 (2026-12-24).

## Prompt 1: Draft release notes from a change list

- **Use it when:** a release's change list is frozen and users need to know what changed
- **Feeds:** [release checklist template](../../ProjectLead-Resources/templates/release-checklist-template.md) (release notes item)
- **Inputs you must have:** the merged changes and which users are affected by each

```text
You are acting as a project lead drafting user-facing release notes.

Context:
- Changes in this release: [paste, e.g. "US-1042 password reset by email -
  support tickets expected to drop"]
- Known issues in this release: [paste, with severity]
- Audience: [paste, e.g. "internal staff, non-technical"]

Task: Draft release notes with:
1. Three headline items: what changed, phrased as a benefit
2. A "What you need to do" list, only if action is required
3. Known issues in plain cause-and-effect wording

Constraints: One line per item under 20 words for headlines. Benefit
wording ("reset your password yourself") not feature wording ("implemented
self-service reset module"). Use only my facts; no invented numbers.

Check: If a change's impact is unclear, list it in a "needs wording
confirmation" section rather than assuming.
```

**Verify before trusting:** every item shipped (checked against the actual release); technical claims were kept out unless true.

## Prompt 2: Refine rough notes into a user story draft

- **Use it when:** someone raises a need in words and you want a structured story draft for refinement
- **Feeds:** [user story template](../../QA-Resources/templates/user-story-template.md)
- **Inputs you must have:** the original notes and the business goal that made them appear

```text
You are acting as a product owner drafting a user story from raw notes.

Context:
- The raw notes (verbatim, don't polish the intent): [paste, e.g. "people
  keep forgetting passwords and mailing the admins, can we do a reset like
  everyone else"]
- The value this should deliver: [paste, e.g. "cut password-reset support
  tickets to near zero"]

Task: Draft the story with: the As a / I want / so that line, a 1-3
sentence description of the problem in the notes, a business value line
tied to the stated goal, and 3 questions I should ask the requester to
de-risk the scope (e.g. what happens for MFA accounts today).

Constraints: Keep the requester's meaning; do not solve design questions
in the story; mark anything you inferred beyond the notes with [INFERRED].

Check: List assumptions you had to make to complete the draft.
```

**Verify before trusting:** the [INFERRED] items are confirmed with the requester; the three questions actually get asked.

## Prompt 3: Turn a user story draft into acceptance criteria

- **Use it when:** a story is agreed and criteria are needed before development starts
- **Feeds:** [acceptance criteria template](../../QA-Resources/templates/acceptance-criteria-template.md)
- **Inputs you must have:** the story text and the scope boundary

```text
You are acting as a QA lead writing acceptance criteria draft for an agreed
story.

Context:
- Story: [paste the as a / I want / so that text and description]
- In scope: [paste]
- Out of scope: [paste]

Task: Draft acceptance criteria in Given/When/Then covering: the primary
happy paths, negative cases (invalid input, missing state), and state
transitions (what happens after refresh, retry, repeat). Number them AC-1,
AC-2... with a short title each.

Constraints: Testable by a QA without follow-up questions; specific values
("minimum 10 characters") instead of "appropriate"; no implementation steps;
each criterion stays inside the scope boundary I gave.

Check: If a scenario seems important but falls outside the stated scope,
say so in an "outside scope - confirm" list instead of writing criteria
for it.
```

**Verify before trusting:** criteria pass the template's own quality checklist; the team reviews before development starts (this is a draft, not agreement).

## Prompt 4: Draft the UAT plan skeleton from agreed criteria

- **Use it when:** a feature is moving to UAT and business testers need a plan they can run
- **Feeds:** [UAT template](../../QA-Resources/templates/uat-template.md)
- **Inputs you must have:** the agreed acceptance criteria and the tester personas

```text
You are acting as a UAT lead drafting test cases for business acceptance
testing.

Context:
- Agreed criteria: [paste the final AC list, given/when/then]
- Testers: [paste roles/business areas, no names if sharing outside the
  team - e.g. "support operations, account security reviewer"]
- What UAT must confirm overall: [paste, e.g. "the feature works with
  realistic accounts and data before release"]

Task: Draft UAT test cases (TC-UAT-1, TC-UAT-2...) that group criteria into
business-meaningful scenarios: give each case a name the tester would
recognize ("Recover access end to end"), a Given, numbered business-language
steps, and the expected result as the business would state it.

Constraints: Maximum 6 cases; business language only, no QA jargon; do not
split one user journey into technical sub-cases; map each case to the AC
numbers it covers.

Check: List criteria that no case covers - those are a coverage gap to fix
before the round, not something to ignore.
```

**Verify before trusting:** testers confirm the cases make sense to them; every criterion has at least one case before the round starts.
