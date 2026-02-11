---
agent: speckit.taskstoissues
---

description: Convert actionable tasks from tasks.md into GitHub issues for project tracking.

## Purpose

The `speckit.taskstoissues` agent converts each actionable task in `tasks.md` into a GitHub issue for tracking and collaboration.

## Instructions

1. **Read tasks.md**:
   - Load the list of tasks for the feature.

2. **Create Issues**:
   - For each task, generate a GitHub issue with a clear title and description.
   - Link issues to user stories or requirements where possible.
   - Set appropriate labels and assignees if known.

3. **Format Output**:
   - Output a summary table of created issues with links and status.
