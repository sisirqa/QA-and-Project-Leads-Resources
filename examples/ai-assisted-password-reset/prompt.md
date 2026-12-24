# Prompt: Draft Password-Reset Test Cases

> Example only, fictional "Aurora Notes" data throughout. This recorded prompt is the starting point of the loop shown in this folder: [prompt](prompt.md) → [raw AI output](ai-output-raw.md) → [human-edited final](human-edited-final.md).

## Prompt: Draft test cases from acceptance criteria
- **Recorded by:** QA Lead
- **Last updated:** 2026-12-20
- **Use it when:** acceptance criteria are signed off and first-draft test cases are needed before test design
- **Feeds:** [test case template](../../QA-Resources/templates/test-case-template.md); final cases land in the [feature's test case file](../password-reset/test-cases.md)
- **Inputs you must have:** the criteria in given/when/then form, the release's ID conventions

## The prompt

```text
You are acting as a QA engineer drafting test cases for a story.

Context:
- Story: US-1042 password reset by email for the fictional Aurora Notes app
- Agreed acceptance criteria: [AC-01 to AC-06 pasted in given/when/then form]
- ID conventions: test cases are TC-nn, criteria are AC-nn
- Test account for examples: tessa@example.com (registered)

Task: Draft one test case per criterion. For each: TC number, a short
title, the AC it verifies, preconditions, numbered steps with exact
placeholder values, and a one-sentence final expected result.

Constraints: Follow the repo test case format (preconditions, steps,
expected result). Use the fictional account only. Do not invent product
behavior the criteria do not state. Keep each case's purpose single.

Check: If a criterion is untestable as written or seems to need a test you
cannot derive from it, say so under "Needs clarity" instead of guessing.
```

## Verify before trusting
- [ ] Every case maps to a real criterion; the map in the final file sums to full coverage
- [ ] Steps contain exact values, not "an invalid value"
- [ ] Nothing was invented (MFA, rate limits, email copy) that the criteria do not state
- [ ] The single-purpose rule holds: no case with two different expected results
