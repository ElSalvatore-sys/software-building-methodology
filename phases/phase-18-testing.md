# Phase 18: Testing Strategy

**Unit, Integration, and End-to-End Testing**

---

## Overview

Implement comprehensive testing to ensure reliability, catch regressions, and enable confident deployments.

---

## Prerequisites

- [ ] Phase 17 (Performance) completed
- [ ] Core features stable
- [ ] Test infrastructure set up
- [ ] CI/CD pipeline ready

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 5, Section 5.5

**Key Principles:**
- "Test behavior, not implementation"
- "Pyramid: many unit, some integration, few E2E"
- "Test the critical path thoroughly"
- "Fast tests run on every commit"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| E2E testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |
| Database | supabase | - | `npx @supabase/mcp-server` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| React Testing | "React Testing Library best practices" | 8234962172f4a6ef |
| Playwright | "Playwright E2E testing" | playwright_source |
| Vitest | "Vitest testing Next.js" | vitest_source |

---

## Step-by-Step Execution

### Step 1: Testing Setup

```bash
# Install testing dependencies
npm install -D vitest @vitejs/plugin-react @testing-library/react @testing-library/jest-dom @testing-library/user-event msw happy-dom

# Install Playwright
npm install -D @playwright/test
npx playwright install
```

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'happy-dom',
    globals: true,
    setupFiles: ['./tests/setup.ts'],
    include: ['**/*.{test,spec}.{ts,tsx}'],
    exclude: ['**/node_modules/**', '**/e2e/**'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'tests/',
        '**/*.d.ts',
        '**/*.config.*',
        '**/types/',
      ],
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

```typescript
// tests/setup.ts
import '@testing-library/jest-dom'
import { afterAll, afterEach, beforeAll } from 'vitest'
import { cleanup } from '@testing-library/react'
import { setupServer } from 'msw/node'
import { handlers } from './mocks/handlers'

// MSW server for API mocking
export const server = setupServer(...handlers)

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => {
  cleanup()
  server.resetHandlers()
})
afterAll(() => server.close())
```

```typescript
// tests/mocks/handlers.ts
import { http, HttpResponse } from 'msw'

export const handlers = [
  // Auth handlers
  http.post('/auth/v1/token', () => {
    return HttpResponse.json({
      access_token: 'mock-access-token',
      token_type: 'bearer',
      expires_in: 3600,
      user: {
        id: 'user-123',
        email: 'test@example.com',
      },
    })
  }),

  // API handlers
  http.get('/api/workspaces', () => {
    return HttpResponse.json([
      { id: 'ws-1', name: 'Test Workspace', slug: 'test-workspace' },
    ])
  }),

  http.get('/api/tasks', ({ request }) => {
    const url = new URL(request.url)
    const workspaceId = url.searchParams.get('workspaceId')
    return HttpResponse.json({
      tasks: [
        { id: 'task-1', title: 'Test Task', status: 'todo', workspace_id: workspaceId },
      ],
      total: 1,
    })
  }),
]
```

**Verification:**
- [ ] Vitest configured
- [ ] MSW handlers set up
- [ ] Test utilities ready

---

### Step 2: Unit Tests

```typescript
// src/lib/__tests__/validation.test.ts
import { describe, it, expect } from 'vitest'
import { emailSchema, passwordSchema, sanitizeHtml, validateUrl } from '../validation'

describe('validation', () => {
  describe('emailSchema', () => {
    it('accepts valid emails', () => {
      expect(emailSchema.parse('test@example.com')).toBe('test@example.com')
      expect(emailSchema.parse('  Test@Example.COM  ')).toBe('test@example.com')
    })

    it('rejects invalid emails', () => {
      expect(() => emailSchema.parse('invalid')).toThrow()
      expect(() => emailSchema.parse('test@')).toThrow()
      expect(() => emailSchema.parse('@example.com')).toThrow()
    })
  })

  describe('passwordSchema', () => {
    it('accepts valid passwords', () => {
      expect(() => passwordSchema.parse('SecurePass1!')).not.toThrow()
    })

    it('rejects weak passwords', () => {
      expect(() => passwordSchema.parse('short')).toThrow()
      expect(() => passwordSchema.parse('nouppercase1!')).toThrow()
      expect(() => passwordSchema.parse('NOLOWERCASE1!')).toThrow()
      expect(() => passwordSchema.parse('NoNumbers!')).toThrow()
      expect(() => passwordSchema.parse('NoSpecial1')).toThrow()
    })
  })

  describe('sanitizeHtml', () => {
    it('allows safe tags', () => {
      expect(sanitizeHtml('<b>bold</b>')).toBe('<b>bold</b>')
      expect(sanitizeHtml('<a href="https://example.com">link</a>')).toContain('href')
    })

    it('removes dangerous tags', () => {
      expect(sanitizeHtml('<script>alert("xss")</script>')).toBe('')
      expect(sanitizeHtml('<img onerror="alert(1)" src="x">')).not.toContain('onerror')
    })
  })

  describe('validateUrl', () => {
    it('accepts valid URLs', () => {
      expect(validateUrl('https://example.com')).toBe('https://example.com/')
      expect(validateUrl('http://test.com/path?query=1')).toContain('test.com')
    })

    it('rejects invalid URLs', () => {
      expect(validateUrl('javascript:alert(1)')).toBeNull()
      expect(validateUrl('ftp://files.com')).toBeNull()
    })

    it('validates allowed domains', () => {
      expect(validateUrl('https://example.com', ['example.com'])).toBeTruthy()
      expect(validateUrl('https://evil.com', ['example.com'])).toBeNull()
    })
  })
})
```

```typescript
// src/services/__tests__/tasks.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { TaskService, createTaskSchema } from '../tasks'

// Mock supabase
vi.mock('@/lib/supabase', () => ({
  supabase: {
    auth: {
      getUser: vi.fn().mockResolvedValue({
        data: { user: { id: 'user-123' } },
      }),
    },
    from: vi.fn(() => ({
      insert: vi.fn().mockReturnThis(),
      select: vi.fn().mockReturnThis(),
      single: vi.fn().mockResolvedValue({
        data: { id: 'task-1', title: 'Test Task' },
        error: null,
      }),
    })),
  },
}))

describe('TaskService', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  describe('createTaskSchema', () => {
    it('validates correct input', () => {
      const input = {
        workspace_id: '550e8400-e29b-41d4-a716-446655440000',
        title: 'Test Task',
        priority: 'medium',
      }
      expect(() => createTaskSchema.parse(input)).not.toThrow()
    })

    it('rejects missing required fields', () => {
      expect(() => createTaskSchema.parse({})).toThrow()
      expect(() => createTaskSchema.parse({ workspace_id: 'invalid' })).toThrow()
    })
  })

  describe('create', () => {
    it('creates a task with valid input', async () => {
      const input = {
        workspace_id: '550e8400-e29b-41d4-a716-446655440000',
        title: 'Test Task',
      }

      const result = await TaskService.create(input)

      expect(result).toHaveProperty('id')
      expect(result.title).toBe('Test Task')
    })
  })
})
```

**Verification:**
- [ ] Unit tests for utilities
- [ ] Unit tests for services
- [ ] Mocking working correctly

---

### Step 3: Component Tests

```typescript
// src/components/__tests__/button.test.tsx
import { describe, it, expect, vi } from 'vitest'
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { Button } from '../ui/button'

describe('Button', () => {
  it('renders with text', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByRole('button', { name: 'Click me' })).toBeInTheDocument()
  })

  it('handles click events', async () => {
    const user = userEvent.setup()
    const onClick = vi.fn()

    render(<Button onClick={onClick}>Click me</Button>)
    await user.click(screen.getByRole('button'))

    expect(onClick).toHaveBeenCalledTimes(1)
  })

  it('can be disabled', () => {
    render(<Button disabled>Click me</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })

  it('shows loading state', () => {
    render(<Button loading>Click me</Button>)
    expect(screen.getByRole('button')).toHaveAttribute('aria-busy', 'true')
  })
})
```

```typescript
// src/components/__tests__/task-list.test.tsx
import { describe, it, expect, vi } from 'vitest'
import { render, screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { TaskList } from '../features/tasks/task-list'

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false },
    },
  })
  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
  )
}

// Mock the hooks
vi.mock('@/hooks/use-tasks', () => ({
  useTasks: vi.fn().mockReturnValue({
    data: {
      tasks: [
        { id: '1', title: 'Task 1', status: 'todo', priority: 'high' },
        { id: '2', title: 'Task 2', status: 'done', priority: 'low' },
      ],
      total: 2,
    },
    isLoading: false,
    error: null,
  }),
  useCompleteTask: vi.fn().mockReturnValue({
    mutate: vi.fn(),
    isPending: false,
  }),
  useDeleteTask: vi.fn().mockReturnValue({
    mutate: vi.fn(),
    isPending: false,
  }),
}))

vi.mock('@/stores', () => ({
  useWorkspaceStore: vi.fn().mockReturnValue({
    currentWorkspaceId: 'ws-123',
  }),
}))

describe('TaskList', () => {
  it('renders tasks', async () => {
    render(<TaskList onCreateClick={vi.fn()} />, { wrapper: createWrapper() })

    await waitFor(() => {
      expect(screen.getByText('Task 1')).toBeInTheDocument()
      expect(screen.getByText('Task 2')).toBeInTheDocument()
    })
  })

  it('shows empty state when no tasks', async () => {
    const { useTasks } = await import('@/hooks/use-tasks')
    vi.mocked(useTasks).mockReturnValue({
      data: { tasks: [], total: 0 },
      isLoading: false,
      error: null,
    } as any)

    render(<TaskList onCreateClick={vi.fn()} />, { wrapper: createWrapper() })

    await waitFor(() => {
      expect(screen.getByText(/no tasks yet/i)).toBeInTheDocument()
    })
  })

  it('shows loading state', async () => {
    const { useTasks } = await import('@/hooks/use-tasks')
    vi.mocked(useTasks).mockReturnValue({
      data: null,
      isLoading: true,
      error: null,
    } as any)

    render(<TaskList onCreateClick={vi.fn()} />, { wrapper: createWrapper() })

    expect(screen.getByRole('status')).toBeInTheDocument() // Loading spinner
  })
})
```

**Verification:**
- [ ] Component tests passing
- [ ] User interactions tested
- [ ] Loading/error states covered

---

### Step 4: Integration Tests

```typescript
// tests/integration/auth.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest'
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_ANON_KEY!
)

describe('Auth Integration', () => {
  const testEmail = `test-${Date.now()}@example.com`
  const testPassword = 'TestPassword123!'

  afterEach(async () => {
    // Cleanup: sign out
    await supabase.auth.signOut()
  })

  it('can sign up a new user', async () => {
    const { data, error } = await supabase.auth.signUp({
      email: testEmail,
      password: testPassword,
    })

    expect(error).toBeNull()
    expect(data.user).toBeDefined()
    expect(data.user?.email).toBe(testEmail)
  })

  it('creates a profile on signup', async () => {
    const { data: authData } = await supabase.auth.signUp({
      email: `profile-test-${Date.now()}@example.com`,
      password: testPassword,
    })

    // Wait for trigger to create profile
    await new Promise((r) => setTimeout(r, 1000))

    const { data: profile } = await supabase
      .from('profiles')
      .select('*')
      .eq('id', authData.user?.id)
      .single()

    expect(profile).toBeDefined()
    expect(profile?.email).toBe(authData.user?.email)
  })

  it('enforces RLS on profiles', async () => {
    // Without auth, should not be able to read profiles
    const { data, error } = await supabase
      .from('profiles')
      .select('*')

    // Should return empty array due to RLS
    expect(data).toEqual([])
  })
})
```

```typescript
// tests/integration/tasks.test.ts
import { describe, it, expect, beforeAll, afterAll } from 'vitest'
import { createClient } from '@supabase/supabase-js'

describe('Tasks Integration', () => {
  let supabase: ReturnType<typeof createClient>
  let workspaceId: string
  let userId: string

  beforeAll(async () => {
    supabase = createClient(
      process.env.SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_ROLE_KEY!
    )

    // Create test user and workspace
    const { data: user } = await supabase.auth.admin.createUser({
      email: `test-${Date.now()}@example.com`,
      password: 'TestPassword123!',
      email_confirm: true,
    })
    userId = user.user!.id

    const { data: workspace } = await supabase
      .from('workspaces')
      .insert({ name: 'Test Workspace', slug: `test-${Date.now()}`, created_by: userId })
      .select()
      .single()
    workspaceId = workspace.id

    // Add user as member
    await supabase.from('workspace_members').insert({
      workspace_id: workspaceId,
      user_id: userId,
      role: 'owner',
    })
  })

  afterAll(async () => {
    // Cleanup
    await supabase.from('workspaces').delete().eq('id', workspaceId)
    await supabase.auth.admin.deleteUser(userId)
  })

  it('can create a task', async () => {
    const { data, error } = await supabase
      .from('tasks')
      .insert({
        workspace_id: workspaceId,
        title: 'Test Task',
        created_by: userId,
      })
      .select()
      .single()

    expect(error).toBeNull()
    expect(data?.title).toBe('Test Task')
    expect(data?.status).toBe('todo')
  })

  it('can list tasks with filters', async () => {
    // Create some tasks
    await supabase.from('tasks').insert([
      { workspace_id: workspaceId, title: 'Task 1', status: 'todo', created_by: userId },
      { workspace_id: workspaceId, title: 'Task 2', status: 'done', created_by: userId },
    ])

    const { data } = await supabase
      .from('tasks')
      .select('*')
      .eq('workspace_id', workspaceId)
      .eq('status', 'todo')

    expect(data?.length).toBeGreaterThan(0)
    expect(data?.every((t) => t.status === 'todo')).toBe(true)
  })
})
```

**Verification:**
- [ ] Auth integration tests passing
- [ ] Database integration tests passing
- [ ] RLS policies tested

---

### Step 5: E2E Tests with Playwright

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ['list'],
    ['html', { outputFolder: 'playwright-report' }],
  ],
  use: {
    baseURL: process.env.PLAYWRIGHT_BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'mobile',
      use: { ...devices['iPhone 12'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
})
```

```typescript
// tests/e2e/auth.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Authentication', () => {
  test('can sign up', async ({ page }) => {
    await page.goto('/auth/signup')

    await page.fill('[data-testid="email-input"]', `test-${Date.now()}@example.com`)
    await page.fill('[data-testid="password-input"]', 'SecurePass123!')
    await page.fill('[data-testid="name-input"]', 'Test User')
    await page.click('[data-testid="signup-button"]')

    // Should redirect to verify email page or dashboard
    await expect(page).toHaveURL(/\/(verify|dashboard)/)
  })

  test('can sign in', async ({ page }) => {
    await page.goto('/auth/login')

    await page.fill('[data-testid="email-input"]', 'existing@example.com')
    await page.fill('[data-testid="password-input"]', 'ExistingPass123!')
    await page.click('[data-testid="login-button"]')

    await expect(page).toHaveURL('/dashboard')
  })

  test('shows error for invalid credentials', async ({ page }) => {
    await page.goto('/auth/login')

    await page.fill('[data-testid="email-input"]', 'wrong@example.com')
    await page.fill('[data-testid="password-input"]', 'WrongPassword!')
    await page.click('[data-testid="login-button"]')

    await expect(page.locator('[data-testid="error-message"]')).toBeVisible()
  })
})
```

```typescript
// tests/e2e/tasks.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Tasks', () => {
  test.beforeEach(async ({ page }) => {
    // Login before each test
    await page.goto('/auth/login')
    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.fill('[data-testid="password-input"]', 'TestPassword123!')
    await page.click('[data-testid="login-button"]')
    await expect(page).toHaveURL('/dashboard')
  })

  test('can create a task', async ({ page }) => {
    await page.click('[data-testid="create-task-button"]')
    await page.fill('[data-testid="task-title"]', 'E2E Test Task')
    await page.fill('[data-testid="task-description"]', 'Created by Playwright')
    await page.click('[data-testid="submit-task"]')

    await expect(page.locator('text=E2E Test Task')).toBeVisible()
  })

  test('can complete a task', async ({ page }) => {
    // Create a task first
    await page.click('[data-testid="create-task-button"]')
    await page.fill('[data-testid="task-title"]', 'Task to Complete')
    await page.click('[data-testid="submit-task"]')

    // Complete it
    const checkbox = page.locator('[data-testid="task-checkbox"]').first()
    await checkbox.click()

    // Verify it's marked as done
    await expect(checkbox).toBeChecked()
  })

  test('can filter tasks', async ({ page }) => {
    await page.click('[data-testid="filter-status"]')
    await page.click('[data-testid="filter-option-done"]')

    // All visible tasks should be completed
    const tasks = page.locator('[data-testid="task-item"]')
    const count = await tasks.count()

    for (let i = 0; i < count; i++) {
      const checkbox = tasks.nth(i).locator('[data-testid="task-checkbox"]')
      await expect(checkbox).toBeChecked()
    }
  })
})
```

**Verification:**
- [ ] Playwright configured
- [ ] Auth E2E tests passing
- [ ] Task E2E tests passing
- [ ] Mobile tests included

---

### Step 6: CI/CD Integration

```yaml
# .github/workflows/test.yml
name: Test

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run unit tests
        run: npm run test:unit -- --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Run E2E tests
        run: npm run test:e2e
        env:
          PLAYWRIGHT_BASE_URL: ${{ secrets.STAGING_URL }}

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

**Verification:**
- [ ] CI running tests
- [ ] Coverage reporting
- [ ] E2E tests in CI

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Unit test coverage > 80%
- [ ] Integration tests passing
- [ ] E2E tests for critical paths
- [ ] CI pipeline green
- [ ] No flaky tests

### Testing Pyramid

| Level | Count | Coverage |
|-------|-------|----------|
| Unit | 100+ | 80%+ |
| Integration | 20+ | Critical paths |
| E2E | 10+ | User journeys |

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Flaky tests | Timing issues | Use proper waits, not timeouts |
| Slow tests | Database calls | Mock external dependencies |
| Test pollution | Shared state | Reset state between tests |
| CI failures | Environment differences | Match CI to local environment |

---

## Files Created/Modified

- `vitest.config.ts` - Vitest configuration
- `playwright.config.ts` - Playwright configuration
- `tests/setup.ts` - Test setup
- `tests/mocks/handlers.ts` - MSW handlers
- `tests/e2e/*.spec.ts` - E2E tests
- `.github/workflows/test.yml` - CI workflow

---

## Next Phase

→ [Phase 19: Deployment](./phase-19-deployment.md)

---

*Phase 18 ensures your SaaS is reliable and well-tested.*
