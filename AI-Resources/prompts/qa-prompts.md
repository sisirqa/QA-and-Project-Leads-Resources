# QA Prompts

> **When to use:** ready-to-copy prompts for QA daily work, each recorded in the [AI prompt template](../templates/ai-prompt-template.md) format. Replace bracketed placeholders with your own text - and keep the [data rules](../guidelines/ai-working-guidelines.md) in mind: invented examples only, no real customer data or product names.
>
> This file is the source of truth for the [qa-testing skill](../skills/qa-testing/SKILL.md), which copies its prompts for AI assistants. Update both together; v1 (2026-12-24).

## Prompt 1: Generate test ideas from acceptance criteria

- **Use it when:** acceptance criteria are agreed and you want first-pass test ideas before writing final test cases
- **Feeds:** [test case template](../../QA-Resources/templates/test-case-template.md)
- **Inputs you must have:** the criteria in given/when/then form

```text
You are acting as a QA lead preparing test design for a story.

Context - the agreed acceptance criteria (given/when/then):
[Paste the criteria, e.g. AC-01 to AC-06 from your feature]

Task: For each criterion, list test ideas in three groups:
1. Main-path cases that confirm the criterion
2. Negative cases (invalid input, missing state, denied permission)
3. Edge cases (boundary values, timing, concurrent use, repeat actions)

Constraints:
- One line per test idea, with concrete placeholder values, e.g. "24-hour-old link"
- Do not invent functionality that the criteria do not mention
- Use the identifiers I gave the criteria (AC-01 etc.) so ideas map back

Check: If any criterion is ambiguous or untestable as written, say so in a
"Needs clarity" list instead of guessing what to test.
```

**Verify before trusting:** ideas trace to real criteria; no invented features; the "Needs clarity" list is handled, not skipped.

## Prompt 2: Build a first-pass regression list from a change summary

- **Use it when:** a set of changes is about to release and you need the regression scope to re-verify
- **Feeds:** [test plan template](../../QA-Resources/templates/test-plan-template.md), [traceability matrix template](../../QA-Resources/templates/traceability-matrix.md)
- **Inputs you must have:** the change list and your existing test case inventory

```text
You are acting as a QA lead scoping regression for a release.

Context:
- Changes in this build: [paste change list, e.g. story IDs and one-line summaries]
- Existing test cases: [paste case IDs and titles only]
- Critical user journeys: [paste, e.g. login, checkout, password reset]

Task: Propose a regression list in three tiers:
1. Directly affected cases (touched code or behavior)
2. Core-journey cases (worth re-running regardless)
3. Not needed this cycle (say which are safe to skip and why)

Constraints: Output as a table with columns Tier, Test case ID, Reason.
Do not add test cases that are not in my inventory.

Check: If the change list is not enough to decide tiering for some cases,
list those cases and what information would decide.
```

**Verify before trusting:** every case ID exists in your inventory; the skip tier has a genuine reason you can defend.

## Prompt 3: Screen for likely duplicate bug reports

- **Use it when:** before filing a new bug, when reports pile up faster than triage
- **Feeds:** [bug report template](../../QA-Resources/templates/bug-report-template.md)
- **Inputs you must have:** the fresh report text and the open bug list

```text
You are acting as a QA triager finding duplicate bug reports.

Context - a freshly reported issue:
[Paste the new report: summary, steps, expected/actual]

Context - open bug reports:
[Paste only titles, IDs and one-line descriptions of open bugs]

Task: For each open report, judge likely duplicate, related, or unrelated
to the new issue, and answer with:
- Match verdict (Likely duplicate / Related / Unrelated)
- What symptom the two reports share
- What differs

Constraints: Judge from the text given, not assumptions about the product.
If nothing looks like a duplicate, say so plainly.

Check: List the facts missing from the reports that would decide your
uncertain verdicts (e.g. exact build number).
```

**Verify before trusting:** a person confirms the duplicate against both reports side by side; the AI only screens.

## Prompt 4: Tighten a bug report's summary and steps

- **Use it when:** your report is written but readers might not reproduce the issue from it
- **Feeds:** [bug report template](../../QA-Resources/templates/bug-report-template.md)
- **Inputs you must have:** your drafted report

```text
You are acting as an editor for a bug report about to be filed.

Context - my draft report:
[Paste the draft, fictional examples only if sharing outside your team]

Task: Improve the report so a busy developer can reproduce the issue on the
first try:
- Rewrite the summary to name the symptom, the condition, and the impact
- Number the steps precisely, with exact values I used
- Make expected and actual results one sentence each
- Keep every fact I wrote; delete nothing

Constraints: Plain declarative sentences, no adjectives intensifiers like
"crash" unless my draft says a crash occurs. Do not add facts.

Check: List anything in the report that reads as missing evidence (e.g.
"no build number given") instead of filling gaps yourself.
```

**Verify before trusting:** every rewritten step matches what you actually did; the "missing evidence" list gets filled in before filing.
