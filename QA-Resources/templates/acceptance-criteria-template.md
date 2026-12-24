# Acceptance Criteria Template

## Feature / Story: [Name]
- **Related Story ID:** [ID]
- **Author:** [Name]
- **Last Updated:** [Date]

## Purpose
Acceptance criteria define the conditions a feature must meet to be accepted. Each criterion must be specific, testable, and written so that both the development team and QA interpret it the same way.

## Format: Given / When / Then
Use the structure below for each criterion:

- **Given** [the initial state or precondition]
- **When** [the action or event being tested]
- **Then** [the expected, observable outcome]

### AC 1: [Short title of the criterion]
- **Given** [state, e.g. the user is logged in with admin role]
- **When** [action, e.g. the user submits the form with all required fields filled]
- **Then** [outcome, e.g. the record is saved and a confirmation message is shown]

### AC 2: [Short title of the criterion]
- **Given** [state]
- **When** [action]
- **Then** [outcome]

### AC 3: [Short title of the criterion]
- **Given** [state]
- **When** [action]
- **Then** [outcome]

## Don't Forget These Categories
A complete set of acceptance criteria usually covers:

- [ ] **Happy path** - the primary successful scenario
- [ ] **Negative cases** - invalid input, missing required fields
- [ ] **Edge cases** - boundary values, large/small data, concurrent users
- [ ] **Error handling** - clear error messages, no data loss on failure
- [ ] **Permissions** - behavior for users without the required role
- [ ] **State transitions** - what happens after refresh, back navigation, or retry

## Quality Checklist for Each Criterion
- [ ] It is testable - QA can verify it without asking follow-up questions
- [ ] It is unambiguous - two readers would write the same test for it
- [ ] It describes outcomes, not implementation steps
- [ ] It names specific values instead of saying "appropriate" or "correct"

## Out of Scope (for this story)
- [Behaviors intentionally excluded and covered elsewhere]

## Sign-off
| Role | Name | Approved / Date |
|------|------|-----------------|
| Product Owner | [Name] | |
| QA Lead | [Name] | |
| Developer | [Name] | |
