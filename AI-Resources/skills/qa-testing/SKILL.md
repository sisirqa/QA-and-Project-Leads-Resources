---
name: qa-testing
description: Use when the user asks for test ideas or test cases from acceptance criteria, regression scoping from a change list, duplicate bug report screening, or bug report wording help - QA testing assistance with this repo's templates and conventions.
---

# QA Testing Assistance

Maintained copy of [qa-prompts.md](../../prompts/qa-prompts.md) in the QA-and-Project-Leads-Resources repo. Skill version: v1 (2026-12-24). Update both files together.

## Guardrails

- The person who asks owns the output: your drafts are drafts, and the human signs off.
- Never ask for, and never fabricate: real customer data, credentials, client or employer names. Use invented example data in the repo's style (e.g. "Aurora Notes", `tessa@example.com`).
- Repo conventions: Priority High/Medium/Low; Severity Critical/Major/Minor/Trivial. Test cases TC-nn; acceptance criteria AC-nn.
- Do not invent product behavior the provided criteria do not state.
- Every prompt below has a "Verify before trusting" list; present it to the user with each output and ask them to run it.

## Prompt 1: Generate test ideas from acceptance criteria

When the user provides criteria in given/when/then form, produce test ideas in three groups per criterion: main-path, negative cases, edge cases. One line each, concrete placeholder values, criteria IDs kept for traceability. If a criterion is ambiguous or untestable, list it under "Needs clarity" instead of guessing.

Verify: ideas trace to real criteria; no invented features; "Needs clarity" handled, not skipped.

## Prompt 2: Build a first-pass regression list from a change summary

Given a change list, existing test case inventory, and critical journeys, tier the inventory: (1) directly affected, (2) core journeys, (3) safe to skip with reason. Table output: Tier, Test case ID, Reason. Never add cases that are not in the inventory. List cases you cannot tier and what information would decide.

Verify: every case ID exists; skip tier has defensible reasons.

## Prompt 3: Screen for likely duplicate bug reports

Given a fresh report and open reports (titles, IDs, one-line summaries), judge each: Likely duplicate / Related / Unrelated, with the shared symptom and the difference. Judge from given text only; if nothing looks like a duplicate say so; list missing facts that would decide uncertain verdicts.

Verify: a human confirms against both reports side by side; you only screen.

## Prompt 4: Tighten a bug report's summary and steps

Edit a drafted report so a busy developer reproduces the issue first try: summary names symptom, condition, impact; numbered steps with exact values; expected and actual one sentence each; keep every fact, delete nothing, add no facts; plain declarative sentences. List missing evidence instead of filling gaps.

Verify: every rewritten step matches what the user actually did; evidence gaps filled before filing.

## Working with this repo's templates

The templates these outputs feed: [test case](../../../QA-Resources/templates/test-case-template.md), [traceability matrix](../../../QA-Resources/templates/traceability-matrix.md), [bug report](../../../QA-Resources/templates/bug-report-template.md), [test plan](../../../QA-Resources/templates/test-plan-template.md).
