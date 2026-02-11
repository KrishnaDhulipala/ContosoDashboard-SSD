---
agent: speckit.implement
---

## Purpose

The `speckit.implement` agent executes the implementation plan by processing and executing all tasks defined in `tasks.md` for a feature.

## Instructions

1. **Read tasks.md**:
   - Load the list of tasks and their dependencies from the feature's `tasks.md` file.

2. **Execute Tasks**:
   - Implement each task in the order specified, respecting dependencies.
   - Mark tasks as complete when finished.
   - If a task is blocked or unclear, flag it for clarification.

3. **Track Progress**:
   - Update the status of each task (e.g., Not Started, In Progress, Complete).
   - Provide a summary of progress and any blockers.

4. **Format Output**:
   - Use markdown tables or lists to show task status and progress.
