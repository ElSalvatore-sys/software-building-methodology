# Phase 15: Admin Panel

**Administrative Tools, User Management, and System Controls**

---

## Overview

Build an admin panel for managing users, subscriptions, content moderation, and system configuration. Essential for operating your SaaS at scale.

---

## Prerequisites

- [ ] Phase 14 (Analytics) completed
- [ ] Admin role system defined
- [ ] Core features functional
- [ ] Billing system in place

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 5, Section 5.2

**Key Principles:**
- "Admin actions should be auditable"
- "Principle of least privilege"
- "Separate admin from user routes"
- "Always confirm destructive actions"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database | supabase | - | `npx @supabase/mcp-server` |
| UI components | - | - | - |
| Testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| RBAC patterns | "role based access control" | rbac_source |
| Admin UI | "admin dashboard React" | 8234962172f4a6ef |
| Audit logging | "audit trail database" | audit_source |

---

## Step-by-Step Execution

### Step 1: Admin Role & Permission System

```sql
-- supabase/migrations/xxx_admin_system.sql

-- Admin roles enum
CREATE TYPE public.admin_role AS ENUM ('super_admin', 'admin', 'support', 'viewer');

-- Admin users table
CREATE TABLE public.admin_users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  role admin_role NOT NULL DEFAULT 'viewer',
  permissions JSONB DEFAULT '[]',
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id)
);

-- Audit log for admin actions
CREATE TABLE public.admin_audit_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  admin_user_id UUID NOT NULL REFERENCES auth.users(id),
  action TEXT NOT NULL,
  entity_type TEXT NOT NULL,
  entity_id TEXT,
  old_value JSONB,
  new_value JSONB,
  ip_address INET,
  user_agent TEXT,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- System settings
CREATE TABLE public.system_settings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  key TEXT UNIQUE NOT NULL,
  value JSONB NOT NULL,
  description TEXT,
  updated_by UUID REFERENCES auth.users(id),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Feature flags
CREATE TABLE public.feature_flags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT UNIQUE NOT NULL,
  description TEXT,
  enabled BOOLEAN DEFAULT FALSE,
  rollout_percentage INTEGER DEFAULT 0 CHECK (rollout_percentage >= 0 AND rollout_percentage <= 100),
  rules JSONB DEFAULT '[]',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_admin_users_user ON public.admin_users(user_id);
CREATE INDEX idx_admin_audit_log_admin ON public.admin_audit_log(admin_user_id);
CREATE INDEX idx_admin_audit_log_entity ON public.admin_audit_log(entity_type, entity_id);
CREATE INDEX idx_admin_audit_log_created ON public.admin_audit_log(created_at DESC);

-- RLS
ALTER TABLE public.admin_users ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.admin_audit_log ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.system_settings ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.feature_flags ENABLE ROW LEVEL SECURITY;

-- Admin users can view admin table
CREATE POLICY "Admin users can view admin users"
  ON public.admin_users FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM public.admin_users au
      WHERE au.user_id = auth.uid()
    )
  );

-- Only super_admin can modify admin users
CREATE POLICY "Super admin can manage admin users"
  ON public.admin_users FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM public.admin_users au
      WHERE au.user_id = auth.uid()
      AND au.role = 'super_admin'
    )
  );

-- Admin can view audit logs
CREATE POLICY "Admin can view audit logs"
  ON public.admin_audit_log FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM public.admin_users au
      WHERE au.user_id = auth.uid()
    )
  );

-- Service role inserts audit logs
CREATE POLICY "Service role inserts audit logs"
  ON public.admin_audit_log FOR INSERT
  WITH CHECK (auth.role() = 'service_role');

-- Function to check admin permission
CREATE OR REPLACE FUNCTION public.is_admin(min_role admin_role DEFAULT 'viewer')
RETURNS BOOLEAN AS $$
DECLARE
  user_role admin_role;
  role_order CONSTANT TEXT[] := ARRAY['viewer', 'support', 'admin', 'super_admin'];
BEGIN
  SELECT role INTO user_role
  FROM public.admin_users
  WHERE user_id = auth.uid();

  IF user_role IS NULL THEN
    RETURN FALSE;
  END IF;

  RETURN array_position(role_order, user_role::TEXT) >= array_position(role_order, min_role::TEXT);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Trigger for audit logging
CREATE OR REPLACE FUNCTION public.log_admin_action()
RETURNS TRIGGER AS $$
BEGIN
  -- This would be called from service layer, not directly
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

**Verification:**
- [ ] Admin tables created
- [ ] Roles defined
- [ ] RLS policies in place
- [ ] Permission function working

---

### Step 2: Admin Service Layer

```typescript
// src/services/admin.ts
import { supabase, supabaseAdmin } from '@/lib/supabase'

export type AdminRole = 'super_admin' | 'admin' | 'support' | 'viewer'

export interface AdminUser {
  id: string
  user_id: string
  role: AdminRole
  permissions: string[]
  created_at: string
  profile?: {
    full_name: string
    email: string
    avatar_url: string
  }
}

export interface AuditLogEntry {
  id: string
  admin_user_id: string
  action: string
  entity_type: string
  entity_id?: string
  old_value?: Record<string, unknown>
  new_value?: Record<string, unknown>
  ip_address?: string
  metadata?: Record<string, unknown>
  created_at: string
}

export class AdminService {
  /**
   * Check if current user is admin
   */
  static async isAdmin(minRole: AdminRole = 'viewer'): Promise<boolean> {
    const { data } = await supabase.rpc('is_admin', { min_role: minRole })
    return data === true
  }

  /**
   * Get current admin user
   */
  static async getCurrentAdmin(): Promise<AdminUser | null> {
    const { data: { user } } = await supabase.auth.getUser()
    if (!user) return null

    const { data } = await supabase
      .from('admin_users')
      .select('*, profile:profiles(*)')
      .eq('user_id', user.id)
      .single()

    return data
  }

  /**
   * List all admin users
   */
  static async listAdmins(): Promise<AdminUser[]> {
    const { data, error } = await supabase
      .from('admin_users')
      .select('*, profile:profiles(full_name, email, avatar_url)')
      .order('created_at', { ascending: false })

    if (error) throw error
    return data || []
  }

  /**
   * Create admin user (super_admin only)
   */
  static async createAdmin(userId: string, role: AdminRole): Promise<void> {
    const { data: { user } } = await supabase.auth.getUser()

    const { error } = await supabaseAdmin.from('admin_users').insert({
      user_id: userId,
      role,
      created_by: user?.id,
    })

    if (error) throw error

    await this.logAction('admin_created', 'admin_user', userId, null, { role })
  }

  /**
   * Update admin role
   */
  static async updateAdminRole(adminId: string, newRole: AdminRole): Promise<void> {
    const { data: existing } = await supabase
      .from('admin_users')
      .select('role')
      .eq('id', adminId)
      .single()

    const { error } = await supabaseAdmin
      .from('admin_users')
      .update({ role: newRole })
      .eq('id', adminId)

    if (error) throw error

    await this.logAction('admin_role_updated', 'admin_user', adminId, { role: existing?.role }, { role: newRole })
  }

  /**
   * Remove admin access
   */
  static async removeAdmin(adminId: string): Promise<void> {
    const { error } = await supabaseAdmin
      .from('admin_users')
      .delete()
      .eq('id', adminId)

    if (error) throw error

    await this.logAction('admin_removed', 'admin_user', adminId)
  }

  /**
   * List all users (with pagination)
   */
  static async listUsers(options?: {
    page?: number
    limit?: number
    search?: string
    status?: 'all' | 'active' | 'suspended'
  }) {
    const page = options?.page || 1
    const limit = options?.limit || 20
    const offset = (page - 1) * limit

    let query = supabaseAdmin
      .from('profiles')
      .select(`
        *,
        subscription:subscriptions(status, stripe_price_id),
        workspace_count:workspace_members(count)
      `, { count: 'exact' })
      .range(offset, offset + limit - 1)
      .order('created_at', { ascending: false })

    if (options?.search) {
      query = query.or(`full_name.ilike.%${options.search}%,email.ilike.%${options.search}%`)
    }

    const { data, count, error } = await query

    if (error) throw error
    return { users: data, total: count }
  }

  /**
   * Get user details
   */
  static async getUser(userId: string) {
    const { data, error } = await supabaseAdmin
      .from('profiles')
      .select(`
        *,
        subscription:subscriptions(*),
        workspaces:workspace_members(workspace:workspaces(*)),
        invoices:invoices(*)
      `)
      .eq('id', userId)
      .single()

    if (error) throw error
    return data
  }

  /**
   * Suspend user
   */
  static async suspendUser(userId: string, reason: string): Promise<void> {
    // Update user metadata in auth
    const { error } = await supabaseAdmin.auth.admin.updateUserById(userId, {
      user_metadata: { suspended: true, suspended_reason: reason, suspended_at: new Date().toISOString() },
    })

    if (error) throw error

    await this.logAction('user_suspended', 'user', userId, null, { reason })
  }

  /**
   * Unsuspend user
   */
  static async unsuspendUser(userId: string): Promise<void> {
    const { error } = await supabaseAdmin.auth.admin.updateUserById(userId, {
      user_metadata: { suspended: false, suspended_reason: null, suspended_at: null },
    })

    if (error) throw error

    await this.logAction('user_unsuspended', 'user', userId)
  }

  /**
   * Delete user and all data
   */
  static async deleteUser(userId: string): Promise<void> {
    // This will cascade delete due to FK constraints
    const { error } = await supabaseAdmin.auth.admin.deleteUser(userId)

    if (error) throw error

    await this.logAction('user_deleted', 'user', userId)
  }

  /**
   * Get audit logs
   */
  static async getAuditLogs(options?: {
    page?: number
    limit?: number
    adminId?: string
    entityType?: string
    action?: string
  }): Promise<{ logs: AuditLogEntry[]; total: number }> {
    const page = options?.page || 1
    const limit = options?.limit || 50
    const offset = (page - 1) * limit

    let query = supabase
      .from('admin_audit_log')
      .select('*', { count: 'exact' })
      .order('created_at', { ascending: false })
      .range(offset, offset + limit - 1)

    if (options?.adminId) {
      query = query.eq('admin_user_id', options.adminId)
    }
    if (options?.entityType) {
      query = query.eq('entity_type', options.entityType)
    }
    if (options?.action) {
      query = query.eq('action', options.action)
    }

    const { data, count, error } = await query

    if (error) throw error
    return { logs: data || [], total: count || 0 }
  }

  /**
   * Log admin action
   */
  static async logAction(
    action: string,
    entityType: string,
    entityId?: string,
    oldValue?: Record<string, unknown> | null,
    newValue?: Record<string, unknown>
  ): Promise<void> {
    const { data: { user } } = await supabase.auth.getUser()

    await supabaseAdmin.from('admin_audit_log').insert({
      admin_user_id: user?.id,
      action,
      entity_type: entityType,
      entity_id: entityId,
      old_value: oldValue,
      new_value: newValue,
    })
  }

  /**
   * Update system setting
   */
  static async updateSetting(key: string, value: unknown): Promise<void> {
    const { data: { user } } = await supabase.auth.getUser()

    const { data: existing } = await supabase
      .from('system_settings')
      .select('value')
      .eq('key', key)
      .single()

    await supabaseAdmin.from('system_settings').upsert({
      key,
      value,
      updated_by: user?.id,
    }, { onConflict: 'key' })

    await this.logAction('setting_updated', 'system_setting', key, { value: existing?.value }, { value })
  }

  /**
   * Get system setting
   */
  static async getSetting<T>(key: string, defaultValue: T): Promise<T> {
    const { data } = await supabase
      .from('system_settings')
      .select('value')
      .eq('key', key)
      .single()

    return (data?.value as T) ?? defaultValue
  }
}
```

**Verification:**
- [ ] Admin service created
- [ ] User management working
- [ ] Audit logging functional

---

### Step 3: Admin Route Protection

```typescript
// src/middleware.ts (update existing)
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs'
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export async function middleware(req: NextRequest) {
  const res = NextResponse.next()
  const supabase = createMiddlewareClient({ req, res })

  const { data: { session } } = await supabase.auth.getSession()

  // Admin routes protection
  if (req.nextUrl.pathname.startsWith('/admin')) {
    if (!session) {
      return NextResponse.redirect(new URL('/auth/login', req.url))
    }

    // Check admin status
    const { data: admin } = await supabase
      .from('admin_users')
      .select('role')
      .eq('user_id', session.user.id)
      .single()

    if (!admin) {
      return NextResponse.redirect(new URL('/dashboard', req.url))
    }
  }

  return res
}

export const config = {
  matcher: ['/admin/:path*'],
}
```

```typescript
// src/components/admin/admin-guard.tsx
'use client'

import { useEffect, useState } from 'react'
import { useRouter } from 'next/navigation'
import { AdminService, type AdminRole } from '@/services/admin'
import { LoadingSpinner } from '@/components/ui/loading-spinner'

interface AdminGuardProps {
  children: React.ReactNode
  minRole?: AdminRole
}

export function AdminGuard({ children, minRole = 'viewer' }: AdminGuardProps) {
  const router = useRouter()
  const [isAdmin, setIsAdmin] = useState<boolean | null>(null)

  useEffect(() => {
    AdminService.isAdmin(minRole).then((result) => {
      setIsAdmin(result)
      if (!result) {
        router.push('/dashboard')
      }
    })
  }, [minRole, router])

  if (isAdmin === null) {
    return (
      <div className="flex justify-center py-20">
        <LoadingSpinner />
      </div>
    )
  }

  if (!isAdmin) {
    return null
  }

  return <>{children}</>
}
```

**Verification:**
- [ ] Middleware protecting admin routes
- [ ] Admin guard component working
- [ ] Role checking functional

---

### Step 4: Admin Dashboard Layout

```typescript
// src/app/(admin)/admin/layout.tsx
import { AdminGuard } from '@/components/admin/admin-guard'
import { AdminSidebar } from '@/components/admin/admin-sidebar'
import { AdminHeader } from '@/components/admin/admin-header'

export default function AdminLayout({ children }: { children: React.ReactNode }) {
  return (
    <AdminGuard>
      <div className="flex h-screen">
        <AdminSidebar />
        <div className="flex-1 flex flex-col overflow-hidden">
          <AdminHeader />
          <main className="flex-1 overflow-y-auto bg-muted/30 p-6">
            {children}
          </main>
        </div>
      </div>
    </AdminGuard>
  )
}
```

```typescript
// src/components/admin/admin-sidebar.tsx
'use client'

import Link from 'next/link'
import { usePathname } from 'next/navigation'
import { cn } from '@/lib/utils'
import {
  LayoutDashboard,
  Users,
  CreditCard,
  Settings,
  FileText,
  Shield,
  BarChart,
  Flag,
  ScrollText,
} from 'lucide-react'

const navigation = [
  { name: 'Dashboard', href: '/admin', icon: LayoutDashboard },
  { name: 'Users', href: '/admin/users', icon: Users },
  { name: 'Subscriptions', href: '/admin/subscriptions', icon: CreditCard },
  { name: 'Analytics', href: '/admin/analytics', icon: BarChart },
  { name: 'Feature Flags', href: '/admin/feature-flags', icon: Flag },
  { name: 'Audit Log', href: '/admin/audit-log', icon: ScrollText },
  { name: 'Admin Users', href: '/admin/admins', icon: Shield },
  { name: 'Settings', href: '/admin/settings', icon: Settings },
]

export function AdminSidebar() {
  const pathname = usePathname()

  return (
    <div className="w-64 bg-card border-r flex flex-col">
      <div className="p-6 border-b">
        <h1 className="text-xl font-bold">Admin Panel</h1>
      </div>
      <nav className="flex-1 p-4 space-y-1">
        {navigation.map((item) => {
          const isActive = pathname === item.href
          return (
            <Link
              key={item.name}
              href={item.href}
              className={cn(
                'flex items-center gap-3 px-3 py-2 rounded-md text-sm font-medium transition-colors',
                isActive
                  ? 'bg-primary text-primary-foreground'
                  : 'text-muted-foreground hover:bg-accent hover:text-accent-foreground'
              )}
            >
              <item.icon className="h-4 w-4" />
              {item.name}
            </Link>
          )
        })}
      </nav>
    </div>
  )
}
```

**Verification:**
- [ ] Admin layout working
- [ ] Sidebar navigation functional
- [ ] Route protection active

---

### Step 5: User Management Page

```typescript
// src/app/(admin)/admin/users/page.tsx
'use client'

import { useState } from 'react'
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table'
import { Input } from '@/components/ui/input'
import { Button } from '@/components/ui/button'
import { Badge } from '@/components/ui/badge'
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu'
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
} from '@/components/ui/alert-dialog'
import { AdminService } from '@/services/admin'
import { Search, MoreHorizontal, Ban, Trash2, Eye } from 'lucide-react'
import { format } from 'date-fns'
import Link from 'next/link'

export default function AdminUsersPage() {
  const [search, setSearch] = useState('')
  const [page, setPage] = useState(1)
  const [deleteUserId, setDeleteUserId] = useState<string | null>(null)
  const queryClient = useQueryClient()

  const { data, isLoading } = useQuery({
    queryKey: ['admin', 'users', page, search],
    queryFn: () => AdminService.listUsers({ page, limit: 20, search }),
  })

  const suspendMutation = useMutation({
    mutationFn: ({ userId, reason }: { userId: string; reason: string }) =>
      AdminService.suspendUser(userId, reason),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['admin', 'users'] })
    },
  })

  const deleteMutation = useMutation({
    mutationFn: (userId: string) => AdminService.deleteUser(userId),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['admin', 'users'] })
      setDeleteUserId(null)
    },
  })

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Users</h1>
        <div className="flex items-center gap-4">
          <div className="relative">
            <Search className="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-muted-foreground" />
            <Input
              placeholder="Search users..."
              value={search}
              onChange={(e) => setSearch(e.target.value)}
              className="pl-10 w-64"
            />
          </div>
        </div>
      </div>

      <div className="border rounded-lg">
        <Table>
          <TableHeader>
            <TableRow>
              <TableHead>User</TableHead>
              <TableHead>Email</TableHead>
              <TableHead>Subscription</TableHead>
              <TableHead>Workspaces</TableHead>
              <TableHead>Joined</TableHead>
              <TableHead className="w-12"></TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            {isLoading ? (
              <TableRow>
                <TableCell colSpan={6} className="text-center py-8">
                  Loading...
                </TableCell>
              </TableRow>
            ) : data?.users.length === 0 ? (
              <TableRow>
                <TableCell colSpan={6} className="text-center py-8 text-muted-foreground">
                  No users found
                </TableCell>
              </TableRow>
            ) : (
              data?.users.map((user: any) => (
                <TableRow key={user.id}>
                  <TableCell>
                    <div className="flex items-center gap-3">
                      <div className="h-8 w-8 rounded-full bg-muted flex items-center justify-center">
                        {user.full_name?.[0]?.toUpperCase() || '?'}
                      </div>
                      <div>
                        <p className="font-medium">{user.full_name || 'No name'}</p>
                        {user.suspended && (
                          <Badge variant="destructive" className="text-xs">
                            Suspended
                          </Badge>
                        )}
                      </div>
                    </div>
                  </TableCell>
                  <TableCell>{user.email}</TableCell>
                  <TableCell>
                    <Badge variant={user.subscription?.[0]?.status === 'active' ? 'default' : 'secondary'}>
                      {user.subscription?.[0]?.status || 'Free'}
                    </Badge>
                  </TableCell>
                  <TableCell>{user.workspace_count?.[0]?.count || 0}</TableCell>
                  <TableCell>
                    {format(new Date(user.created_at), 'MMM d, yyyy')}
                  </TableCell>
                  <TableCell>
                    <DropdownMenu>
                      <DropdownMenuTrigger asChild>
                        <Button variant="ghost" size="icon">
                          <MoreHorizontal className="h-4 w-4" />
                        </Button>
                      </DropdownMenuTrigger>
                      <DropdownMenuContent align="end">
                        <DropdownMenuItem asChild>
                          <Link href={`/admin/users/${user.id}`}>
                            <Eye className="h-4 w-4 mr-2" />
                            View Details
                          </Link>
                        </DropdownMenuItem>
                        <DropdownMenuItem
                          onClick={() => suspendMutation.mutate({
                            userId: user.id,
                            reason: 'Admin action',
                          })}
                        >
                          <Ban className="h-4 w-4 mr-2" />
                          {user.suspended ? 'Unsuspend' : 'Suspend'}
                        </DropdownMenuItem>
                        <DropdownMenuItem
                          className="text-destructive"
                          onClick={() => setDeleteUserId(user.id)}
                        >
                          <Trash2 className="h-4 w-4 mr-2" />
                          Delete User
                        </DropdownMenuItem>
                      </DropdownMenuContent>
                    </DropdownMenu>
                  </TableCell>
                </TableRow>
              ))
            )}
          </TableBody>
        </Table>
      </div>

      {/* Pagination */}
      {data && data.total > 20 && (
        <div className="flex justify-center gap-2">
          <Button
            variant="outline"
            onClick={() => setPage(p => Math.max(1, p - 1))}
            disabled={page === 1}
          >
            Previous
          </Button>
          <Button
            variant="outline"
            onClick={() => setPage(p => p + 1)}
            disabled={page * 20 >= data.total}
          >
            Next
          </Button>
        </div>
      )}

      {/* Delete Confirmation */}
      <AlertDialog open={!!deleteUserId} onOpenChange={() => setDeleteUserId(null)}>
        <AlertDialogContent>
          <AlertDialogHeader>
            <AlertDialogTitle>Delete User</AlertDialogTitle>
            <AlertDialogDescription>
              This will permanently delete the user and all their data. This action cannot be undone.
            </AlertDialogDescription>
          </AlertDialogHeader>
          <AlertDialogFooter>
            <AlertDialogCancel>Cancel</AlertDialogCancel>
            <AlertDialogAction
              className="bg-destructive text-destructive-foreground"
              onClick={() => deleteUserId && deleteMutation.mutate(deleteUserId)}
            >
              Delete
            </AlertDialogAction>
          </AlertDialogFooter>
        </AlertDialogContent>
      </AlertDialog>
    </div>
  )
}
```

**Verification:**
- [ ] User list displaying
- [ ] Search working
- [ ] Suspend/delete functional
- [ ] Pagination working

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Admin roles working
- [ ] User management functional
- [ ] Audit logging in place
- [ ] Route protection active
- [ ] Destructive actions confirmed

### Automated Checks

```bash
# Test admin access
npm run test -- --grep "admin"

# Verify audit logs
psql -c "SELECT * FROM admin_audit_log ORDER BY created_at DESC LIMIT 10;"
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Admin access denied | Missing admin_users record | Add user to admin_users table |
| Audit logs empty | Service role not used | Use supabaseAdmin for inserts |
| Role check slow | No index | Add index on admin_users.user_id |
| Cascade delete fails | FK constraints | Check constraint definitions |

---

## Files Created/Modified

- `supabase/migrations/xxx_admin_system.sql` - Admin schema
- `src/services/admin.ts` - Admin service
- `src/middleware.ts` - Route protection
- `src/components/admin/` - Admin components
- `src/app/(admin)/admin/` - Admin pages

---

## Next Phase

→ [Phase 16: Security](./phase-16-security.md)

---

*Phase 15 provides control over your SaaS operations.*
