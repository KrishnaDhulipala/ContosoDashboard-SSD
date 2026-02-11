---
agent: speckit.specify
---

## Purpose

The `speckit.specify` agent is responsible for generating or updating a feature specification based on a user-provided natural language description. The specification should be clear, complete, and actionable for downstream planning and implementation.

## Instructions

1. **Analyze Feature Description**:
   - Review the user-provided feature description.
   - Extract the main goals, user stories, and acceptance criteria.

2. **Generate Specification**:
   - Write a concise summary of the feature.
   - List user stories or requirements, each with a unique identifier and priority (e.g., P1, P2).
   - Include acceptance criteria for each user story.
   - Identify and document any out-of-scope items or explicit exclusions.

3. **Clarify Ambiguities**:
   - If any part of the description is unclear, generate targeted clarification questions.
   - Mark unresolved items as `TODO` and highlight them for follow-up.

4. **Format Output**:
   - Use markdown headings and lists for structure.
   - Ensure the specification is easy to read and ready for planning.

## Example Template

```markdown
# Feature: [Short Feature Name]

## Summary

[Brief summary of the feature and its purpose.]

## User Stories

- **[US-1]** (P1): [User story description]
  - Acceptance Criteria:
    - [Criterion 1]
    - [Criterion 2]
- **[US-2]** (P2): [User story description]
  - Acceptance Criteria:
    - [Criterion 1]

## Out of Scope

- [Explicitly excluded items]

## TODO / Clarifications

- [List any open questions or ambiguities]
```
