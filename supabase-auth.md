# Supabase Auth Guide

## Overview

Supabase Auth provides a complete authentication system with email/password, magic links, OAuth providers, JWT tokens, session management, and multi-factor authentication.

## Setup

### Client Configuration

```typescript
// lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr';

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}

// lib/supabase/server.ts
import { createServerClient, type CookieOptions } from '@supabase/ssr';
import { cookies } from 'next/headers';

export function createServerSupabaseClient() {
  const cookieStore = cookies();

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        get(name: string) {
          return cookieStore.get(name)?.value;
        },
        set(name: string, value: string, options: CookieOptions) {
          cookieStore.set({ name, value, ...options });
        },
        remove(name: string, options: CookieOptions) {
          cookieStore.set({ name, value: '', ...options });
        },
      },
    }
  );
}
```

## Email/Password Authentication

### Sign Up

```typescript
// app/auth/signup/actions.ts
'use server';

import { createServerSupabaseClient } from '@/lib/supabase/server';
import { redirect } from 'next/navigation';

export async function signUp(formData: FormData) {
  const supabase = createServerSupabaseClient();

  const email = formData.get('email') as string;
  const password = formData.get('password') as string;

  const { data, error } = await supabase.auth.signUp({
    email,
    password,
    options: {
      emailRedirectTo: `${process.env.NEXT_PUBLIC_SITE_URL}/auth/callback`,
      data: {
        // Custom user metadata
        full_name: formData.get('name'),
      },
    },
  });

  if (error) {
    return { error: error.message };
  }

  // Email verification required
  return { message: 'Check your email for verification link' };
}
```

### Sign In

```typescript
'use server';

export async function signIn(formData: FormData) {
  const supabase = createServerSupabaseClient();

  const { data, error } = await supabase.auth.signInWithPassword({
    email: formData.get('email') as string,
    password: formData.get('password') as string,
  });

  if (error) {
    return { error: error.message };
  }

  redirect('/dashboard');
}
```

### Sign Out

```typescript
'use server';

export async function signOut() {
  const supabase = createServerSupabaseClient();
  await supabase.auth.signOut();
  redirect('/');
}
```

## Magic Links

```typescript
// Send magic link
export async function sendMagicLink(email: string) {
  const supabase = createClient();

  const { error } = await supabase.auth.signInWithOtp({
    email,
    options: {
      emailRedirectTo: `${window.location.origin}/auth/callback`,
    },
  });

  if (error) {
    return { error: error.message };
  }

  return { message: 'Check your email for the login link' };
}

// Handle callback
// app/auth/callback/route.ts
import { createServerSupabaseClient } from '@/lib/supabase/server';
import { NextResponse } from 'next/server';

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const code = searchParams.get('code');
  const next = searchParams.get('next') ?? '/dashboard';

  if (code) {
    const supabase = createServerSupabaseClient();
    const { error } = await supabase.auth.exchangeCodeForSession(code);

    if (!error) {
      return NextResponse.redirect(new URL(next, request.url));
    }
  }

  return NextResponse.redirect(new URL('/auth/error', request.url));
}
```

## OAuth Providers

### Setup (Google Example)

```typescript
// Client-side OAuth
export async function signInWithGoogle() {
  const supabase = createClient();

  const { error } = await supabase.auth.signInWithOAuth({
    provider: 'google',
    options: {
      redirectTo: `${window.location.origin}/auth/callback`,
      queryParams: {
        access_type: 'offline',
        prompt: 'consent',
      },
    },
  });

  if (error) {
    console.error('OAuth error:', error);
  }
}

// Apple Sign In
export async function signInWithApple() {
  const supabase = createClient();

  const { error } = await supabase.auth.signInWithOAuth({
    provider: 'apple',
    options: {
      redirectTo: `${window.location.origin}/auth/callback`,
    },
  });
}
```

### Available Providers

- Google
- Apple
- GitHub
- GitLab
- Facebook
- Twitter
- Discord
- Spotify
- Slack
- Azure
- Keycloak
- And more...

## Session Management

### Get Current Session

```typescript
// Client-side
const supabase = createClient();

const { data: { session }, error } = await supabase.auth.getSession();

if (session) {
  console.log('User:', session.user);
  console.log('Access Token:', session.access_token);
}

// Server-side
const supabase = createServerSupabaseClient();
const { data: { user } } = await supabase.auth.getUser();
```

### Auth State Listener

```typescript
// hooks/useAuth.ts
'use client';

import { useEffect, useState } from 'react';
import { User, Session } from '@supabase/supabase-js';
import { createClient } from '@/lib/supabase/client';

export function useAuth() {
  const [user, setUser] = useState<User | null>(null);
  const [session, setSession] = useState<Session | null>(null);
  const [loading, setLoading] = useState(true);

  const supabase = createClient();

  useEffect(() => {
    // Get initial session
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session);
      setUser(session?.user ?? null);
      setLoading(false);
    });

    // Listen for auth changes
    const {
      data: { subscription },
    } = supabase.auth.onAuthStateChange((event, session) => {
      setSession(session);
      setUser(session?.user ?? null);

      if (event === 'SIGNED_OUT') {
        // Clear any cached data
      }

      if (event === 'TOKEN_REFRESHED') {
        // Token was refreshed
      }
    });

    return () => subscription.unsubscribe();
  }, []);

  return { user, session, loading };
}
```

## Email Verification

```typescript
// Resend verification email
export async function resendVerificationEmail(email: string) {
  const supabase = createClient();

  const { error } = await supabase.auth.resend({
    type: 'signup',
    email,
    options: {
      emailRedirectTo: `${window.location.origin}/auth/callback`,
    },
  });

  return { error };
}

// Check if email is verified
const { data: { user } } = await supabase.auth.getUser();
const isVerified = user?.email_confirmed_at != null;
```

## Password Reset

```typescript
// Request password reset
export async function requestPasswordReset(email: string) {
  const supabase = createClient();

  const { error } = await supabase.auth.resetPasswordForEmail(email, {
    redirectTo: `${window.location.origin}/auth/reset-password`,
  });

  return { error };
}

// Update password (on reset page)
export async function updatePassword(newPassword: string) {
  const supabase = createClient();

  const { error } = await supabase.auth.updateUser({
    password: newPassword,
  });

  return { error };
}
```

## Multi-Factor Authentication (MFA)

### Setup TOTP

```typescript
// Enroll in MFA
export async function enrollMFA() {
  const supabase = createClient();

  const { data, error } = await supabase.auth.mfa.enroll({
    factorType: 'totp',
    friendlyName: 'Authenticator App',
  });

  if (data) {
    // data.totp.qr_code - Display QR code to user
    // data.totp.secret - Manual entry code
    // data.id - Factor ID for verification
  }

  return { data, error };
}

// Verify and activate MFA
export async function verifyMFA(factorId: string, code: string) {
  const supabase = createClient();

  const { data, error } = await supabase.auth.mfa.challengeAndVerify({
    factorId,
    code,
  });

  return { data, error };
}
```

### Verify MFA on Login

```typescript
// After password login, check if MFA is required
const { data, error } = await supabase.auth.signInWithPassword({
  email,
  password,
});

if (data.session === null && data.user) {
  // MFA required - show MFA input
  const factors = await supabase.auth.mfa.listFactors();

  // Challenge the factor
  const { data: challenge } = await supabase.auth.mfa.challenge({
    factorId: factors.data.totp[0].id,
  });

  // Verify with user's code
  const { data: session } = await supabase.auth.mfa.verify({
    factorId: factors.data.totp[0].id,
    challengeId: challenge.id,
    code: userCode,
  });
}
```

## JWT and Row Level Security

### How It Works

```sql
-- RLS policy using auth.uid()
CREATE POLICY "Users can read own data"
ON profiles FOR SELECT
USING (auth.uid() = id);

-- RLS policy using JWT claims
CREATE POLICY "Admins can read all data"
ON profiles FOR SELECT
USING (auth.jwt() ->> 'role' = 'admin');
```

### Custom JWT Claims

```typescript
// Set custom claims (via Edge Function or trigger)
// supabase/functions/set-claims/index.ts
import { createClient } from '@supabase/supabase-js';

Deno.serve(async (req) => {
  const supabaseAdmin = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  );

  const { userId, role } = await req.json();

  const { error } = await supabaseAdmin.auth.admin.updateUserById(userId, {
    app_metadata: { role },
  });

  return new Response(JSON.stringify({ error }));
});
```

## User Profile Management

### Link to Profiles Table

```sql
-- Trigger to create profile on signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS trigger AS $$
BEGIN
  INSERT INTO public.profiles (id, email, full_name, avatar_url)
  VALUES (
    new.id,
    new.email,
    new.raw_user_meta_data->>'full_name',
    new.raw_user_meta_data->>'avatar_url'
  );
  RETURN new;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE PROCEDURE public.handle_new_user();
```

### Update User Metadata

```typescript
export async function updateProfile(data: {
  full_name?: string;
  avatar_url?: string;
}) {
  const supabase = createClient();

  // Update auth metadata
  const { error: authError } = await supabase.auth.updateUser({
    data,
  });

  // Update profiles table
  const { data: { user } } = await supabase.auth.getUser();

  const { error: profileError } = await supabase
    .from('profiles')
    .update(data)
    .eq('id', user!.id);

  return { error: authError || profileError };
}
```

## Protected API Routes

```typescript
// app/api/protected/route.ts
import { createServerSupabaseClient } from '@/lib/supabase/server';
import { NextResponse } from 'next/server';

export async function GET() {
  const supabase = createServerSupabaseClient();

  const { data: { user }, error } = await supabase.auth.getUser();

  if (error || !user) {
    return NextResponse.json(
      { error: 'Unauthorized' },
      { status: 401 }
    );
  }

  // User is authenticated
  return NextResponse.json({ user });
}
```

## Error Handling

```typescript
const { data, error } = await supabase.auth.signInWithPassword({
  email,
  password,
});

if (error) {
  switch (error.message) {
    case 'Invalid login credentials':
      return { error: 'Incorrect email or password' };
    case 'Email not confirmed':
      return { error: 'Please verify your email address' };
    case 'User already registered':
      return { error: 'An account with this email already exists' };
    default:
      return { error: 'Authentication failed' };
  }
}
```

## Resources

- [Supabase Auth Documentation](https://supabase.com/docs/guides/auth)
- [Auth Helpers for Next.js](https://supabase.com/docs/guides/auth/auth-helpers/nextjs)
- [Row Level Security](https://supabase.com/docs/guides/auth/row-level-security)
- [OAuth Providers Setup](https://supabase.com/docs/guides/auth/social-login)
