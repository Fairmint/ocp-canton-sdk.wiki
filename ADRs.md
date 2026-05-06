# Architecture Decision Records (ADRs)

This page indexes Architecture Decision Records for the OCP Canton SDK.

## ADR Index

| ADR | Status | Date | Summary |
| --- | ------ | ---- | ------- |
| [ADR-001](./ADR-001-Batch-Cap-Table-Updates) | Accepted | 2026-01-12 | Primary cap-table writes: batch `UpdateCapTable` via fluent builder |

## What is an ADR?

An Architecture Decision Record (ADR) documents a significant architectural decision, including:

- **Context**: What problem are we solving?
- **Decision**: What did we decide?
- **Consequences**: What are the trade-offs?

## ADR Lifecycle

| Status     | Meaning                               |
| ---------- | ------------------------------------- |
| Proposed   | Under discussion, not yet approved    |
| Accepted   | Approved and reflected in `main`; spot-check the ADR body against the codebase when behavior changes |
| Rejected   | Considered but not adopted            |
| Superseded | Replaced by a newer ADR               |

## Creating a New ADR

1. Create a new wiki page: `ADR-NNN-Short-Title`
2. Use the template structure from existing ADRs
3. **Update this page** to add the ADR to the index table above
4. Link from [[Home]] or [[Contributing]] where the decision affects contributors or consumers

## Template

```markdown
# ADR-NNN: Title

**Status**: Proposed  
**Date**: YYYY-MM-DD  
**Authors**: Name  
**Reviewers**: @reviewer

## Context

[Describe the problem and background]

## Decision

[Describe the decision and approach]

## Consequences

### Positive

- [Benefits]

### Negative

- [Trade-offs]

## References

- [Related links]
```
