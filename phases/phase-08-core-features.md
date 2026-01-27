# Phase 8: Core Features

**MVP Feature Implementation**

---

## Overview

Implement the core features that make your SaaS valuable. Focus on the critical path - the minimum features needed to deliver value to users.

---

## Prerequisites

- [ ] Phase 7 (State Management) completed
- [ ] State patterns established
- [ ] API layer functional
- [ ] Core UI components ready

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 4, Section 4.2

**Key Principles:**
- "Build the feature development loop: Understand → Design → Implement → Test → Review → Ship"
- "Order of implementation: Database → Service → UI → Integration"
- "Feature:Fix ratio above 2:1 - If below, you have technical debt"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database changes | supabase | - | `npx @supabase/mcp-server` |
| Code management | github | - | `npx @modelcontextprotocol/server-github` |
| Testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| React patterns | "React component patterns" | 8234962172f4a6ef |
| Supabase queries | "Supabase complex queries" | 47d0203a7b9d285a |

---

## Step-by-Step Execution

### Step 1: Identify Core Features

Based on Phase 0 discovery, list the MVP features:

```markdown
## MVP Feature List

### Must Have (Launch Blockers)
1. [Feature 1] - Core value proposition
2. [Feature 2] - Essential for user flow
3. [Feature 3] - Required for monetization

### Should Have (Post-Launch Priority)
1. [Feature 4]
2. [Feature 5]

### Nice to Have (Future)
1. [Feature 6]
2. [Feature 7]
```

**Example for a task management SaaS:**
- Must Have: Create/edit/delete tasks, task lists, basic filtering
- Should Have: Due dates, assignments, tags
- Nice to Have: Time tracking, recurring tasks, integrations

**Verification:**
- [ ] MVP features identified
- [ ] Features prioritized
- [ ] Scope is realistic

---

### Step 2: Feature Development Loop

For each feature, follow this pattern:

#### 2.1: Understand
- What problem does this feature solve?
- What's the user story?
- What's the acceptance criteria?

#### 2.2: Design (Light)
- Database schema changes
- API endpoints needed
- UI components required

#### 2.3: Implement

**Database Migration:**
```sql
-- Example: Tasks table
CREATE TABLE public.tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
  created_by UUID NOT NULL REFERENCES public.profiles(id),
  assigned_to UUID REFERENCES public.profiles(id),
  title TEXT NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'todo' CHECK (status IN ('todo', 'in_progress', 'done')),
  priority TEXT DEFAULT 'medium' CHECK (priority IN ('low', 'medium', 'high')),
  due_date TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_tasks_workspace ON public.tasks(workspace_id);
CREATE INDEX idx_tasks_status ON public.tasks(status);
CREATE INDEX idx_tasks_assigned ON public.tasks(assigned_to);

ALTER TABLE public.tasks ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Workspace members can view tasks"
  ON public.tasks FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM public.workspace_members
      WHERE workspace_id = tasks.workspace_id
      AND user_id = auth.uid()
    )
  );

CREATE POLICY "Workspace members can create tasks"
  ON public.tasks FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM public.workspace_members
      WHERE workspace_id = tasks.workspace_id
      AND user_id = auth.uid()
    )
  );

CREATE POLICY "Task creator or assignee can update"
  ON public.tasks FOR UPDATE
  USING (
    created_by = auth.uid() OR assigned_to = auth.uid()
  );

CREATE TRIGGER update_tasks_updated_at
  BEFORE UPDATE ON public.tasks
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at();
```

**Service Layer:**
```typescript
// src/services/tasks.ts
import { supabase } from '@/lib/supabase'
import { z } from 'zod'

export const createTaskSchema = z.object({
  workspace_id: z.string().uuid(),
  title: z.string().min(1).max(200),
  description: z.string().optional(),
  assigned_to: z.string().uuid().optional(),
  priority: z.enum(['low', 'medium', 'high']).default('medium'),
  due_date: z.string().datetime().optional(),
})

export type CreateTaskInput = z.infer<typeof createTaskSchema>

export class TaskService {
  static async create(input: CreateTaskInput) {
    const validated = createTaskSchema.parse(input)
    const { data: { user } } = await supabase.auth.getUser()
    if (!user) throw new Error('Not authenticated')

    const { data, error } = await supabase
      .from('tasks')
      .insert({ ...validated, created_by: user.id })
      .select()
      .single()

    if (error) throw error
    return data
  }

  static async list(workspaceId: string, options?: {
    status?: string
    assignedTo?: string
    limit?: number
    offset?: number
  }) {
    let query = supabase
      .from('tasks')
      .select('*, assigned_user:profiles!assigned_to(*)', { count: 'exact' })
      .eq('workspace_id', workspaceId)
      .order('created_at', { ascending: false })

    if (options?.status) {
      query = query.eq('status', options.status)
    }
    if (options?.assignedTo) {
      query = query.eq('assigned_to', options.assignedTo)
    }
    if (options?.limit) {
      query = query.limit(options.limit)
    }
    if (options?.offset) {
      query = query.range(options.offset, options.offset + (options.limit || 20) - 1)
    }

    const { data, error, count } = await query

    if (error) throw error
    return { tasks: data, total: count }
  }

  static async update(id: string, updates: Partial<CreateTaskInput>) {
    const { data, error } = await supabase
      .from('tasks')
      .update(updates)
      .eq('id', id)
      .select()
      .single()

    if (error) throw error
    return data
  }

  static async delete(id: string) {
    const { error } = await supabase
      .from('tasks')
      .delete()
      .eq('id', id)

    if (error) throw error
  }

  static async complete(id: string) {
    return this.update(id, {
      status: 'done' as any,
      completed_at: new Date().toISOString() as any,
    })
  }
}
```

**React Query Hooks:**
```typescript
// src/hooks/use-tasks.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { TaskService, type CreateTaskInput } from '@/services/tasks'

export const taskKeys = {
  all: ['tasks'] as const,
  lists: () => [...taskKeys.all, 'list'] as const,
  list: (workspaceId: string, filters?: object) =>
    [...taskKeys.lists(), workspaceId, filters] as const,
  detail: (id: string) => [...taskKeys.all, 'detail', id] as const,
}

export function useTasks(workspaceId: string, options?: {
  status?: string
  assignedTo?: string
  page?: number
  limit?: number
}) {
  return useQuery({
    queryKey: taskKeys.list(workspaceId, options),
    queryFn: () => TaskService.list(workspaceId, {
      ...options,
      offset: ((options?.page || 1) - 1) * (options?.limit || 20),
    }),
    enabled: !!workspaceId,
  })
}

export function useCreateTask() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (input: CreateTaskInput) => TaskService.create(input),
    onSuccess: (_, variables) => {
      queryClient.invalidateQueries({
        queryKey: taskKeys.list(variables.workspace_id),
      })
    },
  })
}

export function useUpdateTask() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: ({ id, ...updates }: { id: string } & Partial<CreateTaskInput>) =>
      TaskService.update(id, updates),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: taskKeys.lists() })
    },
  })
}

export function useDeleteTask() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (id: string) => TaskService.delete(id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: taskKeys.lists() })
    },
  })
}

export function useCompleteTask() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (id: string) => TaskService.complete(id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: taskKeys.lists() })
    },
  })
}
```

**UI Components:**
```typescript
// src/components/features/tasks/task-list.tsx
import { useTasks, useCompleteTask, useDeleteTask } from '@/hooks/use-tasks'
import { useWorkspaceStore } from '@/stores'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { Badge } from '@/components/ui/badge'
import { Checkbox } from '@/components/ui/checkbox'
import { EmptyState } from '@/components/ui/empty-state'
import { LoadingSpinner } from '@/components/ui/loading-spinner'
import { ListTodo, Plus, Trash2 } from 'lucide-react'

interface TaskListProps {
  onCreateClick: () => void
}

export function TaskList({ onCreateClick }: TaskListProps) {
  const { currentWorkspaceId } = useWorkspaceStore()
  const { data, isLoading, error } = useTasks(currentWorkspaceId || '')
  const completeTask = useCompleteTask()
  const deleteTask = useDeleteTask()

  if (!currentWorkspaceId) {
    return <EmptyState
      icon={ListTodo}
      title="No workspace selected"
      description="Select a workspace to view tasks"
    />
  }

  if (isLoading) {
    return (
      <div className="flex justify-center py-8">
        <LoadingSpinner />
      </div>
    )
  }

  if (error) {
    return (
      <div className="text-center py-8 text-destructive">
        Failed to load tasks
      </div>
    )
  }

  if (!data?.tasks?.length) {
    return (
      <EmptyState
        icon={ListTodo}
        title="No tasks yet"
        description="Create your first task to get started"
        action={{ label: 'Create Task', onClick: onCreateClick }}
      />
    )
  }

  const priorityColors = {
    low: 'bg-gray-100 text-gray-800',
    medium: 'bg-yellow-100 text-yellow-800',
    high: 'bg-red-100 text-red-800',
  }

  return (
    <div className="space-y-3">
      {data.tasks.map((task) => (
        <Card key={task.id}>
          <CardContent className="flex items-center gap-4 py-4">
            <Checkbox
              checked={task.status === 'done'}
              onCheckedChange={() => completeTask.mutate(task.id)}
            />
            <div className="flex-1 min-w-0">
              <p className={`font-medium ${task.status === 'done' ? 'line-through text-muted-foreground' : ''}`}>
                {task.title}
              </p>
              {task.description && (
                <p className="text-sm text-muted-foreground truncate">
                  {task.description}
                </p>
              )}
            </div>
            <Badge className={priorityColors[task.priority as keyof typeof priorityColors]}>
              {task.priority}
            </Badge>
            <Button
              variant="ghost"
              size="icon"
              onClick={() => deleteTask.mutate(task.id)}
            >
              <Trash2 className="h-4 w-4" />
            </Button>
          </CardContent>
        </Card>
      ))}
    </div>
  )
}
```

#### 2.4: Test
- Test happy path
- Test error cases
- Test edge cases (empty states, limits)

#### 2.5: Review
- Code review checklist passed
- Types are correct
- No console.logs
- Error handling present

#### 2.6: Ship
- Merge to main
- Deploy automatically
- Verify in production

**Verification:**
- [ ] Feature loop completed for each MVP feature

---

### Step 3: Implement Remaining MVP Features

Repeat the feature development loop for each remaining MVP feature.

**Track progress:**

| Feature | DB | Service | Hooks | UI | Tests | Status |
|---------|:--:|:-------:|:-----:|:--:|:-----:|:------:|
| Feature 1 | ✓ | ✓ | ✓ | ✓ | ✓ | Done |
| Feature 2 | ✓ | ✓ | ✓ | | | In Progress |
| Feature 3 | | | | | | Todo |

---

### Step 4: Integration Testing

Write E2E tests for critical user flows:

```typescript
// tests/tasks.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Tasks', () => {
  test.beforeEach(async ({ page }) => {
    // Login and navigate to workspace
    await page.goto('/auth/login')
    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.fill('[data-testid="password-input"]', 'password')
    await page.click('[data-testid="login-button"]')
    await page.waitForURL('/dashboard')
  })

  test('user can create a task', async ({ page }) => {
    await page.click('[data-testid="create-task-button"]')
    await page.fill('[data-testid="task-title"]', 'New Task')
    await page.click('[data-testid="submit-task"]')

    await expect(page.locator('text=New Task')).toBeVisible()
  })

  test('user can complete a task', async ({ page }) => {
    // Create a task first
    await page.click('[data-testid="create-task-button"]')
    await page.fill('[data-testid="task-title"]', 'Task to Complete')
    await page.click('[data-testid="submit-task"]')

    // Complete it
    await page.click('[data-testid="task-checkbox"]')

    // Verify it's marked as done
    await expect(page.locator('[data-testid="task-checkbox"]')).toBeChecked()
  })

  test('user can delete a task', async ({ page }) => {
    // Create and delete
    await page.click('[data-testid="create-task-button"]')
    await page.fill('[data-testid="task-title"]', 'Task to Delete')
    await page.click('[data-testid="submit-task"]')

    await page.click('[data-testid="delete-task-button"]')
    await page.click('[data-testid="confirm-delete"]')

    await expect(page.locator('text=Task to Delete')).not.toBeVisible()
  })
})
```

**Verification:**
- [ ] E2E tests for all critical flows
- [ ] Tests passing

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] All MVP features implemented
- [ ] Feature:Fix ratio > 2:1
- [ ] E2E tests for critical paths
- [ ] No blocking bugs
- [ ] Performance acceptable (no obvious issues)

### Automated Checks

```bash
# Run all tests
npm run test:e2e

# Check TypeScript
npx tsc --noEmit

# Run linter
npm run lint
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Feature creep | No scope discipline | Stick to MVP list, defer nice-to-haves |
| Slow queries | Missing indexes | Add database indexes |
| RLS errors | Policy mismatch | Review RLS policies for new tables |
| State not updating | Cache not invalidated | Check queryClient.invalidateQueries |

---

## Files Created/Modified

- `supabase/migrations/xxx_features.sql` - Feature tables
- `src/services/[feature].ts` - Service layers
- `src/hooks/use-[feature].ts` - React Query hooks
- `src/components/features/[feature]/` - UI components
- `tests/[feature].spec.ts` - E2E tests

---

## Next Phase

→ [Phase 9: File Handling](./phase-09-file-handling.md)

---

*Phase 8 delivers the core value of your SaaS.*
