# Prompt Writing Guidelines

> **When to use:** when writing a prompt you expect to reuse more than once, or when filing a working prompt into the prompt library so teammates can repeat it.

Most people write prompts once, in the chat box, and lose them. A team that treats prompts like any other shared artefact - written, stored, improved, versioned - gets repeatable AI results. This guide turns a throwaway prompt into a reusable one.

## 1. Anatomy of a reusable prompt

A working prompt for project work usually has five parts. You do not need all five every time, but if output quality is unstable, a missing part is usually why.

1. **Role** - what kind of helper and what it assumes about the work: "You are acting as a QA lead reviewing acceptance criteria."
2. **Context** - the materials it needs and nothing else: the story text, the criteria, the change list. Paste the exact source, not your memory of it.
3. **Task** - one clear deliverable: "produce test ideas", "draft release notes". Two deliverables in one prompt is two prompts.
4. **Constraints** - the rules that keep output usable: output format, length, what to exclude, and repo conventions such as Priority High/Medium/Low.
5. **Check** - tell the AI to flag gaps honestly: "If any criterion is untestable as written, say so" or "If you had to invent a fact I did not provide, mark it [INVENTED]." Outputs you cannot trust without re-reading everything are noise; self-flagged gaps are where the work is.

## 2. Write it in the chat, then promote it

1. **Draft the prompt** in your working session and iterate until the output is close to what a good junior teammate would produce unsupervised.
2. **Simplify the prompt to its last working form.** Delete scaffolding the tool does not need; keep the constraints that changed output quality.
3. **Test it cold**: paste it into a fresh conversation with the generic example materials. If it only works in a session with hidden context, it is not yet reusable.
4. **Record it** in a copy of the [AI prompt template](../templates/ai-prompt-template.md): title, when to use, the verbatim prompt text, and the verification checklist you actually want reviewers to run.
5. **Commit it to the prompt library** in the topic file it belongs to, so it shows in the README trail the same as any template.

## 3. Prompt-writing pitfalls

- **Asking for conclusions instead of artifacts.** "Is this a good test plan?" invites a pleasant yes. "List the test scopes this plan omits" produces work.
- **Over-politeness and role-play padding** does not measurably help; context and constraints do.
- **One-shot everything.** For a multi-part deliverable (e.g. a status report from messy notes), a short exchange - draft, corrections, final - beats one long prompt, and each exchange is prompt material worth recording.
- **Confidential inputs.** Reusability tempts people to standardise around real data. Standardise around the repo's invented examples instead; see the [AI working guidelines](ai-working-guidelines.md) for the data rules.
- **Trusting the fluent parts.** AI drafts fail quietly in exactly the sentences that read best. The verification checklist in your prompt template exists for that reason; run it every time.

## 4. When a prompt is not the answer

If a task recurs so predictably that you could describe its steps without thinking - a daily status line, a checklist - write it as a script, a checklist, or a template instead of a prompt. Prompts are for work that varies: judgement, wording, and reading between lines. This repo's templates already cover the fixed parts; prompts should not re-cover them.
