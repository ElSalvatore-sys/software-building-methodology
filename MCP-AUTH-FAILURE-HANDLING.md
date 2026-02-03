# MCP Authentication & Failure Handling

> **Critical Question**: What happens when an MCP fails or needs authentication?  
> **Answer**: The system NEVER stops. It degrades gracefully with fallbacks.

---

## The Golden Rules

```
Rule 1: NEVER let a single MCP failure stop the entire workflow.
Rule 2: Every MCP has a fallback. Every fallback has a manual option.
Rule 3: If an MCP fails TWICE → Build a custom MCP OR queue for manual setup at end.
Rule 4: Supabase is ALWAYS the default fallback for data operations.
```

---

## MCP Failure Response Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    MCP CALLED                               │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
              ┌───────────────┐
              │  First Try    │
              └───────┬───────┘
                      │
           ┌──────────┴──────────┐
           │                     │
        SUCCESS               FAILURE
           │                     │
           ▼                     ▼
       Continue            ┌───────────────┐
                          │  Second Try   │
                          │  (with retry) │
                          └───────┬───────┘
                                  │
                       ┌──────────┴──────────┐
                       │                     │
                    SUCCESS               FAILURE
                       │                     │
                       ▼                     ▼
                   Continue          ┌───────────────────┐
                                    │ DECISION POINT    │
                                    └───────┬───────────┘
                                            │
                    ┌───────────────────────┼───────────────────────┐
                    │                       │                       │
                    ▼                       ▼                       ▼
            ┌───────────────┐      ┌───────────────┐      ┌───────────────┐
            │ Use Supabase  │      │ Build Custom  │      │ Queue for     │
            │ as Fallback   │      │ MCP from KB   │      │ Manual Setup  │
            └───────────────┘      └───────────────┘      └───────────────┘
                    │                       │                       │
                    └───────────────────────┴───────────────────────┘
                                            │
                                            ▼
                                    ┌───────────────┐
                                    │   Continue    │
                                    │   Workflow    │
                                    └───────────────┘
```

---

## MCP Authentication Tiers

### Tier 1: No Auth Required (Always Available)
These MCPs work immediately without any setup:

| MCP | What It Does | Status |
|-----|--------------|--------|
| `filesystem` | Read/write local files | ✅ Always works |
| `sequential-thinking` | Complex reasoning | ✅ Always works |
| `context7` | Library documentation | ✅ Always works |

### Tier 2: One-Time Auth (Setup Once)
These need initial configuration but then work forever:

| MCP | Auth Type | Setup Location | Fallback if Not Set Up |
|-----|-----------|----------------|------------------------|
| `github` | Personal Access Token | MCP settings | Manual git commands |
| `playwright` | None (npm install) | package.json | Manual testing |

### Tier 3: Per-Project Auth (Each Project Needs Setup)
These need configuration for each new project:

| MCP | What's Needed | When to Configure |
|-----|---------------|-------------------|
| `supabase-[project]` | Project URL + Service Key | Before starting project |
| `stripe` | API Keys (test + live) | Phase 11 (Payments) |
| `resend` | API Key | Phase 12 (Email) |

---

## NEW: MCP Auto-Creation System

### When MCP Fails Twice → Build It

If a standard MCP fails twice, the system can automatically create a custom MCP for that specific task using the MCP Knowledge Base.

**MCP Knowledge Base Location**: `~/Developer/mcp-research/`

**Auto-Creation Process**:

```yaml
Step 1: Detect double failure
  - MCP [name] failed on attempt 1
  - MCP [name] failed on attempt 2 (after retry)
  
Step 2: Check MCP Knowledge Base
  - Search: ~/Developer/mcp-research/
  - Find: Alternative MCPs for same task
  - Find: MCP creation templates
  
Step 3: Decision
  Option A: Alternative MCP exists → Use it
  Option B: Can build simple MCP → Build it automatically
  Option C: Too complex → Queue for manual setup at END of session
  
Step 4: If building custom MCP
  - Use template from knowledge base
  - Create minimal MCP for specific task
  - Save to: ~/Developer/custom-mcps/[task]-mcp/
  - Auto-configure in Claude settings
  
Step 5: Continue workflow (NEVER stop)
```

### Auto-Build Decision Matrix

| MCP Failed | Complexity | Action |
|------------|------------|--------|
| stripe | Low | Build custom Stripe API wrapper |
| resend | Low | Build custom email sender |
| github | Medium | Use git CLI fallback |
| supabase | High | NEVER auto-build → queue for manual |
| figma | High | Use screenshot + manual extraction |
| vercel | Medium | Use Vercel CLI fallback |

---

## Fallback Chains

### Database Operations

| Primary | Fallback 1 | Fallback 2 | Manual Fallback |
|---------|------------|------------|-----------------|
| `supabase-[project]` MCP | Direct SQL via psql | Generate .sql file | Copy SQL to Supabase dashboard |

### Repository Operations

| Primary | Fallback 1 | Fallback 2 | Manual Fallback |
|---------|------------|------------|-----------------|
| `github` MCP | Git CLI commands | Generate git commands | Manual GitHub web UI |

### Testing Operations

| Primary | Fallback 1 | Fallback 2 | Manual Fallback |
|---------|------------|------------|-----------------|
| `playwright` MCP | Direct Playwright API | Generate test files | Manual testing checklist |

---

## Failed MCP Queue (End of Session)

When MCPs can't be auto-created, add to the end-of-session queue:

```markdown
## MCP Setup Required (End of Session)

### Priority 1: Blocking Development
| MCP | Why Failed | What's Needed | Time Est |
|-----|------------|---------------|----------|
| supabase-bloghead | Not configured | Add credentials to MCP config | 5 min |

### Priority 2: Degraded Functionality  
| MCP | Why Failed | Current Workaround | What's Needed |
|-----|------------|-------------------|---------------|
| stripe | Auth failed | Using mock payments | Add API keys |

### Priority 3: Nice to Have
| MCP | Why Failed | Impact | What's Needed |
|-----|------------|--------|---------------|
| figma | No access | Manual design export | Get Figma token |
```

---

## Supabase: The Universal Fallback

**Supabase is ALWAYS the default fallback for any data-related operation.**

When other MCPs fail for data operations:
1. Try the specific MCP (e.g., `stripe` for payments)
2. If fails → Use Supabase to store/retrieve data
3. If Supabase MCP fails → Use direct SQL
4. If direct SQL fails → Generate SQL file for manual execution

**Why Supabase?**
- Already configured for every project
- Can store any structured data
- Has RLS for security
- Free tier is generous
- Direct SQL always works as ultimate fallback

---

## Per-Project Supabase MCP Setup

**CRITICAL**: You MUST configure a separate Supabase MCP for EACH project.

### Template for New Project MCP

```json
{
  "supabase-[project-name]": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server"],
    "env": {
      "SUPABASE_URL": "https://[project-ref].supabase.co",
      "SUPABASE_SERVICE_ROLE_KEY": "[your-service-role-key]"
    }
  }
}
```

### Currently Needed MCPs

| Project | MCP Name | Status |
|---------|----------|--------|
| Bloghead | `supabase-bloghead` | ⚠️ Configure before analysis |
| WiesbadenAfterDark | `supabase-wiesbaden` | ⚠️ Configure before analysis |
| New projects | `supabase-[name]` | Configure during pre-flight |

---

## Workflow Continuation Rules

### Rule 1: Never Block on Optional MCPs
```yaml
Optional MCPs (continue without them):
  - stripe (until payments needed)
  - resend (until email needed)
  - figma (nice to have)
  - sentry (until monitoring needed)

If not configured:
  → Generate integration code
  → Create setup instructions
  → Continue with mocks/stubs
  → Flag for later setup
```

### Rule 2: Always Block on Essential MCPs
```yaml
Essential MCPs (must configure):
  - filesystem (always available)
  - supabase-[project] (for database phases)
  
If not configured:
  → Stop and request configuration
  → Provide exact setup instructions
  → Cannot continue database phases without DB access
```

### Rule 3: Accumulate Deferred Tasks
```yaml
At session end, present:
  - "Configure Stripe API keys"
  - "Set up Resend for email"
  - "Add Sentry DSN"

Format as actionable checklist with time estimates.
```

---

## Error Handling Behavior

### When MCP Fails Mid-Operation

```yaml
Response:
1. Log the error (don't panic)
2. Check if operation can use fallback
3. If fallback available:
   - Switch to fallback automatically
   - Continue operation
   - Add warning to final report
4. If no fallback:
   - Save current progress
   - Generate manual instructions
   - Skip to next independent task
   - Add blocker to final report
```

### When MCP Times Out

```yaml
Response:
1. Retry once with 10-second delay
2. If still fails:
   - Use cached result if available
   - Try simpler version of operation
   - Use fallback MCP
3. Report timeout in final summary
```

---

## Summary Table

| Scenario | System Response |
|----------|-----------------|
| MCP not installed | Use fallback or generate code |
| MCP not authenticated | Prompt for auth, then fallback |
| MCP times out | Retry once, then fallback |
| MCP returns error | Log, use fallback |
| Essential MCP unavailable | Block and request setup |
| Optional MCP unavailable | Defer and continue |
| MCP fails twice | Build custom MCP OR queue for manual |

**The workflow NEVER stops completely. It always:**
1. Tries the primary MCP
2. Falls back to alternatives
3. Generates code/files if all else fails
4. Provides manual instructions as last resort
5. Continues to the next task
6. Logs what needs manual completion at the END
