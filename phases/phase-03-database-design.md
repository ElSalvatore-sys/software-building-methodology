# Phase 3: Database Design

**Schema, Migrations, and Row Level Security**

---

## Overview

Design and implement the database schema with proper security from day one. Every table gets RLS policies. English snake_case naming is non-negotiable.

---

## Prerequisites

- [ ] Phase 2 (Project Setup) completed
- [ ] Supabase project created
- [ ] Naming conventions documented
- [ ] Core entities identified from Phase 0

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 2, Section 2.3 and Part 3, Section 3.2

**Key Principles:**
- "English snake_case database columns ALWAYS - No exceptions"
- "Enable RLS on every table"
- "Bloghead spent 69 commits on database issues, including German→English column migration"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database operations | supabase | postgresql | `npx @supabase/mcp-server` |
| Schema exploration | prisma | - | `npx prisma-mcp` |
| Migration management | supabase | - | Via Supabase CLI |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| Supabase setup | "Supabase database setup" | 47d0203a7b9d285a |
| RLS policies | "Row Level Security policies" | 47d0203a7b9d285a |
| Database functions | "PostgreSQL functions triggers" | 47d0203a7b9d285a |
| Drizzle ORM | "Drizzle schema definition" | 6cc1130f02dd9ff5 |

---

## Step-by-Step Execution

### Step 1: Set Up Supabase Client

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="Supabase client setup JavaScript",
    source_id="47d0203a7b9d285a"
)
```

Install Supabase:

```bash
npm install @supabase/supabase-js
```

Create `src/lib/supabase.ts`:

```typescript
import { createClient } from '@supabase/supabase-js'
import type { Database } from '@/types/database'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

if (!supabaseUrl || !supabaseAnonKey) {
  throw new Error('Missing Supabase environment variables')
}

export const supabase = createClient<Database>(supabaseUrl, supabaseAnonKey)
```

**Verification:**
- [ ] Supabase client created
- [ ] Environment variables working
- [ ] TypeScript types ready

---

### Step 2: Design Core Schema

**MCP:** supabase

Create migration file `supabase/migrations/001_initial_schema.sql`:

```sql
-- =============================================
-- PROFILES TABLE (extends auth.users)
-- =============================================
CREATE TABLE public.profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  role TEXT DEFAULT 'user' CHECK (role IN ('user', 'admin', 'moderator')),
  onboarding_completed BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create index for common queries
CREATE INDEX idx_profiles_email ON public.profiles(email);
CREATE INDEX idx_profiles_role ON public.profiles(role);

-- Enable RLS
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;

-- RLS Policies
CREATE POLICY "Users can view own profile"
  ON public.profiles FOR SELECT
  USING (auth.uid() = id);

CREATE POLICY "Users can update own profile"
  ON public.profiles FOR UPDATE
  USING (auth.uid() = id)
  WITH CHECK (auth.uid() = id);

CREATE POLICY "Admins can view all profiles"
  ON public.profiles FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM public.profiles
      WHERE id = auth.uid() AND role = 'admin'
    )
  );

-- =============================================
-- TRIGGER: Create profile on signup
-- =============================================
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (id, email, full_name, avatar_url)
  VALUES (
    NEW.id,
    NEW.email,
    COALESCE(NEW.raw_user_meta_data->>'full_name', ''),
    COALESCE(NEW.raw_user_meta_data->>'avatar_url', '')
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();

-- =============================================
-- TRIGGER: Update updated_at timestamp
-- =============================================
CREATE OR REPLACE FUNCTION public.update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_profiles_updated_at
  BEFORE UPDATE ON public.profiles
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at();
```

**Verification:**
- [ ] Profiles table created
- [ ] RLS policies enabled
- [ ] Trigger for profile creation working

---

### Step 3: Add Business-Specific Tables

Customize based on your domain. Example for a SaaS with workspaces:

```sql
-- =============================================
-- WORKSPACES TABLE
-- =============================================
CREATE TABLE public.workspaces (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  owner_id UUID NOT NULL REFERENCES public.profiles(id),
  plan TEXT DEFAULT 'free' CHECK (plan IN ('free', 'pro', 'enterprise')),
  settings JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_workspaces_owner ON public.workspaces(owner_id);
CREATE INDEX idx_workspaces_slug ON public.workspaces(slug);

ALTER TABLE public.workspaces ENABLE ROW LEVEL SECURITY;

-- =============================================
-- WORKSPACE_MEMBERS TABLE (junction)
-- =============================================
CREATE TABLE public.workspace_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  role TEXT DEFAULT 'member' CHECK (role IN ('owner', 'admin', 'member', 'viewer')),
  invited_at TIMESTAMPTZ DEFAULT NOW(),
  joined_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(workspace_id, user_id)
);

CREATE INDEX idx_workspace_members_workspace ON public.workspace_members(workspace_id);
CREATE INDEX idx_workspace_members_user ON public.workspace_members(user_id);

ALTER TABLE public.workspace_members ENABLE ROW LEVEL SECURITY;

-- =============================================
-- WORKSPACE RLS POLICIES
-- =============================================
CREATE POLICY "Workspace members can view workspace"
  ON public.workspaces FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM public.workspace_members
      WHERE workspace_id = workspaces.id
      AND user_id = auth.uid()
    )
  );

CREATE POLICY "Workspace owner can update"
  ON public.workspaces FOR UPDATE
  USING (owner_id = auth.uid());

CREATE POLICY "Members can view workspace members"
  ON public.workspace_members FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM public.workspace_members wm
      WHERE wm.workspace_id = workspace_members.workspace_id
      AND wm.user_id = auth.uid()
    )
  );

-- Trigger for updated_at
CREATE TRIGGER update_workspaces_updated_at
  BEFORE UPDATE ON public.workspaces
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at();
```

**Verification:**
- [ ] Business tables created
- [ ] Relationships defined
- [ ] RLS policies set

---

### Step 4: Add Subscriptions Table (if payments planned)

```sql
-- =============================================
-- SUBSCRIPTIONS TABLE
-- =============================================
CREATE TABLE public.subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  workspace_id UUID REFERENCES public.workspaces(id) ON DELETE SET NULL,
  stripe_customer_id TEXT,
  stripe_subscription_id TEXT UNIQUE,
  stripe_price_id TEXT,
  plan_id TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'active'
    CHECK (status IN ('active', 'canceled', 'past_due', 'trialing', 'paused')),
  current_period_start TIMESTAMPTZ,
  current_period_end TIMESTAMPTZ,
  cancel_at_period_end BOOLEAN DEFAULT false,
  canceled_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_subscriptions_user ON public.subscriptions(user_id);
CREATE INDEX idx_subscriptions_workspace ON public.subscriptions(workspace_id);
CREATE INDEX idx_subscriptions_stripe_customer ON public.subscriptions(stripe_customer_id);
CREATE INDEX idx_subscriptions_status ON public.subscriptions(status);

ALTER TABLE public.subscriptions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own subscriptions"
  ON public.subscriptions FOR SELECT
  USING (user_id = auth.uid());

CREATE TRIGGER update_subscriptions_updated_at
  BEFORE UPDATE ON public.subscriptions
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at();
```

**Verification:**
- [ ] Subscriptions table created
- [ ] Stripe fields present
- [ ] Status enum defined

---

### Step 5: Generate TypeScript Types

Install Supabase CLI:

```bash
npm install -D supabase
npx supabase init
npx supabase login
```

Link to your project:

```bash
npx supabase link --project-ref your-project-ref
```

Generate types:

```bash
npx supabase gen types typescript --linked > src/types/database.ts
```

Add to `package.json`:

```json
{
  "scripts": {
    "db:types": "supabase gen types typescript --linked > src/types/database.ts"
  }
}
```

**Verification:**
- [ ] Types generated
- [ ] Types match schema
- [ ] Supabase client typed

---

### Step 6: Create Helper Functions

Create `src/services/database.ts`:

```typescript
import { supabase } from '@/lib/supabase'
import type { Database } from '@/types/database'

type Profile = Database['public']['Tables']['profiles']['Row']
type ProfileUpdate = Database['public']['Tables']['profiles']['Update']

// Profile operations
export async function getProfile(userId: string): Promise<Profile | null> {
  const { data, error } = await supabase
    .from('profiles')
    .select('*')
    .eq('id', userId)
    .single()

  if (error) {
    console.error('Error fetching profile:', error)
    return null
  }

  return data
}

export async function updateProfile(
  userId: string,
  updates: ProfileUpdate
): Promise<Profile | null> {
  const { data, error } = await supabase
    .from('profiles')
    .update(updates)
    .eq('id', userId)
    .select()
    .single()

  if (error) {
    console.error('Error updating profile:', error)
    throw error
  }

  return data
}

// Workspace operations
export async function getUserWorkspaces(userId: string) {
  const { data, error } = await supabase
    .from('workspace_members')
    .select(`
      role,
      workspace:workspaces (
        id,
        name,
        slug,
        plan
      )
    `)
    .eq('user_id', userId)

  if (error) {
    console.error('Error fetching workspaces:', error)
    return []
  }

  return data
}
```

**Verification:**
- [ ] Helper functions created
- [ ] Types working correctly
- [ ] Queries returning expected data

---

### Step 7: Test RLS Policies

Create test to verify RLS:

```typescript
// tests/rls.test.ts
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.VITE_SUPABASE_URL!
const serviceKey = process.env.SUPABASE_SERVICE_ROLE_KEY!

// Service client bypasses RLS
const adminClient = createClient(supabaseUrl, serviceKey)

describe('RLS Policies', () => {
  test('Users cannot view other profiles', async () => {
    // Create two test users
    // Try to access other user's profile
    // Should return empty/error
  })

  test('Users can view own profile', async () => {
    // Create test user
    // Access own profile
    // Should succeed
  })

  test('Workspace members can view workspace', async () => {
    // Create workspace with member
    // Access as member
    // Should succeed
  })

  test('Non-members cannot view workspace', async () => {
    // Create workspace
    // Access as non-member
    // Should fail
  })
})
```

**Verification:**
- [ ] RLS tests written
- [ ] Tests passing
- [ ] Security verified

---

### Step 8: Set Up Database Migrations Workflow

Create migration helper script:

```bash
# Create new migration
npx supabase migration new migration_name

# Apply migrations locally
npx supabase db reset

# Push to remote
npx supabase db push
```

Add to `package.json`:

```json
{
  "scripts": {
    "db:reset": "supabase db reset",
    "db:push": "supabase db push",
    "db:pull": "supabase db pull",
    "db:types": "supabase gen types typescript --linked > src/types/database.ts",
    "db:migrate": "supabase migration new"
  }
}
```

**Verification:**
- [ ] Migration workflow documented
- [ ] Scripts added
- [ ] Team can run migrations

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] All tables use English snake_case naming
- [ ] RLS enabled on every table
- [ ] RLS policies defined for all access patterns
- [ ] TypeScript types generated
- [ ] Database helper functions created
- [ ] Migration workflow established
- [ ] Triggers for updated_at working

### Automated Checks

```sql
-- Verify RLS is enabled on all tables
SELECT schemaname, tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public';

-- All should show rowsecurity = true
```

```bash
# Verify types are up to date
npm run db:types
git diff src/types/database.ts  # Should show no changes
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| RLS blocking all access | Missing policies | Add SELECT policy for authenticated users |
| Profile not created on signup | Trigger not working | Check trigger function permissions |
| Type mismatch | Outdated types | Run `npm run db:types` |
| Migration fails | Syntax error | Test locally with `db:reset` first |
| Foreign key fails | Wrong order | Create referenced table first |

---

## Files Created/Modified

- `src/lib/supabase.ts` - Supabase client
- `src/types/database.ts` - Generated types
- `src/services/database.ts` - Database helpers
- `supabase/migrations/*.sql` - Migration files

---

## Next Phase

→ [Phase 4: Authentication](./phase-04-authentication.md)

---

*Phase 3 establishes a secure, type-safe database foundation.*
