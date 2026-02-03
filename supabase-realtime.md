# Supabase Realtime Guide

## Overview

Supabase Realtime enables real-time Postgres changes subscriptions, presence tracking, and broadcast channels via WebSocket connections.

## Setup

### Enable Realtime on Tables

```sql
-- Enable via SQL
ALTER PUBLICATION supabase_realtime ADD TABLE messages;
ALTER PUBLICATION supabase_realtime ADD TABLE notifications;

-- Set replica identity for UPDATE/DELETE events
ALTER TABLE messages REPLICA IDENTITY FULL;
```

### Client Configuration

```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js';

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
  {
    realtime: {
      params: {
        eventsPerSecond: 10,
      },
    },
  }
);
```

## Postgres Changes Subscriptions

### Basic Subscription

```typescript
// Subscribe to all changes on a table
const channel = supabase
  .channel('messages-channel')
  .on(
    'postgres_changes',
    {
      event: '*', // INSERT, UPDATE, DELETE, or *
      schema: 'public',
      table: 'messages',
    },
    (payload) => {
      console.log('Change received:', payload);
      // payload.eventType: 'INSERT' | 'UPDATE' | 'DELETE'
      // payload.new: New row data (INSERT/UPDATE)
      // payload.old: Old row data (UPDATE/DELETE)
    }
  )
  .subscribe();

// Cleanup
channel.unsubscribe();
```

### Filtered Subscriptions

```typescript
// Filter by column value
const channel = supabase
  .channel('room-messages')
  .on(
    'postgres_changes',
    {
      event: 'INSERT',
      schema: 'public',
      table: 'messages',
      filter: 'room_id=eq.123',
    },
    (payload) => {
      console.log('New message in room 123:', payload.new);
    }
  )
  .subscribe();

// Multiple filters
const channel = supabase
  .channel('user-notifications')
  .on(
    'postgres_changes',
    {
      event: '*',
      schema: 'public',
      table: 'notifications',
      filter: 'user_id=eq.abc123',
    },
    handleNotification
  )
  .on(
    'postgres_changes',
    {
      event: 'INSERT',
      schema: 'public',
      table: 'messages',
      filter: 'recipient_id=eq.abc123',
    },
    handleMessage
  )
  .subscribe();
```

### React Hook

```typescript
// hooks/useRealtimeMessages.ts
import { useEffect, useState } from 'react';
import { supabase } from '@/lib/supabase';
import { RealtimePostgresChangesPayload } from '@supabase/supabase-js';

interface Message {
  id: string;
  content: string;
  user_id: string;
  room_id: string;
  created_at: string;
}

export function useRealtimeMessages(roomId: string) {
  const [messages, setMessages] = useState<Message[]>([]);

  useEffect(() => {
    // Initial fetch
    supabase
      .from('messages')
      .select('*')
      .eq('room_id', roomId)
      .order('created_at', { ascending: true })
      .then(({ data }) => {
        if (data) setMessages(data);
      });

    // Subscribe to changes
    const channel = supabase
      .channel(`room-${roomId}`)
      .on(
        'postgres_changes',
        {
          event: '*',
          schema: 'public',
          table: 'messages',
          filter: `room_id=eq.${roomId}`,
        },
        (payload: RealtimePostgresChangesPayload<Message>) => {
          if (payload.eventType === 'INSERT') {
            setMessages((prev) => [...prev, payload.new as Message]);
          } else if (payload.eventType === 'UPDATE') {
            setMessages((prev) =>
              prev.map((msg) =>
                msg.id === (payload.new as Message).id
                  ? (payload.new as Message)
                  : msg
              )
            );
          } else if (payload.eventType === 'DELETE') {
            setMessages((prev) =>
              prev.filter((msg) => msg.id !== payload.old.id)
            );
          }
        }
      )
      .subscribe();

    return () => {
      supabase.removeChannel(channel);
    };
  }, [roomId]);

  return messages;
}
```

## Presence Tracking

### User Presence

```typescript
// Track online users in a room
function useRoomPresence(roomId: string, userId: string) {
  const [onlineUsers, setOnlineUsers] = useState<string[]>([]);

  useEffect(() => {
    const channel = supabase.channel(`room-${roomId}-presence`, {
      config: {
        presence: {
          key: userId,
        },
      },
    });

    channel
      .on('presence', { event: 'sync' }, () => {
        const state = channel.presenceState();
        const users = Object.keys(state);
        setOnlineUsers(users);
      })
      .on('presence', { event: 'join' }, ({ key, newPresences }) => {
        console.log('User joined:', key);
      })
      .on('presence', { event: 'leave' }, ({ key, leftPresences }) => {
        console.log('User left:', key);
      })
      .subscribe(async (status) => {
        if (status === 'SUBSCRIBED') {
          await channel.track({
            user_id: userId,
            online_at: new Date().toISOString(),
          });
        }
      });

    return () => {
      channel.untrack();
      supabase.removeChannel(channel);
    };
  }, [roomId, userId]);

  return onlineUsers;
}
```

### Typing Indicators

```typescript
function useTypingIndicator(roomId: string, userId: string) {
  const [typingUsers, setTypingUsers] = useState<string[]>([]);
  const channelRef = useRef<RealtimeChannel | null>(null);

  useEffect(() => {
    const channel = supabase.channel(`room-${roomId}-typing`);

    channel
      .on('presence', { event: 'sync' }, () => {
        const state = channel.presenceState();
        const typing = Object.entries(state)
          .filter(([_, presences]) =>
            (presences as any[]).some((p) => p.typing)
          )
          .map(([userId]) => userId);
        setTypingUsers(typing);
      })
      .subscribe();

    channelRef.current = channel;

    return () => {
      supabase.removeChannel(channel);
    };
  }, [roomId]);

  const setTyping = useCallback(
    async (isTyping: boolean) => {
      await channelRef.current?.track({
        user_id: userId,
        typing: isTyping,
      });
    },
    [userId]
  );

  return { typingUsers, setTyping };
}
```

## Broadcast Channels

### Ephemeral Messages

```typescript
// Broadcasting without persistence
function useBroadcast(channelName: string) {
  const channelRef = useRef<RealtimeChannel | null>(null);

  useEffect(() => {
    const channel = supabase
      .channel(channelName)
      .on('broadcast', { event: 'cursor' }, (payload) => {
        console.log('Cursor update:', payload);
      })
      .on('broadcast', { event: 'reaction' }, (payload) => {
        console.log('Reaction:', payload);
      })
      .subscribe();

    channelRef.current = channel;

    return () => {
      supabase.removeChannel(channel);
    };
  }, [channelName]);

  const broadcast = useCallback(
    (event: string, payload: unknown) => {
      channelRef.current?.send({
        type: 'broadcast',
        event,
        payload,
      });
    },
    []
  );

  return { broadcast };
}

// Usage: Live cursors
function CollaborativeCanvas() {
  const { broadcast } = useBroadcast('canvas-collab');

  const handleMouseMove = (e: MouseEvent) => {
    broadcast('cursor', {
      x: e.clientX,
      y: e.clientY,
      userId: currentUserId,
    });
  };

  return <canvas onMouseMove={handleMouseMove} />;
}
```

## Row Level Security for Realtime

### Policies for Postgres Changes

```sql
-- RLS policies apply to Realtime Postgres Changes
CREATE POLICY "Users can see messages in their rooms"
ON messages FOR SELECT
USING (
  room_id IN (
    SELECT room_id FROM room_members
    WHERE user_id = auth.uid()
  )
);

-- Users will only receive changes for messages they can SELECT
```

### Auth Token Refresh

```typescript
// Refresh auth token for realtime connection
async function refreshRealtimeAuth() {
  const { data: { session } } = await supabase.auth.getSession();

  if (session?.access_token) {
    supabase.realtime.setAuth(session.access_token);
  }
}

// Call on auth state change
supabase.auth.onAuthStateChange((event, session) => {
  if (session?.access_token) {
    supabase.realtime.setAuth(session.access_token);
  }
});
```

## Scaling Considerations

### Rate Limiting

```typescript
// Configure events per second
const supabase = createClient(url, key, {
  realtime: {
    params: {
      eventsPerSecond: 10, // Default is 10
    },
  },
});
```

### Channel Management

```typescript
// Remove unused channels
function cleanupChannels() {
  const channels = supabase.getChannels();
  channels.forEach((channel) => {
    if (shouldRemove(channel)) {
      supabase.removeChannel(channel);
    }
  });
}

// Limit concurrent subscriptions
const MAX_CHANNELS = 10;

function subscribeWithLimit(channelName: string) {
  const channels = supabase.getChannels();

  if (channels.length >= MAX_CHANNELS) {
    // Remove oldest channel
    supabase.removeChannel(channels[0]);
  }

  return supabase.channel(channelName).subscribe();
}
```

### Server-Side Broadcasting

For high-throughput scenarios, use server-side broadcasting:

```typescript
// app/api/broadcast/route.ts
import { createClient } from '@supabase/supabase-js';

const supabaseAdmin = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
);

export async function POST(request: Request) {
  const { channel, event, payload } = await request.json();

  // Broadcast from server with service role
  const response = await supabaseAdmin
    .channel(channel)
    .send({
      type: 'broadcast',
      event,
      payload,
    });

  return Response.json({ success: true });
}
```

## Complete Chat Example

```typescript
// components/ChatRoom.tsx
'use client';

import { useState, useEffect, useRef } from 'react';
import { supabase } from '@/lib/supabase';

interface Message {
  id: string;
  content: string;
  user_id: string;
  user: { name: string; avatar_url: string };
  created_at: string;
}

export function ChatRoom({ roomId }: { roomId: string }) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [newMessage, setNewMessage] = useState('');
  const [onlineUsers, setOnlineUsers] = useState<string[]>([]);
  const messagesEndRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    // Fetch initial messages
    supabase
      .from('messages')
      .select('*, user:users(name, avatar_url)')
      .eq('room_id', roomId)
      .order('created_at')
      .then(({ data }) => data && setMessages(data));

    // Subscribe to new messages
    const messagesChannel = supabase
      .channel(`room-${roomId}-messages`)
      .on(
        'postgres_changes',
        {
          event: 'INSERT',
          schema: 'public',
          table: 'messages',
          filter: `room_id=eq.${roomId}`,
        },
        async (payload) => {
          // Fetch user data for new message
          const { data: user } = await supabase
            .from('users')
            .select('name, avatar_url')
            .eq('id', payload.new.user_id)
            .single();

          setMessages((prev) => [
            ...prev,
            { ...payload.new, user } as Message,
          ]);
        }
      )
      .subscribe();

    // Subscribe to presence
    const presenceChannel = supabase
      .channel(`room-${roomId}-presence`)
      .on('presence', { event: 'sync' }, () => {
        setOnlineUsers(Object.keys(presenceChannel.presenceState()));
      })
      .subscribe(async (status) => {
        if (status === 'SUBSCRIBED') {
          await presenceChannel.track({ user_id: currentUserId });
        }
      });

    return () => {
      supabase.removeChannel(messagesChannel);
      supabase.removeChannel(presenceChannel);
    };
  }, [roomId]);

  const sendMessage = async () => {
    if (!newMessage.trim()) return;

    await supabase.from('messages').insert({
      room_id: roomId,
      content: newMessage,
      user_id: currentUserId,
    });

    setNewMessage('');
  };

  return (
    <div className="flex flex-col h-screen">
      <div className="p-4 border-b">
        <span>{onlineUsers.length} online</span>
      </div>

      <div className="flex-1 overflow-y-auto p-4">
        {messages.map((msg) => (
          <div key={msg.id} className="mb-4">
            <strong>{msg.user.name}</strong>
            <p>{msg.content}</p>
          </div>
        ))}
        <div ref={messagesEndRef} />
      </div>

      <div className="p-4 border-t">
        <input
          value={newMessage}
          onChange={(e) => setNewMessage(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
          placeholder="Type a message..."
          className="w-full p-2 border rounded"
        />
      </div>
    </div>
  );
}
```

## Resources

- [Supabase Realtime Documentation](https://supabase.com/docs/guides/realtime)
- [Postgres Changes](https://supabase.com/docs/guides/realtime/postgres-changes)
- [Presence](https://supabase.com/docs/guides/realtime/presence)
- [Broadcast](https://supabase.com/docs/guides/realtime/broadcast)
