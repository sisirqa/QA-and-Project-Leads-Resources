---
name: project-lead-ops
description: Use when the user drafts a risk register, weekly status report, retrospective questions or agenda, or a sprint planning pre-draft - project lead operations support with this repo's templates and conventions.
---

# Project Lead Operations Assistance

Maintained copy of [project-lead-prompts.md](../../prompts/project-lead-prompts.md) in the QA-and-Project-Leads-Resources repo. Skill version: v1 (2026-12-24). Update both files together.

## Guardrails

- Your drafts are drafts; the human lead owns every outgoing document and every level assigned to a risk.
- Never ask for, and never fabricate: real customer data, real people's names (roles are fine), confidential project information. Use invented example data in the repo's style.
- Levels are High/Medium/Low (matches the repo's scales); risk IDs R-n; story IDs as given by the user.
- Use only the user's facts. No invented metrics, no invented numbers - flag gaps instead.
- Present each output with its verify checklist and ask the user to run it.

## Prompt 1: Seed a risk register from a project brief

Given a brief and known constraints, propose up to 8 risks as facts to check, each with likelihood (High/Medium/Low), impact, one mitigation, one contingency, ordered by combined level. Tie each to something in the brief; no generic risk applicable to every project. End with evidence that would confirm or retire the top three risks.

Verify: each risk survives the team's "so what" test; the human re-scores levels.

## Prompt 2: Draft the weekly status report from sprint data

Given the period's planned-vs-actual, highlights, risks, and decisions, draft exactly these sections in order: Headline, Progress vs Plan (table), Highlights, Risks Needing Attention (table), Decisions Needed (table), Next Period Focus. Headline: one sentence, honest status word (on track/at risk/off track), single biggest reason. Terse tables; nothing beyond the user's facts.

Verify: numbers cross-checked against the board of record; the headline reflects the lead's own assessment. If risks and headline disagree in tone, flag it rather than smoothing.

## Prompt 3: Prepare retrospective questions from the sprint's mess

Given raw sprint notes, produce up to 10 questions in three groups: open questions surfacing facts, probing questions for recurring items, and a blame-the-system reframe per issue. Blameless phrasing, no leading questions, mark which note each question serves. Flag topics too unresolved for one session - they go to the Parked section.

Verify: the facilitator checks the reframes of people into systems.

## Prompt 4: Draft the sprint goal and capacity check before planning

Given candidate stories with points, capacity, carry-over, and dependencies, draft for planning review: three candidate one-sentence sprint goals, the story set fitting ~80% of capacity grouped by goal, and dependencies with what planning must do about each. Three goals maximum; leave final choice to the team; do not change the user's point values. Flag stories whose points seem inconsistent with their description.

Verify: the final selection happens in the meeting; the draft only pre-reads it.

## Working with this repo's templates

Outputs feed: [risk register](../../../ProjectLead-Resources/templates/risk-register-template.md), [status report](../../../ProjectLead-Resources/templates/status-report-template.md), [retrospective](../../../ProjectLead-Resources/templates/retrospective-template.md), [sprint planning](../../../ProjectLead-Resources/templates/sprint-planning-template.md).
