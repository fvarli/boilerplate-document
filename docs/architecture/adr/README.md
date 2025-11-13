# Architecture Decision Records (ADRs)

## What are ADRs?

Architecture Decision Records (ADRs) are documents that capture important architectural decisions made along with their context and consequences.

## Why Use ADRs?

- **Knowledge Preservation:** Understand why decisions were made, even years later
- **Onboarding:** Help new team members understand the system's evolution
- **Accountability:** Document who made decisions and when
- **Learning:** Understand what alternatives were considered and why they were rejected
- **Context:** Preserve the context that led to decisions

## ADR Format

Each ADR follows this structure:

```markdown
# ADR-NNNN: [Short descriptive title]

**Status:** [Proposed | Accepted | Deprecated | Superseded]
**Date:** YYYY-MM-DD
**Decision Makers:** [Names or roles]
**Consulted:** [Names or roles]

## Context

[Describe the problem and why a decision is needed. Include constraints, requirements, and goals.]

## Decision

[State the decision clearly. What are we going to do?]

## Alternatives Considered

### Alternative 1: [Name]
**Pros:**
- ...

**Cons:**
- ...

**Why Rejected:**
- ...

### Alternative 2: [Name]
...

## Consequences

### Positive
- ...

### Negative
- ...

### Neutral
- ...

## Implementation Notes

[Optional: Technical details about implementation]

## References

- [Link to related ADRs]
- [Link to RFCs, documentation]
- [Link to discussions]

---

**Last Updated:** YYYY-MM-DD
**Superseded By:** [ADR number if superseded]
```

## ADR Statuses

- **Proposed:** Decision is proposed but not yet accepted
- **Accepted:** Decision has been accepted and is active
- **Deprecated:** Decision is no longer recommended but not formally replaced
- **Superseded:** Decision has been replaced by another ADR (link to new ADR)

## Naming Convention

ADRs are numbered sequentially with zero-padding:
- `0001-use-microservices-architecture.md`
- `0002-choose-postgresql-as-database.md`
- `0003-implement-event-sourcing-for-orders.md`

## When to Write an ADR

Write an ADR when:
- Making a decision that affects the system's structure
- Choosing between multiple viable alternatives
- Making a decision that is hard to reverse
- Making a decision with significant cost implications
- Making a decision that affects multiple teams
- Making a decision that sets a precedent

**Don't** write ADRs for:
- Trivial decisions (e.g., variable naming conventions)
- Decisions that are easily reversible
- Decisions already covered by organizational standards

## Process

1. **Identify the Decision:** Recognize that an architectural decision needs to be made
2. **Research:** Gather information about alternatives
3. **Draft ADR:** Create a new ADR in "Proposed" status
4. **Review:** Share with team for feedback
5. **Discuss:** Hold a meeting if necessary
6. **Decide:** Make the decision and update status to "Accepted"
7. **Implement:** Execute the decision
8. **Update:** Keep ADRs up-to-date if context changes

## Tools

- **Manual:** Store ADRs as Markdown files in Git (recommended)
- **adr-tools:** Command-line tool for managing ADRs
- **ADR Manager:** VS Code extension
- **Confluence/Notion:** For teams preferring wiki-based documentation

## Example ADRs in This Directory

- [ADR-0001: Use Microservices Architecture](0001-use-microservices-architecture.md)
- [ADR-0002: Choose PostgreSQL as Primary Database](0002-choose-postgresql-as-database.md)
- [ADR-0003: Implement API Versioning Strategy](0003-implement-api-versioning.md)
- [ADR-0004: Use JWT for Authentication](0004-use-jwt-for-authentication.md)

## References

- [Documenting Architecture Decisions by Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [ADR GitHub Organization](https://adr.github.io/)
- [Architecture Decision Records (ThoughtWorks)](https://www.thoughtworks.com/radar/techniques/lightweight-architecture-decision-records)

---

**Maintained By:** Architecture Team
**Review Frequency:** ADRs are immutable once accepted. New decisions supersede old ones.
