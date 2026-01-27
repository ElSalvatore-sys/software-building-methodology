# Phase 6: API Layer

**API Design, Endpoints, and Validation**

---

## Overview

Design and implement the API layer with proper validation, error handling, and type safety. Choose between Supabase direct queries, tRPC, or REST endpoints.

---

## Prerequisites

- [ ] Phase 5 (Core UI) completed
- [ ] Database schema finalized
- [ ] RLS policies tested
- [ ] TypeScript types generated

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 4, Sections 4.1-4.4

**Key Principles:**
- "Type safety end-to-end"
- "Validate at boundaries"
- "Supabase auto-generated APIs for CRUD, custom for complex logic"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database queries | supabase | - | `npx @supabase/mcp-server` |
| API testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| Supabase queries | "Supabase JavaScript queries" | 47d0203a7b9d285a |
| tRPC setup | "tRPC router procedures" | d6450ed8f288e1f4 |
| Zod validation | "Zod schema validation" | a2c3772c3fc50f03 |

---

## Step-by-Step Execution

### Step 1: Choose API Architecture

**Decision Tree:**

```
What's your API complexity?
│
├─► Simple CRUD operations
│   └─► Use Supabase client directly
│       ✓ Auto-generated types
│       ✓ RLS handles authorization
│       ✓ Real-time built-in
│
├─► Complex business logic
│   └─► Supabase Edge Functions
│       ✓ Server-side logic
│       ✓ Third-party integrations
│       ✓ Webhooks handling
│
├─► Type-safe API with procedures
│   └─► tRPC (if using Next.js)
│       ✓ End-to-end type safety
│       ✓ Automatic validation
│       ✓ Great DX
│
└─► Public API for external consumers
    └─► REST API with OpenAPI spec
```

**For most SaaS apps:** Use Supabase client directly + Edge Functions for complex logic.

**Verification:**
- [ ] API architecture decided
- [ ] Pattern documented

---

### Step 2: Set Up Validation with Zod

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="Zod schema validation TypeScript",
    source_id="a2c3772c3fc50f03"
)
```

Install Zod:

```bash
npm install zod
```

Create `src/lib/validations.ts`:

```typescript
import { z } from 'zod'

// User schemas
export const profileSchema = z.object({
  full_name: z.string().min(1, 'Name is required').max(100),
  avatar_url: z.string().url().optional().or(z.literal('')),
})

export const updateProfileSchema = profileSchema.partial()

// Workspace schemas
export const createWorkspaceSchema = z.object({
  name: z.string().min(1, 'Name is required').max(50),
  slug: z.string()
    .min(3, 'Slug must be at least 3 characters')
    .max(30)
    .regex(/^[a-z0-9-]+$/, 'Slug can only contain lowercase letters, numbers, and hyphens'),
})

export const updateWorkspaceSchema = createWorkspaceSchema.partial()

// Common schemas
export const paginationSchema = z.object({
  page: z.coerce.number().min(1).default(1),
  limit: z.coerce.number().min(1).max(100).default(20),
})

export const idSchema = z.object({
  id: z.string().uuid('Invalid ID format'),
})

// Type exports
export type ProfileInput = z.infer<typeof profileSchema>
export type UpdateProfileInput = z.infer<typeof updateProfileSchema>
export type CreateWorkspaceInput = z.infer<typeof createWorkspaceSchema>
export type UpdateWorkspaceInput = z.infer<typeof updateWorkspaceSchema>
export type PaginationInput = z.infer<typeof paginationSchema>
```

**Verification:**
- [ ] Zod installed
- [ ] Validation schemas created
- [ ] Types exported

---

### Step 3: Create Service Layer

Create `src/services/profiles.ts`:

```typescript
import { supabase } from '@/lib/supabase'
import { profileSchema, updateProfileSchema, type UpdateProfileInput } from '@/lib/validations'
import type { Database } from '@/types/database'

type Profile = Database['public']['Tables']['profiles']['Row']

export class ProfileService {
  /**
   * Get profile by user ID
   */
  static async getById(userId: string): Promise<Profile | null> {
    const { data, error } = await supabase
      .from('profiles')
      .select('*')
      .eq('id', userId)
      .single()

    if (error) {
      if (error.code === 'PGRST116') return null // Not found
      throw new Error(`Failed to fetch profile: ${error.message}`)
    }

    return data
  }

  /**
   * Get current user's profile
   */
  static async getCurrent(): Promise<Profile | null> {
    const { data: { user } } = await supabase.auth.getUser()
    if (!user) return null
    return this.getById(user.id)
  }

  /**
   * Update profile
   */
  static async update(userId: string, input: UpdateProfileInput): Promise<Profile> {
    // Validate input
    const validated = updateProfileSchema.parse(input)

    const { data, error } = await supabase
      .from('profiles')
      .update(validated)
      .eq('id', userId)
      .select()
      .single()

    if (error) {
      throw new Error(`Failed to update profile: ${error.message}`)
    }

    return data
  }

  /**
   * Update current user's profile
   */
  static async updateCurrent(input: UpdateProfileInput): Promise<Profile> {
    const { data: { user } } = await supabase.auth.getUser()
    if (!user) throw new Error('Not authenticated')
    return this.update(user.id, input)
  }
}
```

Create `src/services/workspaces.ts`:

```typescript
import { supabase } from '@/lib/supabase'
import {
  createWorkspaceSchema,
  updateWorkspaceSchema,
  type CreateWorkspaceInput,
  type UpdateWorkspaceInput,
} from '@/lib/validations'
import type { Database } from '@/types/database'

type Workspace = Database['public']['Tables']['workspaces']['Row']
type WorkspaceMember = Database['public']['Tables']['workspace_members']['Row']

export class WorkspaceService {
  /**
   * Create a new workspace
   */
  static async create(input: CreateWorkspaceInput): Promise<Workspace> {
    const validated = createWorkspaceSchema.parse(input)

    const { data: { user } } = await supabase.auth.getUser()
    if (!user) throw new Error('Not authenticated')

    // Check if slug is available
    const { data: existing } = await supabase
      .from('workspaces')
      .select('id')
      .eq('slug', validated.slug)
      .single()

    if (existing) {
      throw new Error('Workspace slug already taken')
    }

    // Create workspace
    const { data: workspace, error: workspaceError } = await supabase
      .from('workspaces')
      .insert({
        ...validated,
        owner_id: user.id,
      })
      .select()
      .single()

    if (workspaceError) {
      throw new Error(`Failed to create workspace: ${workspaceError.message}`)
    }

    // Add owner as member
    const { error: memberError } = await supabase
      .from('workspace_members')
      .insert({
        workspace_id: workspace.id,
        user_id: user.id,
        role: 'owner',
        joined_at: new Date().toISOString(),
      })

    if (memberError) {
      // Rollback workspace creation
      await supabase.from('workspaces').delete().eq('id', workspace.id)
      throw new Error(`Failed to add member: ${memberError.message}`)
    }

    return workspace
  }

  /**
   * Get workspace by ID
   */
  static async getById(id: string): Promise<Workspace | null> {
    const { data, error } = await supabase
      .from('workspaces')
      .select('*')
      .eq('id', id)
      .single()

    if (error) {
      if (error.code === 'PGRST116') return null
      throw new Error(`Failed to fetch workspace: ${error.message}`)
    }

    return data
  }

  /**
   * Get workspace by slug
   */
  static async getBySlug(slug: string): Promise<Workspace | null> {
    const { data, error } = await supabase
      .from('workspaces')
      .select('*')
      .eq('slug', slug)
      .single()

    if (error) {
      if (error.code === 'PGRST116') return null
      throw new Error(`Failed to fetch workspace: ${error.message}`)
    }

    return data
  }

  /**
   * Get workspaces for current user
   */
  static async listForCurrentUser(): Promise<(WorkspaceMember & { workspace: Workspace })[]> {
    const { data: { user } } = await supabase.auth.getUser()
    if (!user) throw new Error('Not authenticated')

    const { data, error } = await supabase
      .from('workspace_members')
      .select(`
        *,
        workspace:workspaces(*)
      `)
      .eq('user_id', user.id)

    if (error) {
      throw new Error(`Failed to fetch workspaces: ${error.message}`)
    }

    return data as (WorkspaceMember & { workspace: Workspace })[]
  }

  /**
   * Update workspace
   */
  static async update(id: string, input: UpdateWorkspaceInput): Promise<Workspace> {
    const validated = updateWorkspaceSchema.parse(input)

    const { data, error } = await supabase
      .from('workspaces')
      .update(validated)
      .eq('id', id)
      .select()
      .single()

    if (error) {
      throw new Error(`Failed to update workspace: ${error.message}`)
    }

    return data
  }

  /**
   * Delete workspace
   */
  static async delete(id: string): Promise<void> {
    const { error } = await supabase
      .from('workspaces')
      .delete()
      .eq('id', id)

    if (error) {
      throw new Error(`Failed to delete workspace: ${error.message}`)
    }
  }

  /**
   * Get workspace members
   */
  static async getMembers(workspaceId: string): Promise<WorkspaceMember[]> {
    const { data, error } = await supabase
      .from('workspace_members')
      .select(`
        *,
        profile:profiles(id, email, full_name, avatar_url)
      `)
      .eq('workspace_id', workspaceId)

    if (error) {
      throw new Error(`Failed to fetch members: ${error.message}`)
    }

    return data
  }
}
```

**Verification:**
- [ ] ProfileService created
- [ ] WorkspaceService created
- [ ] Validation integrated

---

### Step 4: Create React Query Hooks

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="TanStack Query React hooks",
    source_id="8234962172f4a6ef"
)
```

Install TanStack Query:

```bash
npm install @tanstack/react-query
```

Create `src/hooks/use-profile.ts`:

```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { ProfileService } from '@/services/profiles'
import type { UpdateProfileInput } from '@/lib/validations'

export const profileKeys = {
  all: ['profiles'] as const,
  current: () => [...profileKeys.all, 'current'] as const,
  detail: (id: string) => [...profileKeys.all, 'detail', id] as const,
}

export function useProfile() {
  return useQuery({
    queryKey: profileKeys.current(),
    queryFn: () => ProfileService.getCurrent(),
  })
}

export function useProfileById(userId: string) {
  return useQuery({
    queryKey: profileKeys.detail(userId),
    queryFn: () => ProfileService.getById(userId),
    enabled: !!userId,
  })
}

export function useUpdateProfile() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (input: UpdateProfileInput) => ProfileService.updateCurrent(input),
    onSuccess: (data) => {
      queryClient.setQueryData(profileKeys.current(), data)
      queryClient.invalidateQueries({ queryKey: profileKeys.all })
    },
  })
}
```

Create `src/hooks/use-workspaces.ts`:

```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { WorkspaceService } from '@/services/workspaces'
import type { CreateWorkspaceInput, UpdateWorkspaceInput } from '@/lib/validations'

export const workspaceKeys = {
  all: ['workspaces'] as const,
  lists: () => [...workspaceKeys.all, 'list'] as const,
  list: (filters: string) => [...workspaceKeys.lists(), filters] as const,
  details: () => [...workspaceKeys.all, 'detail'] as const,
  detail: (id: string) => [...workspaceKeys.details(), id] as const,
  members: (id: string) => [...workspaceKeys.detail(id), 'members'] as const,
}

export function useWorkspaces() {
  return useQuery({
    queryKey: workspaceKeys.lists(),
    queryFn: () => WorkspaceService.listForCurrentUser(),
  })
}

export function useWorkspace(id: string) {
  return useQuery({
    queryKey: workspaceKeys.detail(id),
    queryFn: () => WorkspaceService.getById(id),
    enabled: !!id,
  })
}

export function useWorkspaceBySlug(slug: string) {
  return useQuery({
    queryKey: workspaceKeys.detail(slug),
    queryFn: () => WorkspaceService.getBySlug(slug),
    enabled: !!slug,
  })
}

export function useCreateWorkspace() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (input: CreateWorkspaceInput) => WorkspaceService.create(input),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: workspaceKeys.lists() })
    },
  })
}

export function useUpdateWorkspace() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: ({ id, ...input }: UpdateWorkspaceInput & { id: string }) =>
      WorkspaceService.update(id, input),
    onSuccess: (data) => {
      queryClient.setQueryData(workspaceKeys.detail(data.id), data)
      queryClient.invalidateQueries({ queryKey: workspaceKeys.lists() })
    },
  })
}

export function useDeleteWorkspace() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (id: string) => WorkspaceService.delete(id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: workspaceKeys.lists() })
    },
  })
}

export function useWorkspaceMembers(workspaceId: string) {
  return useQuery({
    queryKey: workspaceKeys.members(workspaceId),
    queryFn: () => WorkspaceService.getMembers(workspaceId),
    enabled: !!workspaceId,
  })
}
```

**Verification:**
- [ ] TanStack Query installed
- [ ] Profile hooks created
- [ ] Workspace hooks created

---

### Step 5: Set Up Query Provider

Create `src/lib/query-client.ts`:

```typescript
import { QueryClient } from '@tanstack/react-query'

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5 minutes
      gcTime: 1000 * 60 * 30, // 30 minutes
      retry: 1,
      refetchOnWindowFocus: false,
    },
    mutations: {
      retry: 0,
    },
  },
})
```

Update `src/main.tsx`:

```typescript
import React from 'react'
import ReactDOM from 'react-dom/client'
import { QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import App from './App'
import { queryClient } from './lib/query-client'
import { initSentry } from './lib/sentry'
import './index.css'

initSentry()

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  </React.StrictMode>
)
```

Install devtools:

```bash
npm install @tanstack/react-query-devtools
```

**Verification:**
- [ ] QueryClient configured
- [ ] Provider added
- [ ] Devtools working

---

### Step 6: Create Error Handling

Create `src/lib/errors.ts`:

```typescript
export class AppError extends Error {
  constructor(
    message: string,
    public code: string,
    public status: number = 400
  ) {
    super(message)
    this.name = 'AppError'
  }
}

export class ValidationError extends AppError {
  constructor(message: string, public errors: Record<string, string[]>) {
    super(message, 'VALIDATION_ERROR', 400)
    this.name = 'ValidationError'
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, 'NOT_FOUND', 404)
    this.name = 'NotFoundError'
  }
}

export class UnauthorizedError extends AppError {
  constructor(message = 'Unauthorized') {
    super(message, 'UNAUTHORIZED', 401)
    this.name = 'UnauthorizedError'
  }
}

export class ForbiddenError extends AppError {
  constructor(message = 'Access denied') {
    super(message, 'FORBIDDEN', 403)
    this.name = 'ForbiddenError'
  }
}

export function handleError(error: unknown): AppError {
  if (error instanceof AppError) {
    return error
  }

  if (error instanceof Error) {
    return new AppError(error.message, 'UNKNOWN_ERROR', 500)
  }

  return new AppError('An unexpected error occurred', 'UNKNOWN_ERROR', 500)
}
```

Create error toast handler:

```typescript
// src/lib/toast.ts
import { toast } from 'sonner'
import { AppError } from './errors'

export function showError(error: unknown) {
  const appError = error instanceof AppError ? error : handleError(error)

  toast.error(appError.message, {
    description: appError.code !== 'UNKNOWN_ERROR' ? `Code: ${appError.code}` : undefined,
  })
}

export function showSuccess(message: string) {
  toast.success(message)
}
```

Install Sonner:

```bash
npm install sonner
npx shadcn@latest add sonner
```

**Verification:**
- [ ] Error classes created
- [ ] Toast notifications working
- [ ] Errors handled gracefully

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Validation schemas defined with Zod
- [ ] Service layer created
- [ ] React Query hooks implemented
- [ ] Error handling in place
- [ ] TypeScript types end-to-end
- [ ] API calls working correctly

### Automated Checks

```bash
# Type check
npx tsc --noEmit

# Test API calls manually
# Use React Query Devtools to inspect queries
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Type mismatch | Outdated DB types | Run `npm run db:types` |
| RLS blocking | Missing policy | Check Supabase RLS policies |
| Validation fails | Wrong schema | Check Zod schema matches input |
| Query not updating | Cache not invalidated | Use `invalidateQueries` |

---

## Files Created/Modified

- `src/lib/validations.ts` - Zod schemas
- `src/services/profiles.ts` - Profile service
- `src/services/workspaces.ts` - Workspace service
- `src/hooks/use-profile.ts` - Profile hooks
- `src/hooks/use-workspaces.ts` - Workspace hooks
- `src/lib/query-client.ts` - Query configuration
- `src/lib/errors.ts` - Error classes
- `src/lib/toast.ts` - Toast utilities

---

## Next Phase

→ [Phase 7: State Management](./phase-07-state-management.md)

---

*Phase 6 establishes type-safe data fetching patterns.*
