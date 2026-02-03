# Full-Text Search: Meilisearch vs Algolia

## Quick Comparison

| Feature | Meilisearch | Algolia |
|---------|-------------|---------|
| **License** | Open Source (MIT) | Proprietary |
| **Self-Hosted** | Yes (free) | No |
| **Cloud** | Optional | Required |
| **Speed** | <50ms | <50ms |
| **Typo Tolerance** | Built-in | Advanced + AI |
| **Pricing** | Free self-host | Pay per query |

## Meilisearch Implementation

### Installation

```bash
# Docker
docker run -it --rm \
  -p 7700:7700 \
  -v $(pwd)/meili_data:/meili_data \
  getmeili/meilisearch:latest

# JavaScript SDK
npm install meilisearch
```

### Client Setup

```typescript
// lib/meilisearch.ts
import { MeiliSearch } from 'meilisearch';

export const meili = new MeiliSearch({
  host: process.env.MEILISEARCH_HOST || 'http://localhost:7700',
  apiKey: process.env.MEILISEARCH_API_KEY,
});

// Initialize indexes
export async function initializeSearch() {
  const productsIndex = meili.index('products');

  // Configure searchable attributes
  await productsIndex.updateSearchableAttributes([
    'name',
    'description',
    'category',
    'brand',
  ]);

  // Configure filterable attributes
  await productsIndex.updateFilterableAttributes([
    'category',
    'brand',
    'price',
    'inStock',
  ]);

  // Configure sortable attributes
  await productsIndex.updateSortableAttributes(['price', 'createdAt']);

  // Configure ranking rules
  await productsIndex.updateRankingRules([
    'words',
    'typo',
    'proximity',
    'attribute',
    'sort',
    'exactness',
  ]);
}
```

### Indexing Documents

```typescript
// Sync products to search index
export async function indexProducts(products: Product[]) {
  const index = meili.index('products');

  // Meilisearch auto-detects primary key, or specify it
  await index.addDocuments(products, { primaryKey: 'id' });
}

// Update single document
export async function updateProductIndex(product: Product) {
  const index = meili.index('products');
  await index.updateDocuments([product]);
}

// Delete document
export async function removeFromIndex(productId: string) {
  const index = meili.index('products');
  await index.deleteDocument(productId);
}
```

### Search Queries

```typescript
// Basic search
export async function searchProducts(query: string) {
  const index = meili.index('products');

  const results = await index.search(query, {
    limit: 20,
    attributesToHighlight: ['name', 'description'],
    attributesToCrop: ['description'],
    cropLength: 50,
  });

  return results.hits;
}

// Filtered search
export async function searchWithFilters(
  query: string,
  filters: {
    category?: string;
    minPrice?: number;
    maxPrice?: number;
    inStock?: boolean;
  }
) {
  const index = meili.index('products');

  const filterArray: string[] = [];

  if (filters.category) {
    filterArray.push(`category = "${filters.category}"`);
  }
  if (filters.minPrice !== undefined) {
    filterArray.push(`price >= ${filters.minPrice}`);
  }
  if (filters.maxPrice !== undefined) {
    filterArray.push(`price <= ${filters.maxPrice}`);
  }
  if (filters.inStock !== undefined) {
    filterArray.push(`inStock = ${filters.inStock}`);
  }

  return index.search(query, {
    filter: filterArray.length > 0 ? filterArray.join(' AND ') : undefined,
    sort: ['price:asc'],
  });
}

// Faceted search
export async function searchWithFacets(query: string) {
  const index = meili.index('products');

  return index.search(query, {
    facets: ['category', 'brand'],
  });
  // Returns facetDistribution: { category: { "Electronics": 42, ... } }
}
```

### React Integration

```typescript
// hooks/useSearch.ts
import { useState, useEffect, useCallback } from 'react';
import { useDebouncedCallback } from 'use-debounce';
import { meili } from '@/lib/meilisearch';

export function useSearch(indexName: string) {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<any[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [facets, setFacets] = useState<Record<string, Record<string, number>>>({});

  const search = useDebouncedCallback(async (searchQuery: string) => {
    if (!searchQuery.trim()) {
      setResults([]);
      return;
    }

    setIsLoading(true);
    try {
      const response = await meili.index(indexName).search(searchQuery, {
        limit: 20,
        facets: ['category', 'brand'],
      });

      setResults(response.hits);
      setFacets(response.facetDistribution || {});
    } catch (error) {
      console.error('Search error:', error);
    } finally {
      setIsLoading(false);
    }
  }, 300);

  useEffect(() => {
    search(query);
  }, [query, search]);

  return {
    query,
    setQuery,
    results,
    isLoading,
    facets,
  };
}

// Component
function SearchPage() {
  const { query, setQuery, results, isLoading, facets } = useSearch('products');

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search products..."
      />

      <div className="flex">
        {/* Facet filters */}
        <aside>
          <h3>Categories</h3>
          {Object.entries(facets.category || {}).map(([cat, count]) => (
            <label key={cat}>
              <input type="checkbox" /> {cat} ({count})
            </label>
          ))}
        </aside>

        {/* Results */}
        <main>
          {isLoading ? (
            <p>Searching...</p>
          ) : (
            results.map((product) => (
              <ProductCard key={product.id} product={product} />
            ))
          )}
        </main>
      </div>
    </div>
  );
}
```

## Algolia Implementation

### Installation

```bash
npm install algoliasearch react-instantsearch
```

### Client Setup

```typescript
// lib/algolia.ts
import algoliasearch from 'algoliasearch';

export const algoliaClient = algoliasearch(
  process.env.NEXT_PUBLIC_ALGOLIA_APP_ID!,
  process.env.ALGOLIA_ADMIN_API_KEY! // Server-side only
);

export const searchClient = algoliasearch(
  process.env.NEXT_PUBLIC_ALGOLIA_APP_ID!,
  process.env.NEXT_PUBLIC_ALGOLIA_SEARCH_KEY! // Client-side safe
);

export const productsIndex = algoliaClient.initIndex('products');
```

### Indexing

```typescript
export async function indexProducts(products: Product[]) {
  // Algolia requires objectID
  const records = products.map((p) => ({
    ...p,
    objectID: p.id,
  }));

  await productsIndex.saveObjects(records);
}

// Partial update
export async function updateProduct(productId: string, updates: Partial<Product>) {
  await productsIndex.partialUpdateObject({
    objectID: productId,
    ...updates,
  });
}
```

### React InstantSearch

```typescript
// components/AlgoliaSearch.tsx
import {
  InstantSearch,
  SearchBox,
  Hits,
  RefinementList,
  Pagination,
  Highlight,
  Configure,
} from 'react-instantsearch';
import { searchClient } from '@/lib/algolia';

function Hit({ hit }: { hit: any }) {
  return (
    <article>
      <h3>
        <Highlight attribute="name" hit={hit} />
      </h3>
      <p>
        <Highlight attribute="description" hit={hit} />
      </p>
      <span>€{hit.price}</span>
    </article>
  );
}

export function AlgoliaSearchPage() {
  return (
    <InstantSearch
      searchClient={searchClient}
      indexName="products"
      insights={true}
    >
      <Configure hitsPerPage={20} />

      <div className="flex gap-8">
        {/* Filters */}
        <aside className="w-64">
          <h3>Category</h3>
          <RefinementList attribute="category" />

          <h3>Brand</h3>
          <RefinementList attribute="brand" />
        </aside>

        {/* Search Results */}
        <main className="flex-1">
          <SearchBox placeholder="Search products..." />
          <Hits hitComponent={Hit} />
          <Pagination />
        </main>
      </div>
    </InstantSearch>
  );
}
```

## Self-Hosted Meilisearch Setup

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  meilisearch:
    image: getmeili/meilisearch:v1.6
    container_name: meilisearch
    ports:
      - '7700:7700'
    environment:
      - MEILI_MASTER_KEY=${MEILI_MASTER_KEY}
      - MEILI_ENV=production
      - MEILI_NO_ANALYTICS=true
    volumes:
      - meili_data:/meili_data
    restart: unless-stopped

volumes:
  meili_data:
```

### Production Configuration

```typescript
// lib/meilisearch.ts
import { MeiliSearch } from 'meilisearch';

const meili = new MeiliSearch({
  host: process.env.MEILISEARCH_HOST!,
  apiKey: process.env.MEILISEARCH_MASTER_KEY,
});

// Generate search-only API key
export async function createSearchKey() {
  const key = await meili.createKey({
    description: 'Search-only key for frontend',
    actions: ['search'],
    indexes: ['products'],
    expiresAt: null,
  });
  return key.key;
}
```

## Pricing Comparison

### Meilisearch

| Option | Cost |
|--------|------|
| Self-hosted | Free (+ infrastructure) |
| Meilisearch Cloud (Free) | 100K docs, 10K searches/mo |
| Meilisearch Cloud (Pro) | From €35/mo |

### Algolia

| Tier | Included | Cost |
|------|----------|------|
| Free | 10K searches/mo | $0 |
| Standard | 100K searches/mo | $35/mo |
| Premium | Custom | Custom |

## When to Choose

### Choose Meilisearch When:
- Self-hosting is preferred
- Cost is a concern
- Simple, fast search is sufficient
- Data privacy is critical
- Small to medium scale

### Choose Algolia When:
- Need managed service
- Advanced AI features required
- Large-scale enterprise
- Need instant global CDN
- Rich analytics needed

## Sync Pattern with Supabase

```typescript
// Sync database changes to search index
import { supabase } from '@/lib/supabase';
import { meili } from '@/lib/meilisearch';

// Subscribe to changes
supabase
  .channel('products')
  .on(
    'postgres_changes',
    { event: '*', schema: 'public', table: 'products' },
    async (payload) => {
      const index = meili.index('products');

      if (payload.eventType === 'INSERT' || payload.eventType === 'UPDATE') {
        await index.updateDocuments([payload.new]);
      } else if (payload.eventType === 'DELETE') {
        await index.deleteDocument(payload.old.id);
      }
    }
  )
  .subscribe();
```

## Resources

- [Meilisearch Documentation](https://docs.meilisearch.com)
- [Algolia Documentation](https://www.algolia.com/doc/)
- [React InstantSearch](https://www.algolia.com/doc/guides/building-search-ui/what-is-instantsearch/react/)
- [Meilisearch Cloud](https://cloud.meilisearch.com)
