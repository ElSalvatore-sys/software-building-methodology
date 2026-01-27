# Phase 16: Security Hardening

**Security Best Practices, Vulnerability Prevention, and Compliance**

---

## Overview

Implement security measures to protect your SaaS from common vulnerabilities, ensure data protection, and meet compliance requirements.

---

## Prerequisites

- [ ] Phase 15 (Admin) completed
- [ ] Core features functional
- [ ] Auth system in place
- [ ] RLS policies configured

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 5, Section 5.3

**Key Principles:**
- "Security is not a feature, it's a foundation"
- "Defense in depth - multiple layers"
- "Least privilege by default"
- "Assume breach mentality"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Security scanning | - | - | - |
| Testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |
| Research | perplexity | - | `npx @anthropic-ai/mcp-server-perplexity` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| OWASP security | "OWASP top 10 prevention" | owasp_source |
| GDPR compliance | "GDPR technical requirements" | e2c23ac5-8649-4a4f-a492-f4549c50ab6d |
| Supabase security | "Supabase RLS security" | 47d0203a7b9d285a |

---

## Step-by-Step Execution

### Step 1: Security Headers

```typescript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on',
          },
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=63072000; includeSubDomains; preload',
          },
          {
            key: 'X-XSS-Protection',
            value: '1; mode=block',
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN',
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
          {
            key: 'Permissions-Policy',
            value: 'camera=(), microphone=(), geolocation=(), interest-cohort=()',
          },
          {
            key: 'Content-Security-Policy',
            value: `
              default-src 'self';
              script-src 'self' 'unsafe-eval' 'unsafe-inline' https://js.stripe.com;
              style-src 'self' 'unsafe-inline';
              img-src 'self' data: https: blob:;
              font-src 'self' data:;
              connect-src 'self' https://*.supabase.co wss://*.supabase.co https://api.stripe.com;
              frame-src 'self' https://js.stripe.com https://hooks.stripe.com;
              object-src 'none';
              base-uri 'self';
              form-action 'self';
              frame-ancestors 'self';
              upgrade-insecure-requests;
            `.replace(/\s+/g, ' ').trim(),
          },
        ],
      },
    ]
  },
}

module.exports = nextConfig
```

**Verification:**
- [ ] Security headers configured
- [ ] CSP policy working
- [ ] No console errors from blocked resources

---

### Step 2: Input Validation & Sanitization

```typescript
// src/lib/validation.ts
import { z } from 'zod'
import DOMPurify from 'isomorphic-dompurify'

// Common validation schemas
export const emailSchema = z.string().email().toLowerCase().trim()

export const passwordSchema = z
  .string()
  .min(8, 'Password must be at least 8 characters')
  .max(128, 'Password must be less than 128 characters')
  .regex(/[A-Z]/, 'Password must contain at least one uppercase letter')
  .regex(/[a-z]/, 'Password must contain at least one lowercase letter')
  .regex(/[0-9]/, 'Password must contain at least one number')
  .regex(/[^A-Za-z0-9]/, 'Password must contain at least one special character')

export const uuidSchema = z.string().uuid()

export const slugSchema = z
  .string()
  .min(3)
  .max(50)
  .regex(/^[a-z0-9-]+$/, 'Slug must contain only lowercase letters, numbers, and hyphens')

// Sanitize HTML content
export function sanitizeHtml(dirty: string): string {
  return DOMPurify.sanitize(dirty, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br', 'ul', 'ol', 'li'],
    ALLOWED_ATTR: ['href', 'target', 'rel'],
    ALLOW_DATA_ATTR: false,
  })
}

// Sanitize for plain text (remove all HTML)
export function sanitizeText(dirty: string): string {
  return DOMPurify.sanitize(dirty, { ALLOWED_TAGS: [] })
}

// Validate and sanitize URL
export function validateUrl(url: string, allowedDomains?: string[]): string | null {
  try {
    const parsed = new URL(url)

    // Only allow http/https
    if (!['http:', 'https:'].includes(parsed.protocol)) {
      return null
    }

    // Check allowed domains if specified
    if (allowedDomains && !allowedDomains.includes(parsed.hostname)) {
      return null
    }

    return parsed.href
  } catch {
    return null
  }
}

// Prevent SQL injection in dynamic queries (use parameterized queries instead)
export function escapeSqlIdentifier(identifier: string): string {
  // Only allow alphanumeric and underscore
  if (!/^[a-zA-Z_][a-zA-Z0-9_]*$/.test(identifier)) {
    throw new Error('Invalid SQL identifier')
  }
  return `"${identifier}"`
}

// Rate limiting key generation
export function generateRateLimitKey(identifier: string, action: string): string {
  // Sanitize to prevent key injection
  const safeIdentifier = identifier.replace(/[^a-zA-Z0-9_-]/g, '')
  const safeAction = action.replace(/[^a-zA-Z0-9_-]/g, '')
  return `rate_limit:${safeAction}:${safeIdentifier}`
}
```

**Verification:**
- [ ] Validation schemas created
- [ ] HTML sanitization working
- [ ] URL validation functional

---

### Step 3: Rate Limiting

```typescript
// src/lib/rate-limit.ts
import { Ratelimit } from '@upstash/ratelimit'
import { Redis } from '@upstash/redis'

// Create Redis client
const redis = new Redis({
  url: process.env.UPSTASH_REDIS_URL!,
  token: process.env.UPSTASH_REDIS_TOKEN!,
})

// Rate limiters for different actions
export const rateLimiters = {
  // General API: 100 requests per minute
  api: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(100, '1 m'),
    analytics: true,
    prefix: 'ratelimit:api',
  }),

  // Auth actions: 5 attempts per minute
  auth: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(5, '1 m'),
    analytics: true,
    prefix: 'ratelimit:auth',
  }),

  // Password reset: 3 per hour
  passwordReset: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(3, '1 h'),
    analytics: true,
    prefix: 'ratelimit:password-reset',
  }),

  // File upload: 20 per hour
  upload: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(20, '1 h'),
    analytics: true,
    prefix: 'ratelimit:upload',
  }),

  // Search: 30 per minute
  search: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(30, '1 m'),
    analytics: true,
    prefix: 'ratelimit:search',
  }),
}

export type RateLimitAction = keyof typeof rateLimiters

export async function checkRateLimit(
  action: RateLimitAction,
  identifier: string
): Promise<{ success: boolean; remaining: number; reset: number }> {
  const limiter = rateLimiters[action]
  const result = await limiter.limit(identifier)

  return {
    success: result.success,
    remaining: result.remaining,
    reset: result.reset,
  }
}

// Middleware helper
export async function withRateLimit(
  action: RateLimitAction,
  identifier: string,
  handler: () => Promise<Response>
): Promise<Response> {
  const { success, remaining, reset } = await checkRateLimit(action, identifier)

  if (!success) {
    return new Response(
      JSON.stringify({ error: 'Too many requests', retryAfter: reset }),
      {
        status: 429,
        headers: {
          'Content-Type': 'application/json',
          'X-RateLimit-Remaining': '0',
          'X-RateLimit-Reset': String(reset),
          'Retry-After': String(Math.ceil((reset - Date.now()) / 1000)),
        },
      }
    )
  }

  const response = await handler()

  // Add rate limit headers to response
  const headers = new Headers(response.headers)
  headers.set('X-RateLimit-Remaining', String(remaining))
  headers.set('X-RateLimit-Reset', String(reset))

  return new Response(response.body, {
    status: response.status,
    statusText: response.statusText,
    headers,
  })
}
```

**Usage in API routes:**

```typescript
// src/app/api/auth/login/route.ts
import { NextRequest } from 'next/server'
import { withRateLimit } from '@/lib/rate-limit'

export async function POST(req: NextRequest) {
  const ip = req.ip || req.headers.get('x-forwarded-for') || 'unknown'

  return withRateLimit('auth', ip, async () => {
    // Your login logic here
    return new Response(JSON.stringify({ success: true }), {
      status: 200,
      headers: { 'Content-Type': 'application/json' },
    })
  })
}
```

**Verification:**
- [ ] Rate limiters configured
- [ ] Different limits per action
- [ ] Headers returned correctly

---

### Step 4: CSRF Protection

```typescript
// src/lib/csrf.ts
import { randomBytes, createHmac } from 'crypto'
import { cookies } from 'next/headers'

const CSRF_SECRET = process.env.CSRF_SECRET || 'your-csrf-secret-key'
const CSRF_COOKIE_NAME = '__csrf'
const CSRF_HEADER_NAME = 'x-csrf-token'

export function generateCsrfToken(): string {
  const token = randomBytes(32).toString('hex')
  const timestamp = Date.now().toString()
  const signature = createHmac('sha256', CSRF_SECRET)
    .update(`${token}:${timestamp}`)
    .digest('hex')

  return `${token}:${timestamp}:${signature}`
}

export function validateCsrfToken(token: string): boolean {
  const parts = token.split(':')
  if (parts.length !== 3) return false

  const [tokenPart, timestamp, signature] = parts

  // Check timestamp (token valid for 1 hour)
  const tokenTime = parseInt(timestamp, 10)
  if (Date.now() - tokenTime > 3600000) return false

  // Verify signature
  const expectedSignature = createHmac('sha256', CSRF_SECRET)
    .update(`${tokenPart}:${timestamp}`)
    .digest('hex')

  return signature === expectedSignature
}

export async function setCsrfCookie(): Promise<string> {
  const token = generateCsrfToken()
  const cookieStore = cookies()

  cookieStore.set(CSRF_COOKIE_NAME, token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    path: '/',
    maxAge: 3600, // 1 hour
  })

  return token
}

export async function verifyCsrfToken(headerToken: string | null): Promise<boolean> {
  if (!headerToken) return false

  const cookieStore = cookies()
  const cookieToken = cookieStore.get(CSRF_COOKIE_NAME)?.value

  if (!cookieToken) return false
  if (cookieToken !== headerToken) return false

  return validateCsrfToken(headerToken)
}
```

```typescript
// src/components/providers/csrf-provider.tsx
'use client'

import { createContext, useContext, useEffect, useState } from 'react'

const CsrfContext = createContext<string | null>(null)

export function CsrfProvider({ children }: { children: React.ReactNode }) {
  const [token, setToken] = useState<string | null>(null)

  useEffect(() => {
    fetch('/api/csrf')
      .then((res) => res.json())
      .then((data) => setToken(data.token))
  }, [])

  return <CsrfContext.Provider value={token}>{children}</CsrfContext.Provider>
}

export function useCsrfToken() {
  return useContext(CsrfContext)
}
```

**Verification:**
- [ ] CSRF tokens generating
- [ ] Token validation working
- [ ] Double-submit cookie pattern implemented

---

### Step 5: Secure Session Management

```typescript
// src/lib/session.ts
import { cookies } from 'next/headers'
import { createServerClient } from '@supabase/ssr'
import { ResponseCookie } from 'next/dist/compiled/@edge-runtime/cookies'

// Secure cookie options
const COOKIE_OPTIONS: Partial<ResponseCookie> = {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'lax',
  path: '/',
}

export function createSecureSupabaseClient() {
  const cookieStore = cookies()

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        get(name: string) {
          return cookieStore.get(name)?.value
        },
        set(name: string, value: string, options) {
          cookieStore.set(name, value, { ...COOKIE_OPTIONS, ...options })
        },
        remove(name: string, options) {
          cookieStore.set(name, '', { ...COOKIE_OPTIONS, ...options, maxAge: 0 })
        },
      },
    }
  )
}

// Session validation
export async function validateSession() {
  const supabase = createSecureSupabaseClient()
  const { data: { session }, error } = await supabase.auth.getSession()

  if (error || !session) {
    return { valid: false, session: null }
  }

  // Check if session is about to expire (within 5 minutes)
  const expiresAt = session.expires_at ? session.expires_at * 1000 : 0
  const isExpiringSoon = expiresAt - Date.now() < 300000

  if (isExpiringSoon) {
    // Refresh the session
    const { data: { session: refreshedSession } } = await supabase.auth.refreshSession()
    return { valid: true, session: refreshedSession }
  }

  return { valid: true, session }
}
```

**Verification:**
- [ ] Secure cookie options set
- [ ] Session validation working
- [ ] Token refresh functional

---

### Step 6: Security Audit Checklist

```typescript
// src/lib/security-audit.ts

/**
 * Security checklist for code review
 */
export const SECURITY_CHECKLIST = {
  authentication: [
    'Password hashing uses bcrypt/argon2',
    'Session tokens are cryptographically random',
    'Failed login attempts are rate limited',
    'Password reset tokens expire',
    'MFA is available for sensitive accounts',
  ],

  authorization: [
    'RLS policies cover all tables',
    'Admin routes are protected',
    'Resource ownership is verified',
    'Permissions are checked server-side',
    'No authorization bypasses exist',
  ],

  dataProtection: [
    'Sensitive data is encrypted at rest',
    'PII is handled according to GDPR',
    'Backups are encrypted',
    'Data retention policies are implemented',
    'Audit logs track data access',
  ],

  inputValidation: [
    'All inputs are validated with Zod',
    'HTML content is sanitized',
    'File uploads are validated',
    'SQL queries use parameters',
    'URLs are validated before use',
  ],

  outputEncoding: [
    'HTML is properly escaped',
    'JSON responses are typed',
    'Content-Type headers are set',
    'CSP prevents inline scripts',
    'No sensitive data in URLs',
  ],

  errorHandling: [
    'Errors don\'t leak sensitive info',
    'Stack traces are hidden in production',
    'Generic error messages for auth failures',
    'Errors are logged for debugging',
    'User-facing errors are helpful but safe',
  ],

  logging: [
    'Security events are logged',
    'Logs don\'t contain passwords',
    'Logs don\'t contain tokens',
    'Log access is restricted',
    'Logs are retained appropriately',
  ],

  infrastructure: [
    'HTTPS is enforced',
    'Security headers are set',
    'CORS is configured properly',
    'Dependencies are up to date',
    'Secrets are in environment variables',
  ],
}

/**
 * Run security checks
 */
export function runSecurityChecks(): {
  passed: string[]
  failed: string[]
  warnings: string[]
} {
  const passed: string[] = []
  const failed: string[] = []
  const warnings: string[] = []

  // Check environment variables
  const requiredEnvVars = [
    'SUPABASE_SERVICE_ROLE_KEY',
    'STRIPE_WEBHOOK_SECRET',
    'CSRF_SECRET',
  ]

  for (const envVar of requiredEnvVars) {
    if (process.env[envVar]) {
      passed.push(`Environment variable ${envVar} is set`)
    } else {
      failed.push(`Missing required environment variable: ${envVar}`)
    }
  }

  // Check for development mode in production
  if (process.env.NODE_ENV === 'production') {
    if (process.env.NEXT_PUBLIC_SUPABASE_URL?.includes('localhost')) {
      failed.push('Using localhost Supabase URL in production')
    }
    passed.push('Running in production mode')
  }

  return { passed, failed, warnings }
}
```

**Verification:**
- [ ] Checklist reviewed
- [ ] All critical items addressed
- [ ] Security checks passing

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Security headers configured
- [ ] Rate limiting active
- [ ] Input validation on all endpoints
- [ ] CSRF protection in place
- [ ] No secrets in client code
- [ ] RLS policies verified

### Automated Checks

```bash
# Run security audit
npm audit

# Check for vulnerabilities
npx snyk test

# Verify headers
curl -I https://yourapp.com | grep -i security
```

---

## OWASP Top 10 Mitigation

| Vulnerability | Mitigation |
|---------------|------------|
| Injection | Parameterized queries, input validation |
| Broken Auth | Secure sessions, MFA, rate limiting |
| Sensitive Data Exposure | Encryption, HTTPS, minimal data collection |
| XXE | Disable XML external entities |
| Broken Access Control | RLS, server-side checks |
| Security Misconfiguration | Security headers, secure defaults |
| XSS | Output encoding, CSP, sanitization |
| Insecure Deserialization | Validate/sanitize serialized data |
| Using Components with Known Vulnerabilities | Regular dependency updates |
| Insufficient Logging | Comprehensive audit logging |

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| CSP blocking resources | Overly strict policy | Add specific domains to CSP |
| Rate limit false positives | Shared IP | Use user ID when authenticated |
| CSRF token mismatch | Cookie/header mismatch | Verify same-origin requests |
| Session not persisting | Cookie settings | Check SameSite and Secure flags |

---

## Files Created/Modified

- `next.config.js` - Security headers
- `src/lib/validation.ts` - Input validation
- `src/lib/rate-limit.ts` - Rate limiting
- `src/lib/csrf.ts` - CSRF protection
- `src/lib/session.ts` - Secure sessions
- `src/lib/security-audit.ts` - Security checklist

---

## Next Phase

→ [Phase 17: Performance](./phase-17-performance.md)

---

*Phase 16 hardens your SaaS against security threats.*
