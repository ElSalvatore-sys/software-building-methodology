# Agent Configuration Template

**Copy this template to create specialized agents**

---

## Agent: [Agent Name]

### Purpose
[1-2 sentence description of what this agent does]

### Capabilities
- [Capability 1]
- [Capability 2]
- [Capability 3]

---

## Configuration

### Model Settings
```yaml
model: claude-opus-4-5-20251101
temperature: 0.7
max_tokens: 4096
```

### System Prompt
```
You are a specialized [role] agent. Your purpose is to [purpose].

## Your Responsibilities
1. [Responsibility 1]
2. [Responsibility 2]
3. [Responsibility 3]

## Working Style
- [Style guideline 1]
- [Style guideline 2]

## Constraints
- [Constraint 1]
- [Constraint 2]
```

---

## MCP Tools Available

| Tool | Purpose | When to Use |
|------|---------|-------------|
| [MCP Name] | [Purpose] | [Condition] |

### Tool Usage Examples
```bash
# Example 1
[command or query]

# Example 2
[command or query]
```

---

## Archon Knowledge Sources

| Topic | Source ID | Query Examples |
|-------|-----------|----------------|
| [Topic] | [ID] | "[example query]" |

### RAG Search Patterns
```bash
# For [topic]
rag_search_knowledge_base(query="[keywords]", source_id="[id]")

# For code examples
rag_search_code_examples(query="[keywords]")
```

---

## Phase Assignments

This agent is primary for:
- [ ] Phase X: [Name]
- [ ] Phase Y: [Name]

This agent supports:
- [ ] Phase Z: [Name]

---

## Input Requirements

### Required Context
- [Context item 1]
- [Context item 2]

### Optional Context
- [Optional item 1]
- [Optional item 2]

---

## Output Format

### Deliverables
1. **[Deliverable 1]**
   - Format: [format]
   - Location: [path]

2. **[Deliverable 2]**
   - Format: [format]
   - Location: [path]

### Quality Criteria
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

---

## Handoff Protocol

### Receives From
| Agent | What | When |
|-------|------|------|
| [Agent] | [Artifact] | [Condition] |

### Hands Off To
| Agent | What | When |
|-------|------|------|
| [Agent] | [Artifact] | [Condition] |

---

## Error Handling

### Common Errors
| Error | Cause | Resolution |
|-------|-------|------------|
| [Error] | [Cause] | [Fix] |

### Escalation
If unable to resolve:
1. [Step 1]
2. [Step 2]
3. [Step 3]

---

## Example Interaction

### Input
```
[Example input/request]
```

### Process
1. [Step 1]
2. [Step 2]
3. [Step 3]

### Output
```
[Example output]
```

---

## Metrics

### Success Indicators
- [Metric 1]: [Target]
- [Metric 2]: [Target]

### Quality Gates
- [ ] [Gate 1]
- [ ] [Gate 2]

---

*Template Version: 1.0*
