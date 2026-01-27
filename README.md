# SaaS Builder System

**The Ultimate Framework for Claude Code Autonomous SaaS Development**

> A modular, self-contained system that connects Methodology (14,657 lines), MCP Research (300+ MCPs), and Archon RAG (51 sources) for autonomous Claude Code execution.

---

## Quick Start

### 1. Understand the System

```
This System = Methodology + MCPs + Archon RAG
            = WHAT to do + TOOLS to do it + KNOWLEDGE to reference
```

### 2. Pick Your Starting Point

| Scenario | Start Here |
|----------|------------|
| New SaaS project | [Phase 00: Discovery](./phases/phase-00-discovery.md) |
| Existing project, adding feature | [MASTER-INDEX.md](./MASTER-INDEX.md) |
| Need specific MCP | [MCP-DECISION-ROUTER.md](./routing/MCP-DECISION-ROUTER.md) |
| Need documentation reference | [ARCHON-KNOWLEDGE-ROUTER.md](./routing/ARCHON-KNOWLEDGE-ROUTER.md) |

### 3. Execute Phases Sequentially

```bash
Phase 00 (Discovery) → Phase 01 (Planning) → Phase 02 (Setup) → ...
```

Each phase includes:
- Prerequisites checklist
- MCP tools to use
- Archon RAG sources to search
- Step-by-step execution guide
- Quality gates before proceeding

---

## System Architecture

```
saas-builder-system/
├── README.md                     # You are here
├── MASTER-INDEX.md               # Complete routing table
│
├── phases/                       # 26 phase files (0-25)
│   ├── phase-00-discovery.md     # Problem validation
│   ├── phase-01-planning.md      # Architecture decisions
│   ├── ...
│   └── phase-25-iteration.md     # Post-launch cycles
│
├── routing/                      # Decision engines
│   ├── MCP-DECISION-ROUTER.md    # Task → MCP mapping
│   ├── ARCHON-KNOWLEDGE-ROUTER.md # Topic → RAG source
│   └── TOOL-SELECTION-FLOWCHART.md
│
├── agents/                       # Claude Code agent configs
│   ├── AGENT-TEMPLATE.md         # Base template
│   ├── agent-foundation.md       # Phases 0-5
│   ├── agent-backend.md          # Phases 6-7, 9-10, 14-15
│   └── ...
│
├── checklists/                   # Actionable checklists
│   ├── pre-development-checklist.md
│   ├── sprint-checklist.md
│   ├── pre-launch-checklist.md
│   ├── security-checklist.md
│   └── german-market-checklist.md
│
└── templates/                    # Document templates
    ├── prd-template.md
    ├── technical-spec-template.md
    ├── adr-template.md
    └── sprint-retro-template.md
```

---

## Core Principles

### The 10 Commandments (from Methodology)

1. **Test auth and payments FIRST** - Before any other features
2. **English snake_case database columns ALWAYS** - No exceptions
3. **Performance budgets BEFORE development** - Bundle size, Lighthouse targets
4. **Lock designs BEFORE implementation** - Prevent pixel-perfect fix cycles
5. **Monolith FIRST, extract later** - Premature microservices kills startups
6. **1-week sprints, demo every Friday** - Consistent cadence
7. **Feature:Fix ratio above 2:1** - Below means technical debt
8. **E2E tests for critical paths from Day 1** - Signup, login, core transaction
9. **Error tracking (Sentry) from Day 1** - Before first user
10. **Ship to production within Week 1** - Continuous deployment

### Default Tech Stack (2025-2026)

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Frontend | React 19 + Vite (SPA) or Next.js (SSR) | Ecosystem, performance |
| Language | TypeScript (strict mode) | Type safety |
| Styling | TailwindCSS 4 | Utility-first |
| Backend | Supabase | Auth + DB + Storage + Realtime |
| Database | PostgreSQL | Battle-tested |
| Payments | Stripe | Industry standard |
| Hosting | Vercel + Supabase | Zero-config |
| Monitoring | Sentry + UptimeRobot | Essential visibility |
| Testing | Playwright (E2E) + Vitest (unit) | Fast, reliable |

---

## Phase Overview

| Phase | Name | Duration | Key Deliverables |
|-------|------|----------|------------------|
| 0 | Discovery | 2-5 days | Problem validation, user research |
| 1 | Planning | 2-3 days | Tech stack, architecture decisions |
| 2 | Project Setup | 1 day | Scaffolding, tooling, CI/CD |
| 3 | Database Design | 1-2 days | Schema, migrations, RLS |
| 4 | Authentication | 1-2 days | Auth provider, sessions, OAuth |
| 5 | Core UI | 2-3 days | Design system, layouts |
| 6 | API Layer | 2-3 days | Endpoints, validation |
| 7 | State Management | 1-2 days | Client/server state, forms |
| 8 | Core Features | 1-2 weeks | MVP implementation |
| 9 | File Handling | 1-2 days | Storage, uploads, CDN |
| 10 | Search | 1-2 days | Full-text, filtering |
| 11 | Payments | 2-3 days | Stripe, subscriptions |
| 12 | Email | 1-2 days | Transactional, templates |
| 13 | Notifications | 1-2 days | Push, in-app |
| 14 | Realtime | 1-2 days | WebSockets, presence |
| 15 | Background Jobs | 1-2 days | Queues, scheduled tasks |
| 16 | i18n | 2-3 days | Internationalization |
| 17 | GDPR Compliance | 2-3 days | Privacy, consent |
| 18 | Testing | 2-3 days | Unit, E2E, visual |
| 19 | Security | 2-3 days | Hardening, audit |
| 20 | Performance | 2-3 days | Optimization, caching |
| 21 | Analytics | 1-2 days | Product analytics |
| 22 | DevOps | 1-2 days | CI/CD, infrastructure |
| 23 | Documentation | 1-2 days | API docs, guides |
| 24 | Launch | 1 day | Launch protocol |
| 25 | Iteration | Ongoing | Feedback loops |

---

## MCP Integration

### Tier 1 - Essential (Always Available)
- `supabase` - Database, Auth, Storage
- `github` - Code, PRs, Issues
- `playwright` - Testing, Screenshots
- `filesystem` - File operations

### Tier 2 - High Priority
- `stripe` - Payments
- `vercel` - Deployment
- `sentry` - Error tracking

### Tier 3 - Domain-Specific
- `figma` - Design
- `resend` - Email
- `posthog` - Analytics
- `meilisearch` - Search

See [MCP-DECISION-ROUTER.md](./routing/MCP-DECISION-ROUTER.md) for complete routing logic.

---

## Archon RAG Sources (51 Total)

### Core Development
| Source | Topics |
|--------|--------|
| React | Components, hooks, patterns |
| Next.js | SSR, routing, API routes |
| Supabase | Auth, DB, Storage, Realtime |
| Tailwind CSS | Styling, utilities |
| shadcn/ui | UI components |

### Testing & Quality
| Source | Topics |
|--------|--------|
| Playwright | E2E testing |
| Vitest | Unit testing |
| Testing Library | Component testing |
| MSW | API mocking |

### Compliance
| Source | Topics |
|--------|--------|
| GDPR | EU data protection |
| DSGVO | German privacy law |

See [ARCHON-KNOWLEDGE-ROUTER.md](./routing/ARCHON-KNOWLEDGE-ROUTER.md) for complete routing.

---

## German Market Specifics

This system includes full support for German market requirements:

- **GDPR/DSGVO compliance** built into Phase 17
- **German locale formatting** (DD.MM.YYYY, 1.234,56 EUR)
- **Legal pages** (Impressum, Datenschutz, AGB)
- **Cookie consent** (opt-in required)
- **Payment methods** (SEPA, Giropay, Klarna)

See [german-market-checklist.md](./checklists/german-market-checklist.md) for complete requirements.

---

## For Claude Code Agents

### Using This System

1. **Check current phase** - Identify where you are in the development lifecycle
2. **Read phase file** - Get specific MCPs, RAG sources, and steps
3. **Execute steps** - Follow step-by-step with verification checks
4. **Pass quality gates** - Don't proceed until gates are passed
5. **Move to next phase** - Continue sequential execution

### Agent Configs

Pre-configured agents for specialized work:

| Agent | Phases | Specialization |
|-------|--------|----------------|
| agent-foundation | 0-5 | Setup, auth, core UI |
| agent-backend | 6-7, 9-10, 14-15 | APIs, storage, realtime |
| agent-frontend | 5, 7-8 | UI, state, features |
| agent-payments | 11 | Stripe integration |
| agent-comms | 12-13 | Email, notifications |
| agent-compliance | 16-17 | i18n, GDPR |
| agent-quality | 18-20 | Testing, security, perf |
| agent-ops | 21-22 | Analytics, DevOps |
| agent-launch | 23-25 | Docs, launch, iteration |

---

## Source Materials

This system was built from:

1. **SAAS-DEVELOPMENT-METHODOLOGY-V2.md** - 14,657 lines of methodology
2. **MASTER-MCP-CATALOG.md** - 300+ MCPs cataloged
3. **MCP-METHODOLOGY-MAPPING.md** - MCP to methodology mapping
4. **Archon RAG** - 51 knowledge sources (~16M words)

---

## Success Criteria

A SaaS built with this system will have:

- [ ] TypeScript strict mode enabled
- [ ] Auth tested from Day 1
- [ ] Payments tested before launch
- [ ] E2E tests for critical paths
- [ ] Sentry error tracking
- [ ] Performance budgets met
- [ ] GDPR compliant (if EU)
- [ ] Security audit passed
- [ ] Documentation complete

---

*System created: January 2026*
*For autonomous Claude Code execution*
