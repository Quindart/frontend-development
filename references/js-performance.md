# JavaScript Performance Optimization

Low-level JavaScript performance patterns for efficient runtime execution.

---

## Batch DOM Changes

Group style changes via CSS classes or `cssText` to minimize reflows:

```tsx
// BAD - Multiple reflows (each style change triggers layout)
element.style.width = '100px';
element.style.height = '100px';
element.style.margin = '10px';
element.style.padding = '5px';

// GOOD - Single reflow with cssText
element.style.cssText = 'width: 100px; height: 100px; margin: 10px; padding: 5px;';

// BETTER - Use CSS classes (recommended for React)
element.classList.add('card-expanded');

// BEST - React with Tailwind (no direct DOM manipulation)
export const Card: React.FC<{ isExpanded: boolean }> = ({ isExpanded }) => (
  <div
    className={cn(
      'transition-all',
      isExpanded ? 'w-full h-64 m-4 p-6' : 'w-48 h-32 m-2 p-3'
    )}
  />
);
```

**When to Apply:**
- Animations or transitions affecting multiple properties
- Dynamic styling based on user interaction
- Batch updates in vanilla JS integrations

---

## Index Maps for O(1) Lookups

Convert arrays to Maps for repeated search operations:

```tsx
interface User {
  id: string;
  name: string;
  email: string;
}

// BAD - O(n) lookup every time
const users: User[] = [...];
const findUser = (id: string) => users.find((u) => u.id === id);

// Called multiple times = O(n * m) total
selectedIds.forEach((id) => {
  const user = findUser(id); // O(n) each time
});

// GOOD - O(1) lookup with index Map
const userIndex = useMemo(() => {
  return new Map(users.map((user) => [user.id, user]));
}, [users]);

const findUser = (id: string) => userIndex.get(id);

// Called multiple times = O(m) total
selectedIds.forEach((id) => {
  const user = findUser(id); // O(1) each time
});
```

**When to Apply:**
- Looking up items by ID repeatedly
- Processing selections against a dataset
- Joining data from multiple sources

---

## Loop Caching

Cache property access (e.g., `arr.length`, nested objects) outside loops:

```tsx
interface Order {
  items: Array<{
    product: {
      pricing: {
        basePrice: number;
        discount: number;
      };
    };
    quantity: number;
  }>;
}

// BAD - Property access in every iteration
function calculateTotal(order: Order): number {
  let total = 0;
  for (let i = 0; i < order.items.length; i++) {
    // Nested access computed each iteration
    total += order.items[i].product.pricing.basePrice * order.items[i].quantity;
  }
  return total;
}

// GOOD - Cache length and use destructuring
function calculateTotal(order: Order): number {
  const { items } = order;
  const len = items.length;
  let total = 0;

  for (let i = 0; i < len; i++) {
    const { product, quantity } = items[i];
    const { basePrice } = product.pricing;
    total += basePrice * quantity;
  }
  return total;
}

// BEST - Functional approach with reduce (cleaner, comparable performance)
function calculateTotal(order: Order): number {
  return order.items.reduce((total, { product, quantity }) => {
    return total + product.pricing.basePrice * quantity;
  }, 0);
}
```

**When to Apply:**
- Processing large arrays (1000+ items)
- Hot paths called frequently
- Deeply nested object access in loops

---

## Function Result Caching

Use module-level Maps to cache expensive function results (memoization):

```tsx
// Module-level cache for expensive computations
const fibCache = new Map<number, number>();

function fibonacci(n: number): number {
  if (n <= 1) return n;

  const cached = fibCache.get(n);
  if (cached !== undefined) return cached;

  const result = fibonacci(n - 1) + fibonacci(n - 2);
  fibCache.set(n, result);
  return result;
}

// Generic memoization utility
function memoize<TArgs extends unknown[], TResult>(
  fn: (...args: TArgs) => TResult,
  keyFn: (...args: TArgs) => string = (...args) => JSON.stringify(args)
): (...args: TArgs) => TResult {
  const cache = new Map<string, TResult>();

  return (...args: TArgs): TResult => {
    const key = keyFn(...args);
    if (cache.has(key)) {
      return cache.get(key)!;
    }
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}

// Usage
const expensiveCalculation = memoize((x: number, y: number) => {
  // Simulate expensive computation
  return Math.pow(x, y) * Math.random();
});
```

**React Hook Integration:**

```tsx
// For React components, use useMemo for render-scoped caching
export const ExpensiveComponent: React.FC<{ data: number[] }> = ({ data }) => {
  const processedData = useMemo(() => {
    return data.map((n) => fibonacci(n));
  }, [data]);

  return <div>{processedData.join(', ')}</div>;
};
```

---

## Storage API Caching

Cache synchronous reads from `localStorage` or cookies in memory:

```tsx
// BAD - Reading from localStorage on every access
function getUserPreference(key: string): string | null {
  return localStorage.getItem(`pref_${key}`);
}

// Called in render = blocking I/O each time
const theme = getUserPreference('theme');
const language = getUserPreference('language');

// GOOD - In-memory cache with lazy loading
class PreferenceCache {
  private cache = new Map<string, string | null>();
  private loaded = false;

  private loadAll(): void {
    if (this.loaded) return;

    // Single read to get all preferences
    for (let i = 0; i < localStorage.length; i++) {
      const key = localStorage.key(i);
      if (key?.startsWith('pref_')) {
        this.cache.set(key, localStorage.getItem(key));
      }
    }
    this.loaded = true;
  }

  get(key: string): string | null {
    this.loadAll();
    const fullKey = `pref_${key}`;
    return this.cache.get(fullKey) ?? null;
  }

  set(key: string, value: string): void {
    const fullKey = `pref_${key}`;
    this.cache.set(fullKey, value);
    localStorage.setItem(fullKey, value);
  }
}

export const preferences = new PreferenceCache();

// Usage - reads from memory after first load
const theme = preferences.get('theme');
const language = preferences.get('language');
```

**React Hook Pattern:**

```tsx
const usePreference = (key: string, defaultValue: string): string => {
  const [value] = useState(() => {
    return preferences.get(key) ?? defaultValue;
  });
  return value;
};
```

---

## Combine Iterations

Merge multiple `filter` and `map` operations into a single loop:

```tsx
interface Product {
  id: string;
  name: string;
  price: number;
  inStock: boolean;
  category: string;
}

// BAD - Multiple iterations (3 passes through array)
const result = products
  .filter((p) => p.inStock)           // Pass 1
  .filter((p) => p.price > 10)        // Pass 2
  .map((p) => ({ id: p.id, name: p.name }));  // Pass 3

// GOOD - Single iteration with reduce
const result = products.reduce<Array<{ id: string; name: string }>>(
  (acc, product) => {
    if (product.inStock && product.price > 10) {
      acc.push({ id: product.id, name: product.name });
    }
    return acc;
  },
  []
);

// GOOD - Single iteration with flatMap (cleaner syntax)
const result = products.flatMap((product) =>
  product.inStock && product.price > 10
    ? [{ id: product.id, name: product.name }]
    : []
);

// For React - combine in useMemo
const availableProducts = useMemo(() => {
  return products.reduce<Array<{ id: string; name: string }>>(
    (acc, product) => {
      if (product.inStock && product.price > 10) {
        acc.push({ id: product.id, name: product.name });
      }
      return acc;
    },
    []
  );
}, [products]);
```

**When to Apply:**
- Multiple chained array methods
- Large datasets (1000+ items)
- Hot render paths

---

## Array Comparison Optimization

Check array lengths before performing expensive deep comparisons:

```tsx
// BAD - Always performs full comparison
function arraysEqual<T>(a: T[], b: T[]): boolean {
  return JSON.stringify(a) === JSON.stringify(b);
}

// GOOD - Early exit on length mismatch
function arraysEqual<T>(a: T[], b: T[]): boolean {
  // O(1) length check first
  if (a.length !== b.length) return false;

  // Only then do O(n) comparison
  return a.every((item, index) => item === b[index]);
}

// BETTER - Multiple early exits
function arraysDeepEqual<T>(a: T[], b: T[]): boolean {
  // Same reference = equal
  if (a === b) return true;

  // Length mismatch = not equal
  if (a.length !== b.length) return false;

  // Empty arrays = equal
  if (a.length === 0) return true;

  // Full comparison only when needed
  return a.every((item, index) => {
    const other = b[index];
    if (typeof item === 'object' && item !== null) {
      return JSON.stringify(item) === JSON.stringify(other);
    }
    return item === other;
  });
}

// React usage - for memo comparison
const MemoizedList = memo(
  ({ items }: { items: Item[] }) => <List items={items} />,
  (prev, next) => {
    if (prev.items === next.items) return true;
    if (prev.items.length !== next.items.length) return false;
    return prev.items.every((item, i) => item.id === next.items[i].id);
  }
);
```

---

## Hoist RegExp

Create Regular Expressions outside render cycle or memoize them:

```tsx
// BAD - RegExp created on every render
export const EmailValidator: React.FC<{ value: string }> = ({ value }) => {
  // New RegExp object created each render
  const isValid = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
  return <span>{isValid ? 'Valid' : 'Invalid'}</span>;
};

// GOOD - Hoisted to module level for static patterns
const EMAIL_REGEX = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
const PHONE_REGEX = /^\+?[\d\s-]{10,}$/;
const URL_REGEX = /^https?:\/\/[^\s/$.?#].[^\s]*$/;

export const EmailValidator: React.FC<{ value: string }> = ({ value }) => {
  const isValid = EMAIL_REGEX.test(value);
  return <span>{isValid ? 'Valid' : 'Invalid'}</span>;
};

// For dynamic patterns - useMemo
export const PatternMatcher: React.FC<{
  pattern: string;
  text: string;
}> = ({ pattern, text }) => {
  const regex = useMemo(() => {
    try {
      return new RegExp(pattern, 'gi');
    } catch {
      return null;
    }
  }, [pattern]);

  const matches = useMemo(() => {
    if (!regex) return [];
    return text.match(regex) ?? [];
  }, [regex, text]);

  return (
    <div>
      Found {matches.length} matches
    </div>
  );
};
```

---

## Set/Map for Membership Checks

Use `Set` or `Map` instead of `Array.includes` for O(1) lookups:

```tsx
// BAD - O(n) lookup with Array.includes
const selectedIds = ['id1', 'id2', 'id3', ...]; // Could be hundreds

function isSelected(id: string): boolean {
  return selectedIds.includes(id); // O(n)
}

// Rendering 1000 items = 1000 * n operations
items.map((item) => (
  <Item key={item.id} selected={isSelected(item.id)} />
));

// GOOD - O(1) lookup with Set
const selectedIdSet = useMemo(
  () => new Set(selectedIds),
  [selectedIds]
);

function isSelected(id: string): boolean {
  return selectedIdSet.has(id); // O(1)
}

// Rendering 1000 items = 1000 operations (constant per item)
items.map((item) => (
  <Item key={item.id} selected={selectedIdSet.has(item.id)} />
));

// For key-value lookups - use Map
interface Permission {
  canRead: boolean;
  canWrite: boolean;
}

// BAD
const permissions: Array<{ userId: string; permission: Permission }> = [...];
const getUserPermission = (id: string) =>
  permissions.find((p) => p.userId === id)?.permission;

// GOOD
const permissionMap = useMemo(
  () => new Map(permissions.map((p) => [p.userId, p.permission])),
  [permissions]
);
const getUserPermission = (id: string) => permissionMap.get(id);
```

---

## Immutable Sorting

Use `toSorted()` instead of `sort()` to avoid mutating original array:

```tsx
// BAD - Mutates original array
const sortedUsers = users.sort((a, b) => a.name.localeCompare(b.name));
// users array is now also sorted (unintended side effect)

// GOOD - Creates new sorted array (ES2023+)
const sortedUsers = users.toSorted((a, b) => a.name.localeCompare(b.name));
// users array unchanged

// Other immutable array methods (ES2023+)
const reversedItems = items.toReversed();
const withoutThird = items.toSpliced(2, 1);
const withReplacement = items.with(0, newFirstItem);

// Polyfill pattern for older environments
const sortedUsers = [...users].sort((a, b) => a.name.localeCompare(b.name));
const reversedItems = [...items].reverse();
const withoutThird = [...items.slice(0, 2), ...items.slice(3)];

// React pattern - always create new references for state
export const SortableList: React.FC<{ initialItems: Item[] }> = ({
  initialItems,
}) => {
  const [items, setItems] = useState(initialItems);
  const [sortOrder, setSortOrder] = useState<'asc' | 'desc'>('asc');

  const sortedItems = useMemo(() => {
    return items.toSorted((a, b) => {
      const comparison = a.name.localeCompare(b.name);
      return sortOrder === 'asc' ? comparison : -comparison;
    });
  }, [items, sortOrder]);

  return (
    <div>
      <button onClick={() => setSortOrder((o) => (o === 'asc' ? 'desc' : 'asc'))}>
        Toggle Sort
      </button>
      {sortedItems.map((item) => (
        <div key={item.id}>{item.name}</div>
      ))}
    </div>
  );
};
```

**Immutable Array Methods (ES2023+):**
- `toSorted()` - Returns new sorted array
- `toReversed()` - Returns new reversed array
- `toSpliced()` - Returns new array with splice applied
- `with(index, value)` - Returns new array with element replaced

---

## Performance Optimization Checklist

### DOM & Rendering
- [ ] Batch DOM style changes via CSS classes or `cssText`
- [ ] Use React's `cn()` utility for conditional classes
- [ ] Avoid inline style objects (create new references each render)

### Data Structures
- [ ] Use `Map` for O(1) key-value lookups
- [ ] Use `Set` for O(1) membership checks
- [ ] Convert arrays to index Maps for repeated searches
- [ ] Choose appropriate data structure for access patterns

### Loops & Iterations
- [ ] Cache array length and nested properties outside loops
- [ ] Combine multiple `filter`/`map` into single `reduce`
- [ ] Use early exits in comparisons (length check first)
- [ ] Consider `for` loop for hot paths with 10k+ items

### Caching & Memoization
- [ ] Memoize expensive pure functions at module level
- [ ] Cache localStorage/cookie reads in memory
- [ ] Use `useMemo` for expensive computations in components
- [ ] Hoist static RegExp patterns to module level

### Immutability
- [ ] Use `toSorted()`, `toReversed()`, `toSpliced()` (ES2023+)
- [ ] Spread arrays before mutating methods in older environments
- [ ] Never mutate state directly in React

### Measurement
- [ ] Profile before optimizing (avoid premature optimization)
- [ ] Use browser DevTools Performance tab
- [ ] Benchmark with realistic data sizes
- [ ] Test on low-end devices
