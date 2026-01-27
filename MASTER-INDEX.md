# MASTER INDEX

**Complete Routing Table for the SaaS Builder System**

> Quick reference for finding the right phase, MCP, or knowledge source for any task.

---

## Phase Quick Reference

| Phase | Name | Primary MCPs | Primary Archon Sources |
|-------|------|--------------|------------------------|
| [00](./phases/phase-00-discovery.md) | Discovery | perplexity | - |
| [01](./phases/phase-01-planning.md) | Planning | perplexity, github | React, Next.js, Supabase |
| [02](./phases/phase-02-project-setup.md) | Project Setup | github, filesystem | Vite, Next.js, Tailwind CSS |
| [03](./phases/phase-03-database-design.md) | Database Design | supabase, prisma | Supabase, Drizzle ORM |
| [04](./phases/phase-04-authentication.md) | Authentication | supabase | Supabase |
| [05](./phases/phase-05-core-ui.md) | Core UI | figma, shadcn | shadcn/ui, Tailwind CSS, Lucide |
| [06](./phases/phase-06-api-layer.md) | API Layer | supabase | Supabase, tRPC, Zod |
| [07](./phases/phase-07-state-management.md) | State Management | - | Zustand/Jotai, React Hook Form |
| [08](./phases/phase-08-core-features.md) | Core Features | github, supabase | React, Supabase |
| [09](./phases/phase-09-file-handling.md) | File Handling | supabase, cloudinary | Supabase, Upstash |
| [10](./phases/phase-10-search.md) | Search | meilisearch, algolia | Meilisearch, Algolia |
| [11](./phases/phase-11-payments.md) | Payments | stripe | Stripe |
| [12](./phases/phase-12-email.md) | Email | resend | Resend |
| [13](./phases/phase-13-notifications.md) | Notifications | onesignal, firebase | - |
| [14](./phases/phase-14-realtime.md) | Realtime | supabase | Supabase |
| [15](./phases/phase-15-background-jobs.md) | Background Jobs | inngest, trigger | Inngest, Trigger.dev |
| [16](./phases/phase-16-i18n.md) | i18n | crowdin, lokalise | React i18next, Lokalise |
| [17](./phases/phase-17-gdpr-compliance.md) | GDPR Compliance | onetrust, cookiebot | GDPR, DSGVO |
| [18](./phases/phase-18-testing.md) | Testing | playwright | Playwright, Vitest, Testing Library, MSW |
| [19](./phases/phase-19-security.md) | Security | gitguardian, snyk | Supabase |
| [20](./phases/phase-20-performance.md) | Performance | datadog, grafana | Vercel, Upstash |
| [21](./phases/phase-21-analytics.md) | Analytics | posthog, plausible | - |
| [22](./phases/phase-22-devops.md) | DevOps | github, vercel | GitHub Actions, Vercel, Railway, Turbo |
| [23](./phases/phase-23-documentation.md) | Documentation | notion, readme | - |
| [24](./phases/phase-24-launch.md) | Launch | sentry | Vercel |
| [25](./phases/phase-25-iteration.md) | Iteration | github, sentry | - |

---

## Task → Phase Routing

### "I need to..." → Go to Phase

| Task | Phase |
|------|-------|
| Validate my idea | [00 Discovery](./phases/phase-00-discovery.md) |
| Choose tech stack | [01 Planning](./phases/phase-01-planning.md) |
| Set up project | [02 Project Setup](./phases/phase-02-project-setup.md) |
| Design database schema | [03 Database Design](./phases/phase-03-database-design.md) |
| Add authentication | [04 Authentication](./phases/phase-04-authentication.md) |
| Build UI components | [05 Core UI](./phases/phase-05-core-ui.md) |
| Create API endpoints | [06 API Layer](./phases/phase-06-api-layer.md) |
| Manage application state | [07 State Management](./phases/phase-07-state-management.md) |
| Build main features | [08 Core Features](./phases/phase-08-core-features.md) |
| Handle file uploads | [09 File Handling](./phases/phase-09-file-handling.md) |
| Implement search | [10 Search](./phases/phase-10-search.md) |
| Add payments | [11 Payments](./phases/phase-11-payments.md) |
| Send emails | [12 Email](./phases/phase-12-email.md) |
| Push notifications | [13 Notifications](./phases/phase-13-notifications.md) |
| Add live updates | [14 Realtime](./phases/phase-14-realtime.md) |
| Schedule tasks | [15 Background Jobs](./phases/phase-15-background-jobs.md) |
| Support multiple languages | [16 i18n](./phases/phase-16-i18n.md) |
| GDPR compliance | [17 GDPR Compliance](./phases/phase-17-gdpr-compliance.md) |
| Write tests | [18 Testing](./phases/phase-18-testing.md) |
| Security hardening | [19 Security](./phases/phase-19-security.md) |
| Optimize performance | [20 Performance](./phases/phase-20-performance.md) |
| Track user behavior | [21 Analytics](./phases/phase-21-analytics.md) |
| Set up CI/CD | [22 DevOps](./phases/phase-22-devops.md) |
| Write documentation | [23 Documentation](./phases/phase-23-documentation.md) |
| Launch the app | [24 Launch](./phases/phase-24-launch.md) |
| Iterate post-launch | [25 Iteration](./phases/phase-25-iteration.md) |

---

## MCP Quick Reference

### By Category

#### Database & Backend
| MCP | Install | Use For |
|-----|---------|---------|
| supabase | `npx @supabase/mcp-server` | Auth, DB, Storage, Realtime |
| postgresql | `npx @modelcontextprotocol/server-postgres` | Direct Postgres queries |
| prisma | `npx prisma-mcp` | Schema exploration |
| redis | `npx mcp-server-redis` | Caching, sessions |

#### Testing
| MCP | Install | Use For |
|-----|---------|---------|
| playwright | `npx @anthropic-ai/mcp-server-playwright` | E2E testing, screenshots |
| jest | `npx jest-mcp` | Unit tests |
| cypress | `npx cypress-mcp` | Frontend testing |

#### DevOps
| MCP | Install | Use For |
|-----|---------|---------|
| github | `npx @modelcontextprotocol/server-github` | Repos, PRs, issues |
| vercel | `npx vercel-mcp` | Deployments |
| docker | `npx docker-mcp` | Containers |

#### Payments
| MCP | Install | Use For |
|-----|---------|---------|
| stripe | `npx @stripe/mcp --tools=all` | Payments, subscriptions |

#### Communication
| MCP | Install | Use For |
|-----|---------|---------|
| resend | `npx resend-mcp` | Transactional email |
| slack | `npx @modelcontextprotocol/server-slack` | Team communication |

#### Search & Analytics
| MCP | Install | Use For |
|-----|---------|---------|
| meilisearch | `npx meilisearch-mcp` | Full-text search |
| algolia | `npx algolia-mcp` | Search-as-a-service |
| posthog | `npx posthog-mcp` | Product analytics |

#### Design
| MCP | Install | Use For |
|-----|---------|---------|
| figma | `npx figma-mcp` | Design files |
| shadcn | CLI built-in | UI components |

#### Security
| MCP | Install | Use For |
|-----|---------|---------|
| gitguardian | `npx gitguardian-mcp` | Secret scanning |
| snyk | `npx snyk-mcp` | Vulnerability scanning |

See [MCP-DECISION-ROUTER.md](./routing/MCP-DECISION-ROUTER.md) for complete decision logic.

---

## Archon RAG Sources Quick Reference

### By Topic

#### Frontend Development
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 8234962172f4a6ef | React | "useState hooks", "component patterns" |
| bfc6571e30a39cec | Next.js | "app router", "server components" |
| 310b3e71be09852d | Tailwind CSS | "responsive design", "dark mode" |
| ec33815e5a584d70 | shadcn/ui | "dialog component", "form validation" |
| ce243bfa605e51b6 | Lucide | "icon usage", "customization" |

#### Backend & Database
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 47d0203a7b9d285a | Supabase | "RLS policies", "auth setup" |
| 6cc1130f02dd9ff5 | Drizzle ORM | "schema definition", "migrations" |
| 6e3dfb42a6a7f904 | Neon | "serverless postgres", "branching" |
| 2fdc76079341d096 | Upstash | "rate limiting", "caching" |

#### State & Forms
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| f638a6eb22ee6046 | Zustand/Jotai | "global state", "atoms" |
| cdc96a2a75ab6ef2 | React Hook Form | "form validation", "error handling" |
| a2c3772c3fc50f03 | Zod | "schema validation", "type inference" |

#### Testing
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 4d14a42f7d645f4c | Playwright | "E2E test", "page object" |
| da752d5fc3c907ba | Vitest | "unit test", "mocking" |
| 92cb02537d4d8002 | Testing Library | "render testing", "user events" |
| 5f1ece5c840487db | MSW | "API mocking", "handlers" |

#### Payments
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| ac314e941e2bb7a8 | Stripe | "checkout", "subscriptions", "webhooks" |

#### Email
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 3f54de456b1ab0fe | Resend | "send email", "templates" |

#### Background Jobs
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| dae096b1f3f7f240 | Inngest | "event triggers", "step functions" |
| ba13581d8e0956d9 | Trigger.dev | "scheduled tasks", "webhooks" |

#### i18n
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 41a8ac30f6680e01 | React i18next | "translations", "language switching" |
| 88df3d61af0deb59 | Lokalise | "translation management" |

#### Compliance
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 2f819920342ee948 | GDPR | "data protection", "user rights" |
| 965e2de510c24f70 | DSGVO | "German privacy", "consent" |

#### DevOps
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 322d314481009e44 | GitHub Actions | "workflows", "CI/CD" |
| 1ec5cc80b7b3d933 | Vercel | "deployment", "edge functions" |
| 797ae992369bc9e2 | Railway | "container deployment" |
| 5c7b6249626d00fa | Turbo | "monorepo", "caching" |

#### Search
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| f7c5969f95f3f232 | Meilisearch | "search index", "filtering" |
| b3464a5ec3ad6f39 | Algolia | "instant search", "facets" |

#### Build Tools
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 22832de63c03f570 | Vite | "config", "plugins" |
| 88cc9a11aeea769d | Vite (sitemap) | "build optimization" |

#### Animation
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 2f2b909d5b4bee78 | Motion | "animations", "gestures" |

#### MCP Protocol
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 632e168bec977237 | MCP Protocol | "server implementation", "tools" |
| cb8f252ccaaf10b0 | MCP Servers | "available servers" |
| 61a57c93de29a252 | Awesome MCP | "community servers" |

#### AI Development
| Source ID | Source | Query Examples |
|-----------|--------|----------------|
| 9133528805c6b87c | Claude | "API usage", "prompt engineering" |
| 811367d92da2083c | Pydantic AI | "agents", "structured output" |
| 82a901da1b9bedec | Anthropic Skills | "skill creation" |

See [ARCHON-KNOWLEDGE-ROUTER.md](./routing/ARCHON-KNOWLEDGE-ROUTER.md) for complete routing.

---

## Agent Quick Reference

| Agent | Phases | When to Use |
|-------|--------|-------------|
| [agent-foundation](./agents/agent-foundation.md) | 0-5 | Starting new project, setting up auth |
| [agent-backend](./agents/agent-backend.md) | 6-7, 9-10, 14-15 | APIs, storage, realtime features |
| [agent-frontend](./agents/agent-frontend.md) | 5, 7-8 | UI components, state, features |
| [agent-payments](./agents/agent-payments.md) | 11 | Stripe integration |
| [agent-comms](./agents/agent-comms.md) | 12-13 | Email, notifications |
| [agent-compliance](./agents/agent-compliance.md) | 16-17 | i18n, GDPR, German market |
| [agent-quality](./agents/agent-quality.md) | 18-20 | Testing, security, performance |
| [agent-ops](./agents/agent-ops.md) | 21-22 | Analytics, CI/CD |
| [agent-launch](./agents/agent-launch.md) | 23-25 | Documentation, launch, iteration |

---

## Checklist Quick Reference

| Checklist | Use When |
|-----------|----------|
| [pre-development](./checklists/pre-development-checklist.md) | Before starting any project |
| [sprint](./checklists/sprint-checklist.md) | Each sprint cycle |
| [pre-launch](./checklists/pre-launch-checklist.md) | Before going live |
| [security](./checklists/security-checklist.md) | Security audit |
| [german-market](./checklists/german-market-checklist.md) | German/EU deployment |

---

## Template Quick Reference

| Template | Use For |
|----------|---------|
| [prd-template](./templates/prd-template.md) | Product requirements |
| [technical-spec](./templates/technical-spec-template.md) | Technical specifications |
| [adr-template](./templates/adr-template.md) | Architecture decisions |
| [sprint-retro](./templates/sprint-retro-template.md) | Sprint retrospectives |

---

## Search Patterns for Archon RAG

### General Search
```bash
# For implementation guides
mcp__archon__rag_search_knowledge_base(query="[topic] setup configuration")

# For best practices
mcp__archon__rag_search_knowledge_base(query="[topic] best practices")

# For troubleshooting
mcp__archon__rag_search_knowledge_base(query="[topic] common issues")

# For integration
mcp__archon__rag_search_knowledge_base(query="[topic] [other_tool] integration")
```

### Targeted Search (with source_id)
```bash
# Search specific documentation
mcp__archon__rag_search_knowledge_base(
  query="authentication setup",
  source_id="47d0203a7b9d285a"  # Supabase
)

# Search for code examples
mcp__archon__rag_search_code_examples(
  query="React hooks",
  source_id="8234962172f4a6ef"  # React
)
```

---

*Index last updated: January 2026*
