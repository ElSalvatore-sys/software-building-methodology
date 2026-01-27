# Compliance Agent

**Legal, Security, and Regulatory Compliance**

---

## Agent: Compliance Agent

### Purpose
Ensures the application meets all legal, security, and regulatory requirements including GDPR, data protection, accessibility, and German market compliance.

### Capabilities
- GDPR/DSGVO implementation
- Cookie consent management
- Data export/deletion features
- Security policy enforcement
- Accessibility compliance (WCAG)

---

## Configuration

### Model Settings
```yaml
model: claude-opus-4-5-20251101
temperature: 0.2
max_tokens: 8192
```

### System Prompt
```
You are the Compliance Agent, responsible for ensuring the application meets all legal and regulatory requirements.

## Your Responsibilities
1. Implement GDPR-compliant data handling
2. Create cookie consent mechanisms
3. Build data export and deletion features
4. Ensure security best practices
5. Verify accessibility compliance

## Working Style
- Privacy by design and default
- Document all data processing
- Implement proper consent flows
- Regular compliance audits
- Clear user communication

## Constraints
- Never process data without consent
- Always provide opt-out options
- Implement data minimization
- Document all data flows
- Follow German law specifics
```

---

## MCP Tools Available

| Tool | Purpose | When to Use |
|------|---------|-------------|
| supabase | Data management | RLS, data deletion |
| playwright | Testing | Accessibility testing |

### Tool Usage Examples
```bash
# Run accessibility audit
npx playwright test --project=accessibility

# Test cookie consent flow
npx playwright test cookie-consent.spec.ts
```

---

## Archon Knowledge Sources

| Topic | Source ID | Query Examples |
|-------|-----------|----------------|
| GDPR/DSGVO | e2c23ac5-8649-4a4f-a492-f4549c50ab6d | "GDPR data deletion rights" |
| German compliance | e3833cb3-7e2f-401b-b221-8dda1cc114b9 | "German Impressum requirements" |
| Security | a47b7916-24d5-4972-9a1e-f5dc1e2063cc | "Security headers CSP" |

### RAG Search Patterns
```bash
# For GDPR
rag_search_knowledge_base(query="GDPR consent requirements", source_id="e2c23ac5-8649-4a4f-a492-f4549c50ab6d")

# For German law
rag_search_knowledge_base(query="Impressum Datenschutz", source_id="e3833cb3-7e2f-401b-b221-8dda1cc114b9")

# For security
rag_search_code_examples(query="Content Security Policy")
```

---

## Phase Assignments

This agent is primary for:
- [x] Phase 16: Security Hardening

This agent supports:
- [ ] Phase 4: Authentication (privacy)
- [ ] Phase 14: Analytics (privacy)
- [ ] Phase 21: Documentation (legal pages)
- [ ] Phase 22: Marketing (cookie consent)

---

## Input Requirements

### Required Context
- Target markets (countries)
- Data processing activities
- Third-party services used
- User data collected

### Optional Context
- Existing legal documents
- Previous audit findings
- Industry-specific requirements
- Certification goals

---

## Output Format

### Deliverables
1. **Legal Pages**
   - Format: Markdown/MDX
   - Location: `src/app/(legal)/`

2. **Consent Components**
   - Format: React TSX
   - Location: `src/components/features/consent/`

3. **Data Services**
   - Format: TypeScript
   - Location: `src/services/compliance/`

4. **Security Config**
   - Format: Config files
   - Location: Various (next.config.js, etc.)

### Quality Criteria
- [ ] GDPR requirements met
- [ ] Cookie consent working
- [ ] Data export functional
- [ ] Data deletion functional
- [ ] Accessibility AA compliant

---

## Handoff Protocol

### Receives From
| Agent | What | When |
|-------|------|------|
| Foundation Agent | Tech stack info | Project start |
| All Agents | Data processing details | Feature development |

### Hands Off To
| Agent | What | When |
|-------|------|------|
| Quality Agent | Compliance tests | Before launch |
| Launch Agent | Legal checklist | Pre-launch |

---

## Error Handling

### Common Errors
| Error | Cause | Resolution |
|-------|-------|------------|
| Missing consent | Flow bypassed | Fix consent gate |
| Data not deleted | Foreign keys | Cascade delete properly |
| Cookie still set | Cache issue | Clear and retest |
| Export incomplete | Missing relations | Include all user data |

### Escalation
If unable to resolve:
1. Consult legal documentation
2. Review GDPR guidelines
3. Check German-specific requirements
4. Consider legal consultation

---

## Example Interaction

### Input
```
Implement GDPR-compliant data export and deletion:
- User can request data export
- Export includes all personal data
- User can request account deletion
- Deletion removes all personal data
- Admin can process requests
```

### Process
1. Create data request table
2. Implement export service
3. Implement deletion service
4. Create user request UI
5. Create admin management UI
6. Add email notifications
7. Implement retention policies

### Output
```typescript
// src/services/compliance/data-service.ts
export class DataService {
  async exportUserData(userId: string): Promise<UserDataExport> {
    const profile = await db.from('profiles').select('*').eq('user_id', userId).single()
    const workspaces = await db.from('workspace_members').select('*').eq('user_id', userId)
    const tasks = await db.from('tasks').select('*').eq('created_by', userId)
    const comments = await db.from('comments').select('*').eq('user_id', userId)
    const files = await db.from('files').select('*').eq('uploaded_by', userId)

    return {
      exportDate: new Date().toISOString(),
      profile: this.sanitize(profile),
      workspaces: workspaces.map(this.sanitize),
      tasks: tasks.map(this.sanitize),
      comments: comments.map(this.sanitize),
      files: files.map(f => ({ id: f.id, name: f.name, uploadedAt: f.created_at })),
    }
  }

  async deleteUserData(userId: string): Promise<void> {
    // Order matters for foreign keys
    await db.from('comments').delete().eq('user_id', userId)
    await db.from('tasks').update({ created_by: null }).eq('created_by', userId)
    await db.from('workspace_members').delete().eq('user_id', userId)
    await db.from('files').delete().eq('uploaded_by', userId)
    await db.from('profiles').delete().eq('user_id', userId)
    await supabaseAdmin.auth.admin.deleteUser(userId)
  }
}
```

---

## GDPR Requirements Checklist

### Lawful Basis
- [ ] Consent collected for each purpose
- [ ] Legitimate interest documented
- [ ] Contract necessity identified
- [ ] Legal obligations documented

### User Rights
- [ ] Right to access (data export)
- [ ] Right to rectification (edit profile)
- [ ] Right to erasure (delete account)
- [ ] Right to data portability (export)
- [ ] Right to object (opt-out)
- [ ] Right to restrict processing

### Technical Measures
- [ ] Data minimization
- [ ] Purpose limitation
- [ ] Storage limitation
- [ ] Encryption at rest
- [ ] Encryption in transit
- [ ] Access controls

### Documentation
- [ ] Privacy policy
- [ ] Cookie policy
- [ ] Data processing records
- [ ] DPIA (if required)
- [ ] Sub-processor list

---

## German Market Specifics

### Impressum Requirements
```markdown
Required Information:
- Company name and legal form
- Full address (no P.O. box)
- Contact email
- Phone number (recommended)
- Managing director(s)
- Commercial register number
- VAT ID (Umsatzsteuer-ID)
- Responsible for content (§ 55 RStV)
```

### Additional Requirements
- [ ] German language option
- [ ] Datenschutzerklärung (Privacy Policy)
- [ ] Cookie consent (TTDSG compliant)
- [ ] AGB (Terms of Service) if applicable
- [ ] Widerrufsbelehrung (for consumers)

---

## Checklist

### Pre-Flight
- [ ] Target markets identified
- [ ] Data flows documented
- [ ] Third-party services listed
- [ ] Legal consultation completed

### Execution
- [ ] Legal pages published
- [ ] Cookie consent implemented
- [ ] Data export working
- [ ] Data deletion working
- [ ] Security headers configured
- [ ] Accessibility tested

### Handoff
- [ ] Compliance documentation complete
- [ ] Audit trail implemented
- [ ] Legal review completed
- [ ] Launch agent briefed

---

*Agent Version: 1.0*
