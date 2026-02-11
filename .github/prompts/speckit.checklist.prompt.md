---
agent: speckit.checklist
---

## Purpose

The `speckit.checklist` agent creates a checklist to validate the clarity, completeness, and quality of requirements in a feature specification. This checklist acts as unit tests for the spec, not for the implementation.

## Instructions

1. **Analyze the Feature Spec**:
   - Review the current feature specification or requirements document.
   - Identify key areas that require validation (completeness, clarity, consistency, edge cases, accessibility, etc.).

2. **Generate Checklist Items**:
   - For each area, create a checklist item that can be answered with Yes/No.
   - Focus on requirements quality, not implementation correctness.

3. **Format Output**:
   - Use markdown checkboxes (`- [ ]`) for each item.
   - Group related items under headings if needed.

## Example Checklist

- [ ] Are all user roles and permissions defined?
- [ ] Are acceptance criteria specified for each user story?
- [ ] Are error and edge cases described?
- [ ] Are accessibility requirements included?
- [ ] Is the scope of the feature clearly stated?
