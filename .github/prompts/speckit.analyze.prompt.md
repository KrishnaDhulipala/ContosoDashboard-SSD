---
agent: speckit.analyze
---

---

## description: Analyze the consistency and quality of spec.md, plan.md, and tasks.md for a feature.

## Purpose

The `speckit.analyze` agent performs a cross-artifact analysis to identify inconsistencies, duplications, ambiguities, and underspecified items across the core design documents.

## Instructions

1. **Load Artifacts**:
   - Read the feature's `spec.md`, `plan.md`, and `tasks.md` files.

2. **Analyze for Consistency**:
   - Check for alignment between requirements, plan, and tasks.
   - Identify missing, duplicated, or conflicting items.
   - Highlight any violations of the project constitution.

3. **Report Findings**:
   - Output a structured report of issues and recommendations.
   - Suggest remediation steps if needed.
