# ADR-[NUMBER]: [Title]

**Architecture Decision Record**

---

## Metadata

| Field | Value |
|-------|-------|
| Status | Proposed / Accepted / Deprecated / Superseded |
| Date | [YYYY-MM-DD] |
| Decision Makers | [Names] |
| Technical Story | [Link to ticket/issue] |
| Supersedes | ADR-[X] (if applicable) |
| Superseded by | ADR-[Y] (if applicable) |

---

## Context and Problem Statement

[Describe the context and problem statement in 2-4 sentences. What is the issue that we're addressing? What forces are at play?]

Example: *We need to decide how to handle authentication in our SaaS application. The solution must support multiple auth methods (email, OAuth), be secure, and integrate well with our Next.js frontend.*

---

## Decision Drivers

* [Driver 1: e.g., security requirements]
* [Driver 2: e.g., developer experience]
* [Driver 3: e.g., scalability needs]
* [Driver 4: e.g., time to market]
* [Driver 5: e.g., cost constraints]

---

## Considered Options

### Option 1: [Title]
[Brief description of the option]

### Option 2: [Title]
[Brief description of the option]

### Option 3: [Title]
[Brief description of the option]

---

## Decision Outcome

**Chosen option:** "[Option X]"

**Because:**
* [Reason 1]
* [Reason 2]
* [Reason 3]

---

## Pros and Cons of Options

### Option 1: [Title]

**Description:** [More detailed description]

| Pros | Cons |
|------|------|
| [Pro 1] | [Con 1] |
| [Pro 2] | [Con 2] |
| [Pro 3] | [Con 3] |

**Effort:** Low / Medium / High
**Risk:** Low / Medium / High

### Option 2: [Title]

**Description:** [More detailed description]

| Pros | Cons |
|------|------|
| [Pro 1] | [Con 1] |
| [Pro 2] | [Con 2] |
| [Pro 3] | [Con 3] |

**Effort:** Low / Medium / High
**Risk:** Low / Medium / High

### Option 3: [Title]

**Description:** [More detailed description]

| Pros | Cons |
|------|------|
| [Pro 1] | [Con 1] |
| [Pro 2] | [Con 2] |
| [Pro 3] | [Con 3] |

**Effort:** Low / Medium / High
**Risk:** Low / Medium / High

---

## Comparison Matrix

| Criterion | Weight | Option 1 | Option 2 | Option 3 |
|-----------|--------|----------|----------|----------|
| [Criterion 1] | [1-5] | [1-5] | [1-5] | [1-5] |
| [Criterion 2] | [1-5] | [1-5] | [1-5] | [1-5] |
| [Criterion 3] | [1-5] | [1-5] | [1-5] | [1-5] |
| [Criterion 4] | [1-5] | [1-5] | [1-5] | [1-5] |
| **Weighted Total** | | **[X]** | **[Y]** | **[Z]** |

---

## Implementation Plan

### Phase 1: [Title]
- [ ] [Task 1]
- [ ] [Task 2]
- [ ] [Task 3]

### Phase 2: [Title]
- [ ] [Task 1]
- [ ] [Task 2]

### Migration Steps (if applicable)
1. [Step 1]
2. [Step 2]
3. [Step 3]

---

## Consequences

### Positive
* [Positive consequence 1]
* [Positive consequence 2]
* [Positive consequence 3]

### Negative
* [Negative consequence 1]
* [Negative consequence 2]

### Neutral
* [Neutral consequence 1]

---

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk 1] | Low/Med/High | Low/Med/High | [Mitigation] |
| [Risk 2] | Low/Med/High | Low/Med/High | [Mitigation] |

---

## Validation

### Success Criteria
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

### Metrics to Track
| Metric | Baseline | Target |
|--------|----------|--------|
| [Metric 1] | [Current] | [Goal] |
| [Metric 2] | [Current] | [Goal] |

### Review Timeline
- **Initial Review:** [Date] - Verify implementation matches decision
- **6-Month Review:** [Date] - Assess long-term impact
- **Reconsideration Trigger:** [Condition that would trigger re-evaluation]

---

## Related Decisions

* ADR-[X]: [Related decision title]
* ADR-[Y]: [Related decision title]

---

## References

* [Reference 1: Link or citation]
* [Reference 2: Link or citation]
* [Reference 3: Link or citation]

---

## Notes

[Any additional notes, discussions, or context that doesn't fit elsewhere]

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| [Date] | 1.0 | [Name] | Initial proposal |
| [Date] | 1.1 | [Name] | Added implementation plan |
| [Date] | 2.0 | [Name] | Status changed to Accepted |

---

*Template based on [MADR](https://adr.github.io/madr/) format*

---

# ADR Quick Reference

## When to Write an ADR

Write an ADR when you need to:
- Choose between multiple technical approaches
- Introduce a new technology or library
- Change an existing architectural pattern
- Make a decision with long-term implications
- Document why something was NOT done

## ADR Lifecycle

```
Proposed → Accepted → [Deprecated | Superseded]
    ↓
  Rejected
```

## Common ADR Categories

- **Architecture:** System structure, patterns, components
- **Technology:** Languages, frameworks, libraries, tools
- **Data:** Storage, schemas, migrations
- **Security:** Auth, encryption, compliance
- **Integration:** APIs, third-party services
- **Process:** Development, deployment, testing

## Tips for Good ADRs

1. **Be concise** - Decision should fit on one page
2. **Be specific** - Avoid vague language
3. **Be honest** - Document real trade-offs
4. **Be timely** - Write when decision is made
5. **Be complete** - Include rejected options

---

*Template Version: 1.0*
