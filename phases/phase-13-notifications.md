# Phase 13: Push Notifications

**Real-time Notifications and Alert System**

---

## Overview

Implement push notifications for web and mobile, including in-app notifications, browser notifications, and mobile push (APNs/FCM).

---

## Prerequisites

- [ ] Phase 12 (Email) completed
- [ ] Notification events identified
- [ ] Push notification service account (OneSignal/Firebase)
- [ ] User preferences system in place

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 4, Section 4.11

**Key Principles:**
- "Notifications should be actionable"
- "Respect user preferences"
- "Don't over-notify - quality over quantity"
- "Support multiple channels with unified API"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database | supabase | - | `npx @supabase/mcp-server` |
| Realtime | supabase | - | `npx @supabase/mcp-server` |
| Testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| Push notifications | "push notifications APNs FCM" | 9e43435f-697c-4fa1-962f-38f4a4d73d2c |
| OneSignal | "OneSignal React integration" | onesignal_source |
| Realtime subscriptions | "Supabase realtime" | 47d0203a7b9d285a |

---

## Step-by-Step Execution

### Step 1: Notification Database Schema

```sql
-- supabase/migrations/xxx_notifications.sql

-- Notifications table
CREATE TABLE public.notifications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  type TEXT NOT NULL,
  title TEXT NOT NULL,
  body TEXT,
  data JSONB DEFAULT '{}',
  link TEXT,
  read_at TIMESTAMPTZ,
  seen_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Push subscriptions (for web push)
CREATE TABLE public.push_subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  endpoint TEXT NOT NULL,
  p256dh TEXT NOT NULL,
  auth TEXT NOT NULL,
  user_agent TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, endpoint)
);

-- Device tokens (for mobile push)
CREATE TABLE public.device_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  platform TEXT NOT NULL CHECK (platform IN ('ios', 'android', 'web')),
  token TEXT NOT NULL,
  device_name TEXT,
  app_version TEXT,
  is_active BOOLEAN DEFAULT TRUE,
  last_used_at TIMESTAMPTZ DEFAULT NOW(),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, token)
);

-- Notification preferences
CREATE TABLE public.notification_preferences (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  -- Channel preferences
  push_enabled BOOLEAN DEFAULT TRUE,
  email_enabled BOOLEAN DEFAULT TRUE,
  in_app_enabled BOOLEAN DEFAULT TRUE,
  -- Type preferences
  task_assigned BOOLEAN DEFAULT TRUE,
  task_completed BOOLEAN DEFAULT TRUE,
  mentions BOOLEAN DEFAULT TRUE,
  comments BOOLEAN DEFAULT TRUE,
  workspace_invites BOOLEAN DEFAULT TRUE,
  billing_alerts BOOLEAN DEFAULT TRUE,
  -- Schedule
  quiet_hours_start TIME,
  quiet_hours_end TIME,
  timezone TEXT DEFAULT 'UTC',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id)
);

-- Indexes
CREATE INDEX idx_notifications_user ON public.notifications(user_id);
CREATE INDEX idx_notifications_unread ON public.notifications(user_id) WHERE read_at IS NULL;
CREATE INDEX idx_notifications_created ON public.notifications(created_at DESC);
CREATE INDEX idx_push_subscriptions_user ON public.push_subscriptions(user_id);
CREATE INDEX idx_device_tokens_user ON public.device_tokens(user_id);
CREATE INDEX idx_device_tokens_platform ON public.device_tokens(platform);

-- RLS
ALTER TABLE public.notifications ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.push_subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.device_tokens ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.notification_preferences ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own notifications"
  ON public.notifications FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "Users can update own notifications"
  ON public.notifications FOR UPDATE
  USING (user_id = auth.uid());

CREATE POLICY "Users can manage own push subscriptions"
  ON public.push_subscriptions FOR ALL
  USING (user_id = auth.uid());

CREATE POLICY "Users can manage own device tokens"
  ON public.device_tokens FOR ALL
  USING (user_id = auth.uid());

CREATE POLICY "Users can manage own notification preferences"
  ON public.notification_preferences FOR ALL
  USING (user_id = auth.uid());

-- Enable realtime for notifications
ALTER PUBLICATION supabase_realtime ADD TABLE public.notifications;

-- Create default preferences on signup
CREATE OR REPLACE FUNCTION public.create_default_notification_preferences()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.notification_preferences (user_id)
  VALUES (NEW.id)
  ON CONFLICT (user_id) DO NOTHING;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created_notif_prefs
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.create_default_notification_preferences();
```

**Verification:**
- [ ] Notification tables created
- [ ] Realtime enabled
- [ ] Default preferences trigger working

---

### Step 2: Notification Service

```typescript
// src/services/notifications.ts
import { supabase, supabaseAdmin } from '@/lib/supabase'
import webPush from 'web-push'

export type NotificationType =
  | 'task_assigned'
  | 'task_completed'
  | 'mention'
  | 'comment'
  | 'workspace_invite'
  | 'billing_alert'

interface CreateNotificationInput {
  userId: string
  type: NotificationType
  title: string
  body?: string
  data?: Record<string, unknown>
  link?: string
}

interface NotificationWithPreferences {
  shouldPush: boolean
  shouldEmail: boolean
  shouldInApp: boolean
}

export class NotificationService {
  /**
   * Create and send notification across all channels
   */
  static async create(input: CreateNotificationInput): Promise<void> {
    const { userId, type, title, body, data, link } = input

    // Check user preferences
    const prefs = await this.checkPreferences(userId, type)

    if (!prefs.shouldPush && !prefs.shouldEmail && !prefs.shouldInApp) {
      return // User has disabled all notifications for this type
    }

    // Create in-app notification if enabled
    if (prefs.shouldInApp) {
      await supabaseAdmin.from('notifications').insert({
        user_id: userId,
        type,
        title,
        body,
        data,
        link,
      })
    }

    // Send push notification if enabled
    if (prefs.shouldPush) {
      await this.sendPush(userId, { title, body: body || '', data, link })
    }

    // Queue email if enabled (handled by email service)
    if (prefs.shouldEmail) {
      // Import dynamically to avoid circular dependency
      const { EmailService } = await import('./email')
      // Queue email based on notification type...
    }
  }

  /**
   * Check user preferences for notification type
   */
  private static async checkPreferences(
    userId: string,
    type: NotificationType
  ): Promise<NotificationWithPreferences> {
    const { data: prefs } = await supabaseAdmin
      .from('notification_preferences')
      .select('*')
      .eq('user_id', userId)
      .single()

    if (!prefs) {
      return { shouldPush: true, shouldEmail: true, shouldInApp: true }
    }

    // Check if in quiet hours
    if (prefs.quiet_hours_start && prefs.quiet_hours_end) {
      const now = new Date()
      const currentTime = now.toLocaleTimeString('en-US', {
        hour12: false,
        timeZone: prefs.timezone || 'UTC',
      })
      const start = prefs.quiet_hours_start
      const end = prefs.quiet_hours_end

      if (currentTime >= start && currentTime <= end) {
        return { shouldPush: false, shouldEmail: false, shouldInApp: true }
      }
    }

    // Map notification type to preference key
    const typeEnabled = prefs[type] !== false

    return {
      shouldPush: prefs.push_enabled && typeEnabled,
      shouldEmail: prefs.email_enabled && typeEnabled,
      shouldInApp: prefs.in_app_enabled && typeEnabled,
    }
  }

  /**
   * Send push notification to all user devices
   */
  static async sendPush(
    userId: string,
    notification: { title: string; body: string; data?: Record<string, unknown>; link?: string }
  ): Promise<void> {
    // Get all push subscriptions for user
    const { data: subscriptions } = await supabaseAdmin
      .from('push_subscriptions')
      .select('*')
      .eq('user_id', userId)

    // Get all device tokens for user
    const { data: devices } = await supabaseAdmin
      .from('device_tokens')
      .select('*')
      .eq('user_id', userId)
      .eq('is_active', true)

    // Send to web push subscriptions
    for (const sub of subscriptions || []) {
      try {
        await webPush.sendNotification(
          {
            endpoint: sub.endpoint,
            keys: { p256dh: sub.p256dh, auth: sub.auth },
          },
          JSON.stringify({
            title: notification.title,
            body: notification.body,
            data: notification.data,
            url: notification.link,
          })
        )
      } catch (error: any) {
        if (error.statusCode === 410 || error.statusCode === 404) {
          // Subscription expired, remove it
          await supabaseAdmin
            .from('push_subscriptions')
            .delete()
            .eq('id', sub.id)
        }
      }
    }

    // Send to mobile devices (implement based on your push service)
    // For OneSignal, Firebase, etc.
  }

  /**
   * Get unread notifications for user
   */
  static async getUnread(userId: string, limit = 20) {
    const { data, error } = await supabase
      .from('notifications')
      .select('*')
      .eq('user_id', userId)
      .is('read_at', null)
      .order('created_at', { ascending: false })
      .limit(limit)

    if (error) throw error
    return data
  }

  /**
   * Get all notifications with pagination
   */
  static async getAll(userId: string, options?: { limit?: number; offset?: number }) {
    const limit = options?.limit || 20
    const offset = options?.offset || 0

    const { data, count, error } = await supabase
      .from('notifications')
      .select('*', { count: 'exact' })
      .eq('user_id', userId)
      .order('created_at', { ascending: false })
      .range(offset, offset + limit - 1)

    if (error) throw error
    return { notifications: data, total: count }
  }

  /**
   * Mark notification as read
   */
  static async markRead(notificationId: string): Promise<void> {
    await supabase
      .from('notifications')
      .update({ read_at: new Date().toISOString() })
      .eq('id', notificationId)
  }

  /**
   * Mark all notifications as read
   */
  static async markAllRead(userId: string): Promise<void> {
    await supabase
      .from('notifications')
      .update({ read_at: new Date().toISOString() })
      .eq('user_id', userId)
      .is('read_at', null)
  }

  /**
   * Register push subscription
   */
  static async registerPushSubscription(
    userId: string,
    subscription: PushSubscription
  ): Promise<void> {
    const keys = subscription.toJSON().keys!

    await supabase.from('push_subscriptions').upsert({
      user_id: userId,
      endpoint: subscription.endpoint,
      p256dh: keys.p256dh,
      auth: keys.auth,
      user_agent: navigator.userAgent,
    }, { onConflict: 'user_id,endpoint' })
  }

  /**
   * Register device token for mobile push
   */
  static async registerDeviceToken(
    userId: string,
    token: string,
    platform: 'ios' | 'android',
    deviceName?: string
  ): Promise<void> {
    await supabase.from('device_tokens').upsert({
      user_id: userId,
      token,
      platform,
      device_name: deviceName,
      last_used_at: new Date().toISOString(),
    }, { onConflict: 'user_id,token' })
  }
}
```

**Verification:**
- [ ] Notification service created
- [ ] Preferences checking working
- [ ] Push sending functional

---

### Step 3: React Hooks for Notifications

```typescript
// src/hooks/use-notifications.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { useEffect } from 'react'
import { supabase } from '@/lib/supabase'
import { NotificationService } from '@/services/notifications'
import { useAuth } from '@/hooks/use-auth'
import type { RealtimeChannel } from '@supabase/supabase-js'

export const notificationKeys = {
  all: ['notifications'] as const,
  unread: () => [...notificationKeys.all, 'unread'] as const,
  list: (page?: number) => [...notificationKeys.all, 'list', page] as const,
  count: () => [...notificationKeys.all, 'count'] as const,
}

export function useNotifications(page = 1, limit = 20) {
  const { user } = useAuth()

  return useQuery({
    queryKey: notificationKeys.list(page),
    queryFn: () => NotificationService.getAll(user!.id, {
      limit,
      offset: (page - 1) * limit,
    }),
    enabled: !!user,
  })
}

export function useUnreadNotifications() {
  const { user } = useAuth()

  return useQuery({
    queryKey: notificationKeys.unread(),
    queryFn: () => NotificationService.getUnread(user!.id),
    enabled: !!user,
  })
}

export function useUnreadCount() {
  const { data } = useUnreadNotifications()
  return data?.length || 0
}

export function useMarkNotificationRead() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (id: string) => NotificationService.markRead(id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: notificationKeys.all })
    },
  })
}

export function useMarkAllRead() {
  const { user } = useAuth()
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: () => NotificationService.markAllRead(user!.id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: notificationKeys.all })
    },
  })
}

/**
 * Subscribe to realtime notifications
 */
export function useRealtimeNotifications() {
  const { user } = useAuth()
  const queryClient = useQueryClient()

  useEffect(() => {
    if (!user) return

    let channel: RealtimeChannel

    const setupSubscription = async () => {
      channel = supabase
        .channel(`notifications:${user.id}`)
        .on(
          'postgres_changes',
          {
            event: 'INSERT',
            schema: 'public',
            table: 'notifications',
            filter: `user_id=eq.${user.id}`,
          },
          (payload) => {
            // Invalidate queries to refetch
            queryClient.invalidateQueries({ queryKey: notificationKeys.all })

            // Optionally show browser notification
            if (Notification.permission === 'granted') {
              new Notification(payload.new.title, {
                body: payload.new.body,
                icon: '/icon.png',
              })
            }
          }
        )
        .subscribe()
    }

    setupSubscription()

    return () => {
      if (channel) {
        supabase.removeChannel(channel)
      }
    }
  }, [user, queryClient])
}
```

---

### Step 4: Notification UI Components

```typescript
// src/components/features/notifications/notification-bell.tsx
'use client'

import { useState } from 'react'
import { Bell } from 'lucide-react'
import { Button } from '@/components/ui/button'
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from '@/components/ui/popover'
import { NotificationList } from './notification-list'
import { useUnreadCount, useRealtimeNotifications } from '@/hooks/use-notifications'

export function NotificationBell() {
  const [open, setOpen] = useState(false)
  const unreadCount = useUnreadCount()

  // Subscribe to realtime updates
  useRealtimeNotifications()

  return (
    <Popover open={open} onOpenChange={setOpen}>
      <PopoverTrigger asChild>
        <Button variant="ghost" size="icon" className="relative">
          <Bell className="h-5 w-5" />
          {unreadCount > 0 && (
            <span className="absolute -top-1 -right-1 h-5 w-5 rounded-full bg-destructive text-destructive-foreground text-xs flex items-center justify-center">
              {unreadCount > 9 ? '9+' : unreadCount}
            </span>
          )}
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-80 p-0" align="end">
        <NotificationList onClose={() => setOpen(false)} />
      </PopoverContent>
    </Popover>
  )
}
```

```typescript
// src/components/features/notifications/notification-list.tsx
'use client'

import { formatDistanceToNow } from 'date-fns'
import { Button } from '@/components/ui/button'
import { ScrollArea } from '@/components/ui/scroll-area'
import { Separator } from '@/components/ui/separator'
import {
  useUnreadNotifications,
  useMarkNotificationRead,
  useMarkAllRead,
} from '@/hooks/use-notifications'
import { CheckCircle, Circle, ExternalLink } from 'lucide-react'
import Link from 'next/link'

interface NotificationListProps {
  onClose?: () => void
}

export function NotificationList({ onClose }: NotificationListProps) {
  const { data: notifications, isLoading } = useUnreadNotifications()
  const markRead = useMarkNotificationRead()
  const markAllRead = useMarkAllRead()

  const handleNotificationClick = (id: string, link?: string) => {
    markRead.mutate(id)
    if (link) {
      onClose?.()
    }
  }

  return (
    <div>
      <div className="flex items-center justify-between p-4">
        <h4 className="font-semibold">Notifications</h4>
        {notifications && notifications.length > 0 && (
          <Button
            variant="ghost"
            size="sm"
            onClick={() => markAllRead.mutate()}
            disabled={markAllRead.isPending}
          >
            Mark all read
          </Button>
        )}
      </div>
      <Separator />
      <ScrollArea className="h-80">
        {isLoading && (
          <div className="p-4 text-center text-muted-foreground">
            Loading...
          </div>
        )}

        {!isLoading && notifications?.length === 0 && (
          <div className="p-8 text-center text-muted-foreground">
            <CheckCircle className="h-8 w-8 mx-auto mb-2 text-green-500" />
            <p>You're all caught up!</p>
          </div>
        )}

        {notifications?.map((notification) => (
          <div
            key={notification.id}
            className="p-4 hover:bg-accent transition-colors cursor-pointer"
            onClick={() => handleNotificationClick(notification.id, notification.link)}
          >
            <div className="flex gap-3">
              <Circle className="h-2 w-2 mt-2 fill-primary text-primary flex-shrink-0" />
              <div className="flex-1 min-w-0">
                <p className="font-medium text-sm">{notification.title}</p>
                {notification.body && (
                  <p className="text-sm text-muted-foreground line-clamp-2">
                    {notification.body}
                  </p>
                )}
                <p className="text-xs text-muted-foreground mt-1">
                  {formatDistanceToNow(new Date(notification.created_at), { addSuffix: true })}
                </p>
              </div>
              {notification.link && (
                <Link
                  href={notification.link}
                  onClick={(e) => e.stopPropagation()}
                  className="flex-shrink-0"
                >
                  <ExternalLink className="h-4 w-4 text-muted-foreground" />
                </Link>
              )}
            </div>
          </div>
        ))}
      </ScrollArea>
      <Separator />
      <div className="p-2">
        <Button variant="ghost" className="w-full" asChild>
          <Link href="/notifications">View all notifications</Link>
        </Button>
      </div>
    </div>
  )
}
```

**Verification:**
- [ ] Notification bell displaying count
- [ ] Notification list working
- [ ] Real-time updates functional
- [ ] Mark read working

---

### Step 5: Web Push Setup

```typescript
// src/lib/push.ts
// Service worker registration for web push

export async function registerServiceWorker() {
  if ('serviceWorker' in navigator && 'PushManager' in window) {
    try {
      const registration = await navigator.serviceWorker.register('/sw.js')
      return registration
    } catch (error) {
      console.error('Service worker registration failed:', error)
      return null
    }
  }
  return null
}

export async function subscribeToPush(registration: ServiceWorkerRegistration) {
  const permission = await Notification.requestPermission()

  if (permission !== 'granted') {
    throw new Error('Notification permission denied')
  }

  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: urlBase64ToUint8Array(
      process.env.NEXT_PUBLIC_VAPID_PUBLIC_KEY!
    ),
  })

  return subscription
}

function urlBase64ToUint8Array(base64String: string) {
  const padding = '='.repeat((4 - (base64String.length % 4)) % 4)
  const base64 = (base64String + padding)
    .replace(/-/g, '+')
    .replace(/_/g, '/')

  const rawData = window.atob(base64)
  const outputArray = new Uint8Array(rawData.length)

  for (let i = 0; i < rawData.length; ++i) {
    outputArray[i] = rawData.charCodeAt(i)
  }
  return outputArray
}
```

```javascript
// public/sw.js - Service Worker
self.addEventListener('push', (event) => {
  const data = event.data?.json() ?? {}

  const options = {
    body: data.body,
    icon: '/icon-192.png',
    badge: '/badge-72.png',
    data: { url: data.url },
    actions: [
      { action: 'open', title: 'Open' },
      { action: 'dismiss', title: 'Dismiss' },
    ],
  }

  event.waitUntil(
    self.registration.showNotification(data.title, options)
  )
})

self.addEventListener('notificationclick', (event) => {
  event.notification.close()

  if (event.action === 'open' || !event.action) {
    const url = event.notification.data?.url || '/'
    event.waitUntil(
      clients.openWindow(url)
    )
  }
})
```

**Verification:**
- [ ] Service worker registered
- [ ] Push subscription working
- [ ] Notifications displaying

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] In-app notifications working
- [ ] Realtime subscriptions functional
- [ ] Push notifications sending
- [ ] Preferences respected
- [ ] Quiet hours working
- [ ] Mark read/all read functional

### Automated Checks

```bash
# Test notification creation
npm run test -- --grep "notifications"

# Verify service worker
# Check in browser DevTools > Application > Service Workers
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Push not received | Invalid VAPID keys | Regenerate VAPID keys |
| Realtime not updating | Missing RLS policy | Add SELECT policy for realtime |
| Duplicate notifications | Missing unique constraint | Add upsert logic |
| Service worker not loading | Wrong path | Ensure sw.js in public folder |

---

## Files Created/Modified

- `supabase/migrations/xxx_notifications.sql` - Notification schema
- `src/services/notifications.ts` - Notification service
- `src/hooks/use-notifications.ts` - React hooks
- `src/components/features/notifications/` - UI components
- `src/lib/push.ts` - Push subscription helpers
- `public/sw.js` - Service worker

---

## Next Phase

→ [Phase 14: Analytics](./phase-14-analytics.md)

---

*Phase 13 keeps users engaged with timely notifications.*
