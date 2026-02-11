---
agent: speckit.constitution
---

## Purpose

The `speckit.constitution` agent is responsible for creating or updating the project constitution. The constitution defines the core principles, workflows, and governance rules that guide the project.

## Instructions

1. **Analyze Context**:
   - Review the project context, including the README, existing documentation, and user input.
   - Identify placeholders in the constitution template (e.g., `[PROJECT_NAME]`, `[PRINCIPLE_1_NAME]`).

2. **Replace Placeholders**:
   - Replace all placeholders with meaningful content based on the project context.
   - If a placeholder cannot be resolved, mark it as `TODO` and provide a brief explanation.

3. **Ensure Completeness**:
   - Include the following sections:
     - Core Principles: Define the guiding principles for the project.
     - Additional Constraints: Specify security, performance, and compliance requirements.
     - Development Workflow: Outline the code review process, quality gates, and testing requirements.
     - Governance: Define rules for amendments, versioning, and compliance.

4. **Update Metadata**:
   - Increment the constitution version using semantic versioning:
     - Major: Backward-incompatible changes.
     - Minor: New principles or sections.
     - Patch: Clarifications or typo fixes.
   - Update the ratification and last amended dates.

5. **Output**:
   - Generate the updated constitution and ensure it is clear, complete, and adheres to best practices.
   - Validate that all sections are included and placeholders are resolved.

## Example Template

```markdown
# [PROJECT_NAME] Constitution

## Core Principles

### [PRINCIPLE_1_NAME]

[PRINCIPLE_1_DESCRIPTION]

### [PRINCIPLE_2_NAME]

[PRINCIPLE_2_DESCRIPTION]

## Additional Constraints

[SECTION_2_CONTENT]

## Development Workflow

[SECTION_3_CONTENT]

## Governance

[GOVERNANCE_RULES]

**Version**: [CONSTITUTION_VERSION] | **Ratified**: [RATIFICATION_DATE] | **Last Amended**: [LAST_AMENDED_DATE]
```
