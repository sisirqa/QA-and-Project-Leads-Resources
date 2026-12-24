# AI Working Guidelines

> **When to use:** read once when the team starts using AI assistants at work, and return to whenever a new use case appears that these rules do not clearly cover.

AI assistants are useful to QA engineers and project leads precisely where a human would otherwise copy-paste and rephrase: first drafts, summaries, and lists. They are not useful where judgement is the deliverable. This guide says where the line is, how the repo's templates fit in, and what must never leave your machine.

## 1. The one rule

**The person who asks the AI owns the output.** Reviewing and correcting an AI draft is your work; forwarding, signing or filing an output you have not read and verified is negligent, not efficient. Nothing in this guide removes sign-off, testing, or review steps from the repo's templates.

## 2. Where AI helps day to day

| Work | Use AI to | Human still does | Repo template it feeds |
|------|-----------|------------------|------------------------|
| Requirements | Turn rough notes into a first user-story or acceptance-criteria draft | Check testability and ambiguity; own the final wording | [user story](../../QA-Resources/templates/user-story-template.md), [acceptance criteria](../../QA-Resources/templates/acceptance-criteria-template.md) |
| Test design | Generate test-case ideas from criteria (edge cases, negative paths you forgot) | Pick which cases to keep; verify IDs and coverage | [test case](../../QA-Resources/templates/test-case-template.md), [traceability matrix](../../QA-Resources/templates/traceability-matrix.md) |
| Bug handling | Find likely duplicates in an existing bug list; tidy a report's summary and steps | Confirm the report is accurate; never let the AI restate repro steps it has not verified | [bug report](../../QA-Resources/templates/bug-report-template.md) |
| Status reporting | Turn board data and notes into a first status draft with the right sections | Supply the real numbers; adjust the headline honestly | [status report](../../ProjectLead-Resources/templates/status-report-template.md) |
| Releases | Draft release notes from a change list | Verify every item actually shipped | [release checklist](../../ProjectLead-Resources/templates/release-checklist-template.md) |
| Retrospectives | Draft neutral, blameless versions of raised issues; suggest retro questions | Decide what the actions are | [retrospective](../../ProjectLead-Resources/templates/retrospective-template.md) |
| Planning | Propose risks for a register from a project brief | Score, own, and review them | [risk register](../../ProjectLead-Resources/templates/risk-register-template.md) |

Ready-to-copy prompt texts for each of these live in the prompt library: [QA prompts](../prompts/qa-prompts.md), [project lead prompts](../prompts/project-lead-prompts.md), [release and requirements prompts](../prompts/release-and-requirements-prompts.md) and [PRD prompts](../prompts/prd-prompts.md).

## 3. Where AI does not belong

- **Test results**: an AI did not run your test suite; do not record its summaries as runs in a traceability matrix or UAT table.
- **Sign-off rows**: approval tables are signed by accountable humans only.
- **Anything you have not verified**: numbers, statistics, quotations, and "best practice" claims that appear in AI output but not in your inputs are unverified by definition. Check or delete.
- **Data you may not share**: see section 4 first.

## 4. Data rules before you paste anything

- Never paste into an external AI tool: customer or user data, credentials or tokens, client or employer names, pricing, unreleased product plans, or legal documents.
- If a tool is company-approved and data-bound (a private deployment or a contracted no-training plan), the company's policy governs; when unsure what applies, apply the stricter rule, which is the list above.
- For example content you publish anywhere (including prompts stored in this repo), invent generic data the way the repo's templates do: "Aurora Notes", `tessa@example.com`.

## 5. Reviewing an AI draft

Before an AI draft becomes a real document:

1. **Verify against the source**: every fact in the draft must be traceable to something you provided, or it gets deleted.
2. **Trim**: AI drafts are longer than good documents; cut until a reader gets value in one pass.
3. **Re-own the voice**: rewrite wording you would not say yourself; the draft then passes as yours.
4. **Run the template's own quality checklist** where one exists (e.g. the criterion-level checklists in the [acceptance criteria template](../../QA-Resources/templates/acceptance-criteria-template.md)).
5. **Record the dependency**: when the document is a keeper, store the working prompt in the [prompt template](../templates/ai-prompt-template.md) format so the next person does not reinvent it.

## 6. A pattern that works

The worked example (added in the next phase of the repo build-out, under `examples/ai-assisted-password-reset/`) shows the full loop on one real case: a prompt, the raw AI output, and the human-edited final - the honest distance between the two is what this guide is about.
