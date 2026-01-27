# Phase 10: Search & Filtering

**Full-Text Search and Advanced Filtering**

---

## Overview

Implement search functionality that helps users find what they need quickly. This includes full-text search, faceted filtering, and search suggestions.

---

## Prerequisites

- [ ] Phase 9 (File Handling) completed
- [ ] Database populated with searchable content
- [ ] Core features functional
- [ ] API layer established

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 4, Section 4.8

**Key Principles:**
- "Search is a feature, not a technology choice"
- "Start with PostgreSQL full-text search, upgrade when needed"
- "Faceted search improves UX significantly"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database search | supabase | - | `npx @supabase/mcp-server` |
| Testing search | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |
| External search | perplexity | - | `npx @anthropic-ai/mcp-server-perplexity` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| PostgreSQL FTS | "full-text search postgres" | 47d0203a7b9d285a |
| Search UX patterns | "search interface patterns" | 8234962172f4a6ef |
| Algolia (if needed) | "Algolia search integration" | algolia_source_id |

---

## Step-by-Step Execution

### Step 1: PostgreSQL Full-Text Search Setup

Create the search infrastructure:

```sql
-- supabase/migrations/xxx_search_setup.sql

-- Add search vector columns to searchable tables
ALTER TABLE public.tasks ADD COLUMN IF NOT EXISTS search_vector tsvector;
ALTER TABLE public.workspaces ADD COLUMN IF NOT EXISTS search_vector tsvector;

-- Create function to generate search vector
CREATE OR REPLACE FUNCTION public.tasks_search_vector_update()
RETURNS TRIGGER AS $$
BEGIN
  NEW.search_vector :=
    setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
    setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE OR REPLACE FUNCTION public.workspaces_search_vector_update()
RETURNS TRIGGER AS $$
BEGIN
  NEW.search_vector :=
    setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A') ||
    setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create triggers to auto-update search vectors
CREATE TRIGGER tasks_search_vector_trigger
  BEFORE INSERT OR UPDATE OF title, description
  ON public.tasks
  FOR EACH ROW
  EXECUTE FUNCTION public.tasks_search_vector_update();

CREATE TRIGGER workspaces_search_vector_trigger
  BEFORE INSERT OR UPDATE OF name, description
  ON public.workspaces
  FOR EACH ROW
  EXECUTE FUNCTION public.workspaces_search_vector_update();

-- Create GIN indexes for fast search
CREATE INDEX IF NOT EXISTS idx_tasks_search ON public.tasks USING GIN(search_vector);
CREATE INDEX IF NOT EXISTS idx_workspaces_search ON public.workspaces USING GIN(search_vector);

-- Update existing rows
UPDATE public.tasks SET search_vector =
  setweight(to_tsvector('english', COALESCE(title, '')), 'A') ||
  setweight(to_tsvector('english', COALESCE(description, '')), 'B');

UPDATE public.workspaces SET search_vector =
  setweight(to_tsvector('english', COALESCE(name, '')), 'A') ||
  setweight(to_tsvector('english', COALESCE(description, '')), 'B');
```

**Verification:**
- [ ] Search vectors added to tables
- [ ] Triggers created
- [ ] Indexes created
- [ ] Existing data indexed

---

### Step 2: Search Service Layer

```typescript
// src/services/search.ts
import { supabase } from '@/lib/supabase'
import { z } from 'zod'

export const searchSchema = z.object({
  query: z.string().min(1).max(200),
  types: z.array(z.enum(['tasks', 'workspaces', 'files'])).optional(),
  workspaceId: z.string().uuid().optional(),
  limit: z.number().min(1).max(100).default(20),
  offset: z.number().min(0).default(0),
})

export type SearchInput = z.infer<typeof searchSchema>

export interface SearchResult {
  id: string
  type: 'task' | 'workspace' | 'file'
  title: string
  description?: string
  highlight?: string
  rank: number
  metadata?: Record<string, unknown>
}

export interface SearchResponse {
  results: SearchResult[]
  total: number
  query: string
  facets?: {
    types: { type: string; count: number }[]
    workspaces?: { id: string; name: string; count: number }[]
  }
}

export class SearchService {
  /**
   * Full-text search across multiple entity types
   */
  static async search(input: SearchInput): Promise<SearchResponse> {
    const validated = searchSchema.parse(input)
    const { query, types, workspaceId, limit, offset } = validated

    // Convert query to tsquery format
    const tsQuery = query
      .trim()
      .split(/\s+/)
      .filter(Boolean)
      .map(term => `${term}:*`)
      .join(' & ')

    const results: SearchResult[] = []
    let total = 0

    // Search tasks
    if (!types || types.includes('tasks')) {
      const { data: tasks, count } = await this.searchTasks(tsQuery, workspaceId, limit, offset)
      results.push(...tasks)
      total += count || 0
    }

    // Search workspaces
    if (!types || types.includes('workspaces')) {
      const { data: workspaces, count } = await this.searchWorkspaces(tsQuery, limit, offset)
      results.push(...workspaces)
      total += count || 0
    }

    // Search files
    if (!types || types.includes('files')) {
      const { data: files, count } = await this.searchFiles(query, workspaceId, limit, offset)
      results.push(...files)
      total += count || 0
    }

    // Sort by rank (relevance)
    results.sort((a, b) => b.rank - a.rank)

    // Get facets
    const facets = await this.getFacets(tsQuery, workspaceId)

    return {
      results: results.slice(0, limit),
      total,
      query,
      facets,
    }
  }

  /**
   * Search tasks using full-text search
   */
  private static async searchTasks(
    tsQuery: string,
    workspaceId?: string,
    limit = 20,
    offset = 0
  ) {
    let query = supabase
      .from('tasks')
      .select(`
        id, title, description, status, priority,
        workspace:workspaces(id, name)
      `, { count: 'exact' })
      .textSearch('search_vector', tsQuery)
      .order('created_at', { ascending: false })
      .range(offset, offset + limit - 1)

    if (workspaceId) {
      query = query.eq('workspace_id', workspaceId)
    }

    const { data, count, error } = await query

    if (error) throw error

    return {
      data: (data || []).map((task, index) => ({
        id: task.id,
        type: 'task' as const,
        title: task.title,
        description: task.description,
        rank: 1 - (index * 0.01), // Simple ranking
        metadata: {
          status: task.status,
          priority: task.priority,
          workspace: task.workspace,
        },
      })),
      count,
    }
  }

  /**
   * Search workspaces using full-text search
   */
  private static async searchWorkspaces(
    tsQuery: string,
    limit = 20,
    offset = 0
  ) {
    const { data, count, error } = await supabase
      .from('workspaces')
      .select('id, name, description, slug', { count: 'exact' })
      .textSearch('search_vector', tsQuery)
      .range(offset, offset + limit - 1)

    if (error) throw error

    return {
      data: (data || []).map((workspace, index) => ({
        id: workspace.id,
        type: 'workspace' as const,
        title: workspace.name,
        description: workspace.description,
        rank: 0.9 - (index * 0.01),
        metadata: { slug: workspace.slug },
      })),
      count,
    }
  }

  /**
   * Search files by filename
   */
  private static async searchFiles(
    query: string,
    workspaceId?: string,
    limit = 20,
    offset = 0
  ) {
    let dbQuery = supabase
      .from('files')
      .select('id, filename, file_size, mime_type, workspace_id', { count: 'exact' })
      .ilike('filename', `%${query}%`)
      .range(offset, offset + limit - 1)

    if (workspaceId) {
      dbQuery = dbQuery.eq('workspace_id', workspaceId)
    }

    const { data, count, error } = await dbQuery

    if (error) throw error

    return {
      data: (data || []).map((file, index) => ({
        id: file.id,
        type: 'file' as const,
        title: file.filename,
        rank: 0.8 - (index * 0.01),
        metadata: {
          size: file.file_size,
          mimeType: file.mime_type,
        },
      })),
      count,
    }
  }

  /**
   * Get search facets for filtering
   */
  private static async getFacets(tsQuery: string, workspaceId?: string) {
    // Count by type
    const [tasksCount, workspacesCount, filesCount] = await Promise.all([
      supabase.from('tasks').select('id', { count: 'exact', head: true })
        .textSearch('search_vector', tsQuery),
      supabase.from('workspaces').select('id', { count: 'exact', head: true })
        .textSearch('search_vector', tsQuery),
      supabase.from('files').select('id', { count: 'exact', head: true }),
    ])

    return {
      types: [
        { type: 'tasks', count: tasksCount.count || 0 },
        { type: 'workspaces', count: workspacesCount.count || 0 },
        { type: 'files', count: filesCount.count || 0 },
      ],
    }
  }

  /**
   * Get search suggestions based on partial input
   */
  static async getSuggestions(
    query: string,
    workspaceId?: string,
    limit = 5
  ): Promise<string[]> {
    if (query.length < 2) return []

    // Get task titles that match
    let dbQuery = supabase
      .from('tasks')
      .select('title')
      .ilike('title', `%${query}%`)
      .limit(limit)

    if (workspaceId) {
      dbQuery = dbQuery.eq('workspace_id', workspaceId)
    }

    const { data } = await dbQuery

    return [...new Set((data || []).map(t => t.title))]
  }
}
```

**Verification:**
- [ ] Search service created
- [ ] Full-text search working
- [ ] Facets returned
- [ ] Suggestions working

---

### Step 3: Search Hooks

```typescript
// src/hooks/use-search.ts
import { useQuery, useQueryClient } from '@tanstack/react-query'
import { useState, useMemo, useCallback } from 'react'
import { useDebounce } from '@/hooks/use-debounce'
import { SearchService, type SearchInput } from '@/services/search'

export const searchKeys = {
  all: ['search'] as const,
  results: (query: string, filters?: object) => [...searchKeys.all, 'results', query, filters] as const,
  suggestions: (query: string) => [...searchKeys.all, 'suggestions', query] as const,
}

export function useSearch(options?: Partial<SearchInput>) {
  const [query, setQuery] = useState('')
  const debouncedQuery = useDebounce(query, 300)

  const searchQuery = useQuery({
    queryKey: searchKeys.results(debouncedQuery, options),
    queryFn: () => SearchService.search({
      query: debouncedQuery,
      ...options,
    }),
    enabled: debouncedQuery.length >= 2,
    staleTime: 1000 * 60, // 1 minute
  })

  return {
    query,
    setQuery,
    ...searchQuery,
  }
}

export function useSearchSuggestions(query: string, workspaceId?: string) {
  const debouncedQuery = useDebounce(query, 150)

  return useQuery({
    queryKey: searchKeys.suggestions(debouncedQuery),
    queryFn: () => SearchService.getSuggestions(debouncedQuery, workspaceId),
    enabled: debouncedQuery.length >= 2,
    staleTime: 1000 * 30, // 30 seconds
  })
}

export function useSearchFilters() {
  const [filters, setFilters] = useState<{
    types?: ('tasks' | 'workspaces' | 'files')[]
    workspaceId?: string
  }>({})

  const toggleType = useCallback((type: 'tasks' | 'workspaces' | 'files') => {
    setFilters(prev => {
      const current = prev.types || []
      const exists = current.includes(type)
      return {
        ...prev,
        types: exists
          ? current.filter(t => t !== type)
          : [...current, type],
      }
    })
  }, [])

  const setWorkspace = useCallback((workspaceId?: string) => {
    setFilters(prev => ({ ...prev, workspaceId }))
  }, [])

  const clearFilters = useCallback(() => {
    setFilters({})
  }, [])

  return {
    filters,
    toggleType,
    setWorkspace,
    clearFilters,
  }
}
```

---

### Step 4: Search UI Components

```typescript
// src/components/features/search/search-command.tsx
'use client'

import { useState, useEffect, useCallback } from 'react'
import { useRouter } from 'next/navigation'
import {
  CommandDialog,
  CommandEmpty,
  CommandGroup,
  CommandInput,
  CommandItem,
  CommandList,
  CommandSeparator,
} from '@/components/ui/command'
import { Badge } from '@/components/ui/badge'
import { useSearch, useSearchSuggestions } from '@/hooks/use-search'
import { FileText, Folder, CheckSquare, Search } from 'lucide-react'

const typeIcons = {
  task: CheckSquare,
  workspace: Folder,
  file: FileText,
}

export function SearchCommand() {
  const [open, setOpen] = useState(false)
  const router = useRouter()
  const { query, setQuery, data, isLoading } = useSearch()
  const { data: suggestions } = useSearchSuggestions(query)

  // Keyboard shortcut to open
  useEffect(() => {
    const down = (e: KeyboardEvent) => {
      if (e.key === 'k' && (e.metaKey || e.ctrlKey)) {
        e.preventDefault()
        setOpen(open => !open)
      }
    }
    document.addEventListener('keydown', down)
    return () => document.removeEventListener('keydown', down)
  }, [])

  const handleSelect = useCallback((result: { type: string; id: string }) => {
    setOpen(false)
    switch (result.type) {
      case 'task':
        router.push(`/tasks/${result.id}`)
        break
      case 'workspace':
        router.push(`/workspaces/${result.id}`)
        break
      case 'file':
        router.push(`/files/${result.id}`)
        break
    }
  }, [router])

  return (
    <>
      <button
        onClick={() => setOpen(true)}
        className="flex items-center gap-2 px-3 py-2 text-sm text-muted-foreground border rounded-md hover:bg-accent"
      >
        <Search className="h-4 w-4" />
        <span>Search...</span>
        <kbd className="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground">
          <span className="text-xs">⌘</span>K
        </kbd>
      </button>

      <CommandDialog open={open} onOpenChange={setOpen}>
        <CommandInput
          placeholder="Search tasks, workspaces, files..."
          value={query}
          onValueChange={setQuery}
        />
        <CommandList>
          {isLoading && (
            <div className="py-6 text-center text-sm text-muted-foreground">
              Searching...
            </div>
          )}

          {!isLoading && query.length >= 2 && !data?.results.length && (
            <CommandEmpty>No results found.</CommandEmpty>
          )}

          {suggestions && suggestions.length > 0 && query.length >= 2 && (
            <CommandGroup heading="Suggestions">
              {suggestions.map((suggestion) => (
                <CommandItem
                  key={suggestion}
                  onSelect={() => setQuery(suggestion)}
                >
                  <Search className="mr-2 h-4 w-4" />
                  {suggestion}
                </CommandItem>
              ))}
            </CommandGroup>
          )}

          {data?.results && data.results.length > 0 && (
            <>
              <CommandSeparator />
              <CommandGroup heading={`Results (${data.total})`}>
                {data.results.map((result) => {
                  const Icon = typeIcons[result.type]
                  return (
                    <CommandItem
                      key={`${result.type}-${result.id}`}
                      onSelect={() => handleSelect(result)}
                      className="flex items-center gap-2"
                    >
                      <Icon className="h-4 w-4 text-muted-foreground" />
                      <div className="flex-1 overflow-hidden">
                        <p className="truncate font-medium">{result.title}</p>
                        {result.description && (
                          <p className="truncate text-sm text-muted-foreground">
                            {result.description}
                          </p>
                        )}
                      </div>
                      <Badge variant="outline" className="ml-auto">
                        {result.type}
                      </Badge>
                    </CommandItem>
                  )
                })}
              </CommandGroup>
            </>
          )}
        </CommandList>
      </CommandDialog>
    </>
  )
}
```

```typescript
// src/components/features/search/search-page.tsx
'use client'

import { useState } from 'react'
import { Input } from '@/components/ui/input'
import { Button } from '@/components/ui/button'
import { Badge } from '@/components/ui/badge'
import { Card, CardContent } from '@/components/ui/card'
import { Checkbox } from '@/components/ui/checkbox'
import { useSearch, useSearchFilters } from '@/hooks/use-search'
import { LoadingSpinner } from '@/components/ui/loading-spinner'
import { Search, FileText, Folder, CheckSquare, X } from 'lucide-react'
import Link from 'next/link'

const typeConfig = {
  task: { icon: CheckSquare, color: 'bg-blue-100 text-blue-800', href: '/tasks' },
  workspace: { icon: Folder, color: 'bg-green-100 text-green-800', href: '/workspaces' },
  file: { icon: FileText, color: 'bg-purple-100 text-purple-800', href: '/files' },
}

export function SearchPage() {
  const { filters, toggleType, clearFilters } = useSearchFilters()
  const { query, setQuery, data, isLoading, error } = useSearch(filters)

  return (
    <div className="container max-w-4xl py-8">
      <h1 className="text-2xl font-bold mb-6">Search</h1>

      {/* Search Input */}
      <div className="relative mb-6">
        <Search className="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-muted-foreground" />
        <Input
          placeholder="Search everything..."
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          className="pl-10"
        />
      </div>

      {/* Filters */}
      <div className="flex items-center gap-4 mb-6">
        <span className="text-sm font-medium">Filter by:</span>
        {(['tasks', 'workspaces', 'files'] as const).map((type) => (
          <label key={type} className="flex items-center gap-2 cursor-pointer">
            <Checkbox
              checked={!filters.types || filters.types.includes(type)}
              onCheckedChange={() => toggleType(type)}
            />
            <span className="text-sm capitalize">{type}</span>
          </label>
        ))}
        {filters.types && filters.types.length > 0 && (
          <Button variant="ghost" size="sm" onClick={clearFilters}>
            <X className="h-4 w-4 mr-1" />
            Clear
          </Button>
        )}
      </div>

      {/* Facets */}
      {data?.facets && (
        <div className="flex gap-2 mb-6">
          {data.facets.types.map(({ type, count }) => (
            <Badge key={type} variant="secondary">
              {type}: {count}
            </Badge>
          ))}
        </div>
      )}

      {/* Results */}
      {isLoading && (
        <div className="flex justify-center py-8">
          <LoadingSpinner />
        </div>
      )}

      {error && (
        <div className="text-center py-8 text-destructive">
          Failed to search. Please try again.
        </div>
      )}

      {data?.results && data.results.length > 0 && (
        <div className="space-y-3">
          <p className="text-sm text-muted-foreground">
            Found {data.total} results for "{data.query}"
          </p>
          {data.results.map((result) => {
            const config = typeConfig[result.type]
            const Icon = config.icon
            return (
              <Link key={`${result.type}-${result.id}`} href={`${config.href}/${result.id}`}>
                <Card className="hover:bg-accent transition-colors">
                  <CardContent className="flex items-center gap-4 py-4">
                    <div className={`p-2 rounded ${config.color}`}>
                      <Icon className="h-4 w-4" />
                    </div>
                    <div className="flex-1 min-w-0">
                      <p className="font-medium truncate">{result.title}</p>
                      {result.description && (
                        <p className="text-sm text-muted-foreground truncate">
                          {result.description}
                        </p>
                      )}
                    </div>
                    <Badge variant="outline">{result.type}</Badge>
                  </CardContent>
                </Card>
              </Link>
            )
          })}
        </div>
      )}

      {data?.results && data.results.length === 0 && query.length >= 2 && (
        <div className="text-center py-8">
          <p className="text-muted-foreground">No results found for "{query}"</p>
          <p className="text-sm text-muted-foreground mt-2">
            Try different keywords or remove some filters
          </p>
        </div>
      )}
    </div>
  )
}
```

**Verification:**
- [ ] Search command (⌘K) working
- [ ] Search page functional
- [ ] Filters working
- [ ] Results linking to correct pages

---

### Step 5: Advanced Filtering Components

```typescript
// src/components/features/search/filter-builder.tsx
'use client'

import { useState, useCallback } from 'react'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select'
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from '@/components/ui/popover'
import { Calendar } from '@/components/ui/calendar'
import { Badge } from '@/components/ui/badge'
import { Filter, X, Plus, CalendarIcon } from 'lucide-react'
import { format } from 'date-fns'

interface FilterCondition {
  id: string
  field: string
  operator: string
  value: string | Date
}

interface FilterBuilderProps {
  fields: { value: string; label: string; type: 'text' | 'select' | 'date' }[]
  options?: Record<string, { value: string; label: string }[]>
  onFilterChange: (filters: FilterCondition[]) => void
}

const operators = {
  text: [
    { value: 'contains', label: 'Contains' },
    { value: 'equals', label: 'Equals' },
    { value: 'starts_with', label: 'Starts with' },
    { value: 'ends_with', label: 'Ends with' },
  ],
  select: [
    { value: 'equals', label: 'Is' },
    { value: 'not_equals', label: 'Is not' },
  ],
  date: [
    { value: 'equals', label: 'Is' },
    { value: 'before', label: 'Before' },
    { value: 'after', label: 'After' },
  ],
}

export function FilterBuilder({ fields, options = {}, onFilterChange }: FilterBuilderProps) {
  const [filters, setFilters] = useState<FilterCondition[]>([])
  const [isOpen, setIsOpen] = useState(false)

  const addFilter = useCallback(() => {
    const newFilter: FilterCondition = {
      id: crypto.randomUUID(),
      field: fields[0].value,
      operator: 'contains',
      value: '',
    }
    const updated = [...filters, newFilter]
    setFilters(updated)
    onFilterChange(updated)
  }, [filters, fields, onFilterChange])

  const removeFilter = useCallback((id: string) => {
    const updated = filters.filter(f => f.id !== id)
    setFilters(updated)
    onFilterChange(updated)
  }, [filters, onFilterChange])

  const updateFilter = useCallback((id: string, updates: Partial<FilterCondition>) => {
    const updated = filters.map(f => f.id === id ? { ...f, ...updates } : f)
    setFilters(updated)
    onFilterChange(updated)
  }, [filters, onFilterChange])

  const getFieldType = (fieldValue: string) => {
    return fields.find(f => f.value === fieldValue)?.type || 'text'
  }

  return (
    <Popover open={isOpen} onOpenChange={setIsOpen}>
      <PopoverTrigger asChild>
        <Button variant="outline" size="sm">
          <Filter className="h-4 w-4 mr-2" />
          Filters
          {filters.length > 0 && (
            <Badge variant="secondary" className="ml-2">
              {filters.length}
            </Badge>
          )}
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-96" align="start">
        <div className="space-y-4">
          <div className="flex items-center justify-between">
            <h4 className="font-medium">Filters</h4>
            <Button variant="ghost" size="sm" onClick={addFilter}>
              <Plus className="h-4 w-4 mr-1" />
              Add filter
            </Button>
          </div>

          {filters.length === 0 && (
            <p className="text-sm text-muted-foreground text-center py-4">
              No filters applied
            </p>
          )}

          {filters.map((filter) => {
            const fieldType = getFieldType(filter.field)
            return (
              <div key={filter.id} className="flex items-center gap-2">
                <Select
                  value={filter.field}
                  onValueChange={(value) => updateFilter(filter.id, { field: value })}
                >
                  <SelectTrigger className="w-28">
                    <SelectValue />
                  </SelectTrigger>
                  <SelectContent>
                    {fields.map((field) => (
                      <SelectItem key={field.value} value={field.value}>
                        {field.label}
                      </SelectItem>
                    ))}
                  </SelectContent>
                </Select>

                <Select
                  value={filter.operator}
                  onValueChange={(value) => updateFilter(filter.id, { operator: value })}
                >
                  <SelectTrigger className="w-24">
                    <SelectValue />
                  </SelectTrigger>
                  <SelectContent>
                    {operators[fieldType].map((op) => (
                      <SelectItem key={op.value} value={op.value}>
                        {op.label}
                      </SelectItem>
                    ))}
                  </SelectContent>
                </Select>

                {fieldType === 'text' && (
                  <Input
                    value={filter.value as string}
                    onChange={(e) => updateFilter(filter.id, { value: e.target.value })}
                    className="flex-1"
                    placeholder="Value"
                  />
                )}

                {fieldType === 'select' && options[filter.field] && (
                  <Select
                    value={filter.value as string}
                    onValueChange={(value) => updateFilter(filter.id, { value })}
                  >
                    <SelectTrigger className="flex-1">
                      <SelectValue placeholder="Select..." />
                    </SelectTrigger>
                    <SelectContent>
                      {options[filter.field].map((opt) => (
                        <SelectItem key={opt.value} value={opt.value}>
                          {opt.label}
                        </SelectItem>
                      ))}
                    </SelectContent>
                  </Select>
                )}

                {fieldType === 'date' && (
                  <Popover>
                    <PopoverTrigger asChild>
                      <Button variant="outline" className="flex-1 justify-start">
                        <CalendarIcon className="mr-2 h-4 w-4" />
                        {filter.value instanceof Date
                          ? format(filter.value, 'PP')
                          : 'Pick date'}
                      </Button>
                    </PopoverTrigger>
                    <PopoverContent className="w-auto p-0">
                      <Calendar
                        mode="single"
                        selected={filter.value instanceof Date ? filter.value : undefined}
                        onSelect={(date) => date && updateFilter(filter.id, { value: date })}
                      />
                    </PopoverContent>
                  </Popover>
                )}

                <Button
                  variant="ghost"
                  size="icon"
                  onClick={() => removeFilter(filter.id)}
                >
                  <X className="h-4 w-4" />
                </Button>
              </div>
            )
          })}

          {filters.length > 0 && (
            <Button
              variant="ghost"
              size="sm"
              className="w-full"
              onClick={() => {
                setFilters([])
                onFilterChange([])
              }}
            >
              Clear all filters
            </Button>
          )}
        </div>
      </PopoverContent>
    </Popover>
  )
}
```

**Verification:**
- [ ] Filter builder UI working
- [ ] Multiple filter types supported
- [ ] Filters apply correctly

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Full-text search functional
- [ ] Search suggestions working
- [ ] Faceted filtering implemented
- [ ] ⌘K command palette working
- [ ] Performance acceptable (< 200ms search)

### Automated Checks

```bash
# Test search functionality
npm run test -- --grep "search"

# Check search indexes
psql -c "SELECT indexname FROM pg_indexes WHERE indexname LIKE '%search%';"
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Slow search | Missing GIN index | Add `CREATE INDEX USING GIN(search_vector)` |
| No results | Outdated search vector | Re-run trigger to update vectors |
| Partial matches fail | Missing `:*` suffix | Use `term:*` format in tsquery |
| Ranking wrong | Simple ranking logic | Implement `ts_rank()` in query |

---

## Upgrading to External Search

When PostgreSQL FTS isn't sufficient:

```typescript
// For Algolia integration
// npm install algoliasearch
import algoliasearch from 'algoliasearch'

const client = algoliasearch('APP_ID', 'API_KEY')
const index = client.initIndex('tasks')

// Sync data on insert/update
export async function syncToAlgolia(task: Task) {
  await index.saveObject({
    objectID: task.id,
    ...task,
  })
}

// Search
export async function searchAlgolia(query: string) {
  const { hits } = await index.search(query, {
    hitsPerPage: 20,
    attributesToRetrieve: ['title', 'description'],
  })
  return hits
}
```

---

## Files Created/Modified

- `supabase/migrations/xxx_search_setup.sql` - Search infrastructure
- `src/services/search.ts` - Search service layer
- `src/hooks/use-search.ts` - React Query hooks
- `src/components/features/search/search-command.tsx` - Command palette
- `src/components/features/search/search-page.tsx` - Full search page
- `src/components/features/search/filter-builder.tsx` - Advanced filters

---

## Next Phase

→ [Phase 11: Payments](./phase-11-payments.md)

---

*Phase 10 makes your SaaS searchable and filterable.*
