# Next.js Security Best Practices

## Overview

Securing a Next.js application requires implementing multiple layers of protection across authentication, data validation, HTTP headers, and runtime security.

## Content Security Policy (CSP)

### Middleware Configuration

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString('base64');

  const cspHeader = `
    default-src 'self';
    script-src 'self' 'nonce-${nonce}' 'strict-dynamic';
    style-src 'self' 'unsafe-inline';
    img-src 'self' blob: data: https:;
    font-src 'self';
    object-src 'none';
    base-uri 'self';
    form-action 'self';
    frame-ancestors 'none';
    upgrade-insecure-requests;
  `.replace(/\s{2,}/g, ' ').trim();

  const requestHeaders = new Headers(request.headers);
  requestHeaders.set('x-nonce', nonce);
  requestHeaders.set('Content-Security-Policy', cspHeader);

  const response = NextResponse.next({
    request: { headers: requestHeaders },
  });

  response.headers.set('Content-Security-Policy', cspHeader);
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('X-Frame-Options', 'DENY');
  response.headers.set('X-XSS-Protection', '1; mode=block');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  response.headers.set('Permissions-Policy', 'camera=(), microphone=(), geolocation=()');

  return response;
}

export const config = {
  matcher: [
    '/((?!api|_next/static|_next/image|favicon.ico).*)',
  ],
};
```

### Using Nonce in Components

```typescript
// app/layout.tsx
import { headers } from 'next/headers';
import Script from 'next/script';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  const nonce = headers().get('x-nonce') || '';

  return (
    <html>
      <head>
        <Script
          src="https://analytics.example.com/script.js"
          nonce={nonce}
          strategy="afterInteractive"
        />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

## CSRF Protection

### Server Actions with CSRF Token

```typescript
// lib/csrf.ts
import { cookies } from 'next/headers';
import crypto from 'crypto';

export function generateCSRFToken(): string {
  const token = crypto.randomBytes(32).toString('hex');
  cookies().set('csrf-token', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    path: '/',
  });
  return token;
}

export function validateCSRFToken(token: string): boolean {
  const storedToken = cookies().get('csrf-token')?.value;
  if (!storedToken || !token) return false;

  return crypto.timingSafeEqual(
    Buffer.from(storedToken),
    Buffer.from(token)
  );
}

// In Server Action
'use server';

import { validateCSRFToken } from '@/lib/csrf';

export async function submitForm(formData: FormData) {
  const csrfToken = formData.get('csrf-token') as string;

  if (!validateCSRFToken(csrfToken)) {
    throw new Error('Invalid CSRF token');
  }

  // Process form...
}
```

### Form Component with CSRF

```typescript
// components/SecureForm.tsx
'use client';

import { useEffect, useState } from 'react';

export function SecureForm({ action, children }: Props) {
  const [csrfToken, setCsrfToken] = useState('');

  useEffect(() => {
    fetch('/api/csrf-token')
      .then((r) => r.json())
      .then((data) => setCsrfToken(data.token));
  }, []);

  return (
    <form action={action}>
      <input type="hidden" name="csrf-token" value={csrfToken} />
      {children}
    </form>
  );
}
```

## Rate Limiting

### With Upstash Redis

```typescript
// lib/rateLimit.ts
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_URL!,
  token: process.env.UPSTASH_REDIS_TOKEN!,
});

// Different rate limiters for different routes
export const authRateLimit = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(5, '1 m'), // 5 requests per minute
  analytics: true,
  prefix: 'ratelimit:auth',
});

export const apiRateLimit = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(100, '1 m'), // 100 requests per minute
  analytics: true,
  prefix: 'ratelimit:api',
});

// middleware.ts
import { authRateLimit } from '@/lib/rateLimit';

export async function middleware(request: NextRequest) {
  if (request.nextUrl.pathname.startsWith('/api/auth')) {
    const ip = request.ip ?? '127.0.0.1';
    const { success, limit, reset, remaining } = await authRateLimit.limit(ip);

    if (!success) {
      return NextResponse.json(
        { error: 'Too many requests' },
        {
          status: 429,
          headers: {
            'X-RateLimit-Limit': limit.toString(),
            'X-RateLimit-Remaining': remaining.toString(),
            'X-RateLimit-Reset': reset.toString(),
            'Retry-After': Math.ceil((reset - Date.now()) / 1000).toString(),
          },
        }
      );
    }
  }

  return NextResponse.next();
}
```

## Input Sanitization and Validation

### With Zod

```typescript
// lib/validations.ts
import { z } from 'zod';

// Sanitize and validate user input
export const userInputSchema = z.object({
  name: z
    .string()
    .min(1)
    .max(100)
    .transform((val) => val.trim())
    .refine((val) => !/<script/i.test(val), 'Invalid characters'),

  email: z.string().email().toLowerCase(),

  bio: z
    .string()
    .max(500)
    .transform((val) => {
      // Remove potentially dangerous HTML
      return val.replace(/<[^>]*>/g, '');
    })
    .optional(),

  url: z.string().url().optional().or(z.literal('')),
});

// In Server Action
'use server';

import { userInputSchema } from '@/lib/validations';

export async function updateProfile(formData: FormData) {
  const rawData = Object.fromEntries(formData);

  const result = userInputSchema.safeParse(rawData);

  if (!result.success) {
    return { error: result.error.flatten() };
  }

  // Safe to use result.data
  await db.users.update({
    where: { id: userId },
    data: result.data,
  });
}
```

### XSS Prevention

```typescript
// AVOID: dangerouslySetInnerHTML
<div dangerouslySetInnerHTML={{ __html: userContent }} />

// BETTER: Use a sanitization library
import DOMPurify from 'isomorphic-dompurify';

function SafeHTML({ html }: { html: string }) {
  const sanitized = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br'],
    ALLOWED_ATTR: ['href', 'target', 'rel'],
  });

  return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
}

// BEST: Avoid HTML altogether
function UserContent({ content }: { content: string }) {
  return <p>{content}</p>; // React auto-escapes
}
```

## Authentication Middleware

### Protected Routes

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs';

const protectedRoutes = ['/dashboard', '/settings', '/api/private'];
const authRoutes = ['/login', '/signup'];

export async function middleware(request: NextRequest) {
  const response = NextResponse.next();
  const supabase = createMiddlewareClient({ req: request, res: response });

  const {
    data: { session },
  } = await supabase.auth.getSession();

  const isProtectedRoute = protectedRoutes.some((route) =>
    request.nextUrl.pathname.startsWith(route)
  );

  const isAuthRoute = authRoutes.some((route) =>
    request.nextUrl.pathname.startsWith(route)
  );

  // Redirect unauthenticated users from protected routes
  if (isProtectedRoute && !session) {
    const redirectUrl = new URL('/login', request.url);
    redirectUrl.searchParams.set('redirect', request.nextUrl.pathname);
    return NextResponse.redirect(redirectUrl);
  }

  // Redirect authenticated users from auth routes
  if (isAuthRoute && session) {
    return NextResponse.redirect(new URL('/dashboard', request.url));
  }

  return response;
}
```

### Role-Based Access Control

```typescript
// lib/auth.ts
import { createServerClient } from '@supabase/ssr';
import { cookies } from 'next/headers';

export async function requireRole(allowedRoles: string[]) {
  const supabase = createServerClient(/* config */);

  const { data: { user } } = await supabase.auth.getUser();

  if (!user) {
    throw new Error('Unauthorized');
  }

  const { data: profile } = await supabase
    .from('profiles')
    .select('role')
    .eq('id', user.id)
    .single();

  if (!profile || !allowedRoles.includes(profile.role)) {
    throw new Error('Forbidden');
  }

  return { user, role: profile.role };
}

// In Server Action
'use server';

export async function adminAction() {
  const { user } = await requireRole(['admin']);

  // Only admins can reach here
}
```

## Secure Environment Variables

### Server-Only Secrets

```typescript
// lib/env.ts
import { z } from 'zod';

const serverEnvSchema = z.object({
  DATABASE_URL: z.string().url(),
  STRIPE_SECRET_KEY: z.string().startsWith('sk_'),
  JWT_SECRET: z.string().min(32),
});

const clientEnvSchema = z.object({
  NEXT_PUBLIC_SUPABASE_URL: z.string().url(),
  NEXT_PUBLIC_SUPABASE_ANON_KEY: z.string(),
});

// Validate at startup
export const serverEnv = serverEnvSchema.parse(process.env);
export const clientEnv = clientEnvSchema.parse({
  NEXT_PUBLIC_SUPABASE_URL: process.env.NEXT_PUBLIC_SUPABASE_URL,
  NEXT_PUBLIC_SUPABASE_ANON_KEY: process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY,
});
```

### Using Secrets Manager

```typescript
// lib/secrets.ts
import { SecretsManager } from '@aws-sdk/client-secrets-manager';

const client = new SecretsManager({ region: 'eu-central-1' });

let cachedSecrets: Record<string, string> | null = null;

export async function getSecrets() {
  if (cachedSecrets) return cachedSecrets;

  const response = await client.getSecretValue({
    SecretId: 'myapp/production',
  });

  cachedSecrets = JSON.parse(response.SecretString!);
  return cachedSecrets;
}
```

## SQL Injection Prevention

```typescript
// NEVER do this
const query = `SELECT * FROM users WHERE id = '${userId}'`;

// Use parameterized queries (Prisma handles this)
const user = await prisma.user.findUnique({
  where: { id: userId },
});

// Or with raw SQL (Prisma)
const users = await prisma.$queryRaw`
  SELECT * FROM users WHERE id = ${userId}
`;

// Supabase also handles this
const { data } = await supabase
  .from('users')
  .select('*')
  .eq('id', userId);
```

## Security Headers (next.config.js)

```javascript
// next.config.js
const securityHeaders = [
  {
    key: 'Strict-Transport-Security',
    value: 'max-age=63072000; includeSubDomains; preload',
  },
  {
    key: 'X-Content-Type-Options',
    value: 'nosniff',
  },
  {
    key: 'X-Frame-Options',
    value: 'DENY',
  },
  {
    key: 'X-XSS-Protection',
    value: '1; mode=block',
  },
  {
    key: 'Referrer-Policy',
    value: 'strict-origin-when-cross-origin',
  },
  {
    key: 'Permissions-Policy',
    value: 'camera=(), microphone=(), geolocation=()',
  },
];

module.exports = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: securityHeaders,
      },
    ];
  },
};
```

## Security Checklist

- [ ] CSP headers configured
- [ ] CSRF protection for forms
- [ ] Rate limiting on sensitive endpoints
- [ ] Input validation with Zod
- [ ] XSS prevention (no dangerouslySetInnerHTML)
- [ ] SQL injection prevention (parameterized queries)
- [ ] Authentication middleware
- [ ] Role-based access control
- [ ] Secure session management
- [ ] Environment variables validated
- [ ] Secrets in secrets manager
- [ ] HTTPS enforced
- [ ] Security headers set
- [ ] Dependencies updated regularly
- [ ] Error messages don't leak info

## Resources

- [Next.js Security Checklist](https://blog.arcjet.com/next-js-security-checklist/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Nosecone (CSP Library)](https://github.com/arcjet/nosecone)
