---
agent: speckit.tasks
---

---

## description: Generate an actionable, dependency-ordered tasks.md for the feature based on the plan and specification.

## Purpose

The `speckit.tasks` agent creates a list of actionable tasks for implementing a feature, based on the technical plan and specification.

## Instructions

1. **Analyze Plan and Spec**:
   - Review the feature's `plan.md` and `spec.md` documents.
   - Identify all required implementation steps and dependencies.

2. **Generate Tasks**:
   - Break down the work into small, actionable tasks.
   - Order tasks by dependency and priority.
   - Mark parallelizable tasks where possible.

3. **Format Output**:
   - Use markdown lists or tables for tasks.
   - Include task IDs, descriptions, and dependencies.
