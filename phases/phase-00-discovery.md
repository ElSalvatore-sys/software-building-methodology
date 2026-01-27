# Phase 0: Discovery

**Problem Validation and Market Research**

---

## Overview

Before writing any code, validate that you're solving a real problem worth solving. This phase prevents building products nobody wants.

---

## Prerequisites

- [ ] Initial idea or problem area identified
- [ ] Time allocated for research (2-5 days minimum)
- [ ] Access to potential users for interviews

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 2, Section 2.1

**Key Principle:** "Before writing code, validate that you're solving a real problem."

**Evidence from Bloghead:** Many features were built without proper validation, leading to pivot and rework.

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Market research | perplexity | - | Via Archon RAG |
| Competitor analysis | perplexity | - | Via web search |
| User research docs | notion | - | `npx @notionhq/mcp-server` |

---

## Archon RAG Sources

| Topic | Search Query | Source |
|-------|-------------|--------|
| No specific technical sources for this phase - focus on user research | - | - |

---

## Step-by-Step Execution

### Step 1: Define the Problem Statement

Write a clear problem statement using this format:

```markdown
## Problem Statement

**Target User:** [Who has this problem?]

**Problem:** [What specific pain point do they experience?]

**Current Solutions:** [How do they solve it today?]

**Why Current Solutions Fail:** [What's missing or broken?]

**Our Hypothesis:** [How will we solve it better?]
```

**Verification:**
- [ ] Problem statement is one sentence
- [ ] Target user is specific (not "everyone")
- [ ] Problem is a pain point, not a "nice to have"

---

### Step 2: User Research Interviews

**Minimum:** Talk to 5+ potential users

**Interview Questions:**
1. "What's the hardest part about [problem area]?"
2. "Walk me through the last time you dealt with [problem]."
3. "What have you tried to solve this?"
4. "How much time/money does this problem cost you?"
5. "If you could wave a magic wand, what would change?"

**Document each interview:**

```markdown
## Interview: [Name/Role]
Date: [Date]

### Background
- Role:
- Company size:
- Current tools:

### Pain Points
1.
2.
3.

### Current Solutions
-

### Willingness to Pay
-

### Quotes
> ""

### Insights
-
```

**Verification:**
- [ ] 5+ interviews completed
- [ ] Each interview documented
- [ ] Common pain points identified

---

### Step 3: Competitor Analysis

Research existing solutions:

```markdown
## Competitor Analysis

### Direct Competitors
| Competitor | Pricing | Key Features | Weaknesses |
|------------|---------|--------------|------------|
| | | | |
| | | | |

### Indirect Competitors
| Solution | How Users Use It | Gaps |
|----------|------------------|------|
| | | |

### Our Differentiation
1.
2.
3.
```

**Research Sources:**
- G2/Capterra reviews
- Product Hunt
- Reddit discussions
- Twitter/X conversations
- Industry forums

**Verification:**
- [ ] 3+ direct competitors identified
- [ ] Pricing researched
- [ ] Key weaknesses documented
- [ ] Clear differentiation defined

---

### Step 4: Market Size Estimation

Estimate the opportunity:

```markdown
## Market Size

### TAM (Total Addressable Market)
- Definition: All potential customers worldwide
- Estimate: $X
- Source: [Citation]

### SAM (Serviceable Addressable Market)
- Definition: Customers we could reach
- Estimate: $X
- Calculation: [How derived]

### SOM (Serviceable Obtainable Market)
- Definition: Realistic Year 1-2 capture
- Estimate: $X
- Calculation: [Based on what assumptions]

### Validation
- [ ] Market size supports business model
- [ ] Growth trajectory is positive
- [ ] Entry barriers are surmountable
```

**Verification:**
- [ ] TAM/SAM/SOM calculated
- [ ] Sources cited
- [ ] Market supports business model

---

### Step 5: Define Success Metrics

What does success look like?

```markdown
## Success Metrics

### MVP Success Criteria (3 months)
- [ ] X users signed up
- [ ] Y users active weekly
- [ ] Z paying customers
- [ ] NPS score of [target]

### Product-Market Fit Indicators
- [ ] 40%+ users say they'd be "very disappointed" without product
- [ ] Organic word-of-mouth referrals
- [ ] Low churn rate (<X%)

### Business Metrics
- MRR target: $X
- CAC target: $X
- LTV target: $X
```

**Verification:**
- [ ] Metrics are specific and measurable
- [ ] Timeline is realistic
- [ ] Metrics align with business model

---

### Step 6: Validation Summary

Compile findings:

```markdown
## Discovery Phase Summary

### Problem Validation
- [ ] Talked to 5+ potential users
- [ ] Identified specific pain point (not just "nice to have")
- [ ] Understood current solutions and their shortcomings
- [ ] Defined success metrics
- [ ] Identified willingness to pay

### Decision
- [ ] PROCEED to Phase 1: Planning
- [ ] PIVOT: [New direction]
- [ ] STOP: [Reason]

### Key Insights
1.
2.
3.

### Risks Identified
1.
2.

### Next Steps
1.
2.
```

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Problem statement is clear and specific
- [ ] 5+ user interviews completed and documented
- [ ] Competitor analysis complete
- [ ] Market size validates opportunity
- [ ] Success metrics defined
- [ ] Decision to proceed is justified

### Warning Signs (Pause if Present)

- Users say "sounds cool" but can't describe their pain
- Solution looking for a problem
- Only you have this problem
- Users won't commit time to test MVP
- Market is shrinking
- Competitors have strong moats

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Can't find users to interview | Wrong channels | Try LinkedIn, Reddit, Twitter, industry Slack groups |
| Users say "yes" to everything | Leading questions | Ask about past behavior, not future intent |
| No clear differentiation | Crowded market | Find underserved niche or unique angle |
| Market size too small | Narrow definition | Expand scope or adjacent markets |

---

## Files Created/Modified

- `docs/discovery/problem-statement.md` - Problem definition
- `docs/discovery/user-interviews/` - Interview notes
- `docs/discovery/competitor-analysis.md` - Market research
- `docs/discovery/validation-summary.md` - Phase summary

---

## Next Phase

→ [Phase 1: Planning](./phase-01-planning.md)

---

*Phase 0 validates that you should build before you build.*
