# Phase 7: State Management

**Client State, Server State, and Forms**

---

## Overview

Implement proper state management patterns: TanStack Query for server state, Zustand for client state, and React Hook Form with Zod for forms.

---

## Prerequisites

- [ ] Phase 6 (API Layer) completed
- [ ] TanStack Query configured
- [ ] Zod validation schemas created

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 21

**Key Principles:**
- "Server state ≠ Client state - Use the right tool for each"
- "TanStack Query for server state (caching, sync, background updates)"
- "Zustand for client state (UI state, preferences, local-only data)"
- "React Hook Form for forms (performance, validation, DX)"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| No specific MCPs - code patterns | - | - | - |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| Zustand | "Zustand store patterns" | f638a6eb22ee6046 |
| React Hook Form | "React Hook Form Zod" | cdc96a2a75ab6ef2 |
| Zod | "Zod form validation" | a2c3772c3fc50f03 |

---

## Step-by-Step Execution

### Step 1: Set Up Zustand for Client State

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="Zustand store TypeScript",
    source_id="f638a6eb22ee6046"
)
```

Install Zustand:

```bash
npm install zustand
```

Create `src/stores/ui-store.ts`:

```typescript
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface UIState {
  // Sidebar state
  sidebarOpen: boolean
  sidebarCollapsed: boolean

  // Modal state
  activeModal: string | null
  modalData: Record<string, unknown>

  // Actions
  toggleSidebar: () => void
  collapseSidebar: () => void
  expandSidebar: () => void
  openModal: (modalId: string, data?: Record<string, unknown>) => void
  closeModal: () => void
}

export const useUIStore = create<UIState>()(
  persist(
    (set) => ({
      // Initial state
      sidebarOpen: true,
      sidebarCollapsed: false,
      activeModal: null,
      modalData: {},

      // Actions
      toggleSidebar: () =>
        set((state) => ({ sidebarOpen: !state.sidebarOpen })),

      collapseSidebar: () =>
        set({ sidebarCollapsed: true }),

      expandSidebar: () =>
        set({ sidebarCollapsed: false }),

      openModal: (modalId, data = {}) =>
        set({ activeModal: modalId, modalData: data }),

      closeModal: () =>
        set({ activeModal: null, modalData: {} }),
    }),
    {
      name: 'ui-store',
      partialize: (state) => ({
        sidebarCollapsed: state.sidebarCollapsed,
      }),
    }
  )
)
```

Create `src/stores/workspace-store.ts`:

```typescript
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface WorkspaceState {
  // Current workspace
  currentWorkspaceId: string | null
  recentWorkspaceIds: string[]

  // Actions
  setCurrentWorkspace: (id: string) => void
  clearCurrentWorkspace: () => void
}

export const useWorkspaceStore = create<WorkspaceState>()(
  persist(
    (set, get) => ({
      currentWorkspaceId: null,
      recentWorkspaceIds: [],

      setCurrentWorkspace: (id) => {
        const recent = get().recentWorkspaceIds.filter((wId) => wId !== id)
        set({
          currentWorkspaceId: id,
          recentWorkspaceIds: [id, ...recent].slice(0, 5),
        })
      },

      clearCurrentWorkspace: () =>
        set({ currentWorkspaceId: null }),
    }),
    {
      name: 'workspace-store',
    }
  )
)
```

**Verification:**
- [ ] Zustand installed
- [ ] UI store created
- [ ] Workspace store created
- [ ] Persistence working

---

### Step 2: Create Settings Store

Create `src/stores/settings-store.ts`:

```typescript
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

type Theme = 'light' | 'dark' | 'system'
type Locale = 'en' | 'de'

interface SettingsState {
  // Appearance
  theme: Theme
  reducedMotion: boolean

  // Localization
  locale: Locale
  timezone: string

  // Notifications
  emailNotifications: boolean
  pushNotifications: boolean
  soundEnabled: boolean

  // Actions
  setTheme: (theme: Theme) => void
  setLocale: (locale: Locale) => void
  setTimezone: (timezone: string) => void
  toggleEmailNotifications: () => void
  togglePushNotifications: () => void
  toggleSound: () => void
  setReducedMotion: (reduced: boolean) => void
}

export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      // Initial state
      theme: 'system',
      reducedMotion: false,
      locale: 'en',
      timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
      emailNotifications: true,
      pushNotifications: true,
      soundEnabled: true,

      // Actions
      setTheme: (theme) => set({ theme }),
      setLocale: (locale) => set({ locale }),
      setTimezone: (timezone) => set({ timezone }),
      toggleEmailNotifications: () =>
        set((state) => ({ emailNotifications: !state.emailNotifications })),
      togglePushNotifications: () =>
        set((state) => ({ pushNotifications: !state.pushNotifications })),
      toggleSound: () =>
        set((state) => ({ soundEnabled: !state.soundEnabled })),
      setReducedMotion: (reduced) => set({ reducedMotion: reduced }),
    }),
    {
      name: 'settings-store',
    }
  )
)
```

**Verification:**
- [ ] Settings store created
- [ ] Theme preference persisted
- [ ] Locale preference persisted

---

### Step 3: Set Up React Hook Form

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="React Hook Form Zod resolver",
    source_id="cdc96a2a75ab6ef2"
)
```

Install React Hook Form and Zod resolver:

```bash
npm install react-hook-form @hookform/resolvers
```

Create `src/components/forms/profile-form.tsx`:

```typescript
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { profileSchema, type ProfileInput } from '@/lib/validations'
import { useUpdateProfile } from '@/hooks/use-profile'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from '@/components/ui/form'
import { showSuccess, showError } from '@/lib/toast'
import { Loader2 } from 'lucide-react'

interface ProfileFormProps {
  defaultValues?: Partial<ProfileInput>
  onSuccess?: () => void
}

export function ProfileForm({ defaultValues, onSuccess }: ProfileFormProps) {
  const updateProfile = useUpdateProfile()

  const form = useForm<ProfileInput>({
    resolver: zodResolver(profileSchema),
    defaultValues: {
      full_name: '',
      avatar_url: '',
      ...defaultValues,
    },
  })

  const onSubmit = async (data: ProfileInput) => {
    try {
      await updateProfile.mutateAsync(data)
      showSuccess('Profile updated successfully')
      onSuccess?.()
    } catch (error) {
      showError(error)
    }
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        <FormField
          control={form.control}
          name="full_name"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Full Name</FormLabel>
              <FormControl>
                <Input placeholder="John Doe" {...field} />
              </FormControl>
              <FormDescription>
                This is your public display name.
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="avatar_url"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Avatar URL</FormLabel>
              <FormControl>
                <Input placeholder="https://example.com/avatar.jpg" {...field} />
              </FormControl>
              <FormDescription>
                URL to your profile picture.
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        <Button type="submit" disabled={updateProfile.isPending}>
          {updateProfile.isPending && (
            <Loader2 className="mr-2 h-4 w-4 animate-spin" />
          )}
          Save Changes
        </Button>
      </form>
    </Form>
  )
}
```

Create `src/components/forms/workspace-form.tsx`:

```typescript
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { createWorkspaceSchema, type CreateWorkspaceInput } from '@/lib/validations'
import { useCreateWorkspace } from '@/hooks/use-workspaces'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from '@/components/ui/form'
import { showSuccess, showError } from '@/lib/toast'
import { Loader2 } from 'lucide-react'

interface WorkspaceFormProps {
  onSuccess?: () => void
}

export function WorkspaceForm({ onSuccess }: WorkspaceFormProps) {
  const createWorkspace = useCreateWorkspace()

  const form = useForm<CreateWorkspaceInput>({
    resolver: zodResolver(createWorkspaceSchema),
    defaultValues: {
      name: '',
      slug: '',
    },
  })

  // Auto-generate slug from name
  const watchName = form.watch('name')
  const generateSlug = (name: string) => {
    return name
      .toLowerCase()
      .replace(/[^a-z0-9]+/g, '-')
      .replace(/^-|-$/g, '')
  }

  const onSubmit = async (data: CreateWorkspaceInput) => {
    try {
      await createWorkspace.mutateAsync(data)
      showSuccess('Workspace created successfully')
      form.reset()
      onSuccess?.()
    } catch (error) {
      showError(error)
    }
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        <FormField
          control={form.control}
          name="name"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Workspace Name</FormLabel>
              <FormControl>
                <Input
                  placeholder="My Workspace"
                  {...field}
                  onChange={(e) => {
                    field.onChange(e)
                    // Auto-fill slug if empty or matches previous auto-generated
                    const currentSlug = form.getValues('slug')
                    const prevAutoSlug = generateSlug(field.value)
                    if (!currentSlug || currentSlug === prevAutoSlug) {
                      form.setValue('slug', generateSlug(e.target.value))
                    }
                  }}
                />
              </FormControl>
              <FormDescription>
                The display name for your workspace.
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="slug"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Workspace URL</FormLabel>
              <FormControl>
                <div className="flex items-center">
                  <span className="text-muted-foreground text-sm mr-2">
                    app.yoursite.com/
                  </span>
                  <Input placeholder="my-workspace" {...field} />
                </div>
              </FormControl>
              <FormDescription>
                The URL-friendly identifier for your workspace.
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        <Button type="submit" disabled={createWorkspace.isPending}>
          {createWorkspace.isPending && (
            <Loader2 className="mr-2 h-4 w-4 animate-spin" />
          )}
          Create Workspace
        </Button>
      </form>
    </Form>
  )
}
```

**Verification:**
- [ ] React Hook Form installed
- [ ] Zod resolver working
- [ ] Profile form created
- [ ] Workspace form created

---

### Step 4: Create Form Components Index

Add shadcn Form component:

```bash
npx shadcn@latest add form
```

This creates `src/components/ui/form.tsx` with all necessary form primitives.

**Verification:**
- [ ] Form component installed
- [ ] FormField working
- [ ] Validation messages showing

---

### Step 5: Implement URL State with nuqs

For shareable URL state (filters, pagination, etc.):

```bash
npm install nuqs
```

Create `src/hooks/use-url-state.ts`:

```typescript
import { parseAsInteger, parseAsString, useQueryState } from 'nuqs'

// Pagination
export function usePaginationState() {
  const [page, setPage] = useQueryState('page', parseAsInteger.withDefault(1))
  const [limit, setLimit] = useQueryState('limit', parseAsInteger.withDefault(20))

  return {
    page,
    setPage,
    limit,
    setLimit,
    offset: (page - 1) * limit,
  }
}

// Search
export function useSearchState() {
  const [search, setSearch] = useQueryState('q', parseAsString.withDefault(''))
  return { search, setSearch }
}

// Filters
export function useFilterState<T extends string>(
  key: string,
  defaultValue: T
) {
  const [filter, setFilter] = useQueryState(
    key,
    parseAsString.withDefault(defaultValue)
  )
  return { filter: filter as T, setFilter }
}
```

Example usage in a list component:

```typescript
import { usePaginationState, useSearchState, useFilterState } from '@/hooks/use-url-state'

export function ItemList() {
  const { page, setPage, limit, offset } = usePaginationState()
  const { search, setSearch } = useSearchState()
  const { filter: status, setFilter: setStatus } = useFilterState('status', 'all')

  // Use these values in your query
  const { data } = useItems({ page, limit, search, status })

  return (
    // Component with filters, search, pagination
    // All state is in URL and shareable
  )
}
```

**Verification:**
- [ ] nuqs installed
- [ ] URL state hooks created
- [ ] State syncs with URL

---

### Step 6: Create State Management Best Practices

Create `src/stores/index.ts` for store exports:

```typescript
// UI State
export { useUIStore } from './ui-store'

// Workspace State
export { useWorkspaceStore } from './workspace-store'

// Settings State
export { useSettingsStore } from './settings-store'
```

Document state patterns in `docs/state-management.md`:

```markdown
# State Management Patterns

## State Categories

### Server State (TanStack Query)
Use for: Data from API, cached data, background sync

- Profiles, workspaces, items from database
- Use `useQuery` for reads, `useMutation` for writes
- Handles caching, refetching, optimistic updates

### Client State (Zustand)
Use for: UI state, user preferences, local-only data

- Sidebar open/closed
- Theme preference
- Current workspace selection
- Modal state

### URL State (nuqs)
Use for: Shareable, bookmarkable state

- Search queries
- Filter selections
- Pagination
- Sort order

### Form State (React Hook Form)
Use for: Form inputs, validation

- Controlled inputs with uncontrolled performance
- Zod validation
- Error messages

## Best Practices

1. **Don't duplicate server state in client state**
   - Bad: Copy API data to Zustand
   - Good: Use TanStack Query, derive from cache

2. **Persist only necessary client state**
   - Persist: Theme, sidebar collapsed, recent items
   - Don't persist: Modal open, temp UI state

3. **Use URL state for shareable features**
   - Search params, filters, pagination
   - Users can share URLs with current view

4. **Colocate state with usage**
   - Local state stays in component
   - Lift only when needed
```

**Verification:**
- [ ] Store exports created
- [ ] Documentation written
- [ ] Patterns followed consistently

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Zustand stores created for client state
- [ ] React Hook Form integrated with forms
- [ ] Zod validation working in forms
- [ ] URL state working for shareable state
- [ ] State patterns documented
- [ ] No redundant state management

### Automated Checks

```bash
# Type check
npx tsc --noEmit

# Test forms manually
# - Submit with invalid data (should show errors)
# - Submit with valid data (should succeed)
# - Check URL updates with filters
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Form not validating | Missing resolver | Add zodResolver to useForm |
| State not persisting | Wrong persist config | Check partialize function |
| URL state not updating | Missing provider | Add NuqsAdapter to app |
| Zustand hydration issues | SSR mismatch | Use `skipHydration` or check mounted |

---

## Files Created/Modified

- `src/stores/ui-store.ts` - UI state
- `src/stores/workspace-store.ts` - Workspace state
- `src/stores/settings-store.ts` - Settings state
- `src/stores/index.ts` - Store exports
- `src/components/forms/profile-form.tsx` - Profile form
- `src/components/forms/workspace-form.tsx` - Workspace form
- `src/hooks/use-url-state.ts` - URL state hooks
- `docs/state-management.md` - Documentation

---

## Next Phase

→ [Phase 8: Core Features](./phase-08-core-features.md)

---

*Phase 7 establishes clear patterns for all application state.*
