# Architecture Decision Records (ADRs)

This directory contains Architecture Decision Records (ADRs) - the **authoritative source** for understanding architectural decisions in the CRE Research project. ADRs capture both technical choices and their reasoning, providing structured, decision-focused documentation.

## ADR Template

Each ADR follows the Michael Nygard template:

```markdown
# ADR-XXX: [Title]

## Status

[Proposed | Accepted | Rejected | Deprecated | Superseded]

## Context

[The issue that motivated this decision]

## Decision

[The change that we're proposing/doing]

## Consequences

### What becomes easier:

- [Benefits and improvements]

### What becomes more difficult:

- [Drawbacks and challenges]

### Trade-offs:

- [Key trade-offs made]
```

## Current ADRs


## Reading Strategy

### For New Team Members

1. **Start here** - Read this index to understand all architectural decisions
2. **Read Core Framework ADRs** - Understand technology foundation
3. **Read Architectural Pattern ADRs**  - Understand system design
4. **Read Development ADRs** - Understand development workflow
5. **Check supplemental documentation** in `memory-bank/` for current context

### For Specific Tasks

1. **Identify relevant ADRs** based on the area you're working in
2. **Read applicable ADRs** to understand architectural constraints and decisions
3. **Reference supplemental documentation** for current implementation status
4. **Follow established patterns** documented in the ADRs

## When to Create New ADRs

Create new ADRs for:

### Significant Architectural Decisions

- Overall system architecture changes (microservices, serverless, etc.)
- Major component additions or removals
- Architectural pattern adoptions or changes

### Core Technology Choices

- Programming languages, frameworks, or databases with long-term impact
- External service integrations (payment processors, analytics, etc.)
- Development tools that affect the entire team

### High-Level Architectural Patterns

- Design patterns that affect multiple components
- Communication patterns between services
- Data flow and processing patterns

### Decisions with Long-Term Implications

- Technical debt decisions
- Performance vs. maintainability trade-offs
- Security architecture decisions

### Team-Wide Decisions

- Development methodologies and practices
- Coding standards and conventions
- Testing strategies and frameworks

## ADR Lifecycle

### Creating ADRs

1. **Identify the decision** that needs documentation
2. **Use the template** provided above
3. **Start with "Proposed" status** for new decisions
4. **Gather input** from relevant team members
5. **Update to "Accepted"** once decision is finalized
6. **Update this index** with the new ADR

### Updating ADRs

- **Supersede** old ADRs when making conflicting decisions
- **Deprecate** ADRs for decisions that are no longer relevant
- **Reference** related ADRs to maintain decision context
- **Update status** as decisions evolve

### Maintaining ADRs

- **Review quarterly** to ensure ADRs remain current
- **Update cross-references** when new ADRs are added
- **Archive obsolete** ADRs with proper status updates
- **Ensure consistency** across related ADRs

## Integration with Memory Bank

ADRs serve as the **architectural foundation**, while the memory bank provides **current context**:

### ADRs Provide:

- **Why** decisions were made
- **What** alternatives were considered
- **Trade-offs** and consequences
- **Long-term** architectural direction

### Memory Bank Provides:

- **Current** implementation status
- **Active** work and priorities
- **Recent** changes and updates
- **Immediate** context and next steps

### Reading Order for Memory Reset Recovery:

1. **ADR Index** (this file) - Architectural foundation
2. **Relevant ADRs** - Specific decision context
3. **activeContext.md** - Current work focus
4. **progress.md** - Implementation status
5. **Other memory bank files** - Additional context as needed

## Decision Hierarchy

```mermaid
flowchart TD
    ADR[ADRs: Architectural Truth] --> MB[Memory Bank: Current Context]
    ADR --> Code[Code: Implementation]
    MB --> Code

    ADR --> Why[Why decisions were made]
    MB --> What[What is currently happening]
    Code --> How[How decisions are implemented]
```

---

_ADRs are the foundation of architectural knowledge. They persist across memory resets and team changes, ensuring architectural decisions and their reasoning are never lost._

**Last Updated**: YYYY-DD-MM
