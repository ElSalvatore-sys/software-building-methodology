# Next.js PWA Implementation with Serwist

## Overview

Serwist is the modern replacement for next-pwa, providing seamless service worker integration for Next.js 14+ with App Router support.

## Installation

```bash
npm install @serwist/next serwist
npm install -D @serwist/window
```

## Configuration

### next.config.ts

```typescript
import type { NextConfig } from "next";
import withSerwistInit from "@serwist/next";

const withSerwist = withSerwistInit({
  swSrc: "app/sw.ts",           // Source service worker
  swDest: "public/sw.js",       // Build output
  cacheOnNavigation: true,      // Cache navigation requests
  reloadOnOnline: true,         // Reload on reconnect
  disable: process.env.NODE_ENV === "development",
});

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default withSerwist(nextConfig);
```

### Service Worker (app/sw.ts)

```typescript
import { defaultCache } from "@serwist/next/worker";
import type { PrecacheEntry, SerwistGlobalConfig } from "serwist";
import { Serwist } from "serwist";

declare global {
  interface WorkerGlobalScope extends SerwistGlobalConfig {
    __SW_MANIFEST: (PrecacheEntry | string)[] | undefined;
  }
}

declare const self: WorkerGlobalScope;

const serwist = new Serwist({
  precacheEntries: self.__SW_MANIFEST,
  skipWaiting: true,
  clientsClaim: true,
  navigationPreload: true,
  runtimeCaching: defaultCache,
});

serwist.addEventListeners();
```

## Caching Strategies

### Strategy Overview

| Strategy | Use Case | Behavior |
|----------|----------|----------|
| **Network-first** | API calls, dynamic data | Fetches network, falls back to cache |
| **Cache-first** | Images, fonts, static assets | Serves cache, updates in background |
| **Stale-while-revalidate** | Pages, frequently updated | Shows stale, refreshes silently |

### Custom Runtime Caching

```typescript
import { CacheFirst, NetworkFirst, StaleWhileRevalidate } from "serwist";

const serwist = new Serwist({
  precacheEntries: self.__SW_MANIFEST,
  skipWaiting: true,
  clientsClaim: true,
  runtimeCaching: [
    // API routes - network first
    {
      matcher: ({ url }) => url.pathname.startsWith("/api/"),
      handler: new NetworkFirst({
        cacheName: "api-cache",
        networkTimeoutSeconds: 10,
      }),
    },
    // Images - cache first
    {
      matcher: ({ request }) => request.destination === "image",
      handler: new CacheFirst({
        cacheName: "image-cache",
        expiration: {
          maxEntries: 100,
          maxAgeSeconds: 30 * 24 * 60 * 60, // 30 days
        },
      }),
    },
    // Pages - stale while revalidate
    {
      matcher: ({ request }) => request.mode === "navigate",
      handler: new StaleWhileRevalidate({
        cacheName: "page-cache",
      }),
    },
  ],
});
```

## Offline Data with IndexedDB

### Database Setup

```typescript
// lib/db.ts
import { openDB, DBSchema } from 'idb';

interface MyDB extends DBSchema {
  todos: {
    key: string;
    value: {
      id: string;
      text: string;
      completed: boolean;
      synced: boolean;
      createdAt: number;
    };
    indexes: { 'by-synced': boolean };
  };
}

export async function getDB() {
  return openDB<MyDB>('todo-db', 1, {
    upgrade(db) {
      const store = db.createObjectStore('todos', { keyPath: 'id' });
      store.createIndex('by-synced', 'synced');
    },
  });
}

export async function addTodo(text: string) {
  const db = await getDB();
  const todo = {
    id: crypto.randomUUID(),
    text,
    completed: false,
    synced: false,
    createdAt: Date.now(),
  };
  await db.put('todos', todo);
  return todo;
}

export async function getUnsyncedTodos() {
  const db = await getDB();
  return db.getAllFromIndex('todos', 'by-synced', false);
}

export async function markAsSynced(id: string) {
  const db = await getDB();
  const todo = await db.get('todos', id);
  if (todo) {
    todo.synced = true;
    await db.put('todos', todo);
  }
}
```

### React Hook for Offline Data

```typescript
// hooks/useOfflineTodos.ts
import { useState, useEffect, useCallback } from 'react';
import { getDB, addTodo, getUnsyncedTodos, markAsSynced } from '@/lib/db';

export function useOfflineTodos() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [isOnline, setIsOnline] = useState(navigator.onLine);

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);

    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  const loadTodos = useCallback(async () => {
    const db = await getDB();
    const allTodos = await db.getAll('todos');
    setTodos(allTodos);
  }, []);

  const createTodo = useCallback(async (text: string) => {
    const todo = await addTodo(text);
    setTodos(prev => [...prev, todo]);

    if (isOnline) {
      try {
        await fetch('/api/todos', {
          method: 'POST',
          body: JSON.stringify(todo),
        });
        await markAsSynced(todo.id);
      } catch (error) {
        console.log('Will sync when online');
      }
    }
  }, [isOnline]);

  const syncTodos = useCallback(async () => {
    if (!isOnline) return;

    const unsynced = await getUnsyncedTodos();
    for (const todo of unsynced) {
      try {
        await fetch('/api/todos', {
          method: 'POST',
          body: JSON.stringify(todo),
        });
        await markAsSynced(todo.id);
      } catch (error) {
        console.error('Sync failed:', error);
      }
    }
  }, [isOnline]);

  useEffect(() => {
    loadTodos();
  }, [loadTodos]);

  useEffect(() => {
    if (isOnline) {
      syncTodos();
    }
  }, [isOnline, syncTodos]);

  return { todos, createTodo, isOnline, syncTodos };
}
```

## Background Sync

### Service Worker Background Sync

```typescript
// In sw.ts
self.addEventListener('sync', (event) => {
  if (event.tag === 'sync-todos') {
    event.waitUntil(syncTodos());
  }
});

async function syncTodos() {
  const db = await getDB();
  const unsynced = await db.getAllFromIndex('todos', 'by-synced', false);

  for (const todo of unsynced) {
    try {
      await fetch('/api/todos', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(todo),
      });

      todo.synced = true;
      await db.put('todos', todo);
    } catch (error) {
      console.error('Background sync failed:', error);
    }
  }
}
```

### Registering Background Sync

```typescript
// In React component
async function createTodoWithSync(text: string) {
  const todo = await addTodo(text);

  if ('serviceWorker' in navigator && 'sync' in window.ServiceWorkerRegistration.prototype) {
    const registration = await navigator.serviceWorker.ready;
    await registration.sync.register('sync-todos');
  } else {
    // Fallback: immediate sync attempt
    await syncTodos();
  }
}
```

## Push Notifications

### VAPID Key Generation

```bash
npx web-push generate-vapid-keys
```

### Service Worker Push Handler

```typescript
// In sw.ts
self.addEventListener('push', (event) => {
  const data = event.data?.json() ?? {
    title: 'Notification',
    body: 'You have a new message',
  };

  event.waitUntil(
    self.registration.showNotification(data.title, {
      body: data.body,
      icon: '/icon-192.png',
      badge: '/badge-72.png',
      tag: data.tag || 'default',
      data: data.url,
    })
  );
});

self.addEventListener('notificationclick', (event) => {
  event.notification.close();

  const url = event.notification.data || '/';
  event.waitUntil(
    clients.openWindow(url)
  );
});
```

### Client-Side Subscription

```typescript
// hooks/usePushNotifications.ts
import { useState, useCallback } from 'react';

const VAPID_PUBLIC_KEY = process.env.NEXT_PUBLIC_VAPID_PUBLIC_KEY!;

function urlBase64ToUint8Array(base64String: string) {
  const padding = '='.repeat((4 - (base64String.length % 4)) % 4);
  const base64 = (base64String + padding).replace(/-/g, '+').replace(/_/g, '/');
  const rawData = window.atob(base64);
  return Uint8Array.from([...rawData].map((char) => char.charCodeAt(0)));
}

export function usePushNotifications() {
  const [isSubscribed, setIsSubscribed] = useState(false);

  const subscribe = useCallback(async () => {
    const registration = await navigator.serviceWorker.ready;

    const subscription = await registration.pushManager.subscribe({
      userVisibleOnly: true,
      applicationServerKey: urlBase64ToUint8Array(VAPID_PUBLIC_KEY),
    });

    // Save subscription to server
    await fetch('/api/push/subscribe', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(subscription),
    });

    setIsSubscribed(true);
  }, []);

  const unsubscribe = useCallback(async () => {
    const registration = await navigator.serviceWorker.ready;
    const subscription = await registration.pushManager.getSubscription();

    if (subscription) {
      await subscription.unsubscribe();
      await fetch('/api/push/unsubscribe', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ endpoint: subscription.endpoint }),
      });
    }

    setIsSubscribed(false);
  }, []);

  return { isSubscribed, subscribe, unsubscribe };
}
```

## Web App Manifest

```json
// public/manifest.json
{
  "name": "My PWA App",
  "short_name": "MyApp",
  "description": "A progressive web application",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#000000",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    },
    {
      "src": "/icon-maskable.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    }
  ]
}
```

## Testing PWA Features

### DevTools Testing

1. **Service Worker**: DevTools > Application > Service Workers
2. **Offline Mode**: Network tab > Toggle offline
3. **Push Events**: Application > Service Workers > Push
4. **Cache Storage**: Application > Cache Storage

### Lighthouse PWA Audit

```bash
npx lighthouse http://localhost:3000 --only-categories=pwa
```

## Resources

- [Serwist Documentation](https://serwist.pages.dev/)
- [Next.js PWA Guide](https://nextjs.org/docs/app/guides/progressive-web-apps)
- [Web Push Protocol](https://web.dev/push-notifications-overview/)
