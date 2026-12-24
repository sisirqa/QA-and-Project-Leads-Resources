
# QA-and-Project-Leads-Resources

A collection of QA and project-lead templates, guidelines and a worked example, in plain Markdown you can copy into any project.

## Who this is for

QA engineers, QA leads and project leads on small software teams who want to take a feature from requirement to release without hunting for documents: write the story, agree the acceptance criteria, test it, report bugs, run UAT, plan the sprint and ship it - all with these files.

## Where to start

- **Starting a feature?** Begin with the [user story template](QA-Resources/templates/user-story-template.md) and the [acceptance criteria template](QA-Resources/templates/acceptance-criteria-template.md), then the [test case template](QA-Resources/templates/test-case-template.md) - or read the [worked example](examples/password-reset/user-story.md) first to see the whole trail.
- **Setting up a project?** Begin with the [risk register](ProjectLead-Resources/templates/risk-register-template.md) and the [test plan template](QA-Resources/templates/test-plan-template.md).
- **About to ship?** Begin with the [release checklist](ProjectLead-Resources/templates/release-checklist-template.md) and the [UAT template](QA-Resources/templates/uat-template.md).

## What's Inside

### Templates - QA
Copy any template into your project and fill in the bracketed placeholders.

- [User story template](QA-Resources/templates/user-story-template.md) - write small, valuable stories with acceptance criteria and a definition of ready
- [Acceptance criteria template](QA-Resources/templates/acceptance-criteria-template.md) - given/when/then criteria covering happy paths, edge cases and errors
- [Test case template](QA-Resources/templates/test-case-template.md) - one repeatable test case with steps, expected results and a run record
- [Traceability matrix template](QA-Resources/templates/traceability-matrix.md) - map every acceptance criterion to the test cases that cover it
- [Test plan template](QA-Resources/templates/test-plan-template.md) - scope, strategy, timeline and approval for a testing effort
- [Test scenario template](QA-Resources/templates/test-scenario-template.md) - document scenarios with steps, expected results and status
- [UAT template](QA-Resources/templates/uat-template.md) - plan, run and sign off a user acceptance testing round
- [Bug report template](QA-Resources/templates/bug-report-template.md) - report bugs reproducibly
- [API test template](QA-Resources/templates/api-test-template.md) - test API endpoints and record results

### Checklists - QA (topic files)
- [Smoke test checklist](QA-Resources/templates/smoke-test-checklist.md) - quick sanity checks after a new build
- [Accessibility checklist](QA-Resources/templates/accessibility-checklist.md) - check UI features for accessibility
- [Performance testing checklist](QA-Resources/templates/performance-testing-checklist.md) - load, stress and metrics to monitor
- [Security testing checklist](QA-Resources/templates/security-testing-checklist.md) - authentication, vulnerabilities and data security
- [Mobile testing checklist](QA-Resources/templates/mobile-testing-checklist.md) - devices, mobile features and network conditions
- [Database testing guidelines](QA-Resources/templates/database-testing-guidelines.md) - integrity, performance, backup and recovery
- [Additional QA topics](QA-Resources/templates/additional-qa-topics.md) - usability, test data, environments, defect management and metrics

### Guidelines
- [Testing guidelines](QA-Resources/guidelines/testing-guidelines.md) - general QA practices for the team
- [Test case writing guidelines](QA-Resources/guidelines/test-case-writing-guidelines.md) - how to write clear, repeatable test cases
- [Test scenarios guidelines](QA-Resources/guidelines/test-scenarios-guidelines.md) - how to structure scenario coverage

### Project Lead Templates
- [Sprint planning template](ProjectLead-Resources/templates/sprint-planning-template.md) - run the planning meeting, fill it in as the team talks
- [Risk register template](ProjectLead-Resources/templates/risk-register-template.md) - track project risks from sprint start to closure
- [Release checklist template](ProjectLead-Resources/templates/release-checklist-template.md) - walk a release from quality gates to go/no-go
- [Status report template](ProjectLead-Resources/templates/status-report-template.md) - a one-page weekly update for stakeholders
- [Retrospective template](ProjectLead-Resources/templates/retrospective-template.md) - capture lessons and actions at the end of each sprint

### Working with AI
Guidance, templates and a prompt library for using AI assistants in QA and project-lead work - drafts stay drafts, humans keep sign-off, no confidential data leaves your control.

- [AI working guidelines](AI-Resources/guidelines/ai-working-guidelines.md) - where AI helps day to day, where it does not belong, and the data rules
- [Prompt writing guidelines](AI-Resources/guidelines/prompt-writing-guidelines.md) - how to turn a throwaway prompt into a reusable team asset
- [AI prompt template](AI-Resources/templates/ai-prompt-template.md) - the format every recorded prompt in the library follows
- [AI usage policy template](AI-Resources/templates/ai-usage-policy-template.md) - a team's one-page commitment: tools, data rules, human review

#### Prompt Library
- [QA prompts](AI-Resources/prompts/qa-prompts.md) - test ideas from criteria, regression scoping, bug triage and drafting
- [Project lead prompts](AI-Resources/prompts/project-lead-prompts.md) - risk seeding, status reports, retro prep, sprint planning drafts
- [Release and requirements prompts](AI-Resources/prompts/release-and-requirements-prompts.md) - release notes, story and criteria drafting, UAT plan skeletons
- [PRD prompts](AI-Resources/prompts/prd-prompts.md) - draft, critique and break down product requirements documents

#### AI Skills
Ready-to-install `SKILL.md` files that package the prompt library for AI coding assistants (Claude Code and similar tools) - see the [skills guide](AI-Resources/skills/README.md) for what they are, how to install them, and the deliberate duplication trade-off.
- [qa-testing](AI-Resources/skills/qa-testing/SKILL.md) from [QA prompts](AI-Resources/prompts/qa-prompts.md)
- [project-lead-ops](AI-Resources/skills/project-lead-ops/SKILL.md) from [project lead prompts](AI-Resources/prompts/project-lead-prompts.md)
- [release-requirements](AI-Resources/skills/release-requirements/SKILL.md) from [release and requirements prompts](AI-Resources/prompts/release-and-requirements-prompts.md)
- [prd-work](AI-Resources/skills/prd-work/SKILL.md) from [PRD prompts](AI-Resources/prompts/prd-prompts.md)

#### Worked AI Example
- [AI-assisted test case drafting](examples/ai-assisted-password-reset/prompt.md) - a prompt, the raw AI output, and the human-edited final for one feature's test cases

### Team Playbook
- [Team playbook: one feature, requirement to release](playbook/team-playbook.md) - the whole cycle narrated chapter by chapter on the same fictional feature as the examples folder, with links to every template and its worked instance

### Worked Example
One fictional feature ("Aurora Notes" password reset, US-1042) traced from requirement to release, using the templates above:
- [User story](examples/password-reset/user-story.md)
- [Acceptance criteria](examples/password-reset/acceptance-criteria.md)
- [Test cases](examples/password-reset/test-cases.md)
- [Traceability matrix](examples/password-reset/traceability-matrix.md)
- [Bug report](examples/password-reset/bug-report.md)
- [UAT sign-off](examples/password-reset/uat-signoff.md)

## Getting Started

Clone this repository and start exploring. Resources live in two folders:

- [QA-Resources/templates](QA-Resources/templates/) and [QA-Resources/guidelines](QA-Resources/guidelines/) - QA material
- [ProjectLead-Resources/templates](ProjectLead-Resources/templates/) - project lead material

## Contributing

We welcome contributions from anyone who wants to help improve our resources and guidelines. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to submit a template or change, and use the [issue template](.github/ISSUE_TEMPLATE/issue-template.md) when opening an issue. We'll review your changes and provide feedback.

## Feedback

We value your feedback and would love to hear your thoughts on our project. Please submit an issue or pull request with your feedback, and we'll respond promptly.

## License

Our project is licensed under the MIT License.

## Code of Conduct

We expect all contributors to adhere to our Code of Conduct, which is based on the GitHub Community Guidelines. Please be respectful, professional, and courteous in your interactions with other contributors.

## Acknowledgments

We'd like to thank the following people for their contributions to this project:
- **Shishir Pokharel** - For creating and maintaining this repository.

---

### Badges

![License](https://img.shields.io/badge/license-MIT-blue)
![Contributors](https://img.shields.io/github/contributors/sisirqa/QA-and-Project-Leads-Resources)
