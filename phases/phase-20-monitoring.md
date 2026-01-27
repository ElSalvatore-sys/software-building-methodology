# Phase 20: Monitoring & Observability

**Logging, Metrics, Alerts, and Incident Response**

---

## Overview

Implement comprehensive monitoring to detect issues before users do, understand system health, and enable rapid incident response.

---

## Prerequisites

- [ ] Phase 19 (Deployment) completed
- [ ] Production environment running
- [ ] Monitoring service accounts
- [ ] Alert channels configured

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 6, Section 6.2

**Key Principles:**
- "You can't improve what you don't measure"
- "Alert on symptoms, not causes"
- "Logs are for debugging, metrics are for monitoring"
- "Every alert should be actionable"

---

## Step-by-Step Execution

### Step 1: Structured Logging

```typescript
// src/lib/logger.ts
import pino from 'pino'

const isDevelopment = process.env.NODE_ENV === 'development'

export const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  transport: isDevelopment
    ? { target: 'pino-pretty', options: { colorize: true } }
    : undefined,
  base: {
    env: process.env.NODE_ENV,
    version: process.env.VERCEL_GIT_COMMIT_SHA?.slice(0, 7),
  },
  redact: ['password', 'token', 'secret', 'authorization'],
})

// Create child loggers for different contexts
export function createLogger(context: string) {
  return logger.child({ context })
}

// Request logging middleware
export function logRequest(req: Request, res: Response, duration: number) {
  const url = new URL(req.url)

  logger.info({
    method: req.method,
    path: url.pathname,
    status: res.status,
    duration,
    userAgent: req.headers.get('user-agent'),
    ip: req.headers.get('x-forwarded-for'),
  }, `${req.method} ${url.pathname}`)
}

// Error logging with context
export function logError(error: Error, context?: Record<string, unknown>) {
  logger.error({
    error: {
      name: error.name,
      message: error.message,
      stack: error.stack,
    },
    ...context,
  }, error.message)
}

// Business event logging
export function logEvent(event: string, data?: Record<string, unknown>) {
  logger.info({ event, ...data }, event)
}
```

**Verification:**
- [ ] Logger configured
- [ ] Sensitive data redacted
- [ ] Request logging working

---

### Step 2: Application Metrics

```typescript
// src/lib/metrics.ts
import { Counter, Histogram, Gauge, register } from 'prom-client'

// Initialize default metrics
import { collectDefaultMetrics } from 'prom-client'
collectDefaultMetrics({ prefix: 'app_' })

// Custom metrics
export const httpRequestDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 2, 5],
})

export const httpRequestTotal = new Counter({
  name: 'http_requests_total',
  help: 'Total number of HTTP requests',
  labelNames: ['method', 'route', 'status'],
})

export const activeConnections = new Gauge({
  name: 'active_connections',
  help: 'Number of active connections',
})

export const databaseQueryDuration = new Histogram({
  name: 'database_query_duration_seconds',
  help: 'Duration of database queries in seconds',
  labelNames: ['operation', 'table'],
  buckets: [0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1],
})

// Business metrics
export const userSignups = new Counter({
  name: 'user_signups_total',
  help: 'Total number of user signups',
  labelNames: ['source'],
})

export const subscriptionChanges = new Counter({
  name: 'subscription_changes_total',
  help: 'Total number of subscription changes',
  labelNames: ['type', 'plan'],
})

export const taskCreations = new Counter({
  name: 'task_creations_total',
  help: 'Total number of tasks created',
})

// Export metrics endpoint
export async function getMetrics() {
  return register.metrics()
}
```

```typescript
// src/app/api/metrics/route.ts
import { NextResponse } from 'next/server'
import { getMetrics } from '@/lib/metrics'

export async function GET(req: Request) {
  // Protect metrics endpoint
  const authHeader = req.headers.get('authorization')
  if (authHeader !== `Bearer ${process.env.METRICS_SECRET}`) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  const metrics = await getMetrics()

  return new NextResponse(metrics, {
    headers: { 'Content-Type': 'text/plain' },
  })
}
```

**Verification:**
- [ ] Prometheus metrics exposed
- [ ] Custom metrics tracking
- [ ] Metrics endpoint protected

---

### Step 3: Health Checks

```typescript
// src/app/api/health/route.ts
import { NextResponse } from 'next/server'
import { supabase } from '@/lib/supabase'
import { Redis } from '@upstash/redis'

interface HealthCheck {
  status: 'healthy' | 'degraded' | 'unhealthy'
  checks: {
    name: string
    status: 'pass' | 'fail'
    duration: number
    message?: string
  }[]
  version: string
  timestamp: string
}

export async function GET() {
  const checks: HealthCheck['checks'] = []
  let overallStatus: HealthCheck['status'] = 'healthy'

  // Database check
  const dbStart = Date.now()
  try {
    await supabase.from('profiles').select('id').limit(1)
    checks.push({
      name: 'database',
      status: 'pass',
      duration: Date.now() - dbStart,
    })
  } catch (error) {
    checks.push({
      name: 'database',
      status: 'fail',
      duration: Date.now() - dbStart,
      message: String(error),
    })
    overallStatus = 'unhealthy'
  }

  // Redis check
  const redisStart = Date.now()
  try {
    const redis = new Redis({
      url: process.env.UPSTASH_REDIS_URL!,
      token: process.env.UPSTASH_REDIS_TOKEN!,
    })
    await redis.ping()
    checks.push({
      name: 'redis',
      status: 'pass',
      duration: Date.now() - redisStart,
    })
  } catch (error) {
    checks.push({
      name: 'redis',
      status: 'fail',
      duration: Date.now() - redisStart,
      message: String(error),
    })
    if (overallStatus === 'healthy') overallStatus = 'degraded'
  }

  // External services check (Stripe)
  const stripeStart = Date.now()
  try {
    const res = await fetch('https://api.stripe.com/healthcheck', {
      signal: AbortSignal.timeout(5000),
    })
    checks.push({
      name: 'stripe',
      status: res.ok ? 'pass' : 'fail',
      duration: Date.now() - stripeStart,
    })
  } catch (error) {
    checks.push({
      name: 'stripe',
      status: 'fail',
      duration: Date.now() - stripeStart,
      message: 'Timeout or connection error',
    })
  }

  const health: HealthCheck = {
    status: overallStatus,
    checks,
    version: process.env.VERCEL_GIT_COMMIT_SHA?.slice(0, 7) || 'unknown',
    timestamp: new Date().toISOString(),
  }

  return NextResponse.json(health, {
    status: overallStatus === 'unhealthy' ? 503 : 200,
  })
}
```

**Verification:**
- [ ] Health endpoint working
- [ ] All dependencies checked
- [ ] Appropriate status codes

---

### Step 4: Error Tracking with Sentry

```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs'

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
  integrations: [
    Sentry.replayIntegration({
      maskAllText: true,
      blockAllMedia: true,
    }),
  ],
})
```

```typescript
// sentry.server.config.ts
import * as Sentry from '@sentry/nextjs'

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 0.1,
  profilesSampleRate: 0.1,
})
```

```typescript
// src/lib/error-boundary.tsx
'use client'

import { Component, type ReactNode } from 'react'
import * as Sentry from '@sentry/nextjs'
import { Button } from '@/components/ui/button'

interface Props {
  children: ReactNode
  fallback?: ReactNode
}

interface State {
  hasError: boolean
  eventId: string | null
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props)
    this.state = { hasError: false, eventId: null }
  }

  static getDerivedStateFromError() {
    return { hasError: true }
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    Sentry.withScope((scope) => {
      scope.setExtras({ componentStack: errorInfo.componentStack })
      const eventId = Sentry.captureException(error)
      this.setState({ eventId })
    })
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback || (
          <div className="flex flex-col items-center justify-center min-h-screen p-4">
            <h1 className="text-2xl font-bold mb-4">Something went wrong</h1>
            <p className="text-muted-foreground mb-4">
              We've been notified and are working on a fix.
            </p>
            <div className="flex gap-4">
              <Button onClick={() => window.location.reload()}>
                Refresh Page
              </Button>
              <Button
                variant="outline"
                onClick={() =>
                  Sentry.showReportDialog({ eventId: this.state.eventId || undefined })
                }
              >
                Report Feedback
              </Button>
            </div>
          </div>
        )
      )
    }

    return this.props.children
  }
}
```

**Verification:**
- [ ] Sentry capturing errors
- [ ] Session replay working
- [ ] User feedback enabled

---

### Step 5: Alerting Configuration

```typescript
// src/lib/alerts.ts
import { createLogger } from './logger'

const logger = createLogger('alerts')

interface Alert {
  severity: 'info' | 'warning' | 'error' | 'critical'
  title: string
  description: string
  source: string
  metadata?: Record<string, unknown>
}

// Alert thresholds
const THRESHOLDS = {
  errorRate: 0.05, // 5% error rate
  p99Latency: 2000, // 2 seconds
  databaseConnections: 80, // 80% capacity
  memoryUsage: 0.9, // 90% usage
}

export async function sendAlert(alert: Alert) {
  logger.warn(alert, `Alert: ${alert.title}`)

  // Send to Slack
  if (process.env.SLACK_WEBHOOK_URL) {
    await fetch(process.env.SLACK_WEBHOOK_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        blocks: [
          {
            type: 'header',
            text: {
              type: 'plain_text',
              text: `${severityEmoji(alert.severity)} ${alert.title}`,
            },
          },
          {
            type: 'section',
            text: {
              type: 'mrkdwn',
              text: alert.description,
            },
          },
          {
            type: 'context',
            elements: [
              {
                type: 'mrkdwn',
                text: `*Source:* ${alert.source} | *Severity:* ${alert.severity}`,
              },
            ],
          },
        ],
      }),
    })
  }

  // Send to PagerDuty for critical alerts
  if (alert.severity === 'critical' && process.env.PAGERDUTY_KEY) {
    await fetch('https://events.pagerduty.com/v2/enqueue', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        routing_key: process.env.PAGERDUTY_KEY,
        event_action: 'trigger',
        payload: {
          summary: alert.title,
          source: alert.source,
          severity: 'critical',
          custom_details: alert.metadata,
        },
      }),
    })
  }
}

function severityEmoji(severity: Alert['severity']): string {
  switch (severity) {
    case 'critical': return '🚨'
    case 'error': return '❌'
    case 'warning': return '⚠️'
    default: return 'ℹ️'
  }
}

// Automated checks
export function checkErrorRate(rate: number) {
  if (rate > THRESHOLDS.errorRate) {
    sendAlert({
      severity: rate > 0.1 ? 'critical' : 'error',
      title: 'High Error Rate',
      description: `Error rate is ${(rate * 100).toFixed(1)}% (threshold: ${THRESHOLDS.errorRate * 100}%)`,
      source: 'monitoring',
    })
  }
}

export function checkLatency(p99: number) {
  if (p99 > THRESHOLDS.p99Latency) {
    sendAlert({
      severity: p99 > 5000 ? 'critical' : 'warning',
      title: 'High Latency',
      description: `P99 latency is ${p99}ms (threshold: ${THRESHOLDS.p99Latency}ms)`,
      source: 'monitoring',
    })
  }
}
```

**Verification:**
- [ ] Slack alerts working
- [ ] Critical alerts to PagerDuty
- [ ] Thresholds configured

---

### Step 6: Dashboard Setup

```typescript
// Example Grafana dashboard JSON
{
  "dashboard": {
    "title": "SaaS Application Metrics",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{method}} {{route}}"
          }
        ]
      },
      {
        "title": "Response Time (p99)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))",
            "legendFormat": "p99"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "singlestat",
        "targets": [
          {
            "expr": "sum(rate(http_requests_total{status=~\"5..\"}[5m])) / sum(rate(http_requests_total[5m]))"
          }
        ],
        "thresholds": "0.01,0.05",
        "colors": ["green", "yellow", "red"]
      },
      {
        "title": "Active Users",
        "type": "graph",
        "targets": [
          {
            "expr": "active_connections"
          }
        ]
      },
      {
        "title": "Database Query Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(database_query_duration_seconds_bucket[5m]))",
            "legendFormat": "{{operation}} {{table}}"
          }
        ]
      }
    ]
  }
}
```

**Verification:**
- [ ] Dashboard created
- [ ] Key metrics visualized
- [ ] Alerts linked to dashboards

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Logging implemented
- [ ] Metrics exposed
- [ ] Health checks working
- [ ] Error tracking active
- [ ] Alerts configured
- [ ] Dashboard created

### Key Metrics to Monitor

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| Uptime | 99.9% | < 99.5% |
| Error Rate | < 1% | > 5% |
| P99 Latency | < 500ms | > 2000ms |
| Apdex Score | > 0.9 | < 0.7 |

---

## Files Created/Modified

- `src/lib/logger.ts` - Structured logging
- `src/lib/metrics.ts` - Prometheus metrics
- `src/app/api/health/route.ts` - Health checks
- `src/lib/alerts.ts` - Alert system
- `sentry.*.config.ts` - Error tracking

---

## Next Phase

→ [Phase 21: Documentation](./phase-21-documentation.md)

---

*Phase 20 ensures visibility into your SaaS operations.*
