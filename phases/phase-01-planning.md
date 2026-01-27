# Phase 1: Planning

**Tech Stack Selection and Architecture Decisions**

---

## Overview

Make foundational technology decisions that will impact the entire project. Document these decisions properly to avoid future confusion.

---

## Prerequisites

- [ ] Phase 0 (Discovery) completed
- [ ] Problem validated with real users
- [ ] Success metrics defined
- [ ] Team composition known (solo vs team)

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 2, Sections 2.2-2.5

**Key Principles:**
- "Start simple, evolve as needed"
- "Conventions before code"
- "Choose the simplest solution that could work"

**Default Stack:** React + Vite (SPA) or Next.js (SSR) + TypeScript + Supabase + Stripe + Vercel

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Research best practices | perplexity | - | Via web search |
| Repository setup | github | - | `npx @modelcontextprotocol/server-github` |
| Documentation | notion | - | `npx @notionhq/mcp-server` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| React patterns | "React architecture patterns" | 8234962172f4a6ef |
| Next.js decision | "Next.js vs Vite SPA" | bfc6571e30a39cec |
| Supabase overview | "Supabase features overview" | 47d0203a7b9d285a |
| Build tools | "Vite configuration" | 22832de63c03f570 |

---

## Step-by-Step Execution

### Step 1: Frontend Framework Decision

**Decision Tree:**

```
What type of app are you building?
│
├─► Dashboard/Admin (no SEO)
│   └─► React + Vite (SPA)
│       ✓ Simpler deployment
│       ✓ No server costs
│       ✓ Faster development
│
├─► Marketing + App (SEO matters)
│   └─► Next.js (SSR/SSG)
│       ✓ SEO built-in
│       ✓ Largest ecosystem
│       ✓ Vercel integration
│
├─► Content-heavy (blog, docs)
│   └─► Astro or Next.js
│       ✓ Astro for mostly static
│       ✓ Next.js for dynamic
│
└─► Edge-first requirement
    └─► Remix or Next.js
```

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="app router server components",
    source_id="bfc6571e30a39cec"  # Next.js
)
```

**Document Decision:**
```markdown
# ADR-001: Frontend Framework

## Status
Accepted

## Context
Building [type of app] that [needs/doesn't need] SEO.

## Decision
Using [React + Vite / Next.js] because:
1.
2.
3.

## Consequences
-
-

## Alternatives Considered
- [Alternative]: Rejected because [reason]
```

**Verification:**
- [ ] Decision documented in ADR
- [ ] Team aligned on choice
- [ ] Rationale is clear

---

### Step 2: Database Decision

**Default:** Supabase (PostgreSQL) for most SaaS projects

**Decision Tree:**

```
What are your data requirements?
│
├─► Standard CRUD SaaS
│   └─► Supabase (PostgreSQL)
│       ✓ Auth + DB + Storage bundled
│       ✓ Generous free tier
│       ✓ Real-time subscriptions
│
├─► High-performance MySQL
│   └─► PlanetScale
│       ✓ Excellent performance
│       ✓ Branching workflow
│
├─► Global multi-region
│   └─► CockroachDB or PlanetScale
│
└─► Document-heavy, schemaless
    └─► Usually PostgreSQL JSONB is sufficient
```

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="database setup RLS policies",
    source_id="47d0203a7b9d285a"  # Supabase
)
```

**Verification:**
- [ ] Database choice documented
- [ ] Scaling path considered
- [ ] Cost estimated

---

### Step 3: Authentication Decision

**Default:** Supabase Auth (if using Supabase) or Clerk

**Decision Tree:**

```
What auth features do you need?
│
├─► Standard auth (email, OAuth, basic MFA)
│   └─► Supabase Auth
│       ✓ Free tier generous
│       ✓ Bundled with database
│
├─► Premium UX, prebuilt components
│   └─► Clerk
│       ✓ Beautiful UI
│       ✓ User management dashboard
│
├─► Enterprise SSO (SAML, OIDC)
│   └─► Auth0 or WorkOS
│
└─► Build your own
    └─► DON'T (99% consensus against)
```

**Verification:**
- [ ] Auth provider chosen
- [ ] OAuth providers listed (Google, GitHub, etc.)
- [ ] MFA requirements defined

---

### Step 4: Establish Conventions

**Database Naming (Non-Negotiable):**

| Element | Convention | Example | Anti-Pattern |
|---------|------------|---------|--------------|
| Tables | Plural, snake_case | `users`, `booking_requests` | `User`, `bookingRequests` |
| Columns | Singular, snake_case | `first_name`, `created_at` | `FirstName`, `createdAt` |
| Foreign keys | `{table}_id` | `user_id` | `userId` |
| Timestamps | `{action}_at` | `created_at` | `createdDate` |

**File Naming:**

| Type | Convention | Example |
|------|------------|---------|
| TypeScript files | kebab-case | `user-profile.tsx` |
| React components | PascalCase export | `export function UserProfile()` |
| API endpoints | kebab-case | `/api/user-profile` |
| Environment vars | SCREAMING_SNAKE | `DATABASE_URL` |

**Create conventions document:**

```markdown
# Conventions

## Database
- Tables: plural, snake_case (users, booking_requests)
- Columns: singular, snake_case (first_name, created_at)
- Foreign keys: {table}_id (user_id)
- Always English, never localized column names

## Code
- TypeScript strict mode always
- Files: kebab-case
- Components: PascalCase
- Hooks: usePrefix (useAuth, useUser)

## Git
- Commits: conventional commits (feat:, fix:, chore:)
- Branches: feature/, fix/, chore/
- PRs: require review
```

**Verification:**
- [ ] Database naming documented
- [ ] Code conventions documented
- [ ] Git workflow defined

---

### Step 5: Define Performance Budgets

Set targets BEFORE development:

```markdown
# Performance Budgets

## Bundle Size
- Initial JS: < 200KB gzipped
- Total JS: < 500KB gzipped
- CSS: < 50KB gzipped

## Core Web Vitals
- LCP (Largest Contentful Paint): < 2.5s
- FID (First Input Delay): < 100ms
- CLS (Cumulative Layout Shift): < 0.1

## Lighthouse Scores
- Performance: > 85
- Accessibility: > 90
- Best Practices: > 90
- SEO: > 90 (if applicable)

## API Response Times
- Auth endpoints: < 200ms
- CRUD operations: < 500ms
- Search: < 300ms
```

**Verification:**
- [ ] Bundle size targets set
- [ ] Lighthouse targets defined
- [ ] API response times specified

---

### Step 6: Plan Infrastructure

**Default Stack:**

| Layer | Service | Cost Estimate |
|-------|---------|---------------|
| Frontend Hosting | Vercel | Free → $20/mo |
| Database | Supabase | Free → $25/mo |
| Auth | Supabase Auth | Included |
| Storage | Supabase Storage | Included |
| Payments | Stripe | 2.9% + $0.30 |
| Email | Resend | Free → $20/mo |
| Monitoring | Sentry | Free tier |
| Uptime | UptimeRobot | Free tier |

**Environment Variables:**

```env
# Required Day 1
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
VITE_APP_URL=

# Add when needed
VITE_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
VITE_SENTRY_DSN=
RESEND_API_KEY=
```

**Verification:**
- [ ] Services selected
- [ ] Costs estimated
- [ ] Environment variables listed

---

### Step 7: Create Architecture Document

```markdown
# Architecture Overview

## Stack
- Frontend: [Choice]
- Backend: [Choice]
- Database: [Choice]
- Auth: [Choice]
- Payments: [Choice]
- Hosting: [Choice]

## Folder Structure
```
src/
├── components/
│   ├── ui/           # shadcn/ui
│   ├── layout/       # Header, Footer
│   └── features/     # Feature components
├── pages/            # Route pages
├── services/         # API layer
├── hooks/            # Custom hooks
├── context/          # React context
├── types/            # TypeScript types
├── lib/              # Utilities
└── styles/           # Global styles
```

## Data Flow
[Describe how data flows through the app]

## Security Model
[Describe RLS, auth, and security approach]
```

**Verification:**
- [ ] Architecture documented
- [ ] Folder structure defined
- [ ] Data flow described

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Frontend framework decided and documented (ADR)
- [ ] Database choice decided and documented
- [ ] Auth provider selected
- [ ] Naming conventions documented
- [ ] Performance budgets defined
- [ ] Infrastructure planned
- [ ] Architecture document created

### Automated Checks

```bash
# Verify documentation exists
ls -la docs/architecture/
ls -la docs/adrs/

# Check conventions file
cat CONVENTIONS.md
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Analysis paralysis | Too many options | Use methodology defaults |
| Over-engineering | Anticipating scale | Start simple, document extraction path |
| Skipping conventions | Eager to code | Document first, prevents Bloghead issues |
| Wrong framework | Unclear requirements | Re-read Phase 0 findings |

---

## Files Created/Modified

- `docs/adrs/001-frontend-framework.md`
- `docs/adrs/002-database.md`
- `docs/adrs/003-auth-provider.md`
- `CONVENTIONS.md`
- `docs/architecture/overview.md`
- `docs/architecture/performance-budgets.md`

---

## Next Phase

→ [Phase 2: Project Setup](./phase-02-project-setup.md)

---

*Phase 1 ensures you make informed decisions before writing code.*
