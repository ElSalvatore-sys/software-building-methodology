# MCP Decision Router

**Task → MCP Mapping with Decision Logic**

> Use this document to determine which MCP server to use for any given task.

---

## Decision Flowchart

```
TASK RECEIVED
    │
    ├─► Is it DATABASE related?
    │   │
    │   ├─► PostgreSQL/Supabase? ──► supabase (primary)
    │   ├─► Need direct SQL? ──► postgresql
    │   ├─► Schema exploration? ──► prisma
    │   ├─► MySQL? ──► mysql
    │   ├─► Caching/Sessions? ──► redis
    │   └─► Vector search? ──► qdrant, pinecone
    │
    ├─► Is it AUTHENTICATION related?
    │   │
    │   ├─► Email/Password? ──► supabase
    │   ├─► Social OAuth? ──► supabase
    │   ├─► Enterprise SSO? ──► auth0, workos
    │   └─► Session management? ──► supabase, redis
    │
    ├─► Is it CODE/REPOSITORY related?
    │   │
    │   ├─► Git operations? ──► github
    │   ├─► PRs/Issues? ──► github
    │   ├─► File operations? ──► filesystem
    │   └─► Code search? ──► github
    │
    ├─► Is it TESTING related?
    │   │
    │   ├─► E2E/Browser? ──► playwright (primary)
    │   ├─► Unit tests? ──► jest, vitest (code, not MCP)
    │   ├─► API testing? ──► playwright
    │   ├─► Visual regression? ──► playwright
    │   └─► Screenshots? ──► playwright
    │
    ├─► Is it PAYMENT related?
    │   │
    │   ├─► Stripe integration? ──► stripe
    │   ├─► Subscriptions? ──► stripe
    │   ├─► Invoicing? ──► stripe
    │   ├─► German payments? ──► stripe + sepa
    │   └─► PayPal? ──► paypal
    │
    ├─► Is it DESIGN/UI related?
    │   │
    │   ├─► Design files? ──► figma
    │   ├─► UI components? ──► shadcn (CLI)
    │   ├─► Icons? ──► lucide (code)
    │   └─► 3D modeling? ──► blender, freecad
    │
    ├─► Is it DEPLOYMENT related?
    │   │
    │   ├─► Vercel hosting? ──► vercel
    │   ├─► Container deployment? ──► railway
    │   ├─► Docker? ──► docker
    │   ├─► Kubernetes? ──► kubernetes
    │   └─► Infrastructure? ──► terraform
    │
    ├─► Is it COMMUNICATION related?
    │   │
    │   ├─► Transactional email? ──► resend (primary)
    │   ├─► Email delivery? ──► sendgrid
    │   ├─► Team chat (Slack)? ──► slack
    │   ├─► Team chat (Discord)? ──► discord
    │   └─► SMS? ──► twilio
    │
    ├─► Is it SEARCH related?
    │   │
    │   ├─► Full-text search? ──► meilisearch (primary)
    │   ├─► Search-as-service? ──► algolia
    │   └─► Elasticsearch? ──► elasticsearch
    │
    ├─► Is it ANALYTICS related?
    │   │
    │   ├─► Product analytics? ──► posthog
    │   ├─► Privacy-first web? ──► plausible
    │   ├─► Error tracking? ──► sentry
    │   └─► Performance? ──► datadog
    │
    ├─► Is it AUTOMATION related?
    │   │
    │   ├─► Multi-app workflows? ──► zapier
    │   ├─► Self-hosted? ──► n8n
    │   ├─► Background jobs? ──► inngest, trigger
    │   └─► Webhooks? ──► svix
    │
    ├─► Is it SECURITY related?
    │   │
    │   ├─► Secret scanning? ──► gitguardian
    │   ├─► Vulnerability scan? ──► snyk
    │   ├─► Security testing? ──► owasp-zap
    │   └─► Secrets management? ──► vault
    │
    ├─► Is it COMPLIANCE related?
    │   │
    │   ├─► Cookie consent? ──► cookiebot, onetrust
    │   ├─► GDPR compliance? ──► gdpr-mcp
    │   └─► German tax? ──► datev
    │
    ├─► Is it i18n related?
    │   │
    │   ├─► Translation management? ──► crowdin, lokalise
    │   └─► Localization? ──► phrase
    │
    ├─► Is it DOCUMENTATION related?
    │   │
    │   ├─► Notion? ──► notion
    │   ├─► API docs? ──► readme
    │   └─► Technical docs? ──► gitbook
    │
    ├─► Is it RESEARCH/DOCS related?
    │   │
    │   ├─► Web research? ──► perplexity
    │   ├─► Documentation lookup? ──► context7
    │   └─► Knowledge base? ──► archon (RAG)
    │
    └─► Is it AI/LLM related?
        │
        ├─► Large context (1M)? ──► gemini
        ├─► OpenAI models? ──► openai
        └─► Local LLMs? ──► ollama
```

---

## MCP Priority Tiers

### Tier 1 - Essential (Always Available)

These MCPs should be configured for every SaaS project.

| MCP | Package | Primary Use |
|-----|---------|-------------|
| **supabase** | `npx @supabase/mcp-server` | Database, Auth, Storage, Realtime |
| **github** | `npx @modelcontextprotocol/server-github` | Repository management, PRs, Issues |
| **playwright** | `npx @anthropic-ai/mcp-server-playwright` | E2E testing, browser automation |
| **filesystem** | `npx @modelcontextprotocol/server-filesystem` | Local file operations |
| **memory** | `npx @modelcontextprotocol/server-memory` | Knowledge graph persistence |

### Tier 2 - High Priority

Add these based on project requirements.

| MCP | Package | When to Add |
|-----|---------|-------------|
| **stripe** | `npx @stripe/mcp --tools=all` | Adding payments |
| **vercel** | `npx vercel-mcp` | Vercel deployment |
| **sentry** | `npx sentry-mcp` | Production error tracking |
| **resend** | `npx resend-mcp` | Transactional email |
| **posthog** | `npx posthog-mcp` | Product analytics |

### Tier 3 - Domain-Specific

Add only when needed for specific features.

| MCP | Package | When to Add |
|-----|---------|-------------|
| **meilisearch** | `npx meilisearch-mcp` | Full-text search |
| **algolia** | `npx algolia-mcp` | Search-as-a-service |
| **figma** | `npx figma-mcp` | Design integration |
| **redis** | `npx mcp-server-redis` | Caching, rate limiting |
| **inngest** | Via Archon RAG | Background jobs |
| **crowdin** | `npx crowdin-mcp` | Translation management |

### Tier 4 - Specialized

For specific use cases or enterprise requirements.

| MCP | Package | When to Add |
|-----|---------|-------------|
| **gitguardian** | `npx gitguardian-mcp` | Security audit |
| **snyk** | `npx snyk-mcp` | Vulnerability scanning |
| **terraform** | `pip install tfmcp` | Infrastructure as code |
| **kubernetes** | `npx mcp-server-kubernetes` | Container orchestration |
| **datadog** | `npx datadog-mcp` | APM monitoring |

---

## MCP by Phase

### Phase 0: Discovery
```json
{
  "required": [],
  "recommended": ["perplexity"],
  "optional": []
}
```

### Phase 1: Planning
```json
{
  "required": [],
  "recommended": ["perplexity", "github"],
  "optional": []
}
```

### Phase 2: Project Setup
```json
{
  "required": ["github", "filesystem"],
  "recommended": ["vercel"],
  "optional": []
}
```

### Phase 3: Database Design
```json
{
  "required": ["supabase"],
  "recommended": ["prisma"],
  "optional": ["postgresql"]
}
```

### Phase 4: Authentication
```json
{
  "required": ["supabase"],
  "recommended": ["playwright"],
  "optional": []
}
```

### Phase 5: Core UI
```json
{
  "required": [],
  "recommended": ["figma"],
  "optional": []
}
```
*Note: shadcn uses CLI, not MCP*

### Phase 6: API Layer
```json
{
  "required": ["supabase"],
  "recommended": [],
  "optional": []
}
```

### Phase 7: State Management
```json
{
  "required": [],
  "recommended": [],
  "optional": []
}
```
*Note: State management is code-based, no MCPs needed*

### Phase 8: Core Features
```json
{
  "required": ["supabase", "github"],
  "recommended": ["playwright"],
  "optional": []
}
```

### Phase 9: File Handling
```json
{
  "required": ["supabase"],
  "recommended": [],
  "optional": ["cloudinary"]
}
```

### Phase 10: Search
```json
{
  "required": [],
  "recommended": ["meilisearch"],
  "optional": ["algolia", "elasticsearch"]
}
```

### Phase 11: Payments
```json
{
  "required": ["stripe"],
  "recommended": ["playwright"],
  "optional": ["sepa", "giropay", "klarna"]
}
```

### Phase 12: Email
```json
{
  "required": ["resend"],
  "recommended": [],
  "optional": ["sendgrid"]
}
```

### Phase 13: Notifications
```json
{
  "required": [],
  "recommended": ["onesignal"],
  "optional": ["firebase"]
}
```

### Phase 14: Realtime
```json
{
  "required": ["supabase"],
  "recommended": [],
  "optional": []
}
```

### Phase 15: Background Jobs
```json
{
  "required": [],
  "recommended": [],
  "optional": []
}
```
*Note: Inngest/Trigger.dev are code-based, use Archon RAG for docs*

### Phase 16: i18n
```json
{
  "required": [],
  "recommended": ["crowdin"],
  "optional": ["lokalise", "phrase"]
}
```

### Phase 17: GDPR Compliance
```json
{
  "required": [],
  "recommended": ["cookiebot"],
  "optional": ["onetrust", "gdpr-mcp"]
}
```

### Phase 18: Testing
```json
{
  "required": ["playwright"],
  "recommended": [],
  "optional": []
}
```

### Phase 19: Security
```json
{
  "required": [],
  "recommended": ["gitguardian", "snyk"],
  "optional": ["owasp-zap", "vault"]
}
```

### Phase 20: Performance
```json
{
  "required": [],
  "recommended": ["redis"],
  "optional": ["datadog", "grafana"]
}
```

### Phase 21: Analytics
```json
{
  "required": [],
  "recommended": ["posthog"],
  "optional": ["plausible", "ga4"]
}
```

### Phase 22: DevOps
```json
{
  "required": ["github"],
  "recommended": ["vercel"],
  "optional": ["docker", "terraform", "kubernetes"]
}
```

### Phase 23: Documentation
```json
{
  "required": [],
  "recommended": ["notion"],
  "optional": ["readme", "gitbook"]
}
```

### Phase 24: Launch
```json
{
  "required": ["vercel"],
  "recommended": ["sentry"],
  "optional": []
}
```

### Phase 25: Iteration
```json
{
  "required": ["github", "sentry"],
  "recommended": ["posthog"],
  "optional": []
}
```

---

## MCP Installation Reference

### Anthropic Official
```bash
npx @modelcontextprotocol/server-filesystem /path/to/allowed
npx @modelcontextprotocol/server-github
npx @modelcontextprotocol/server-memory
npx @modelcontextprotocol/server-postgres "postgresql://..."
npx @modelcontextprotocol/server-slack
```

### High-Traffic Production MCPs
```bash
npx @anthropic-ai/mcp-server-playwright
npx @supabase/mcp-server
npx @stripe/mcp --tools=all
```

### Database MCPs
```bash
npx @modelcontextprotocol/server-postgres "postgresql://..."
npx mcp-server-mysql
npx mcp-server-redis
pip install qdrant-mcp
npx pinecone-mcp
```

### Testing MCPs
```bash
npx @anthropic-ai/mcp-server-playwright
npx jest-mcp
npx cypress-mcp
```

### DevOps MCPs
```bash
npx vercel-mcp
npx railway-mcp
npx docker-mcp
npx mcp-server-kubernetes
pip install tfmcp
```

### Communication MCPs
```bash
npx resend-mcp
npx sendgrid-mcp
npx @modelcontextprotocol/server-slack
```

### Search & Analytics MCPs
```bash
npx meilisearch-mcp
npx algolia-mcp
npx posthog-mcp
pip install plausible-mcp
npx sentry-mcp
```

### Security MCPs
```bash
npx gitguardian-mcp
npx snyk-mcp
pip install zap-mcp
```

### Compliance MCPs
```bash
npx cookiebot-mcp
npx onetrust-mcp
pip install gdpr-mcp
```

### i18n MCPs
```bash
npx crowdin-mcp
npx lokalise-mcp
npx phrase-mcp
```

---

## Decision Examples

### Example 1: "I need to add user authentication"
```
Task: User authentication
Category: AUTHENTICATION
└── Using Supabase? Yes
    └── MCP: supabase
```

### Example 2: "I need to process payments"
```
Task: Payment processing
Category: PAYMENT
└── Gateway: Stripe
    └── MCP: stripe
```

### Example 3: "I need to test the login flow"
```
Task: Test login flow
Category: TESTING
└── Type: E2E/Browser
    └── MCP: playwright
```

### Example 4: "I need to deploy to production"
```
Task: Deploy to production
Category: DEPLOYMENT
└── Platform: Vercel
    └── MCP: vercel
```

### Example 5: "I need to send confirmation emails"
```
Task: Send emails
Category: COMMUNICATION
└── Type: Transactional email
    └── MCP: resend
```

### Example 6: "I need to implement search"
```
Task: Implement search
Category: SEARCH
└── Type: Full-text search
    └── MCP: meilisearch (primary)
    └── Fallback: algolia
```

---

## German Market MCPs

For projects targeting the German market:

| Requirement | MCP | Notes |
|-------------|-----|-------|
| GDPR/Cookie Consent | cookiebot, onetrust | Required for EU |
| SEPA Payments | Built into stripe | Enable SEPA in Stripe |
| Giropay | Built into stripe | Enable in Stripe |
| Tax Compliance | datev | Optional integration |
| Electronic Invoicing | xrechnung | B2B/B2G |

---

## MCP Configuration Template

```json
{
  "mcpServers": {
    "supabase": {
      "command": "npx",
      "args": ["@supabase/mcp-server"],
      "env": {
        "SUPABASE_URL": "${SUPABASE_URL}",
        "SUPABASE_SERVICE_KEY": "${SUPABASE_SERVICE_KEY}"
      }
    },
    "github": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "playwright": {
      "command": "npx",
      "args": ["@anthropic-ai/mcp-server-playwright"]
    },
    "stripe": {
      "command": "npx",
      "args": ["@stripe/mcp", "--tools=all"],
      "env": {
        "STRIPE_SECRET_KEY": "${STRIPE_SECRET_KEY}"
      }
    }
  }
}
```

---

*Router last updated: January 2026*
