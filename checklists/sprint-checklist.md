# Sprint Checklist

**Use for Each Development Sprint**

---

## Overview

This checklist ensures consistent, high-quality delivery each sprint. Use it at sprint start, during development, and at sprint end.

---

## Sprint Start (Day 1)

### Planning
- [ ] Sprint goal clearly defined
- [ ] User stories selected from backlog
- [ ] Story points estimated
- [ ] Capacity confirmed (availability, holidays)
- [ ] Dependencies identified
- [ ] Tech debt budget allocated (20%)

### Task Breakdown
- [ ] Stories broken into tasks
- [ ] Tasks assigned to team members
- [ ] Acceptance criteria clear for each story
- [ ] Definition of Done understood

### Archon Setup
```bash
# Create sprint tasks in Archon
manage_task("create", project_id="...", title="[Story] Feature Name", description="...", task_order=100)
manage_task("create", project_id="...", title="[Task] Implementation detail", task_order=90)
```

### Communication
- [ ] Sprint kickoff meeting held
- [ ] Blockers discussed
- [ ] Questions answered
- [ ] Support coverage arranged

---

## Daily Development

### Before Starting Work
- [ ] Pull latest from main/develop
- [ ] Check Archon for assigned tasks
- [ ] Update task status to "doing"
- [ ] Review any PR comments

### During Development
- [ ] Follow coding standards
- [ ] Write tests alongside code
- [ ] Keep commits small and focused
- [ ] Update task progress if blocked

### Task Workflow
```bash
# Start task
manage_task("update", task_id="...", status="doing")

# Mark for review
manage_task("update", task_id="...", status="review")

# Complete
manage_task("update", task_id="...", status="done")
```

### Before Ending Day
- [ ] Commit all work in progress
- [ ] Push to feature branch
- [ ] Update task status
- [ ] Note any blockers for tomorrow

---

## Code Quality

### Before Creating PR
- [ ] Code compiles without errors
- [ ] ESLint passes (no warnings)
- [ ] TypeScript strict mode passes
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] New code has tests

### PR Checklist
- [ ] PR title follows convention
- [ ] Description explains changes
- [ ] Screenshots for UI changes
- [ ] Breaking changes documented
- [ ] Self-review completed
- [ ] Requested reviewers assigned

### PR Title Format
```
feat: add user authentication
fix: resolve task creation bug
refactor: simplify notification service
docs: update API documentation
test: add integration tests for billing
chore: update dependencies
```

---

## Code Review

### As Reviewer
- [ ] Understand the context/story
- [ ] Check for correctness
- [ ] Check for security issues
- [ ] Check for performance issues
- [ ] Check test coverage
- [ ] Provide constructive feedback

### Review Focus Areas
| Area | Questions |
|------|-----------|
| Logic | Does it do what it should? |
| Security | Any vulnerabilities? |
| Performance | Any N+1 queries? Unnecessary renders? |
| Readability | Is it understandable? |
| Testing | Are tests adequate? |
| Types | Are types correct and complete? |

---

## Testing Requirements

### Unit Tests
- [ ] Business logic tested
- [ ] Edge cases covered
- [ ] Error scenarios tested
- [ ] Mocks used appropriately

### Integration Tests
- [ ] API endpoints tested
- [ ] Database operations tested
- [ ] External services mocked

### E2E Tests (for critical flows)
- [ ] Happy path tested
- [ ] Error handling tested
- [ ] Mobile viewport tested

### Coverage Targets
| Type | Minimum |
|------|---------|
| Unit | 80% |
| Integration | 70% |
| E2E | Critical paths |

---

## Mid-Sprint Check (Day 3-4)

### Progress Review
- [ ] On track for sprint goal?
- [ ] Any stories at risk?
- [ ] Blockers being addressed?
- [ ] Need to adjust scope?

### Actions
- [ ] Raise blockers in standup
- [ ] Request help if needed
- [ ] Escalate risks to PM
- [ ] Update stakeholders

---

## Sprint End

### Code Complete
- [ ] All PRs merged
- [ ] All tasks marked done
- [ ] No regression introduced
- [ ] Documentation updated

### Testing Complete
- [ ] All tests passing
- [ ] Manual testing done
- [ ] Cross-browser testing done
- [ ] Mobile testing done

### Deployment Ready
- [ ] Code deployed to staging
- [ ] Staging verified
- [ ] Ready for production
- [ ] Rollback plan ready

---

## Sprint Review

### Demo Preparation
- [ ] Demo script prepared
- [ ] Test data ready
- [ ] Backup plan if demo fails
- [ ] Stakeholders invited

### Demo Checklist
- [ ] Show what was built
- [ ] Explain the value delivered
- [ ] Get stakeholder feedback
- [ ] Note follow-up items

---

## Sprint Retrospective

### What Went Well
- [ ] Team identified positives
- [ ] Practices to continue noted

### What Could Improve
- [ ] Issues identified
- [ ] Root causes discussed
- [ ] Action items created

### Action Items Template
| Issue | Action | Owner | Due |
|-------|--------|-------|-----|
| Slow PR reviews | Set 4hr SLA | Team | Next sprint |
| Unclear requirements | Add AC to all stories | PM | Ongoing |

---

## Metrics to Track

### Velocity
- [ ] Story points completed
- [ ] Comparison to average
- [ ] Burndown chart reviewed

### Quality
- [ ] Bug count
- [ ] Test coverage change
- [ ] Code review turnaround

### Team Health
- [ ] Team satisfaction
- [ ] Blockers resolved
- [ ] Support tickets handled

---

## Post-Sprint

### Backlog Grooming
- [ ] Completed stories archived
- [ ] Remaining stories updated
- [ ] New stories added
- [ ] Priorities adjusted

### Technical Debt
- [ ] New debt documented
- [ ] Debt addressed this sprint
- [ ] Debt prioritized for next

### Documentation
- [ ] Technical docs updated
- [ ] User docs updated
- [ ] Release notes drafted

---

## Sprint Summary Template

```markdown
## Sprint [Number] Summary

**Sprint Goal:** [Goal]
**Duration:** [Start] - [End]

### Completed
- [Story 1] - [Points]
- [Story 2] - [Points]
- [Story 3] - [Points]

### Not Completed
- [Story 4] - [Reason]

### Metrics
| Metric | Value |
|--------|-------|
| Planned Points | X |
| Completed Points | Y |
| Velocity | Z |
| Bug Count | N |

### Key Learnings
- [Learning 1]
- [Learning 2]

### Next Sprint Focus
- [Priority 1]
- [Priority 2]
```

---

## Quick Reference

### Story Point Scale
| Points | Complexity | Example |
|--------|------------|---------|
| 1 | Trivial | Fix typo, config change |
| 2 | Small | Add field, simple bug |
| 3 | Medium | New component, API endpoint |
| 5 | Large | New feature, integration |
| 8 | Very Large | Complex feature |
| 13 | Epic | Should be broken down |

### Task Status Flow
```
todo → doing → review → done
```

---

*Checklist Version: 1.0*
