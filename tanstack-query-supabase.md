# TanStack Query + Supabase Integration

## Overview

TanStack Query (React Query v5+) provides powerful data fetching, caching, and synchronization for React apps. Combined with Supabase, it enables optimistic updates, infinite queries, and real-time invalidation.

## Installation

```bash
npm install @tanstack/react-query supabase-js
npm install -D @tanstack/react-query-devtools
```

## Setup

### Query Client Configuration

```typescript
// lib/queryClient.ts
import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 1000, // 5 seconds
      gcTime: 10 * 60 * 1000, // 10 minutes (formerly cacheTime)
      retry: 1,
      refetchOnWindowFocus: true,
    },
    mutations: {
      retry: 1,
    },
  },
});
```

### Provider Setup (Next.js App Router)

```typescript
// app/providers.tsx
'use client';

import { QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { queryClient } from '@/lib/queryClient';

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

### Supabase Client

```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js';
import { Database } from '@/types/database.types';

export const supabase = createClient<Database>(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

## React Query Hooks

### Basic Query Hook

```typescript
// hooks/useBooks.ts
import { useQuery } from '@tanstack/react-query';
import { supabase } from '@/lib/supabase';

interface Book {
  id: string;
  title: string;
  author: string;
  created_at: string;
}

export function useBooks() {
  return useQuery({
    queryKey: ['books'],
    queryFn: async () => {
      const { data, error } = await supabase
        .from('books')
        .select('*')
        .order('created_at', { ascending: false });

      if (error) throw error;
      return data as Book[];
    },
  });
}

// Single item query
export function useBook(id: string) {
  return useQuery({
    queryKey: ['books', id],
    queryFn: async () => {
      const { data, error } = await supabase
        .from('books')
        .select('*')
        .eq('id', id)
        .single();

      if (error) throw error;
      return data as Book;
    },
    enabled: !!id, // Only run if id exists
  });
}
```

### Mutation Hooks

```typescript
// hooks/useBookMutations.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { supabase } from '@/lib/supabase';

interface CreateBookInput {
  title: string;
  author: string;
}

export function useCreateBook() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (input: CreateBookInput) => {
      const { data, error } = await supabase
        .from('books')
        .insert([input])
        .select()
        .single();

      if (error) throw error;
      return data;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['books'] });
    },
  });
}

export function useUpdateBook() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async ({ id, ...updates }: Partial<Book> & { id: string }) => {
      const { data, error } = await supabase
        .from('books')
        .update(updates)
        .eq('id', id)
        .select()
        .single();

      if (error) throw error;
      return data;
    },
    onSuccess: (data) => {
      queryClient.invalidateQueries({ queryKey: ['books'] });
      queryClient.invalidateQueries({ queryKey: ['books', data.id] });
    },
  });
}

export function useDeleteBook() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (id: string) => {
      const { error } = await supabase
        .from('books')
        .delete()
        .eq('id', id);

      if (error) throw error;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['books'] });
    },
  });
}
```

## Optimistic Updates

```typescript
export function useUpdateBookOptimistic() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async ({ id, ...updates }: Partial<Book> & { id: string }) => {
      const { data, error } = await supabase
        .from('books')
        .update(updates)
        .eq('id', id)
        .select()
        .single();

      if (error) throw error;
      return data;
    },

    // Optimistic update
    onMutate: async (newBook) => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ['books'] });

      // Snapshot previous value
      const previousBooks = queryClient.getQueryData<Book[]>(['books']);

      // Optimistically update cache
      queryClient.setQueryData<Book[]>(['books'], (old) =>
        old?.map((book) =>
          book.id === newBook.id ? { ...book, ...newBook } : book
        )
      );

      // Return context for rollback
      return { previousBooks };
    },

    // Rollback on error
    onError: (err, newBook, context) => {
      if (context?.previousBooks) {
        queryClient.setQueryData(['books'], context.previousBooks);
      }
    },

    // Refetch after success or error
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['books'] });
    },
  });
}
```

## Infinite Queries (Pagination)

```typescript
// hooks/useInfiniteBooks.ts
import { useInfiniteQuery } from '@tanstack/react-query';
import { supabase } from '@/lib/supabase';

const PAGE_SIZE = 10;

export function useInfiniteBooks() {
  return useInfiniteQuery({
    queryKey: ['books', 'infinite'],
    queryFn: async ({ pageParam = 0 }) => {
      const from = pageParam * PAGE_SIZE;
      const to = from + PAGE_SIZE - 1;

      const { data, error } = await supabase
        .from('books')
        .select('*')
        .order('created_at', { ascending: false })
        .range(from, to);

      if (error) throw error;
      return data as Book[];
    },
    getNextPageParam: (lastPage, allPages) => {
      // Return undefined if no more pages
      return lastPage.length === PAGE_SIZE ? allPages.length : undefined;
    },
    initialPageParam: 0,
  });
}

// Usage in component
function BookList() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isLoading,
  } = useInfiniteBooks();

  const books = data?.pages.flat() ?? [];

  return (
    <div>
      {books.map((book) => (
        <BookCard key={book.id} book={book} />
      ))}

      {hasNextPage && (
        <button
          onClick={() => fetchNextPage()}
          disabled={isFetchingNextPage}
        >
          {isFetchingNextPage ? 'Loading...' : 'Load More'}
        </button>
      )}
    </div>
  );
}
```

## Real-Time Invalidation

```typescript
// hooks/useRealtimeBooks.ts
import { useEffect } from 'react';
import { useQueryClient } from '@tanstack/react-query';
import { supabase } from '@/lib/supabase';

export function useRealtimeBooks() {
  const queryClient = useQueryClient();

  useEffect(() => {
    const channel = supabase
      .channel('books-changes')
      .on(
        'postgres_changes',
        {
          event: '*',
          schema: 'public',
          table: 'books',
        },
        (payload) => {
          console.log('Change received:', payload);

          // Invalidate queries to refetch
          queryClient.invalidateQueries({ queryKey: ['books'] });

          // Or update cache directly
          if (payload.eventType === 'INSERT') {
            queryClient.setQueryData<Book[]>(['books'], (old) => {
              if (!old) return [payload.new as Book];
              return [payload.new as Book, ...old];
            });
          }

          if (payload.eventType === 'DELETE') {
            queryClient.setQueryData<Book[]>(['books'], (old) => {
              if (!old) return [];
              return old.filter((book) => book.id !== payload.old.id);
            });
          }
        }
      )
      .subscribe();

    return () => {
      supabase.removeChannel(channel);
    };
  }, [queryClient]);
}
```

## Server-Side Prefetching (Next.js)

```typescript
// app/books/page.tsx
import { dehydrate, HydrationBoundary } from '@tanstack/react-query';
import { queryClient } from '@/lib/queryClient';
import { supabase } from '@/lib/supabase';
import BookList from './BookList';

async function prefetchBooks() {
  await queryClient.prefetchQuery({
    queryKey: ['books'],
    queryFn: async () => {
      const { data } = await supabase
        .from('books')
        .select('*')
        .order('created_at', { ascending: false });
      return data;
    },
  });
}

export default async function BooksPage() {
  await prefetchBooks();

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <BookList />
    </HydrationBoundary>
  );
}
```

## Cache Management Patterns

### Query Key Conventions

```typescript
// Consistent key structure
const queryKeys = {
  all: ['books'] as const,
  lists: () => [...queryKeys.all, 'list'] as const,
  list: (filters: BookFilters) => [...queryKeys.lists(), filters] as const,
  details: () => [...queryKeys.all, 'detail'] as const,
  detail: (id: string) => [...queryKeys.details(), id] as const,
};

// Usage
useQuery({
  queryKey: queryKeys.detail(bookId),
  queryFn: () => fetchBook(bookId),
});

// Invalidation
queryClient.invalidateQueries({ queryKey: queryKeys.all }); // All books
queryClient.invalidateQueries({ queryKey: queryKeys.lists() }); // All lists
queryClient.invalidateQueries({ queryKey: queryKeys.detail(id) }); // Specific book
```

### Selective Invalidation

```typescript
// Invalidate all queries starting with 'books'
queryClient.invalidateQueries({ queryKey: ['books'] });

// Invalidate exact match only
queryClient.invalidateQueries({
  queryKey: ['books', 'list', { status: 'published' }],
  exact: true,
});

// Invalidate with predicate
queryClient.invalidateQueries({
  predicate: (query) =>
    query.queryKey[0] === 'books' &&
    (query.queryKey[1] as any)?.author === 'John',
});
```

### Manual Cache Updates

```typescript
// Set data directly
queryClient.setQueryData(['books', id], newBook);

// Update with previous data
queryClient.setQueryData<Book[]>(['books'], (old) => {
  if (!old) return [newBook];
  return old.map((b) => (b.id === newBook.id ? newBook : b));
});

// Remove from cache
queryClient.removeQueries({ queryKey: ['books', id] });
```

## Error Handling

```typescript
function BookList() {
  const { data, error, isError, refetch } = useBooks();

  if (isError) {
    return (
      <div>
        <p>Error: {error.message}</p>
        <button onClick={() => refetch()}>Retry</button>
      </div>
    );
  }

  return <div>{/* render books */}</div>;
}

// Global error handler
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      onError: (error) => {
        toast.error(`Error: ${error.message}`);
      },
    },
    mutations: {
      onError: (error) => {
        toast.error(`Failed: ${error.message}`);
      },
    },
  },
});
```

## Resources

- [TanStack Query Documentation](https://tanstack.com/query/latest)
- [Supabase JavaScript Client](https://supabase.com/docs/reference/javascript)
- [React Query + Supabase Blog](https://supabase.com/blog/react-query-nextjs-app-router-cache-helpers)
