# Phase 14: Analytics & Metrics

**User Analytics, Product Metrics, and Dashboards**

---

## Overview

Implement analytics to understand user behavior, track key metrics, and make data-driven decisions. Includes event tracking, funnel analysis, and admin dashboards.

---

## Prerequisites

- [ ] Phase 13 (Notifications) completed
- [ ] Analytics service account (PostHog/Mixpanel/Amplitude)
- [ ] Key metrics defined
- [ ] Core features functional for tracking

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 5, Section 5.1

**Key Principles:**
- "Track actions, not pages"
- "Define your north star metric"
- "Privacy-first analytics"
- "Real-time where it matters, batch where it doesn't"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database | supabase | - | `npx @supabase/mcp-server` |
| Dashboard UI | - | - | - |
| Research | perplexity | - | `npx @anthropic-ai/mcp-server-perplexity` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| PostHog integration | "PostHog React analytics" | posthog_source |
| Product metrics | "SaaS metrics analytics" | saas_metrics_source |
| Privacy compliance | "GDPR analytics tracking" | e2c23ac5-8649-4a4f-a492-f4549c50ab6d |

---

## Step-by-Step Execution

### Step 1: Analytics Provider Setup

**1.1: Install PostHog (Self-Hostable, Privacy-Friendly)**

```bash
npm install posthog-js
```

**1.2: Environment Variables**

```bash
# .env.local
NEXT_PUBLIC_POSTHOG_KEY=phc_...
NEXT_PUBLIC_POSTHOG_HOST=https://app.posthog.com
```

**1.3: Analytics Client Configuration**

```typescript
// src/lib/analytics.ts
import posthog from 'posthog-js'

const POSTHOG_KEY = process.env.NEXT_PUBLIC_POSTHOG_KEY
const POSTHOG_HOST = process.env.NEXT_PUBLIC_POSTHOG_HOST

let initialized = false

export function initAnalytics() {
  if (typeof window === 'undefined' || initialized || !POSTHOG_KEY) return

  posthog.init(POSTHOG_KEY, {
    api_host: POSTHOG_HOST,
    capture_pageview: false, // We'll do this manually
    capture_pageleave: true,
    persistence: 'localStorage',
    autocapture: false, // Explicit tracking only
    disable_session_recording: false,
    mask_all_text: false,
    mask_all_element_attributes: false,
  })

  initialized = true
}

export function identifyUser(userId: string, properties?: Record<string, unknown>) {
  if (!initialized) return
  posthog.identify(userId, properties)
}

export function resetUser() {
  if (!initialized) return
  posthog.reset()
}

export function trackEvent(event: string, properties?: Record<string, unknown>) {
  if (!initialized) return
  posthog.capture(event, properties)
}

export function trackPageView(path: string, properties?: Record<string, unknown>) {
  if (!initialized) return
  posthog.capture('$pageview', { $current_url: path, ...properties })
}

export function setUserProperties(properties: Record<string, unknown>) {
  if (!initialized) return
  posthog.people.set(properties)
}

export function trackFeatureUsage(feature: string, properties?: Record<string, unknown>) {
  trackEvent('feature_used', { feature, ...properties })
}

// Feature flags
export function isFeatureEnabled(flag: string): boolean {
  if (!initialized) return false
  return posthog.isFeatureEnabled(flag) ?? false
}

export function getFeatureFlagValue(flag: string): string | boolean | undefined {
  if (!initialized) return undefined
  return posthog.getFeatureFlag(flag)
}

export { posthog }
```

**Verification:**
- [ ] PostHog installed
- [ ] Environment variables set
- [ ] Analytics client created

---

### Step 2: Analytics Provider Component

```typescript
// src/components/providers/analytics-provider.tsx
'use client'

import { useEffect } from 'react'
import { usePathname, useSearchParams } from 'next/navigation'
import { initAnalytics, trackPageView, identifyUser, resetUser } from '@/lib/analytics'
import { useAuth } from '@/hooks/use-auth'

export function AnalyticsProvider({ children }: { children: React.ReactNode }) {
  const pathname = usePathname()
  const searchParams = useSearchParams()
  const { user } = useAuth()

  // Initialize analytics on mount
  useEffect(() => {
    initAnalytics()
  }, [])

  // Track page views
  useEffect(() => {
    const url = pathname + (searchParams?.toString() ? `?${searchParams.toString()}` : '')
    trackPageView(url)
  }, [pathname, searchParams])

  // Identify user when auth changes
  useEffect(() => {
    if (user) {
      identifyUser(user.id, {
        email: user.email,
        created_at: user.created_at,
      })
    } else {
      resetUser()
    }
  }, [user])

  return <>{children}</>
}
```

```typescript
// src/app/layout.tsx - Add provider
import { AnalyticsProvider } from '@/components/providers/analytics-provider'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <AnalyticsProvider>
          {children}
        </AnalyticsProvider>
      </body>
    </html>
  )
}
```

**Verification:**
- [ ] Provider added to layout
- [ ] Page views tracking
- [ ] User identification working

---

### Step 3: Event Tracking Patterns

```typescript
// src/lib/analytics-events.ts
import { trackEvent, trackFeatureUsage } from './analytics'

// Define all trackable events with types
export const AnalyticsEvents = {
  // Auth events
  signUp: (method: 'email' | 'google' | 'github') =>
    trackEvent('user_signed_up', { method }),

  signIn: (method: 'email' | 'google' | 'github') =>
    trackEvent('user_signed_in', { method }),

  signOut: () =>
    trackEvent('user_signed_out'),

  // Onboarding events
  onboardingStarted: () =>
    trackEvent('onboarding_started'),

  onboardingStepCompleted: (step: number, stepName: string) =>
    trackEvent('onboarding_step_completed', { step, step_name: stepName }),

  onboardingCompleted: (totalTime: number) =>
    trackEvent('onboarding_completed', { total_time_seconds: totalTime }),

  // Workspace events
  workspaceCreated: (workspaceId: string) =>
    trackEvent('workspace_created', { workspace_id: workspaceId }),

  workspaceInviteSent: (workspaceId: string, inviteCount: number) =>
    trackEvent('workspace_invite_sent', { workspace_id: workspaceId, invite_count: inviteCount }),

  // Task events
  taskCreated: (workspaceId: string, hasDescription: boolean, hasDueDate: boolean) =>
    trackEvent('task_created', { workspace_id: workspaceId, has_description: hasDescription, has_due_date: hasDueDate }),

  taskCompleted: (workspaceId: string, timeToComplete: number) =>
    trackEvent('task_completed', { workspace_id: workspaceId, time_to_complete_hours: timeToComplete }),

  taskDeleted: (workspaceId: string) =>
    trackEvent('task_deleted', { workspace_id: workspaceId }),

  // Search events
  searchPerformed: (query: string, resultCount: number) =>
    trackEvent('search_performed', { query_length: query.length, result_count: resultCount }),

  searchResultClicked: (resultType: string, position: number) =>
    trackEvent('search_result_clicked', { result_type: resultType, position }),

  // Billing events
  pricingViewed: (source: string) =>
    trackEvent('pricing_viewed', { source }),

  checkoutStarted: (plan: string, price: number) =>
    trackEvent('checkout_started', { plan, price }),

  subscriptionCreated: (plan: string, price: number) =>
    trackEvent('subscription_created', { plan, price }),

  subscriptionCanceled: (plan: string, reason?: string) =>
    trackEvent('subscription_canceled', { plan, reason }),

  // Feature usage
  featureUsed: (feature: string, context?: Record<string, unknown>) =>
    trackFeatureUsage(feature, context),

  // Error events
  errorOccurred: (error: string, context?: Record<string, unknown>) =>
    trackEvent('error_occurred', { error, ...context }),
}
```

**Usage Example:**

```typescript
// In your components
import { AnalyticsEvents } from '@/lib/analytics-events'

function TaskForm() {
  const onSubmit = async (data) => {
    await createTask(data)
    AnalyticsEvents.taskCreated(
      workspaceId,
      !!data.description,
      !!data.dueDate
    )
  }
}
```

**Verification:**
- [ ] Events defined
- [ ] Tracking consistent
- [ ] Properties standardized

---

### Step 4: Internal Analytics Database

```sql
-- supabase/migrations/xxx_analytics.sql

-- Page views (aggregated, not raw)
CREATE TABLE public.analytics_page_views (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  date DATE NOT NULL,
  path TEXT NOT NULL,
  view_count INTEGER DEFAULT 0,
  unique_users INTEGER DEFAULT 0,
  avg_time_on_page INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(date, path)
);

-- Feature usage metrics
CREATE TABLE public.analytics_feature_usage (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  date DATE NOT NULL,
  feature TEXT NOT NULL,
  usage_count INTEGER DEFAULT 0,
  unique_users INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(date, feature)
);

-- User activity summary (for admin dashboard)
CREATE TABLE public.analytics_user_activity (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  date DATE NOT NULL,
  tasks_created INTEGER DEFAULT 0,
  tasks_completed INTEGER DEFAULT 0,
  searches INTEGER DEFAULT 0,
  files_uploaded INTEGER DEFAULT 0,
  session_count INTEGER DEFAULT 0,
  total_session_duration INTEGER DEFAULT 0,
  UNIQUE(user_id, date)
);

-- Workspace metrics
CREATE TABLE public.analytics_workspace_metrics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
  date DATE NOT NULL,
  member_count INTEGER DEFAULT 0,
  task_count INTEGER DEFAULT 0,
  completed_task_count INTEGER DEFAULT 0,
  file_count INTEGER DEFAULT 0,
  storage_used_bytes BIGINT DEFAULT 0,
  UNIQUE(workspace_id, date)
);

-- Funnel tracking
CREATE TABLE public.analytics_funnels (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  funnel_name TEXT NOT NULL,
  step_number INTEGER NOT NULL,
  step_name TEXT NOT NULL,
  date DATE NOT NULL,
  entered_count INTEGER DEFAULT 0,
  completed_count INTEGER DEFAULT 0,
  UNIQUE(funnel_name, step_number, date)
);

-- Indexes
CREATE INDEX idx_analytics_page_views_date ON public.analytics_page_views(date);
CREATE INDEX idx_analytics_feature_usage_date ON public.analytics_feature_usage(date);
CREATE INDEX idx_analytics_user_activity_user ON public.analytics_user_activity(user_id);
CREATE INDEX idx_analytics_user_activity_date ON public.analytics_user_activity(date);
CREATE INDEX idx_analytics_workspace_metrics_workspace ON public.analytics_workspace_metrics(workspace_id);

-- RLS (admin only)
ALTER TABLE public.analytics_page_views ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.analytics_feature_usage ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.analytics_user_activity ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.analytics_workspace_metrics ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.analytics_funnels ENABLE ROW LEVEL SECURITY;

-- Only service role can write analytics
-- Admin users can read (implement admin check function)
```

**Verification:**
- [ ] Analytics tables created
- [ ] Indexes added
- [ ] RLS configured

---

### Step 5: Analytics Service

```typescript
// src/services/analytics.ts
import { supabaseAdmin } from '@/lib/supabase'
import { format, subDays, startOfDay, endOfDay } from 'date-fns'

export interface DashboardMetrics {
  users: {
    total: number
    new: number
    active: number
    trend: number
  }
  revenue: {
    mrr: number
    trend: number
  }
  tasks: {
    created: number
    completed: number
    completionRate: number
  }
  engagement: {
    dau: number
    wau: number
    mau: number
    dauWauRatio: number
  }
}

export interface TimeSeriesData {
  date: string
  value: number
}

export class AnalyticsService {
  /**
   * Get dashboard overview metrics
   */
  static async getDashboardMetrics(days = 30): Promise<DashboardMetrics> {
    const endDate = new Date()
    const startDate = subDays(endDate, days)
    const prevStartDate = subDays(startDate, days)

    // Get user metrics
    const [totalUsers, newUsers, prevNewUsers, activeUsers] = await Promise.all([
      this.getTotalUsers(),
      this.getNewUsers(startDate, endDate),
      this.getNewUsers(prevStartDate, startDate),
      this.getActiveUsers(startDate, endDate),
    ])

    // Get task metrics
    const [tasksCreated, tasksCompleted] = await Promise.all([
      this.getTasksCreated(startDate, endDate),
      this.getTasksCompleted(startDate, endDate),
    ])

    // Get engagement metrics
    const [dau, wau, mau] = await Promise.all([
      this.getActiveUsers(subDays(endDate, 1), endDate),
      this.getActiveUsers(subDays(endDate, 7), endDate),
      this.getActiveUsers(subDays(endDate, 30), endDate),
    ])

    // Get MRR from subscriptions
    const mrr = await this.getMRR()
    const prevMrr = await this.getMRR(subDays(endDate, 30))

    return {
      users: {
        total: totalUsers,
        new: newUsers,
        active: activeUsers,
        trend: prevNewUsers > 0 ? ((newUsers - prevNewUsers) / prevNewUsers) * 100 : 0,
      },
      revenue: {
        mrr,
        trend: prevMrr > 0 ? ((mrr - prevMrr) / prevMrr) * 100 : 0,
      },
      tasks: {
        created: tasksCreated,
        completed: tasksCompleted,
        completionRate: tasksCreated > 0 ? (tasksCompleted / tasksCreated) * 100 : 0,
      },
      engagement: {
        dau,
        wau,
        mau,
        dauWauRatio: wau > 0 ? (dau / wau) * 100 : 0,
      },
    }
  }

  /**
   * Get time series data for charts
   */
  static async getTimeSeries(
    metric: 'users' | 'tasks' | 'revenue',
    days = 30
  ): Promise<TimeSeriesData[]> {
    const endDate = new Date()
    const startDate = subDays(endDate, days)

    switch (metric) {
      case 'users':
        return this.getUserTimeSeries(startDate, endDate)
      case 'tasks':
        return this.getTaskTimeSeries(startDate, endDate)
      case 'revenue':
        return this.getRevenueTimeSeries(startDate, endDate)
      default:
        return []
    }
  }

  /**
   * Get total user count
   */
  private static async getTotalUsers(): Promise<number> {
    const { count } = await supabaseAdmin
      .from('profiles')
      .select('*', { count: 'exact', head: true })

    return count || 0
  }

  /**
   * Get new users in date range
   */
  private static async getNewUsers(start: Date, end: Date): Promise<number> {
    const { count } = await supabaseAdmin
      .from('profiles')
      .select('*', { count: 'exact', head: true })
      .gte('created_at', start.toISOString())
      .lt('created_at', end.toISOString())

    return count || 0
  }

  /**
   * Get active users (users with activity in date range)
   */
  private static async getActiveUsers(start: Date, end: Date): Promise<number> {
    const { count } = await supabaseAdmin
      .from('analytics_user_activity')
      .select('user_id', { count: 'exact', head: true })
      .gte('date', format(start, 'yyyy-MM-dd'))
      .lte('date', format(end, 'yyyy-MM-dd'))

    return count || 0
  }

  /**
   * Get tasks created in date range
   */
  private static async getTasksCreated(start: Date, end: Date): Promise<number> {
    const { count } = await supabaseAdmin
      .from('tasks')
      .select('*', { count: 'exact', head: true })
      .gte('created_at', start.toISOString())
      .lt('created_at', end.toISOString())

    return count || 0
  }

  /**
   * Get tasks completed in date range
   */
  private static async getTasksCompleted(start: Date, end: Date): Promise<number> {
    const { count } = await supabaseAdmin
      .from('tasks')
      .select('*', { count: 'exact', head: true })
      .eq('status', 'done')
      .gte('completed_at', start.toISOString())
      .lt('completed_at', end.toISOString())

    return count || 0
  }

  /**
   * Get Monthly Recurring Revenue
   */
  private static async getMRR(asOf?: Date): Promise<number> {
    const query = supabaseAdmin
      .from('subscriptions')
      .select('stripe_price_id')
      .eq('status', 'active')

    if (asOf) {
      query.lte('created_at', asOf.toISOString())
    }

    const { data } = await query

    // Map price IDs to MRR values (you'd have this mapping configured)
    const priceToMRR: Record<string, number> = {
      [process.env.STRIPE_PRICE_ID_BASIC!]: 9,
      [process.env.STRIPE_PRICE_ID_PRO!]: 29,
      [process.env.STRIPE_PRICE_ID_ENTERPRISE!]: 99,
    }

    return (data || []).reduce((sum, sub) => {
      return sum + (priceToMRR[sub.stripe_price_id] || 0)
    }, 0)
  }

  /**
   * Get user signup time series
   */
  private static async getUserTimeSeries(start: Date, end: Date): Promise<TimeSeriesData[]> {
    const { data } = await supabaseAdmin.rpc('get_user_signups_by_day', {
      start_date: start.toISOString(),
      end_date: end.toISOString(),
    })

    return (data || []).map((d: any) => ({
      date: d.date,
      value: d.count,
    }))
  }

  /**
   * Get task creation time series
   */
  private static async getTaskTimeSeries(start: Date, end: Date): Promise<TimeSeriesData[]> {
    const { data } = await supabaseAdmin.rpc('get_tasks_by_day', {
      start_date: start.toISOString(),
      end_date: end.toISOString(),
    })

    return (data || []).map((d: any) => ({
      date: d.date,
      value: d.count,
    }))
  }

  /**
   * Get revenue time series
   */
  private static async getRevenueTimeSeries(start: Date, end: Date): Promise<TimeSeriesData[]> {
    const { data } = await supabaseAdmin
      .from('invoices')
      .select('created_at, amount_paid')
      .eq('status', 'paid')
      .gte('created_at', start.toISOString())
      .lt('created_at', end.toISOString())
      .order('created_at', { ascending: true })

    // Group by day
    const byDay = new Map<string, number>()
    for (const invoice of data || []) {
      const date = format(new Date(invoice.created_at), 'yyyy-MM-dd')
      byDay.set(date, (byDay.get(date) || 0) + invoice.amount_paid / 100)
    }

    return Array.from(byDay.entries()).map(([date, value]) => ({ date, value }))
  }
}
```

**Verification:**
- [ ] Analytics service created
- [ ] Dashboard metrics working
- [ ] Time series data available

---

### Step 6: Admin Analytics Dashboard

```typescript
// src/app/(admin)/admin/analytics/page.tsx
import { Suspense } from 'react'
import { AnalyticsDashboard } from '@/components/features/admin/analytics-dashboard'

export default function AdminAnalyticsPage() {
  return (
    <div className="container py-8">
      <h1 className="text-2xl font-bold mb-6">Analytics Dashboard</h1>
      <Suspense fallback={<div>Loading analytics...</div>}>
        <AnalyticsDashboard />
      </Suspense>
    </div>
  )
}
```

```typescript
// src/components/features/admin/analytics-dashboard.tsx
'use client'

import { useState } from 'react'
import { useQuery } from '@tanstack/react-query'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs'
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select'
import { AnalyticsService } from '@/services/analytics'
import { Users, DollarSign, CheckSquare, Activity, TrendingUp, TrendingDown } from 'lucide-react'

function MetricCard({
  title,
  value,
  trend,
  icon: Icon,
  format = 'number',
}: {
  title: string
  value: number
  trend?: number
  icon: React.ElementType
  format?: 'number' | 'currency' | 'percent'
}) {
  const formattedValue = format === 'currency'
    ? `$${value.toLocaleString()}`
    : format === 'percent'
    ? `${value.toFixed(1)}%`
    : value.toLocaleString()

  return (
    <Card>
      <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
        <CardTitle className="text-sm font-medium">{title}</CardTitle>
        <Icon className="h-4 w-4 text-muted-foreground" />
      </CardHeader>
      <CardContent>
        <div className="text-2xl font-bold">{formattedValue}</div>
        {trend !== undefined && (
          <p className={`text-xs flex items-center ${trend >= 0 ? 'text-green-500' : 'text-red-500'}`}>
            {trend >= 0 ? <TrendingUp className="h-3 w-3 mr-1" /> : <TrendingDown className="h-3 w-3 mr-1" />}
            {Math.abs(trend).toFixed(1)}% from last period
          </p>
        )}
      </CardContent>
    </Card>
  )
}

export function AnalyticsDashboard() {
  const [period, setPeriod] = useState('30')

  const { data: metrics, isLoading } = useQuery({
    queryKey: ['analytics', 'dashboard', period],
    queryFn: () => AnalyticsService.getDashboardMetrics(parseInt(period)),
  })

  if (isLoading) {
    return <div className="animate-pulse h-96 bg-muted rounded-lg" />
  }

  if (!metrics) return null

  return (
    <div className="space-y-6">
      {/* Period Selector */}
      <div className="flex justify-end">
        <Select value={period} onValueChange={setPeriod}>
          <SelectTrigger className="w-40">
            <SelectValue />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="7">Last 7 days</SelectItem>
            <SelectItem value="30">Last 30 days</SelectItem>
            <SelectItem value="90">Last 90 days</SelectItem>
          </SelectContent>
        </Select>
      </div>

      {/* Key Metrics */}
      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
        <MetricCard
          title="Total Users"
          value={metrics.users.total}
          icon={Users}
        />
        <MetricCard
          title="New Users"
          value={metrics.users.new}
          trend={metrics.users.trend}
          icon={Users}
        />
        <MetricCard
          title="MRR"
          value={metrics.revenue.mrr}
          trend={metrics.revenue.trend}
          icon={DollarSign}
          format="currency"
        />
        <MetricCard
          title="DAU/WAU Ratio"
          value={metrics.engagement.dauWauRatio}
          icon={Activity}
          format="percent"
        />
      </div>

      {/* Task Metrics */}
      <div className="grid gap-4 md:grid-cols-3">
        <MetricCard
          title="Tasks Created"
          value={metrics.tasks.created}
          icon={CheckSquare}
        />
        <MetricCard
          title="Tasks Completed"
          value={metrics.tasks.completed}
          icon={CheckSquare}
        />
        <MetricCard
          title="Completion Rate"
          value={metrics.tasks.completionRate}
          icon={CheckSquare}
          format="percent"
        />
      </div>

      {/* Engagement Metrics */}
      <Card>
        <CardHeader>
          <CardTitle>User Engagement</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="grid gap-4 md:grid-cols-3">
            <div>
              <p className="text-sm text-muted-foreground">Daily Active Users</p>
              <p className="text-2xl font-bold">{metrics.engagement.dau}</p>
            </div>
            <div>
              <p className="text-sm text-muted-foreground">Weekly Active Users</p>
              <p className="text-2xl font-bold">{metrics.engagement.wau}</p>
            </div>
            <div>
              <p className="text-sm text-muted-foreground">Monthly Active Users</p>
              <p className="text-2xl font-bold">{metrics.engagement.mau}</p>
            </div>
          </div>
        </CardContent>
      </Card>
    </div>
  )
}
```

**Verification:**
- [ ] Dashboard displaying metrics
- [ ] Period selector working
- [ ] Trends calculating correctly

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Event tracking implemented
- [ ] Dashboard showing key metrics
- [ ] Time series charts working
- [ ] Privacy compliance verified
- [ ] User identification working

### Automated Checks

```bash
# Verify PostHog events are being sent
# Check PostHog dashboard for event stream

# Test analytics queries
npm run test -- --grep "analytics"
```

---

## Key SaaS Metrics to Track

| Metric | Formula | Target |
|--------|---------|--------|
| MRR | Sum of monthly subscription values | Growing |
| Churn Rate | Lost customers / Total customers | < 5% |
| LTV | Average revenue per user * Average lifespan | > 3x CAC |
| DAU/MAU | Daily active / Monthly active | > 20% |
| Activation Rate | Users who complete onboarding / Total signups | > 40% |
| NPS | Promoters - Detractors | > 30 |

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Events not tracking | Ad blocker | Use server-side tracking for critical events |
| Duplicate events | Component re-renders | Use useEffect cleanup |
| Missing user properties | Late identification | Identify early in auth flow |
| Slow dashboard | Large data queries | Add caching, use aggregated tables |

---

## Files Created/Modified

- `src/lib/analytics.ts` - Analytics client
- `src/lib/analytics-events.ts` - Event definitions
- `src/components/providers/analytics-provider.tsx` - Provider
- `supabase/migrations/xxx_analytics.sql` - Analytics schema
- `src/services/analytics.ts` - Analytics service
- `src/components/features/admin/analytics-dashboard.tsx` - Dashboard

---

## Next Phase

→ [Phase 15: Admin](./phase-15-admin.md)

---

*Phase 14 provides data-driven insights into your SaaS.*
