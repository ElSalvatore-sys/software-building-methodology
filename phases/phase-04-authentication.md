# Phase 4: Authentication

**Auth Provider Setup, Sessions, and OAuth**

---

## Overview

Implement authentication with Supabase Auth. Test auth flows thoroughly - auth bugs are the most embarrassing and damaging.

---

## Prerequisites

- [ ] Phase 3 (Database Design) completed
- [ ] Profiles table with RLS
- [ ] Profile creation trigger working
- [ ] Supabase client configured

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 3, Section 3.2

**Key Principles:**
- "Test auth and payments FIRST - Before any other features"
- "Bloghead had 37 auth-related commits - Even managed auth needs E2E tests"
- "Never build auth from scratch - Use Supabase Auth, Clerk, or Auth0"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Auth configuration | supabase | - | `npx @supabase/mcp-server` |
| E2E testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| Supabase Auth | "Supabase authentication setup" | 47d0203a7b9d285a |
| OAuth config | "Supabase OAuth providers" | 47d0203a7b9d285a |
| Session handling | "Supabase session management" | 47d0203a7b9d285a |

---

## Step-by-Step Execution

### Step 1: Create Auth Context

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="Supabase auth React context",
    source_id="47d0203a7b9d285a"
)
```

Create `src/context/AuthContext.tsx`:

```typescript
import { createContext, useContext, useEffect, useState, useCallback } from 'react'
import type { User, Session, AuthError } from '@supabase/supabase-js'
import { supabase } from '@/lib/supabase'

interface AuthContextType {
  user: User | null
  session: Session | null
  loading: boolean
  signIn: (email: string, password: string) => Promise<void>
  signUp: (email: string, password: string, metadata?: object) => Promise<void>
  signOut: () => Promise<void>
  signInWithGoogle: () => Promise<void>
  signInWithGithub: () => Promise<void>
  resetPassword: (email: string) => Promise<void>
  updatePassword: (password: string) => Promise<void>
}

const AuthContext = createContext<AuthContextType | undefined>(undefined)

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null)
  const [session, setSession] = useState<Session | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    // Get initial session
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session)
      setUser(session?.user ?? null)
      setLoading(false)
    })

    // Listen for auth changes
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      async (event, session) => {
        setSession(session)
        setUser(session?.user ?? null)
        setLoading(false)

        // Handle specific events
        if (event === 'SIGNED_OUT') {
          // Clear any cached data
        }
      }
    )

    return () => subscription.unsubscribe()
  }, [])

  const signIn = useCallback(async (email: string, password: string) => {
    const { error } = await supabase.auth.signInWithPassword({
      email,
      password,
    })
    if (error) throw error
  }, [])

  const signUp = useCallback(async (
    email: string,
    password: string,
    metadata?: object
  ) => {
    const { error } = await supabase.auth.signUp({
      email,
      password,
      options: {
        data: metadata,
        emailRedirectTo: `${window.location.origin}/auth/callback`,
      },
    })
    if (error) throw error
  }, [])

  const signOut = useCallback(async () => {
    const { error } = await supabase.auth.signOut()
    if (error) throw error
  }, [])

  const signInWithGoogle = useCallback(async () => {
    const { error } = await supabase.auth.signInWithOAuth({
      provider: 'google',
      options: {
        redirectTo: `${window.location.origin}/auth/callback`,
      },
    })
    if (error) throw error
  }, [])

  const signInWithGithub = useCallback(async () => {
    const { error } = await supabase.auth.signInWithOAuth({
      provider: 'github',
      options: {
        redirectTo: `${window.location.origin}/auth/callback`,
      },
    })
    if (error) throw error
  }, [])

  const resetPassword = useCallback(async (email: string) => {
    const { error } = await supabase.auth.resetPasswordForEmail(email, {
      redirectTo: `${window.location.origin}/auth/reset-password`,
    })
    if (error) throw error
  }, [])

  const updatePassword = useCallback(async (password: string) => {
    const { error } = await supabase.auth.updateUser({ password })
    if (error) throw error
  }, [])

  const value = {
    user,
    session,
    loading,
    signIn,
    signUp,
    signOut,
    signInWithGoogle,
    signInWithGithub,
    resetPassword,
    updatePassword,
  }

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  )
}

export function useAuth() {
  const context = useContext(AuthContext)
  if (context === undefined) {
    throw new Error('useAuth must be used within an AuthProvider')
  }
  return context
}
```

**Verification:**
- [ ] AuthContext created
- [ ] All auth methods implemented
- [ ] TypeScript types correct

---

### Step 2: Create Auth Pages

Create `src/pages/auth/LoginPage.tsx`:

```typescript
import { useState } from 'react'
import { useNavigate, Link } from 'react-router-dom'
import { useAuth } from '@/context/AuthContext'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from '@/components/ui/card'
import { Alert, AlertDescription } from '@/components/ui/alert'

export function LoginPage() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [error, setError] = useState<string | null>(null)
  const [loading, setLoading] = useState(false)
  const { signIn, signInWithGoogle, signInWithGithub } = useAuth()
  const navigate = useNavigate()

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    setError(null)
    setLoading(true)

    try {
      await signIn(email, password)
      navigate('/dashboard')
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to sign in')
    } finally {
      setLoading(false)
    }
  }

  const handleOAuthSignIn = async (provider: 'google' | 'github') => {
    setError(null)
    try {
      if (provider === 'google') {
        await signInWithGoogle()
      } else {
        await signInWithGithub()
      }
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to sign in')
    }
  }

  return (
    <div className="min-h-screen flex items-center justify-center p-4">
      <Card className="w-full max-w-md">
        <CardHeader>
          <CardTitle>Welcome back</CardTitle>
          <CardDescription>Sign in to your account</CardDescription>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleSubmit} className="space-y-4">
            {error && (
              <Alert variant="destructive" data-testid="error-message">
                <AlertDescription>{error}</AlertDescription>
              </Alert>
            )}

            <div className="space-y-2">
              <Label htmlFor="email">Email</Label>
              <Input
                id="email"
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
                data-testid="email-input"
              />
            </div>

            <div className="space-y-2">
              <Label htmlFor="password">Password</Label>
              <Input
                id="password"
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
                data-testid="password-input"
              />
            </div>

            <Button
              type="submit"
              className="w-full"
              disabled={loading}
              data-testid="login-button"
            >
              {loading ? 'Signing in...' : 'Sign In'}
            </Button>
          </form>

          <div className="relative my-6">
            <div className="absolute inset-0 flex items-center">
              <span className="w-full border-t" />
            </div>
            <div className="relative flex justify-center text-xs uppercase">
              <span className="bg-background px-2 text-muted-foreground">
                Or continue with
              </span>
            </div>
          </div>

          <div className="grid grid-cols-2 gap-4">
            <Button
              variant="outline"
              onClick={() => handleOAuthSignIn('google')}
              data-testid="google-login"
            >
              Google
            </Button>
            <Button
              variant="outline"
              onClick={() => handleOAuthSignIn('github')}
              data-testid="github-login"
            >
              GitHub
            </Button>
          </div>
        </CardContent>
        <CardFooter className="flex flex-col space-y-2">
          <Link
            to="/auth/forgot-password"
            className="text-sm text-muted-foreground hover:underline"
          >
            Forgot password?
          </Link>
          <p className="text-sm text-muted-foreground">
            Don't have an account?{' '}
            <Link to="/auth/signup" className="text-primary hover:underline">
              Sign up
            </Link>
          </p>
        </CardFooter>
      </Card>
    </div>
  )
}
```

Create similar pages for:
- `SignupPage.tsx` - Registration
- `ForgotPasswordPage.tsx` - Password reset request
- `ResetPasswordPage.tsx` - Password reset form
- `AuthCallbackPage.tsx` - OAuth callback handler

**Verification:**
- [ ] Login page created
- [ ] Signup page created
- [ ] Password reset flow created
- [ ] OAuth callback handler created

---

### Step 3: Create Auth Callback Handler

Create `src/pages/auth/AuthCallbackPage.tsx`:

```typescript
import { useEffect } from 'react'
import { useNavigate } from 'react-router-dom'
import { supabase } from '@/lib/supabase'

export function AuthCallbackPage() {
  const navigate = useNavigate()

  useEffect(() => {
    const handleCallback = async () => {
      const { data, error } = await supabase.auth.getSession()

      if (error) {
        console.error('Auth callback error:', error)
        navigate('/auth/login?error=callback_failed')
        return
      }

      if (data.session) {
        navigate('/dashboard')
      } else {
        navigate('/auth/login')
      }
    }

    handleCallback()
  }, [navigate])

  return (
    <div className="min-h-screen flex items-center justify-center">
      <p>Completing sign in...</p>
    </div>
  )
}
```

**Verification:**
- [ ] Callback handler created
- [ ] Handles success case
- [ ] Handles error case

---

### Step 4: Create Protected Route Component

Create `src/components/auth/ProtectedRoute.tsx`:

```typescript
import { Navigate, useLocation } from 'react-router-dom'
import { useAuth } from '@/context/AuthContext'

interface ProtectedRouteProps {
  children: React.ReactNode
  requireAdmin?: boolean
}

export function ProtectedRoute({ children, requireAdmin = false }: ProtectedRouteProps) {
  const { user, loading } = useAuth()
  const location = useLocation()

  if (loading) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-primary" />
      </div>
    )
  }

  if (!user) {
    return <Navigate to="/auth/login" state={{ from: location }} replace />
  }

  // Optional: Check for admin role
  // if (requireAdmin && user.role !== 'admin') {
  //   return <Navigate to="/dashboard" replace />
  // }

  return <>{children}</>
}
```

**Verification:**
- [ ] Protected route component created
- [ ] Loading state handled
- [ ] Redirect working

---

### Step 5: Configure OAuth Providers

In Supabase Dashboard:
1. Go to Authentication > Providers
2. Enable Google:
   - Create OAuth app in Google Cloud Console
   - Add Client ID and Secret
   - Set redirect URL: `https://your-project.supabase.co/auth/v1/callback`
3. Enable GitHub:
   - Create OAuth app in GitHub Settings
   - Add Client ID and Secret
   - Set redirect URL: `https://your-project.supabase.co/auth/v1/callback`

**Verification:**
- [ ] Google OAuth configured
- [ ] GitHub OAuth configured
- [ ] Redirect URLs correct

---

### Step 6: Set Up Auth Routing

Update `src/App.tsx`:

```typescript
import { BrowserRouter, Routes, Route } from 'react-router-dom'
import { AuthProvider } from '@/context/AuthContext'
import { ProtectedRoute } from '@/components/auth/ProtectedRoute'
import { LoginPage } from '@/pages/auth/LoginPage'
import { SignupPage } from '@/pages/auth/SignupPage'
import { AuthCallbackPage } from '@/pages/auth/AuthCallbackPage'
import { ForgotPasswordPage } from '@/pages/auth/ForgotPasswordPage'
import { ResetPasswordPage } from '@/pages/auth/ResetPasswordPage'
import { Dashboard } from '@/pages/Dashboard'
import { LandingPage } from '@/pages/LandingPage'

export default function App() {
  return (
    <BrowserRouter>
      <AuthProvider>
        <Routes>
          {/* Public routes */}
          <Route path="/" element={<LandingPage />} />
          <Route path="/auth/login" element={<LoginPage />} />
          <Route path="/auth/signup" element={<SignupPage />} />
          <Route path="/auth/callback" element={<AuthCallbackPage />} />
          <Route path="/auth/forgot-password" element={<ForgotPasswordPage />} />
          <Route path="/auth/reset-password" element={<ResetPasswordPage />} />

          {/* Protected routes */}
          <Route
            path="/dashboard"
            element={
              <ProtectedRoute>
                <Dashboard />
              </ProtectedRoute>
            }
          />
        </Routes>
      </AuthProvider>
    </BrowserRouter>
  )
}
```

**Verification:**
- [ ] Routes configured
- [ ] Public routes accessible
- [ ] Protected routes redirect to login

---

### Step 7: Write Auth E2E Tests

**MCP:** playwright

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="Playwright authentication testing",
    source_id="4d14a42f7d645f4c"
)
```

Install Playwright:

```bash
npm install -D @playwright/test
npx playwright install
```

Create `tests/auth.spec.ts`:

```typescript
import { test, expect } from '@playwright/test'

test.describe('Authentication', () => {
  test.beforeEach(async ({ page }) => {
    // Clear any existing session
    await page.goto('/')
    await page.evaluate(() => localStorage.clear())
  })

  test('user can sign up with email', async ({ page }) => {
    const testEmail = `test-${Date.now()}@example.com`

    await page.goto('/auth/signup')

    await page.fill('[data-testid="email-input"]', testEmail)
    await page.fill('[data-testid="password-input"]', 'TestPassword123!')
    await page.click('[data-testid="signup-button"]')

    // Should redirect to verify email or dashboard
    await expect(page).toHaveURL(/dashboard|verify/)
  })

  test('user can log in with email', async ({ page }) => {
    await page.goto('/auth/login')

    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.fill('[data-testid="password-input"]', 'TestPassword123!')
    await page.click('[data-testid="login-button"]')

    // Wait for navigation
    await page.waitForURL('/dashboard', { timeout: 10000 })
    await expect(page).toHaveURL('/dashboard')
  })

  test('invalid credentials show error', async ({ page }) => {
    await page.goto('/auth/login')

    await page.fill('[data-testid="email-input"]', 'wrong@example.com')
    await page.fill('[data-testid="password-input"]', 'wrongpassword')
    await page.click('[data-testid="login-button"]')

    await expect(page.locator('[data-testid="error-message"]')).toBeVisible()
  })

  test('protected route redirects to login', async ({ page }) => {
    await page.goto('/dashboard')

    await expect(page).toHaveURL(/auth\/login/)
  })

  test('user can sign out', async ({ page }) => {
    // First, log in
    await page.goto('/auth/login')
    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.fill('[data-testid="password-input"]', 'TestPassword123!')
    await page.click('[data-testid="login-button"]')
    await page.waitForURL('/dashboard')

    // Then sign out
    await page.click('[data-testid="signout-button"]')

    // Should redirect to login or home
    await expect(page).toHaveURL(/auth\/login|\//)
  })

  test('password reset flow works', async ({ page }) => {
    await page.goto('/auth/forgot-password')

    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.click('[data-testid="reset-button"]')

    // Should show success message
    await expect(page.locator('[data-testid="success-message"]')).toBeVisible()
  })
})
```

Add to `package.json`:

```json
{
  "scripts": {
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui"
  }
}
```

Create `playwright.config.ts`:

```typescript
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI,
  },
})
```

**Verification:**
- [ ] Playwright installed
- [ ] Auth tests written
- [ ] Tests passing
- [ ] CI includes E2E tests

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] User can sign up with email
- [ ] User can log in with email
- [ ] User can sign out
- [ ] Invalid credentials show error
- [ ] Protected routes redirect to login
- [ ] Password reset flow works
- [ ] OAuth login works (Google/GitHub)
- [ ] All E2E tests passing

### Automated Checks

```bash
# Run auth tests
npm run test:e2e -- --grep "Authentication"

# All tests should pass
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| OAuth callback fails | Wrong redirect URL | Check Supabase provider settings |
| Session not persisting | Cookie issues | Check site URL in Supabase |
| Profile not created | Trigger not working | Check trigger function in SQL |
| PKCE error | Redirect mismatch | Ensure URLs match exactly |
| "Invalid claim" error | Token expired | Refresh session on auth state change |

---

## Files Created/Modified

- `src/context/AuthContext.tsx` - Auth context
- `src/pages/auth/LoginPage.tsx` - Login page
- `src/pages/auth/SignupPage.tsx` - Signup page
- `src/pages/auth/AuthCallbackPage.tsx` - OAuth callback
- `src/pages/auth/ForgotPasswordPage.tsx` - Password reset request
- `src/pages/auth/ResetPasswordPage.tsx` - Password reset form
- `src/components/auth/ProtectedRoute.tsx` - Route protection
- `tests/auth.spec.ts` - E2E tests
- `playwright.config.ts` - Test configuration

---

## Next Phase

→ [Phase 5: Core UI](./phase-05-core-ui.md)

---

*Phase 4 ensures authentication is rock-solid before building features.*
