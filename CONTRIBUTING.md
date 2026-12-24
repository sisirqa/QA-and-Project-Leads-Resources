# Contributing to QA-and-Project-Leads-Resources

Thanks for helping improve these templates and guidelines. This guide explains how to contribute anything from a typo fix to a whole new template.

## Ground rules for content

1. **Plain English and Markdown only.** No special formats, no spreadsheets.
2. **Keep templates short.** Each one should be fillable during real work; if a template needs more than a couple of pages, split it or move examples into `examples/`.
3. **Use generic, invented examples.** Never include real employers, clients, products, user data, or statistics that cannot be sourced. People in examples are fictional.
4. **Match the repo's conventions.** Priority is High/Medium/Low and severity is Critical/Major/Minor/Trivial. New QA templates start with a short "when to use" note, and IDs follow existing patterns (e.g. `TC-[n]`, `AC-[n]`).
5. **Don't delete content.** If you move content between files, carry all of it with you and fix the links; if content is superseded, say so in the change log or notes rather than silently dropping it.

## Where to put things

- QA fill-in documents: `QA-Resources/templates/`
- QA how-to guidance: `QA-Resources/guidelines/`
- Project lead documents: `ProjectLead-Resources/templates/`
- Filled-in examples: `examples/<feature-name>/`

## Pull request process

1. Clone or fork the repository and create a branch for your change.
2. Make your change and check that every relative link still resolves.
3. If you added a file, list it in the README so readers can find it.
4. Open a pull request describing what changed and why. Small, focused PRs are reviewed faster.

## Reporting a problem

Use the [issue template](.github/ISSUE_TEMPLATE/issue-template.md) when you open an issue. For link rot or typos, a one-line issue is fine.

## License

By contributing, you agree that your contributions are licensed under the MIT License that covers this repository.
