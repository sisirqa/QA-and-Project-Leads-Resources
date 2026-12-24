# Project Lead Prompts

> **When to use:** ready-to-copy prompts for project-lead day-to-day work, each following the [AI prompt template](../templates/ai-prompt-template.md) format. Replace bracketed placeholders with your own text; keep it to [data rules](../guidelines/ai-working-guidelines.md) - board data and team names are fine in an approved tool, but strip anything the policy in your [usage policy](../templates/ai-usage-policy-template.md) forbids.
>
> This file is the source of truth for the [project-lead-ops skill](../skills/project-lead-ops/SKILL.md), which copies its prompts for AI assistants. Update both together; v1 (2026-12-24).

## Prompt 1: Seed a risk register from a project brief

- **Use it when:** a project starts and the register needs a first pass before the team reviews it
- **Feeds:** [risk register template](../../ProjectLead-Resources/templates/risk-register-template.md)
- **Inputs you must have:** the project brief and the team's known constraints

```text
You are acting as a project lead preparing a first risk register.

Context:
- Project brief: [paste the short brief or epic description]
- Constraints we already know: [paste, e.g. "one tester shared with two teams; release window fixed in March"]
- Team: [roles only, no names if sharing outside the team]

Task: Propose risks likely for this project, as one row each:
- Risk stated as a fact to check, not a worry, e.g. "Key resources leave mid-release"
- Likelihood (High/Medium/Low) and Impact (High/Medium/Low)
- One mitigation we could run now
- One contingency if it happens

Constraints: Maximum 8 risks, ordered by combined level. Do not list
general risks that apply to every project; tie each to something in my
brief or constraints.

Check: End with a list of what evidence would confirm or retire the top
three risks.
```

**Verify before trusting:** each risk survives the "so what" test with your team; the AI-proposed levels are re-scored by people.

## Prompt 2: Draft the weekly status report from sprint data

- **Use it when:** the fixed reporting day arrives and the numbers need prose around them
- **Feeds:** [status report template](../../ProjectLead-Resources/templates/status-report-template.md)
- **Inputs you must have:** this period's plan vs actuals, highlights, and open risks

```text
You are acting as a project lead writing the weekly status report.

Context - this period's facts:
- Planned vs actual: [paste line by line, e.g. "US-1042: planned done, done"]
- Highlights: [paste 2-4 bullets, outcome wording]
- Risks: [paste with levels and what you need from readers]
- Decisions needed: [paste with deadlines and consequences]

Task: Draft the report with these exact sections in order: Headline,
Progress vs Plan (table), Highlights, Risks Needing Attention (table),
Decisions Needed (table), Next Period Focus.

Constraints: Headline is one sentence with an honest status word (on
track/at risk/off track) and its single biggest reason. Use only my facts;
keep the tables terse; cut any sentence that adds nothing to the tables.
No invented metrics.

Check: If the risks and the headline disagree in tone, flag it for my
review instead of smoothing it over.
```

**Verify before trusting:** numbers cross-checked against the board of record; the headline reflects your own assessment.

## Prompt 3: Prepare retrospective questions from the sprint's mess

- **Use it when:** the last sprint day, from the rough issues people have already complained about
- **Feeds:** [retrospective template](../../ProjectLead-Resources/templates/retrospective-template.md)
- **Inputs you must have:** the raw notes of what did not go well

```text
You are acting as a facilitator preparing sprint retrospective questions.

Context - raw notes of this sprint's events:
[Paste the raw notes, e.g. "flaky env again, review took 3 days, big
carry-over, release dry run helped"]

Task: Produce questions for the session:
1. Open questions to surface facts: how often, who was blocked, what
   actually delayed what
2. Probing questions for recurring items: what is systemic, what was a
   one-off (use "again" flags in my notes)
3. One blaming-the-system reframe per issue, e.g. "review delay" ->
   "what in the review step made it slow"

Constraints: Blameless phrasing throughout; no leading questions; 10
questions maximum; mark which items from my notes each question serves.

Check: Flag topics in my notes that are too unresolved to discuss in one
session - those go into the Parked section instead.
```

**Verify before trusting:** the session stays blameless - the AI's reframe of people into systems is checked by the facilitator.

## Prompt 4: Draft the sprint goal and capacity check before planning

- **Use it when:** the day before planning, when the backlog read and team availability are known
- **Feeds:** [sprint planning template](../../ProjectLead-Resources/templates/sprint-planning-template.md)
- **Inputs you must have:** candidate stories with points and the availability picture

```text
You are acting as a project lead preparing a sprint planning draft.

Context:
- Candidate stories: [paste story ID, points, priority, one-line value]
- Team capacity: [paste, e.g. "32 points, Priya out Wed-Fri"] - roles only
  if sharing outside the team
- Last sprint carry-over: [paste story IDs and why]
- Dependencies known: [paste]

Task: Draft, for review at planning:
1. Three candidate sprint goals in one sentence each, each tying the
   highest-priority stories together
2. The story set that fits 80% of capacity, grouped by each candidate goal
3. Dependencies and what to do in planning about each

Constraints: Do not include more than the three goals; leave final choice
to the team; keep my point values unchanged.

Check: State any story whose points seem inconsistent with its description,
without re-estimating yourself.
```

**Verify before trusting:** the final selection happens in the meeting with the team; this draft only pre-reads it.
