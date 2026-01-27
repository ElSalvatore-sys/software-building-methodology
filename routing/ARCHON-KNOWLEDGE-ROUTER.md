# Archon Knowledge Router

**Topic → RAG Source Mapping**

> Use this document to find the right Archon RAG source for any topic.

---

## Quick Reference: Topic → Source

| Topic | Primary Source | Source ID | Secondary Sources |
|-------|----------------|-----------|-------------------|
| React patterns | React | 8234962172f4a6ef | - |
| Next.js/SSR | Next.js | bfc6571e30a39cec | Vercel |
| Database/Auth | Supabase | 47d0203a7b9d285a | Neon, Drizzle ORM |
| ORM/Migrations | Drizzle ORM | 6cc1130f02dd9ff5 | Supabase |
| Testing E2E | Playwright | 4d14a42f7d645f4c | Testing Library |
| Testing Unit | Vitest | da752d5fc3c907ba | Testing Library |
| Component Testing | Testing Library | 92cb02537d4d8002 | MSW |
| API Mocking | MSW | 5f1ece5c840487db | - |
| Styling | Tailwind CSS | 310b3e71be09852d | shadcn/ui |
| UI Components | shadcn/ui | ec33815e5a584d70 | Tailwind CSS, Lucide |
| Icons | Lucide | ce243bfa605e51b6 | - |
| Forms | React Hook Form | cdc96a2a75ab6ef2 | Zod |
| Validation | Zod | a2c3772c3fc50f03 | React Hook Form |
| State (Client) | Zustand/Jotai | f638a6eb22ee6046 | React |
| Type-safe API | tRPC | d6450ed8f288e1f4 | Zod |
| Payments | Stripe | ac314e941e2bb7a8 | - |
| Email | Resend | 3f54de456b1ab0fe | - |
| i18n | React i18next | 41a8ac30f6680e01 | Lokalise |
| Translation Mgmt | Lokalise | 88df3d61af0deb59 | - |
| Build Tools | Vite | 22832de63c03f570 | - |
| Monorepo | Turbo | 5c7b6249626d00fa | - |
| Background Jobs | Inngest | dae096b1f3f7f240 | Trigger.dev |
| Task Automation | Trigger.dev | ba13581d8e0956d9 | Inngest |
| Workflow Automation | n8n | 2144d6ed6188d82a | - |
| GDPR | GDPR EU | 2f819920342ee948 | DSGVO |
| German Privacy | DSGVO | 965e2de510c24f70 | GDPR EU |
| Animations | Motion | 2f2b909d5b4bee78 | - |
| MCP Protocol | MCP Protocol | 632e168bec977237 | MCP Servers |
| MCP Servers | MCP Servers | cb8f252ccaaf10b0 | Awesome MCP |
| Claude/AI | Claude | 9133528805c6b87c | Pydantic AI |
| AI Agents | Pydantic AI | 811367d92da2083c | Claude |
| Search | Meilisearch | f7c5969f95f3f232 | Algolia |
| Search (Enterprise) | Algolia | b3464a5ec3ad6f39 | Meilisearch |
| Caching/Redis | Upstash | 2fdc76079341d096 | - |
| Hosting | Vercel | 1ec5cc80b7b3d933 | Railway |
| Container Hosting | Railway | 797ae992369bc9e2 | - |
| CI/CD | GitHub Actions | 322d314481009e44 | - |
| Static Sites | Astro | 99908c6bb09b6fc7 | - |
| iOS Development | SwiftUI | c0006c8d9b57a1ab | Xcode |
| Xcode | Xcode | afb7c4a9a52ec961 | SwiftUI |
| Swift Architecture | Swift Composable | e7024a9cd3fa1c40 | - |
| AI IDE | Cursor | 34599f9e8d89e1d6 | - |
| Design | Figma | 0f5a2800744ca515 | - |
| GitHub | GitHub | 1beca8b2b28263d8 | GitHub Actions |

---

## Sources by Category

### Frontend Development

#### React
- **Source ID:** `8234962172f4a6ef`
- **URL:** https://react.dev/learn
- **Words:** 112,490
- **Topics:** Components, hooks, state, effects, patterns
- **Query Examples:**
  - `"useState hooks"`
  - `"useEffect patterns"`
  - `"component composition"`
  - `"context API"`

#### Next.js
- **Source ID:** `bfc6571e30a39cec`
- **URL:** https://nextjs.org/sitemap.xml
- **Words:** 471,602
- **Topics:** App Router, Server Components, API Routes, SSR
- **Query Examples:**
  - `"app router"`
  - `"server components"`
  - `"API routes"`
  - `"middleware"`

#### Tailwind CSS
- **Source ID:** `310b3e71be09852d`
- **URL:** https://tailwindcss.com/docs/
- **Words:** 213,088
- **Topics:** Utility classes, responsive design, dark mode
- **Query Examples:**
  - `"responsive design"`
  - `"dark mode"`
  - `"custom colors"`
  - `"animations"`

#### shadcn/ui
- **Source ID:** `ec33815e5a584d70`
- **URL:** https://ui.shadcn.com/llms.txt
- **Words:** 76,613
- **Topics:** UI components, theming, accessibility
- **Query Examples:**
  - `"dialog component"`
  - `"form component"`
  - `"data table"`
  - `"theming"`

#### Lucide Icons
- **Source ID:** `ce243bfa605e51b6`
- **URL:** https://lucide.dev
- **Words:** 229
- **Topics:** Icons, customization
- **Query Examples:**
  - `"icon usage"`
  - `"icon customization"`

---

### Backend & Database

#### Supabase
- **Source ID:** `47d0203a7b9d285a`
- **URL:** https://supabase.com/llms.txt
- **Words:** 487,001
- **Topics:** Auth, Database, Storage, Realtime, RLS
- **Query Examples:**
  - `"RLS policies"`
  - `"auth setup"`
  - `"storage buckets"`
  - `"realtime subscriptions"`
  - `"database functions"`

#### Drizzle ORM
- **Source ID:** `6cc1130f02dd9ff5`
- **URL:** https://orm.drizzle.team/llms.txt
- **Words:** 18,632
- **Topics:** Schema, migrations, queries, relations
- **Query Examples:**
  - `"schema definition"`
  - `"migrations"`
  - `"relations"`
  - `"query builder"`

#### Neon
- **Source ID:** `6e3dfb42a6a7f904`
- **URL:** https://neon.com/docs/introduction
- **Words:** 349
- **Topics:** Serverless Postgres, branching
- **Query Examples:**
  - `"serverless postgres"`
  - `"database branching"`

#### Upstash (Redis)
- **Source ID:** `2fdc76079341d096`
- **URL:** https://upstash.com/docs/llms.txt
- **Words:** 302,301
- **Topics:** Redis, rate limiting, caching, QStash
- **Query Examples:**
  - `"rate limiting"`
  - `"caching strategies"`
  - `"QStash"`

---

### State & Forms

#### Zustand/Jotai
- **Source ID:** `f638a6eb22ee6046`
- **URL:** https://docs.pmnd.rs
- **Words:** 8,165
- **Topics:** Global state, atoms, stores
- **Query Examples:**
  - `"zustand store"`
  - `"jotai atoms"`
  - `"state management"`

#### React Hook Form
- **Source ID:** `cdc96a2a75ab6ef2`
- **URL:** https://react-hook-form.com/docs
- **Words:** 12,422
- **Topics:** Form handling, validation, field arrays
- **Query Examples:**
  - `"form validation"`
  - `"field arrays"`
  - `"error handling"`
  - `"useForm"`

#### Zod
- **Source ID:** `a2c3772c3fc50f03`
- **URL:** https://zod.dev/llms.txt
- **Words:** 408,459
- **Topics:** Schema validation, type inference, parsing
- **Query Examples:**
  - `"schema validation"`
  - `"type inference"`
  - `"custom validators"`
  - `"error messages"`

#### tRPC
- **Source ID:** `d6450ed8f288e1f4`
- **URL:** https://trpc.io/llms.txt
- **Words:** 8,206
- **Topics:** Type-safe APIs, procedures, routers
- **Query Examples:**
  - `"procedure creation"`
  - `"router setup"`
  - `"middleware"`

---

### Testing

#### Playwright
- **Source ID:** `4d14a42f7d645f4c`
- **URL:** https://playwright.dev/sitemap.xml
- **Words:** 334,989
- **Topics:** E2E testing, browser automation, screenshots
- **Query Examples:**
  - `"E2E test setup"`
  - `"page objects"`
  - `"assertions"`
  - `"screenshots"`
  - `"test fixtures"`

#### Vitest
- **Source ID:** `da752d5fc3c907ba`
- **URL:** https://vitest.dev/llms.txt
- **Words:** 30,596
- **Topics:** Unit testing, mocking, coverage
- **Query Examples:**
  - `"unit test setup"`
  - `"mocking modules"`
  - `"test coverage"`
  - `"snapshot testing"`

#### Testing Library
- **Source ID:** `92cb02537d4d8002`
- **URL:** https://testing-library.com/docs/
- **Words:** 356
- **Topics:** Component testing, queries, user events
- **Query Examples:**
  - `"render testing"`
  - `"user events"`
  - `"queries"`

#### MSW (Mock Service Worker)
- **Source ID:** `5f1ece5c840487db`
- **URL:** https://mswjs.io/docs/
- **Words:** 16,147
- **Topics:** API mocking, handlers, network interception
- **Query Examples:**
  - `"API mocking"`
  - `"rest handlers"`
  - `"graphql handlers"`

---

### Payments

#### Stripe
- **Source ID:** `ac314e941e2bb7a8`
- **URL:** https://docs.stripe.com/llms.txt
- **Words:** 1,048,499
- **Topics:** Checkout, subscriptions, webhooks, invoicing
- **Query Examples:**
  - `"checkout session"`
  - `"subscription setup"`
  - `"webhook handling"`
  - `"customer portal"`
  - `"SEPA payments"`

---

### Email

#### Resend
- **Source ID:** `3f54de456b1ab0fe`
- **URL:** https://resend.com/docs/llms.txt
- **Words:** 40,096
- **Topics:** Transactional email, templates, domains
- **Query Examples:**
  - `"send email"`
  - `"email templates"`
  - `"domain verification"`

---

### i18n & Localization

#### React i18next
- **Source ID:** `41a8ac30f6680e01`
- **URL:** https://react.i18next.com/llms.txt
- **Words:** 5,121
- **Topics:** Translations, hooks, namespace
- **Query Examples:**
  - `"useTranslation hook"`
  - `"namespaces"`
  - `"language detection"`

#### Lokalise
- **Source ID:** `88df3d61af0deb59`
- **URL:** https://docs.lokalise.com/en/
- **Words:** 173
- **Topics:** Translation management, workflows
- **Query Examples:**
  - `"translation workflow"`
  - `"team collaboration"`

---

### Background Jobs

#### Inngest
- **Source ID:** `dae096b1f3f7f240`
- **URL:** https://www.inngest.com/llms.txt
- **Words:** 52,760
- **Topics:** Event-driven functions, steps, retries
- **Query Examples:**
  - `"event triggers"`
  - `"step functions"`
  - `"error handling"`
  - `"concurrency"`

#### Trigger.dev
- **Source ID:** `ba13581d8e0956d9`
- **URL:** https://trigger.dev/docs/llms.txt
- **Words:** 21,947
- **Topics:** Scheduled tasks, webhooks, integrations
- **Query Examples:**
  - `"scheduled tasks"`
  - `"webhook triggers"`
  - `"integrations"`

#### n8n
- **Source ID:** `2144d6ed6188d82a`
- **URL:** https://docs.n8n.io/llms.txt
- **Words:** 501,098
- **Topics:** Workflow automation, nodes, integrations
- **Query Examples:**
  - `"workflow creation"`
  - `"node configuration"`
  - `"webhook triggers"`

---

### Compliance

#### GDPR EU
- **Source ID:** `2f819920342ee948`
- **URL:** https://gdpr.eu/sitemap_index.xml
- **Words:** 2,548
- **Topics:** Data protection, user rights, compliance
- **Query Examples:**
  - `"data protection"`
  - `"user rights"`
  - `"consent requirements"`

#### DSGVO (German)
- **Source ID:** `965e2de510c24f70`
- **URL:** https://dsgvo-gesetz.de/
- **Words:** 3,851
- **Topics:** German privacy law, regulations
- **Query Examples:**
  - `"Datenschutz"`
  - `"Einwilligung"`
  - `"Betroffenenrechte"`

---

### DevOps & Hosting

#### GitHub Actions
- **Source ID:** `322d314481009e44`
- **URL:** https://docs.github.com/en/actions
- **Words:** 458,592
- **Topics:** Workflows, jobs, CI/CD
- **Query Examples:**
  - `"workflow syntax"`
  - `"job configuration"`
  - `"secrets"`
  - `"matrix builds"`

#### Vercel
- **Source ID:** `1ec5cc80b7b3d933`
- **URL:** https://vercel.com/llms.txt
- **Words:** 742,801
- **Topics:** Deployment, edge functions, domains
- **Query Examples:**
  - `"deployment configuration"`
  - `"edge functions"`
  - `"environment variables"`

#### Railway
- **Source ID:** `797ae992369bc9e2`
- **URL:** https://docs.railway.app/
- **Words:** 40,768
- **Topics:** Container deployment, databases
- **Query Examples:**
  - `"deployment"`
  - `"database services"`
  - `"environment"`

#### Turbo (Monorepo)
- **Source ID:** `5c7b6249626d00fa`
- **URL:** https://turbo.build/repo/docs/llms.txt
- **Words:** 1,117
- **Topics:** Monorepo, caching, pipelines
- **Query Examples:**
  - `"monorepo setup"`
  - `"caching"`
  - `"pipeline"`

---

### Build Tools

#### Vite
- **Source ID:** `22832de63c03f570`
- **URL:** https://vite.dev/llms.txt
- **Words:** 60,657
- **Topics:** Build configuration, plugins, HMR
- **Query Examples:**
  - `"configuration"`
  - `"plugins"`
  - `"environment variables"`

---

### Animations

#### Motion
- **Source ID:** `2f2b909d5b4bee78`
- **URL:** https://motion.dev/docs
- **Words:** 5,951
- **Topics:** Animations, gestures, transitions
- **Query Examples:**
  - `"animation setup"`
  - `"gestures"`
  - `"layout animations"`

---

### Search

#### Meilisearch
- **Source ID:** `f7c5969f95f3f232`
- **URL:** https://www.meilisearch.com/docs/llms.txt
- **Words:** 36,367
- **Topics:** Full-text search, filtering, facets
- **Query Examples:**
  - `"index setup"`
  - `"filtering"`
  - `"faceted search"`

#### Algolia
- **Source ID:** `b3464a5ec3ad6f39`
- **URL:** https://www.algolia.com/doc/llms.txt
- **Words:** 1,458,959
- **Topics:** Search-as-a-service, ranking, analytics
- **Query Examples:**
  - `"instant search"`
  - `"ranking rules"`
  - `"analytics"`

---

### MCP & AI

#### MCP Protocol
- **Source ID:** `632e168bec977237`
- **URL:** https://modelcontextprotocol.io/llms.txt
- **Words:** 22,878
- **Topics:** Protocol spec, server implementation
- **Query Examples:**
  - `"server implementation"`
  - `"tool creation"`
  - `"protocol spec"`

#### MCP Servers
- **Source ID:** `cb8f252ccaaf10b0`
- **URL:** https://github.com/modelcontextprotocol/servers
- **Words:** 3,411,249
- **Topics:** Available servers, examples
- **Query Examples:**
  - `"available servers"`
  - `"server examples"`

#### Claude
- **Source ID:** `9133528805c6b87c`
- **URL:** https://docs.claude.com/sitemap.xml
- **Words:** 2,730,463
- **Topics:** API usage, prompt engineering
- **Query Examples:**
  - `"API usage"`
  - `"prompt engineering"`
  - `"tool use"`

#### Pydantic AI
- **Source ID:** `811367d92da2083c`
- **URL:** https://ai.pydantic.dev/llms.txt
- **Words:** 373,787
- **Topics:** AI agents, structured output
- **Query Examples:**
  - `"agent creation"`
  - `"structured output"`
  - `"function calling"`

---

## Search Query Patterns

### Implementation Guides
```
"[topic] setup configuration"
"[topic] getting started"
"[topic] tutorial"
```

### Best Practices
```
"[topic] best practices"
"[topic] patterns"
"[topic] recommended"
```

### Troubleshooting
```
"[topic] common issues"
"[topic] debugging"
"[topic] error handling"
```

### Integration
```
"[topic] [other_tool] integration"
"[topic] with [framework]"
```

---

## Usage Examples

### Example 1: Set up Supabase Auth
```python
# Search Supabase docs for auth setup
mcp__archon__rag_search_knowledge_base(
    query="auth setup configuration",
    source_id="47d0203a7b9d285a"  # Supabase
)
```

### Example 2: Implement E2E Tests
```python
# Search Playwright docs for test patterns
mcp__archon__rag_search_knowledge_base(
    query="E2E test page objects",
    source_id="4d14a42f7d645f4c"  # Playwright
)
```

### Example 3: Add Stripe Subscriptions
```python
# Search Stripe docs for subscription setup
mcp__archon__rag_search_knowledge_base(
    query="subscription setup webhooks",
    source_id="ac314e941e2bb7a8"  # Stripe
)
```

### Example 4: GDPR Compliance
```python
# Search GDPR docs for consent requirements
mcp__archon__rag_search_knowledge_base(
    query="consent requirements",
    source_id="2f819920342ee948"  # GDPR EU
)

# Also search German-specific requirements
mcp__archon__rag_search_knowledge_base(
    query="Einwilligung",
    source_id="965e2de510c24f70"  # DSGVO
)
```

### Example 5: Background Jobs with Inngest
```python
# Search Inngest docs for event-driven functions
mcp__archon__rag_search_knowledge_base(
    query="event triggers step functions",
    source_id="dae096b1f3f7f240"  # Inngest
)
```

---

## Phase → Sources Mapping

| Phase | Primary Sources | Source IDs |
|-------|----------------|------------|
| 00 Discovery | - | - |
| 01 Planning | React, Next.js, Supabase | 8234962172f4a6ef, bfc6571e30a39cec, 47d0203a7b9d285a |
| 02 Project Setup | Vite, Next.js, Tailwind CSS | 22832de63c03f570, bfc6571e30a39cec, 310b3e71be09852d |
| 03 Database | Supabase, Drizzle ORM | 47d0203a7b9d285a, 6cc1130f02dd9ff5 |
| 04 Auth | Supabase | 47d0203a7b9d285a |
| 05 Core UI | shadcn/ui, Tailwind CSS, Lucide | ec33815e5a584d70, 310b3e71be09852d, ce243bfa605e51b6 |
| 06 API | Supabase, tRPC, Zod | 47d0203a7b9d285a, d6450ed8f288e1f4, a2c3772c3fc50f03 |
| 07 State | Zustand/Jotai, React Hook Form | f638a6eb22ee6046, cdc96a2a75ab6ef2 |
| 08 Features | React, Supabase | 8234962172f4a6ef, 47d0203a7b9d285a |
| 09 Files | Supabase | 47d0203a7b9d285a |
| 10 Search | Meilisearch, Algolia | f7c5969f95f3f232, b3464a5ec3ad6f39 |
| 11 Payments | Stripe | ac314e941e2bb7a8 |
| 12 Email | Resend | 3f54de456b1ab0fe |
| 13 Notifications | - | - |
| 14 Realtime | Supabase | 47d0203a7b9d285a |
| 15 Background Jobs | Inngest, Trigger.dev | dae096b1f3f7f240, ba13581d8e0956d9 |
| 16 i18n | React i18next, Lokalise | 41a8ac30f6680e01, 88df3d61af0deb59 |
| 17 GDPR | GDPR, DSGVO | 2f819920342ee948, 965e2de510c24f70 |
| 18 Testing | Playwright, Vitest, Testing Library, MSW | 4d14a42f7d645f4c, da752d5fc3c907ba, 92cb02537d4d8002, 5f1ece5c840487db |
| 19 Security | Supabase | 47d0203a7b9d285a |
| 20 Performance | Vercel, Upstash | 1ec5cc80b7b3d933, 2fdc76079341d096 |
| 21 Analytics | - | - |
| 22 DevOps | GitHub Actions, Vercel, Railway, Turbo | 322d314481009e44, 1ec5cc80b7b3d933, 797ae992369bc9e2, 5c7b6249626d00fa |
| 23 Documentation | - | - |
| 24 Launch | Vercel | 1ec5cc80b7b3d933 |
| 25 Iteration | - | - |

---

*Router last updated: January 2026*
