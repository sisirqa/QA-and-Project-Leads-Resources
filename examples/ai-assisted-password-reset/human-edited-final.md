# Human-Edited Final: What Shipped as Test Cases

> Example only, fictional "Aurora Notes" data throughout. This is where the loop from the [prompt](prompt.md) and [raw output](ai-output-raw.md) ends: the cases a human kept, corrected, and filed - matched to the feature's real test case file.

## What the edit changed

| Raw output issue | Fix applied | Why it matters |
|------------------|-------------|----------------|
| TC-02 merged two criteria (AC-01 + AC-02) into one case | Split back into single-purpose cases | One expected result per case, or a failure is ambiguous |
| TC-04 invented an MFA flow | Deleted | MFA is out of scope (US-1103); the criteria do not state it |
| TC-03 hand-waved ("appropriate error message per industry standards") | Replaced with the concrete wording and behavior the criteria demand | "Appropriate" is untestable; two readers would write different tests |
| TC-05's expected result contradicted its steps ("saved successfully") | Rewritten around the specific error and no-save outcome | The AI's fluent sentence hid a pass/fail contradiction |
| Steps said "enter a weak password" with no value | Exact values: `short` in both fields, mismatched confirmation | Exact values make steps repeatable |
| Coverage ended at AC-06 but AC-05 (mismatched confirmation) had no case | Added TC-07 | The AI's "Needs clarity: none" was wrong; the coverage table caught it |
| Cases never stated expiry timing (24 hours) | AC-04 gets the 24-hour-old link precondition | Vague time references make test data impossible to prepare |

Three of the six AI cases survived with edits; the rest were rebuilt. That ratio is typical and is the point of the loop.

## The final cases (as filed)

The kept and corrected set of TC-01 to TC-08, with the criteria-to-cases mapping, is in the feature's [test-cases.md](../password-reset/test-cases.md). It reads like this in miniature:

- **TC-01 (AC-01):** registered email → neutral confirmation page and a single-use, 24-hour link arrives. Pass.
- **TC-03 (AC-02, AC-04):** a used link cannot be reused - "link no longer valid" error, password unchanged. Pass as of run 2: run 1 failed with [BUG-001](../password-reset/bug-report.md), which the raw output above would also not have helped catch, because its TC-03 asserted an outcome vaguely enough for a real failure to hide in it.
- **TC-07 (AC-05):** mismatched confirmation is rejected with a specific message, nothing saved, link still usable. Pass - the case that only exists because the human checked the coverage table.

## Lessons for the team

1. **Run the coverage table before trusting "Needs clarity: none."** The AI asserted full coverage; the AC-to-TC table showed a hole. Machines count; people check what is being counted.
2. **Invented scope arrives in case form.** The MFA case looked responsible and testable. Scope boundaries come from the story's out-of-scope section, not from the draft.
3. **The editing is the work.** Budget the review pass; a draft that took the AI a minute still took the tester twenty to make filed-able.
4. **Record what worked.** The surviving prompt shape is in the [QA prompt library](../../AI-Resources/prompts/qa-prompts.md); this example is the worked instance of [ai-prompt-template.md](../../AI-Resources/templates/ai-prompt-template.md)'s format.
