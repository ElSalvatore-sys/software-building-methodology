# Phase 19: Deployment & CI/CD

**Production Deployment and Continuous Delivery**

---

## Overview

Set up production infrastructure, CI/CD pipelines, and deployment automation for reliable, repeatable releases.

---

## Prerequisites

- [ ] Phase 18 (Testing) completed
- [ ] All tests passing
- [ ] Vercel/hosting account ready
- [ ] Domain configured
- [ ] Environment variables documented

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 6, Section 6.1

**Key Principles:**
- "Deploy early, deploy often"
- "Infrastructure as code"
- "Zero-downtime deployments"
- "Rollback capability is essential"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Repository | github | - | `npx @modelcontextprotocol/server-github` |
| Testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |

---

## Step-by-Step Execution

### Step 1: Environment Configuration

```bash
# .env.example - Document all required environment variables
# Database
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# Auth
NEXTAUTH_SECRET=your-secret-key
NEXTAUTH_URL=https://yourapp.com

# Stripe
STRIPE_SECRET_KEY=sk_live_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRICE_ID_BASIC=price_...
STRIPE_PRICE_ID_PRO=price_...
STRIPE_PRICE_ID_ENTERPRISE=price_...

# Email
RESEND_API_KEY=re_...
EMAIL_FROM=noreply@yourapp.com

# Redis (Upstash)
UPSTASH_REDIS_URL=https://xxx.upstash.io
UPSTASH_REDIS_TOKEN=xxx

# Analytics
NEXT_PUBLIC_POSTHOG_KEY=phc_...
NEXT_PUBLIC_POSTHOG_HOST=https://app.posthog.com

# Security
CSRF_SECRET=your-csrf-secret

# Cron
CRON_SECRET=your-cron-secret
```

```typescript
// src/lib/env.ts - Environment validation
import { z } from 'zod'

const envSchema = z.object({
  // Required
  NEXT_PUBLIC_SUPABASE_URL: z.string().url(),
  NEXT_PUBLIC_SUPABASE_ANON_KEY: z.string().min(1),
  SUPABASE_SERVICE_ROLE_KEY: z.string().min(1),
  STRIPE_SECRET_KEY: z.string().startsWith('sk_'),
  STRIPE_WEBHOOK_SECRET: z.string().startsWith('whsec_'),
  RESEND_API_KEY: z.string().startsWith('re_'),

  // Optional with defaults
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
})

export function validateEnv() {
  const parsed = envSchema.safeParse(process.env)

  if (!parsed.success) {
    console.error('Invalid environment variables:')
    console.error(parsed.error.flatten().fieldErrors)
    throw new Error('Invalid environment variables')
  }

  return parsed.data
}

// Validate on startup
if (process.env.NODE_ENV === 'production') {
  validateEnv()
}
```

**Verification:**
- [ ] All env vars documented
- [ ] Validation working
- [ ] No secrets in code

---

### Step 2: Vercel Configuration

```json
// vercel.json
{
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "installCommand": "npm ci",
  "regions": ["fra1"],
  "crons": [
    {
      "path": "/api/cron/process-emails",
      "schedule": "*/5 * * * *"
    },
    {
      "path": "/api/cron/cleanup",
      "schedule": "0 3 * * *"
    }
  ],
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        { "key": "Cache-Control", "value": "no-store" }
      ]
    }
  ],
  "redirects": [
    {
      "source": "/home",
      "destination": "/",
      "permanent": true
    }
  ],
  "rewrites": [
    {
      "source": "/docs/:path*",
      "destination": "https://docs.yourapp.com/:path*"
    }
  ]
}
```

**Verification:**
- [ ] Vercel config created
- [ ] Crons configured
- [ ] Region selected (fra1 for Germany)

---

### Step 3: CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
  VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  test:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run test:unit -- --coverage
      - uses: codecov/codecov-action@v3

  e2e:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
        env:
          PLAYWRIGHT_BASE_URL: ${{ secrets.STAGING_URL }}
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/

  deploy-preview:
    runs-on: ubuntu-latest
    needs: [lint, test]
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - name: Install Vercel CLI
        run: npm install -g vercel
      - name: Pull Vercel Environment
        run: vercel pull --yes --environment=preview --token=${{ secrets.VERCEL_TOKEN }}
      - name: Build
        run: vercel build --token=${{ secrets.VERCEL_TOKEN }}
      - name: Deploy Preview
        id: deploy
        run: |
          url=$(vercel deploy --prebuilt --token=${{ secrets.VERCEL_TOKEN }})
          echo "url=$url" >> $GITHUB_OUTPUT
      - name: Comment PR
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '🚀 Preview deployed to: ${{ steps.deploy.outputs.url }}'
            })

  deploy-production:
    runs-on: ubuntu-latest
    needs: [lint, test, e2e]
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - name: Install Vercel CLI
        run: npm install -g vercel
      - name: Pull Vercel Environment
        run: vercel pull --yes --environment=production --token=${{ secrets.VERCEL_TOKEN }}
      - name: Build
        run: vercel build --prod --token=${{ secrets.VERCEL_TOKEN }}
      - name: Deploy Production
        run: vercel deploy --prebuilt --prod --token=${{ secrets.VERCEL_TOKEN }}

  migrate:
    runs-on: ubuntu-latest
    needs: deploy-production
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: supabase/setup-cli@v1
        with:
          version: latest
      - name: Run migrations
        run: supabase db push --linked
        env:
          SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
```

**Verification:**
- [ ] Lint job passing
- [ ] Test job passing
- [ ] E2E job passing
- [ ] Preview deployments working
- [ ] Production deployments working

---

### Step 4: Database Migrations Strategy

```typescript
// supabase/migrations/README.md
# Database Migrations

## Creating Migrations

```bash
# Create a new migration
supabase migration new <migration_name>

# Apply migrations locally
supabase db push

# Check migration status
supabase migration list
```

## Migration Guidelines

1. **Always test locally first**
   - Run migration on local DB
   - Verify with `supabase db diff`

2. **Make migrations reversible**
   - Include `DROP` statements in comments
   - Test rollback procedure

3. **Handle large tables carefully**
   - Use `CONCURRENTLY` for indexes
   - Consider batching data updates

4. **Update RLS policies atomically**
   - Drop and recreate in same migration
   - Test with different user roles

## Rollback Procedure

If a migration fails in production:

1. Create a new migration that reverses changes
2. Do NOT delete the original migration file
3. Document the issue and resolution
```

```bash
# scripts/db-backup.sh
#!/bin/bash
# Backup production database before migrations

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="backup_${DATE}.sql"

# Using Supabase CLI
supabase db dump -f "$BACKUP_FILE" --linked

# Upload to storage
aws s3 cp "$BACKUP_FILE" "s3://backups/database/$BACKUP_FILE"

echo "Backup created: $BACKUP_FILE"
```

**Verification:**
- [ ] Migration workflow documented
- [ ] Backup script working
- [ ] Rollback procedure tested

---

### Step 5: Monitoring & Alerts

```typescript
// src/lib/monitoring.ts
import * as Sentry from '@sentry/nextjs'

export function initMonitoring() {
  if (process.env.NODE_ENV === 'production') {
    Sentry.init({
      dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
      tracesSampleRate: 0.1,
      profilesSampleRate: 0.1,
      environment: process.env.VERCEL_ENV || 'production',
      release: process.env.VERCEL_GIT_COMMIT_SHA,
    })
  }
}

export function captureException(error: Error, context?: Record<string, unknown>) {
  console.error(error)

  if (process.env.NODE_ENV === 'production') {
    Sentry.captureException(error, {
      extra: context,
    })
  }
}

export function captureMessage(message: string, level: 'info' | 'warning' | 'error' = 'info') {
  if (process.env.NODE_ENV === 'production') {
    Sentry.captureMessage(message, level)
  }
}
```

```yaml
# .github/workflows/notify.yml
name: Deployment Notifications

on:
  deployment_status:

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Notify Slack on Success
        if: ${{ github.event.deployment_status.state == 'success' }}
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "✅ Deployment successful!",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "*Deployment Successful* ✅\n*Environment:* ${{ github.event.deployment_status.environment }}\n*URL:* ${{ github.event.deployment_status.target_url }}"
                  }
                }
              ]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}

      - name: Notify Slack on Failure
        if: ${{ github.event.deployment_status.state == 'failure' }}
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "❌ Deployment failed!",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "*Deployment Failed* ❌\n*Environment:* ${{ github.event.deployment_status.environment }}\n*Check logs:* <${{ github.server_url }}/${{ github.repository }}/actions|View Actions>"
                  }
                }
              ]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

**Verification:**
- [ ] Sentry configured
- [ ] Deployment notifications working
- [ ] Error alerts set up

---

### Step 6: Production Checklist

```markdown
## Pre-Deployment Checklist

### Environment
- [ ] All environment variables set in Vercel
- [ ] Production Supabase project configured
- [ ] Production Stripe account (live keys)
- [ ] Domain configured with SSL
- [ ] Email domain verified

### Security
- [ ] Security headers configured
- [ ] Rate limiting enabled
- [ ] CORS properly configured
- [ ] Secrets rotated from development
- [ ] RLS policies verified

### Performance
- [ ] Build optimization enabled
- [ ] Images optimized
- [ ] Caching configured
- [ ] CDN enabled

### Monitoring
- [ ] Error tracking (Sentry) configured
- [ ] Analytics tracking enabled
- [ ] Uptime monitoring set up
- [ ] Log aggregation configured

### Backup & Recovery
- [ ] Database backups automated
- [ ] Backup restoration tested
- [ ] Disaster recovery plan documented

### Legal & Compliance
- [ ] Privacy policy published
- [ ] Terms of service published
- [ ] Cookie consent implemented
- [ ] GDPR compliance verified (for EU)
```

**Verification:**
- [ ] Checklist completed
- [ ] All items verified
- [ ] Documentation updated

---

## Quality Gates

### Must Pass Before Production

- [ ] All tests passing
- [ ] No security vulnerabilities
- [ ] Performance targets met
- [ ] Monitoring configured
- [ ] Backup strategy in place

### Deployment Metrics

| Metric | Target |
|--------|--------|
| Deploy frequency | Daily capability |
| Lead time | < 1 hour |
| Rollback time | < 5 minutes |
| Deployment success rate | > 99% |

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Build fails | Missing env vars | Check Vercel env settings |
| Migration fails | Schema conflict | Test locally first |
| SSL error | DNS not propagated | Wait or check DNS settings |
| 500 errors | Runtime error | Check Sentry logs |

---

## Files Created/Modified

- `.env.example` - Environment documentation
- `vercel.json` - Vercel configuration
- `.github/workflows/deploy.yml` - CI/CD pipeline
- `src/lib/env.ts` - Environment validation
- `src/lib/monitoring.ts` - Error tracking

---

## Next Phase

→ [Phase 20: Monitoring](./phase-20-monitoring.md)

---

*Phase 19 establishes reliable deployment infrastructure.*
