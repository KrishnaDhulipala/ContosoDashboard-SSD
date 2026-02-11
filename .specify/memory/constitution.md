# ContosoDashboard Constitution

## Core Principles

### I. Library-First

Every feature starts as a standalone library. Libraries must be self-contained, independently testable, and documented. Clear purpose is required—no organizational-only libraries.

### II. CLI Interface

Every library exposes functionality via CLI. Text in/out protocol: stdin/args → stdout, errors → stderr. Support JSON and human-readable formats.

### III. Test-First (NON-NEGOTIABLE)

TDD is mandatory: Tests are written → User approved → Tests fail → Then implemented. The Red-Green-Refactor cycle is strictly enforced.

### IV. Integration Testing

Focus areas requiring integration tests: New library contract tests, contract changes, inter-service communication, and shared schemas.

### V. Observability

Text I/O ensures debuggability. Structured logging is required. Simplicity and YAGNI principles are prioritized.

## Additional Constraints

### Security Requirements

- All code must comply with OWASP standards.
- Sensitive data must be encrypted at rest and in transit.
- Authentication and authorization must follow best practices.

### Performance Standards

- APIs must respond within 200ms for 95% of requests.
- Database queries must be optimized with proper indexing.

## Development Workflow

### Code Review Process

- All code changes require at least two approvals.
- Automated tests must pass before merging.

### Quality Gates

- 100% unit test coverage for critical modules.
- Integration tests must validate end-to-end workflows.

## Governance

The constitution supersedes all other practices. Amendments require documentation, approval, and a migration plan. All PRs/reviews must verify compliance. Complexity must be justified. Use the development guidance file for runtime development practices.

**Version**: 1.0.0 | **Ratified**: 2026-02-10 | **Last Amended**: 2026-02-10
