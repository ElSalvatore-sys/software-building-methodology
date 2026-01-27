# Phase 24: Launch

**Go-Live, Announcement, and Initial Growth**

---

## Overview

Execute the launch, monitor systems, and begin acquiring your first paying customers.

---

## Prerequisites

- [ ] Phase 23 (Launch Prep) completed
- [ ] All checklist items verified
- [ ] Team briefed and ready
- [ ] Rollback procedures tested

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 7, Section 7.3

**Key Principles:**
- "Launch is the beginning, not the end"
- "First impressions matter enormously"
- "Be responsive and present"
- "Celebrate wins, learn from issues"

---

## Step-by-Step Execution

### Step 1: Launch Execution

```markdown
## Launch Day Timeline

### Morning (Pre-Launch)
06:00 - Final health checks, team standup
07:00 - Database backup
08:00 - Final code freeze
09:00 - Marketing materials ready

### Launch Window
10:00 - Remove beta restrictions
10:05 - Deploy final version
10:10 - Verify all systems operational
10:15 - Publish announcement (blog, social)
10:30 - Submit to directories (if planned)

### Post-Launch Monitoring
11:00 - First hour metrics review
12:00 - Lunch break (staggered for coverage)
14:00 - Afternoon metrics review
17:00 - End of day review
21:00 - Evening check-in (reduced team)

### Communication Template

Subject: We're Live! 🚀

Hi [Name],

I'm excited to announce that [YourApp] is now officially live!

After [X months] of development and feedback from our beta testers,
we're ready to help teams like yours [key benefit].

As a thank you for being with us from the start, here's your special
early adopter discount: [LAUNCH20] for 20% off your first year.

[CTA Button: Get Started]

Questions? Just reply to this email - I read every one.

Best,
[Founder Name]
```

### Step 2: Monitoring Dashboard

```typescript
// src/app/admin/launch-dashboard/page.tsx
'use client'

import { useQuery } from '@tanstack/react-query'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { RefreshCw } from 'lucide-react'

interface LaunchMetrics {
  signups: { total: number; lastHour: number }
  activations: { total: number; rate: number }
  revenue: { mrr: number; transactions: number }
  errors: { rate: number; count: number }
  performance: { p50: number; p99: number }
}

export default function LaunchDashboard() {
  const { data, refetch, isRefetching } = useQuery({
    queryKey: ['launch-metrics'],
    queryFn: async (): Promise<LaunchMetrics> => {
      const res = await fetch('/api/admin/launch-metrics')
      return res.json()
    },
    refetchInterval: 30000, // 30 seconds
  })

  if (!data) return <div>Loading...</div>

  return (
    <div className="container py-8">
      <div className="flex items-center justify-between mb-8">
        <h1 className="text-2xl font-bold">Launch Dashboard</h1>
        <button
          onClick={() => refetch()}
          className="flex items-center gap-2 text-sm"
        >
          <RefreshCw className={`h-4 w-4 ${isRefetching ? 'animate-spin' : ''}`} />
          Refresh
        </button>
      </div>

      <div className="grid grid-cols-2 lg:grid-cols-4 gap-4">
        {/* Signups */}
        <Card>
          <CardHeader className="pb-2">
            <CardTitle className="text-sm font-medium text-muted-foreground">
              Total Signups
            </CardTitle>
          </CardHeader>
          <CardContent>
            <div className="text-3xl font-bold">{data.signups.total}</div>
            <p className="text-xs text-muted-foreground">
              +{data.signups.lastHour} last hour
            </p>
          </CardContent>
        </Card>

        {/* Activation Rate */}
        <Card>
          <CardHeader className="pb-2">
            <CardTitle className="text-sm font-medium text-muted-foreground">
              Activation Rate
            </CardTitle>
          </CardHeader>
          <CardContent>
            <div className="text-3xl font-bold">{data.activations.rate}%</div>
            <p className="text-xs text-muted-foreground">
              {data.activations.total} activated
            </p>
          </CardContent>
        </Card>

        {/* Revenue */}
        <Card>
          <CardHeader className="pb-2">
            <CardTitle className="text-sm font-medium text-muted-foreground">
              Revenue (MRR)
            </CardTitle>
          </CardHeader>
          <CardContent>
            <div className="text-3xl font-bold">${data.revenue.mrr}</div>
            <p className="text-xs text-muted-foreground">
              {data.revenue.transactions} transactions
            </p>
          </CardContent>
        </Card>

        {/* Error Rate */}
        <Card className={data.errors.rate > 1 ? 'border-red-500' : ''}>
          <CardHeader className="pb-2">
            <CardTitle className="text-sm font-medium text-muted-foreground">
              Error Rate
            </CardTitle>
          </CardHeader>
          <CardContent>
            <div className={`text-3xl font-bold ${data.errors.rate > 1 ? 'text-red-500' : ''}`}>
              {data.errors.rate}%
            </div>
            <p className="text-xs text-muted-foreground">
              {data.errors.count} errors
            </p>
          </CardContent>
        </Card>
      </div>

      {/* Performance */}
      <Card className="mt-4">
        <CardHeader>
          <CardTitle>Performance</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="grid grid-cols-2 gap-4">
            <div>
              <p className="text-sm text-muted-foreground">P50 Response Time</p>
              <p className="text-2xl font-bold">{data.performance.p50}ms</p>
            </div>
            <div>
              <p className="text-sm text-muted-foreground">P99 Response Time</p>
              <p className="text-2xl font-bold">{data.performance.p99}ms</p>
            </div>
          </div>
        </CardContent>
      </Card>
    </div>
  )
}
```

### Step 3: Launch Announcements

```typescript
// Social media templates
const announcements = {
  twitter: `
🚀 We're live!

After months of building, [YourApp] is officially launching today.

[YourApp] helps teams [key benefit] without [key pain point].

Try it free: [link]

#launch #saas #productivity
  `.trim(),

  linkedin: `
🎉 Exciting news - [YourApp] is officially live!

For the past [X months], our team has been working on solving a problem
that affects countless teams: [problem statement].

Today, we're proud to introduce [YourApp], a [product category] that helps
you [key benefit].

Key features:
✅ [Feature 1]
✅ [Feature 2]
✅ [Feature 3]

Special launch offer: Use code LAUNCH20 for 20% off your first year.

Try it free at [link]

#startup #launch #productivity
  `.trim(),

  productHunt: {
    tagline: '[Short, catchy description]',
    description: `
# The Problem

[Describe the problem you're solving]

# Our Solution

[YourApp] is [product description].

# Key Features

- **[Feature 1]**: [Description]
- **[Feature 2]**: [Description]
- **[Feature 3]**: [Description]

# Special Launch Offer

Use code LAUNCH20 for 20% off your first year!

We'd love your feedback! 🙏
    `.trim(),
    firstComment: `
Hey Product Hunt! 👋

I'm [Name], founder of [YourApp].

We built this because [personal story/motivation].

I'm here all day to answer questions and hear your feedback.

What would you like to know about [YourApp]?
    `.trim(),
  },
}
```

### Step 4: Early User Onboarding

```typescript
// src/components/features/onboarding/launch-welcome.tsx
'use client'

import { useState } from 'react'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Progress } from '@/components/ui/progress'
import { useMutation } from '@tanstack/react-query'
import { ArrowRight, Check } from 'lucide-react'

const steps = [
  {
    id: 'welcome',
    title: 'Welcome to YourApp!',
    description: 'Let\'s get you set up in just a few steps.',
  },
  {
    id: 'workspace',
    title: 'Create Your Workspace',
    description: 'This is where your team will collaborate.',
  },
  {
    id: 'invite',
    title: 'Invite Your Team',
    description: 'Get your teammates on board.',
  },
  {
    id: 'first-task',
    title: 'Create Your First Task',
    description: 'See how easy it is to get organized.',
  },
]

export function LaunchWelcome() {
  const [currentStep, setCurrentStep] = useState(0)
  const [data, setData] = useState({
    workspaceName: '',
    inviteEmails: '',
    taskTitle: '',
  })

  const progress = ((currentStep + 1) / steps.length) * 100

  const complete = useMutation({
    mutationFn: async () => {
      await fetch('/api/onboarding/complete', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data),
      })
    },
    onSuccess: () => {
      // Redirect to dashboard
      window.location.href = '/dashboard'
    },
  })

  return (
    <div className="min-h-screen flex items-center justify-center bg-muted/30">
      <div className="w-full max-w-md p-8 bg-background rounded-xl shadow-lg">
        <Progress value={progress} className="mb-8" />

        <div className="text-center mb-8">
          <h2 className="text-2xl font-bold mb-2">{steps[currentStep].title}</h2>
          <p className="text-muted-foreground">{steps[currentStep].description}</p>
        </div>

        {currentStep === 0 && (
          <div className="space-y-4">
            <div className="text-sm space-y-2">
              <p className="flex items-center gap-2">
                <Check className="h-4 w-4 text-green-500" />
                14-day free trial
              </p>
              <p className="flex items-center gap-2">
                <Check className="h-4 w-4 text-green-500" />
                No credit card required
              </p>
              <p className="flex items-center gap-2">
                <Check className="h-4 w-4 text-green-500" />
                Full access to all features
              </p>
            </div>
            <Button
              className="w-full"
              onClick={() => setCurrentStep(1)}
            >
              Let's Go <ArrowRight className="ml-2 h-4 w-4" />
            </Button>
          </div>
        )}

        {currentStep === 1 && (
          <div className="space-y-4">
            <Input
              placeholder="Workspace name (e.g., Acme Inc)"
              value={data.workspaceName}
              onChange={(e) => setData({ ...data, workspaceName: e.target.value })}
            />
            <Button
              className="w-full"
              disabled={!data.workspaceName}
              onClick={() => setCurrentStep(2)}
            >
              Continue <ArrowRight className="ml-2 h-4 w-4" />
            </Button>
          </div>
        )}

        {currentStep === 2 && (
          <div className="space-y-4">
            <Input
              placeholder="teammate@company.com"
              value={data.inviteEmails}
              onChange={(e) => setData({ ...data, inviteEmails: e.target.value })}
            />
            <p className="text-xs text-muted-foreground">
              Separate multiple emails with commas
            </p>
            <div className="flex gap-2">
              <Button
                variant="outline"
                className="flex-1"
                onClick={() => setCurrentStep(3)}
              >
                Skip for now
              </Button>
              <Button
                className="flex-1"
                onClick={() => setCurrentStep(3)}
              >
                Invite & Continue
              </Button>
            </div>
          </div>
        )}

        {currentStep === 3 && (
          <div className="space-y-4">
            <Input
              placeholder="What's on your to-do list?"
              value={data.taskTitle}
              onChange={(e) => setData({ ...data, taskTitle: e.target.value })}
            />
            <Button
              className="w-full"
              disabled={!data.taskTitle || complete.isPending}
              onClick={() => complete.mutate()}
            >
              {complete.isPending ? 'Setting up...' : 'Complete Setup'}
            </Button>
          </div>
        )}
      </div>
    </div>
  )
}
```

### Step 5: Launch Metrics Tracking

```typescript
// src/services/launch-metrics.ts
import { supabaseAdmin } from '@/lib/supabase'
import { AnalyticsEvents } from '@/lib/analytics-events'

export class LaunchMetricsService {
  /**
   * Track key launch events
   */
  static async trackSignup(userId: string, source?: string) {
    AnalyticsEvents.signUp('email')

    // Track in database for real-time dashboard
    await supabaseAdmin.from('launch_events').insert({
      event_type: 'signup',
      user_id: userId,
      metadata: { source },
    })
  }

  static async trackActivation(userId: string) {
    await supabaseAdmin.from('launch_events').insert({
      event_type: 'activation',
      user_id: userId,
    })
  }

  static async trackConversion(userId: string, plan: string, amount: number) {
    AnalyticsEvents.subscriptionCreated(plan, amount)

    await supabaseAdmin.from('launch_events').insert({
      event_type: 'conversion',
      user_id: userId,
      metadata: { plan, amount },
    })
  }

  /**
   * Get launch dashboard metrics
   */
  static async getDashboardMetrics() {
    const now = new Date()
    const hourAgo = new Date(now.getTime() - 60 * 60 * 1000)
    const dayAgo = new Date(now.getTime() - 24 * 60 * 60 * 1000)

    // Signups
    const { count: totalSignups } = await supabaseAdmin
      .from('profiles')
      .select('*', { count: 'exact', head: true })
      .gte('created_at', dayAgo.toISOString())

    const { count: lastHourSignups } = await supabaseAdmin
      .from('profiles')
      .select('*', { count: 'exact', head: true })
      .gte('created_at', hourAgo.toISOString())

    // Activations (completed onboarding)
    const { count: activations } = await supabaseAdmin
      .from('profiles')
      .select('*', { count: 'exact', head: true })
      .not('onboarding_completed_at', 'is', null)
      .gte('created_at', dayAgo.toISOString())

    // Revenue
    const { data: subscriptions } = await supabaseAdmin
      .from('subscriptions')
      .select('stripe_price_id')
      .eq('status', 'active')
      .gte('created_at', dayAgo.toISOString())

    const priceMap: Record<string, number> = {
      [process.env.STRIPE_PRICE_ID_BASIC!]: 9,
      [process.env.STRIPE_PRICE_ID_PRO!]: 29,
      [process.env.STRIPE_PRICE_ID_ENTERPRISE!]: 99,
    }

    const mrr = (subscriptions || []).reduce((sum, s) => {
      return sum + (priceMap[s.stripe_price_id] || 0)
    }, 0)

    return {
      signups: {
        total: totalSignups || 0,
        lastHour: lastHourSignups || 0,
      },
      activations: {
        total: activations || 0,
        rate: totalSignups ? Math.round(((activations || 0) / totalSignups) * 100) : 0,
      },
      revenue: {
        mrr,
        transactions: subscriptions?.length || 0,
      },
      errors: {
        rate: 0.5, // Get from monitoring
        count: 12,
      },
      performance: {
        p50: 45,
        p99: 230,
      },
    }
  }
}
```

---

## Quality Gates

### Launch Day Success Criteria

- [ ] Zero critical errors
- [ ] Error rate < 1%
- [ ] Response time < 500ms
- [ ] Signups occurring
- [ ] Support tickets manageable

### Post-Launch Review (Day 1)

| Metric | Target | Actual |
|--------|--------|--------|
| Signups | 100+ | ___ |
| Activation rate | 40%+ | ___ |
| Error rate | < 1% | ___ |
| NPS (early feedback) | 30+ | ___ |

---

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| Traffic spike overload | Scale infrastructure, enable caching |
| Payment failures | Check Stripe dashboard, contact support |
| Email deliverability | Verify SPF/DKIM, check spam filters |
| User confusion | Update documentation, add tooltips |

---

## Files Created/Modified

- `src/app/admin/launch-dashboard/page.tsx` - Launch metrics dashboard
- `src/components/features/onboarding/launch-welcome.tsx` - Onboarding flow
- `src/services/launch-metrics.ts` - Launch tracking
- `docs/runbooks/launch-day.md` - Launch runbook

---

## Next Phase

→ [Phase 25: Iteration](./phase-25-iteration.md)

---

*Phase 24 marks the beginning of your SaaS journey with real users.*
