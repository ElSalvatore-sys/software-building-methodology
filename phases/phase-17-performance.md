# Phase 17: Performance Optimization

**Speed, Caching, and Scalability**

---

## Overview

Optimize your SaaS for speed and scalability through caching, query optimization, bundle optimization, and infrastructure improvements.

---

## Prerequisites

- [ ] Phase 16 (Security) completed
- [ ] Core features stable
- [ ] Baseline metrics established
- [ ] Performance monitoring in place

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 5, Section 5.4

**Key Principles:**
- "Measure before optimizing"
- "Cache at the right layer"
- "Optimize the critical path first"
- "Performance is a feature"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database | supabase | - | `npx @supabase/mcp-server` |
| Testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |
| Large analysis | gemini | - | Gemini MCP |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| React performance | "React performance optimization" | 8234962172f4a6ef |
| Next.js caching | "Next.js caching strategies" | nextjs_source |
| PostgreSQL tuning | "PostgreSQL query optimization" | 47d0203a7b9d285a |

---

## Step-by-Step Execution

### Step 1: Performance Metrics Setup

```typescript
// src/lib/performance.ts
import { onCLS, onFCP, onFID, onINP, onLCP, onTTFB } from 'web-vitals'

export type MetricName = 'CLS' | 'FCP' | 'FID' | 'INP' | 'LCP' | 'TTFB'

interface PerformanceMetric {
  name: MetricName
  value: number
  rating: 'good' | 'needs-improvement' | 'poor'
}

const thresholds: Record<MetricName, [number, number]> = {
  CLS: [0.1, 0.25],
  FCP: [1800, 3000],
  FID: [100, 300],
  INP: [200, 500],
  LCP: [2500, 4000],
  TTFB: [800, 1800],
}

function getRating(name: MetricName, value: number): 'good' | 'needs-improvement' | 'poor' {
  const [good, poor] = thresholds[name]
  if (value <= good) return 'good'
  if (value <= poor) return 'needs-improvement'
  return 'poor'
}

export function initWebVitals(onMetric: (metric: PerformanceMetric) => void) {
  const handleMetric = (metric: { name: string; value: number }) => {
    const name = metric.name as MetricName
    onMetric({
      name,
      value: metric.value,
      rating: getRating(name, metric.value),
    })
  }

  onCLS(handleMetric)
  onFCP(handleMetric)
  onFID(handleMetric)
  onINP(handleMetric)
  onLCP(handleMetric)
  onTTFB(handleMetric)
}

// Report to analytics
export function reportWebVitals(metric: PerformanceMetric) {
  // Send to your analytics service
  if (process.env.NODE_ENV === 'production') {
    fetch('/api/analytics/vitals', {
      method: 'POST',
      body: JSON.stringify(metric),
      headers: { 'Content-Type': 'application/json' },
    }).catch(console.error)
  }

  // Log in development
  if (process.env.NODE_ENV === 'development') {
    console.log(`[Web Vitals] ${metric.name}: ${metric.value} (${metric.rating})`)
  }
}
```

```typescript
// src/app/layout.tsx - Add Web Vitals reporting
'use client'

import { useEffect } from 'react'
import { initWebVitals, reportWebVitals } from '@/lib/performance'

export function WebVitalsReporter() {
  useEffect(() => {
    initWebVitals(reportWebVitals)
  }, [])

  return null
}
```

**Verification:**
- [ ] Web Vitals tracking
- [ ] Metrics reporting to analytics
- [ ] Baseline established

---

### Step 2: React Query Caching

```typescript
// src/lib/query-client.ts
import { QueryClient } from '@tanstack/react-query'

export function createQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        // Data considered fresh for 1 minute
        staleTime: 60 * 1000,

        // Keep unused data in cache for 5 minutes
        gcTime: 5 * 60 * 1000,

        // Retry failed requests with exponential backoff
        retry: 3,
        retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),

        // Don't refetch on window focus by default
        refetchOnWindowFocus: false,

        // Don't refetch on reconnect by default
        refetchOnReconnect: false,
      },
      mutations: {
        // Retry mutations once
        retry: 1,
      },
    },
  })
}

// Query key factory for consistent keys
export const queryKeys = {
  // User queries
  user: {
    all: ['user'] as const,
    current: () => [...queryKeys.user.all, 'current'] as const,
    profile: (id: string) => [...queryKeys.user.all, 'profile', id] as const,
  },

  // Workspace queries
  workspaces: {
    all: ['workspaces'] as const,
    list: () => [...queryKeys.workspaces.all, 'list'] as const,
    detail: (id: string) => [...queryKeys.workspaces.all, 'detail', id] as const,
    members: (id: string) => [...queryKeys.workspaces.all, 'members', id] as const,
  },

  // Task queries
  tasks: {
    all: ['tasks'] as const,
    list: (workspaceId: string, filters?: object) =>
      [...queryKeys.tasks.all, 'list', workspaceId, filters] as const,
    detail: (id: string) => [...queryKeys.tasks.all, 'detail', id] as const,
  },
}

// Prefetch helper
export async function prefetchQuery<T>(
  queryClient: QueryClient,
  queryKey: readonly unknown[],
  queryFn: () => Promise<T>
) {
  await queryClient.prefetchQuery({
    queryKey,
    queryFn,
    staleTime: 60 * 1000,
  })
}
```

**Verification:**
- [ ] Query client configured
- [ ] Stale times appropriate
- [ ] Prefetching working

---

### Step 3: Database Query Optimization

```sql
-- supabase/migrations/xxx_performance_indexes.sql

-- Analyze query patterns and add indexes

-- Composite indexes for common queries
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tasks_workspace_status
  ON public.tasks(workspace_id, status);

CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tasks_workspace_created
  ON public.tasks(workspace_id, created_at DESC);

CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tasks_assigned_status
  ON public.tasks(assigned_to, status) WHERE assigned_to IS NOT NULL;

-- Partial indexes for common filters
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tasks_incomplete
  ON public.tasks(workspace_id, created_at DESC)
  WHERE status != 'done';

CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_subscriptions_active
  ON public.subscriptions(user_id)
  WHERE status = 'active';

-- Covering indexes (include frequently accessed columns)
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tasks_list_covering
  ON public.tasks(workspace_id, created_at DESC)
  INCLUDE (title, status, priority, assigned_to);

-- Full-text search optimization
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tasks_search_gin
  ON public.tasks USING GIN(search_vector);

-- BRIN index for time-series data
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_notifications_created_brin
  ON public.notifications USING BRIN(created_at);

-- Statistics update
ANALYZE public.tasks;
ANALYZE public.workspaces;
ANALYZE public.profiles;
```

```typescript
// src/lib/db-helpers.ts

/**
 * Optimized query patterns
 */

// Use select to limit columns
const optimizedTaskQuery = supabase
  .from('tasks')
  .select('id, title, status, priority') // Only needed columns
  .eq('workspace_id', workspaceId)
  .order('created_at', { ascending: false })
  .limit(20)

// Use count with head: true for counting
const { count } = await supabase
  .from('tasks')
  .select('*', { count: 'exact', head: true })
  .eq('workspace_id', workspaceId)

// Batch queries with Promise.all
const [tasks, members, settings] = await Promise.all([
  supabase.from('tasks').select('*').eq('workspace_id', id),
  supabase.from('workspace_members').select('*').eq('workspace_id', id),
  supabase.from('workspace_settings').select('*').eq('workspace_id', id).single(),
])

// Use database functions for complex operations
// Instead of fetching all and filtering client-side
const { data } = await supabase.rpc('get_task_statistics', {
  p_workspace_id: workspaceId,
})
```

**Verification:**
- [ ] Indexes created
- [ ] Query times improved
- [ ] No sequential scans on large tables

---

### Step 4: API Response Caching

```typescript
// src/lib/cache.ts
import { Redis } from '@upstash/redis'

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_URL!,
  token: process.env.UPSTASH_REDIS_TOKEN!,
})

interface CacheOptions {
  ttl?: number // seconds
  tags?: string[]
}

export async function cacheGet<T>(key: string): Promise<T | null> {
  try {
    const data = await redis.get(key)
    return data as T
  } catch (error) {
    console.error('Cache get error:', error)
    return null
  }
}

export async function cacheSet<T>(
  key: string,
  value: T,
  options: CacheOptions = {}
): Promise<void> {
  try {
    const { ttl = 300 } = options // 5 minutes default

    await redis.set(key, JSON.stringify(value), { ex: ttl })

    // Store tags for invalidation
    if (options.tags) {
      for (const tag of options.tags) {
        await redis.sadd(`cache:tag:${tag}`, key)
      }
    }
  } catch (error) {
    console.error('Cache set error:', error)
  }
}

export async function cacheDelete(key: string): Promise<void> {
  try {
    await redis.del(key)
  } catch (error) {
    console.error('Cache delete error:', error)
  }
}

export async function cacheInvalidateTag(tag: string): Promise<void> {
  try {
    const keys = await redis.smembers(`cache:tag:${tag}`)
    if (keys.length > 0) {
      await redis.del(...keys)
    }
    await redis.del(`cache:tag:${tag}`)
  } catch (error) {
    console.error('Cache invalidate error:', error)
  }
}

// Cache wrapper with stale-while-revalidate pattern
export async function cacheFetch<T>(
  key: string,
  fetcher: () => Promise<T>,
  options: CacheOptions & { swr?: boolean } = {}
): Promise<T> {
  const cached = await cacheGet<T>(key)

  if (cached) {
    // If SWR enabled, revalidate in background
    if (options.swr) {
      fetcher().then((fresh) => cacheSet(key, fresh, options)).catch(console.error)
    }
    return cached
  }

  const fresh = await fetcher()
  await cacheSet(key, fresh, options)
  return fresh
}
```

**Usage example:**

```typescript
// src/services/workspace.ts
import { cacheFetch, cacheInvalidateTag } from '@/lib/cache'

export async function getWorkspace(id: string) {
  return cacheFetch(
    `workspace:${id}`,
    async () => {
      const { data } = await supabase
        .from('workspaces')
        .select('*')
        .eq('id', id)
        .single()
      return data
    },
    { ttl: 300, tags: [`workspace:${id}`] }
  )
}

export async function updateWorkspace(id: string, updates: Partial<Workspace>) {
  const { data } = await supabase
    .from('workspaces')
    .update(updates)
    .eq('id', id)
    .select()
    .single()

  // Invalidate cache
  await cacheInvalidateTag(`workspace:${id}`)

  return data
}
```

**Verification:**
- [ ] Redis caching working
- [ ] Cache invalidation functional
- [ ] SWR pattern implemented

---

### Step 5: Bundle Optimization

```typescript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Enable static exports where possible
  output: 'standalone',

  // Optimize images
  images: {
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 750, 828, 1080, 1200],
    imageSizes: [16, 32, 48, 64, 96, 128, 256],
  },

  // Enable experimental features
  experimental: {
    optimizePackageImports: [
      'lucide-react',
      '@radix-ui/react-icons',
      'date-fns',
      'lodash',
    ],
  },

  // Webpack optimizations
  webpack: (config, { isServer }) => {
    // Reduce bundle size
    if (!isServer) {
      config.resolve.alias = {
        ...config.resolve.alias,
        // Use lighter alternatives
        'lodash': 'lodash-es',
      }
    }

    return config
  },
}

module.exports = nextConfig
```

```typescript
// Dynamic imports for large components
// src/components/features/editor/rich-text-editor.tsx
import dynamic from 'next/dynamic'

// Lazy load heavy components
export const RichTextEditor = dynamic(
  () => import('./rich-text-editor-impl').then(mod => mod.RichTextEditorImpl),
  {
    loading: () => <div className="animate-pulse h-40 bg-muted rounded" />,
    ssr: false,
  }
)

// Lazy load charts
export const AnalyticsChart = dynamic(
  () => import('./analytics-chart').then(mod => mod.AnalyticsChart),
  {
    loading: () => <div className="animate-pulse h-80 bg-muted rounded" />,
    ssr: false,
  }
)
```

**Verification:**
- [ ] Bundle size reduced
- [ ] Dynamic imports working
- [ ] Image optimization enabled

---

### Step 6: Server-Side Caching

```typescript
// src/app/api/workspace/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { getWorkspace } from '@/services/workspace'

export async function GET(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const workspace = await getWorkspace(params.id)

  if (!workspace) {
    return NextResponse.json({ error: 'Not found' }, { status: 404 })
  }

  // Add cache headers
  return NextResponse.json(workspace, {
    headers: {
      'Cache-Control': 'private, max-age=60, stale-while-revalidate=300',
      'CDN-Cache-Control': 'max-age=300',
      'Vercel-CDN-Cache-Control': 'max-age=300',
    },
  })
}
```

```typescript
// src/app/dashboard/page.tsx
// Use ISR for semi-static pages
export const revalidate = 60 // Revalidate every 60 seconds

// Or use on-demand revalidation
import { revalidatePath, revalidateTag } from 'next/cache'

export async function updateWorkspaceAction(id: string, data: FormData) {
  'use server'

  await updateWorkspace(id, Object.fromEntries(data))

  // Revalidate the specific path
  revalidatePath(`/workspaces/${id}`)

  // Or revalidate by tag
  revalidateTag(`workspace:${id}`)
}
```

**Verification:**
- [ ] Cache headers set correctly
- [ ] ISR working
- [ ] On-demand revalidation functional

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Core Web Vitals in "good" range
- [ ] Page load < 3 seconds
- [ ] Database queries < 100ms
- [ ] Bundle size < 200KB initial JS
- [ ] No render-blocking resources

### Performance Targets

| Metric | Target | Current |
|--------|--------|---------|
| LCP | < 2.5s | ___ |
| FID | < 100ms | ___ |
| CLS | < 0.1 | ___ |
| TTFB | < 800ms | ___ |
| Total Blocking Time | < 200ms | ___ |

### Automated Checks

```bash
# Run Lighthouse audit
npx lighthouse https://yourapp.com --output=html

# Analyze bundle
npm run build && npx @next/bundle-analyzer

# Check database query performance
psql -c "SELECT * FROM pg_stat_statements ORDER BY total_time DESC LIMIT 10;"
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Slow initial load | Large bundle | Code splitting, dynamic imports |
| Slow database queries | Missing indexes | Add appropriate indexes |
| Stale data | Cache not invalidated | Implement proper invalidation |
| Memory leaks | Unclosed subscriptions | Cleanup in useEffect |

---

## Files Created/Modified

- `src/lib/performance.ts` - Web Vitals tracking
- `src/lib/query-client.ts` - React Query config
- `src/lib/cache.ts` - Redis caching
- `supabase/migrations/xxx_performance_indexes.sql` - Database indexes
- `next.config.js` - Build optimizations

---

## Next Phase

→ [Phase 18: Testing](./phase-18-testing.md)

---

*Phase 17 ensures your SaaS is fast and scalable.*
