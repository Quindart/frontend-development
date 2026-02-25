# Performance Optimization

React performance patterns for efficient rendering and optimal user experience.

---

## useMemo - Expensive Computations

Memoize values that are expensive to compute:

```tsx
import { useMemo } from 'react';

export const DataDisplay: React.FC<{ items: Item[]; searchTerm: string }> = ({
  items,
  searchTerm,
}) => {
  // ✅ Memoize filtering and sorting
  const filteredItems = useMemo(() => {
    return items
      .filter((item) => item.name.toLowerCase().includes(searchTerm.toLowerCase()))
      .sort((a, b) => a.name.localeCompare(b.name));
  }, [items, searchTerm]);

  return (
    <div className="space-y-2">
      {filteredItems.map((item) => (
        <div key={item.id} className="p-2 border rounded">
          {item.name}
        </div>
      ))}
    </div>
  );
};
```

**When to Use:**
- Filtering/sorting arrays
- Complex calculations
- Derived state from props
- Object/array references for child props

**When NOT to Use:**
- Simple values (strings, numbers)
- Values used only once
- Premature optimization

---

## useCallback - Event Handlers

Memoize callbacks passed to child components:

```tsx
import { useCallback, useState } from 'react';

export const ParentComponent: React.FC = () => {
  const [items, setItems] = useState<Item[]>([]);

  // ✅ Memoize handler passed to children
  const handleItemSelect = useCallback((id: number) => {
    setItems((prev) =>
      prev.map((item) =>
        item.id === id ? { ...item, selected: true } : item
      )
    );
  }, []);

  const handleItemDelete = useCallback((id: number) => {
    setItems((prev) => prev.filter((item) => item.id !== id));
  }, []);

  return (
    <div className="space-y-4">
      {items.map((item) => (
        <ItemRow
          key={item.id}
          item={item}
          onSelect={handleItemSelect}
          onDelete={handleItemDelete}
        />
      ))}
    </div>
  );
};
```

**When to Use:**
- Callbacks passed as props
- Event handlers in lists
- Functions in dependency arrays

---

## React.memo - Component Memoization

Prevent unnecessary re-renders of child components:

```tsx
import { memo } from 'react';
import { cn } from '@/shared/lib/utils';
import { Button } from '@/shared/ui/button';

interface ItemRowProps {
  item: Item;
  onSelect: (id: number) => void;
  onDelete: (id: number) => void;
}

// ✅ Memoize list item components
export const ItemRow = memo<ItemRowProps>(({ item, onSelect, onDelete }) => {
  return (
    <div className="flex items-center justify-between p-4 border rounded">
      <span className={cn('font-medium', item.selected && 'text-primary')}>
        {item.name}
      </span>
      <div className="flex gap-2">
        <Button variant="outline" size="sm" onClick={() => onSelect(item.id)}>
          Select
        </Button>
        <Button variant="destructive" size="sm" onClick={() => onDelete(item.id)}>
          Delete
        </Button>
      </div>
    </div>
  );
});

ItemRow.displayName = 'ItemRow';

// With custom comparison
export const ItemRow = memo<ItemRowProps>(
  ({ item, onSelect, onDelete }) => {...},
  (prevProps, nextProps) => {
    return prevProps.item.id === nextProps.item.id
      && prevProps.item.updatedAt === nextProps.item.updatedAt;
  }
);
```

**When to Use:**
- List item components
- Components receiving stable props
- Expensive render components

---

## Debounced Search

Prevent excessive API calls or computations:

```tsx
import { useState, useMemo } from 'react';
import { useDebounce } from 'use-debounce';
import { useSuspenseQuery } from '@tanstack/react-query';
import { Input } from '@/shared/ui/input';

export const SearchableList: React.FC = () => {
  const [searchTerm, setSearchTerm] = useState('');
  const [debouncedSearch] = useDebounce(searchTerm, 300);

  // Query uses debounced value
  const { data } = useSuspenseQuery({
    queryKey: ['items', 'search', debouncedSearch],
    queryFn: () => itemApi.search(debouncedSearch),
    enabled: debouncedSearch.length > 0,
  });

  return (
    <div className="space-y-4">
      <Input
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        placeholder="Search..."
        className="max-w-sm"
      />
      <div className="space-y-2">
        {data?.map((item) => (
          <div key={item.id} className="p-2 border rounded">
            {item.name}
          </div>
        ))}
      </div>
    </div>
  );
};
```

---

## Memory Leak Prevention

Always cleanup side effects:

```tsx
import { useEffect } from 'react';

// Cleanup fetch requests
export const DataFetcher: React.FC<{ url: string }> = ({ url }) => {
  const [data, setData] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    fetch(url, { signal: controller.signal })
      .then((res) => res.json())
      .then(setData)
      .catch((err) => {
        if (err.name !== 'AbortError') {
          console.error(err);
        }
      });

    return () => controller.abort();
  }, [url]);

  return <div>{/* ... */}</div>;
};

// Cleanup timeouts
export const DelayedAction: React.FC = () => {
  useEffect(() => {
    const timeoutId = setTimeout(() => {
      doSomething();
    }, 1000);

    return () => clearTimeout(timeoutId);
  }, []);

  return null;
};

// Cleanup intervals
export const Polling: React.FC = () => {
  useEffect(() => {
    const intervalId = setInterval(() => {
      refresh();
    }, 5000);

    return () => clearInterval(intervalId);
  }, []);

  return null;
};

// Cleanup event listeners
export const KeyboardListener: React.FC<{ onClose: () => void }> = ({ onClose }) => {
  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };

    window.addEventListener('keydown', handleKeyDown);
    return () => window.removeEventListener('keydown', handleKeyDown);
  }, [onClose]);

  return null;
};
```

---

## Virtualized Lists

For large lists (100+ items), use virtualization:

```tsx
import { useVirtualizer } from '@tanstack/react-virtual';
import { useRef } from 'react';

export const VirtualList: React.FC<{ items: Item[] }> = ({ items }) => {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50, // Row height
  });

  return (
    <div ref={parentRef} className="h-[400px] overflow-auto border rounded">
      <div
        style={{ height: virtualizer.getTotalSize(), position: 'relative' }}
      >
        {virtualizer.getVirtualItems().map((virtualItem) => (
          <div
            key={virtualItem.key}
            className="absolute top-0 left-0 w-full p-4 border-b"
            style={{
              height: virtualItem.size,
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            {items[virtualItem.index].name}
          </div>
        ))}
      </div>
    </div>
  );
};
```

---

## Code Splitting by Route

```tsx
// app/router/index.tsx
import { lazy, Suspense } from 'react';
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import { SuspenseLoader } from '@/shared/ui/suspense-loader';

const HomePage = lazy(() => import('@/pages/home'));
const UsersPage = lazy(() => import('@/pages/users'));
const SettingsPage = lazy(() => import('@/pages/settings'));

const router = createBrowserRouter([
  {
    path: '/',
    element: (
      <SuspenseLoader>
        <HomePage />
      </SuspenseLoader>
    ),
  },
  {
    path: '/users',
    element: (
      <SuspenseLoader>
        <UsersPage />
      </SuspenseLoader>
    ),
  },
  {
    path: '/settings',
    element: (
      <SuspenseLoader>
        <SettingsPage />
      </SuspenseLoader>
    ),
  },
]);

export const AppRouter = () => <RouterProvider router={router} />;
```

---

## Avoiding Re-renders

### Stable References

```tsx
// ❌ Creates new object every render
<Component style={{ padding: 16 }} />

// ✅ Use Tailwind classes
<Component className="p-4" />

// ❌ Creates new array every render
<List items={items.filter((i) => i.active)} />

// ✅ Memoized
const activeItems = useMemo(() => items.filter((i) => i.active), [items]);
<List items={activeItems} />
```

### State Colocation

```tsx
// ❌ State too high - re-renders entire tree
const Parent = () => {
  const [inputValue, setInputValue] = useState('');
  return (
    <div>
      <ExpensiveComponent />
      <input
        value={inputValue}
        onChange={(e) => setInputValue(e.target.value)}
      />
    </div>
  );
};

// ✅ State colocated - only SearchInput re-renders
const Parent = () => (
  <div>
    <ExpensiveComponent />
    <SearchInput />
  </div>
);

const SearchInput = () => {
  const [inputValue, setInputValue] = useState('');
  return (
    <input
      value={inputValue}
      onChange={(e) => setInputValue(e.target.value)}
      className="border rounded px-3 py-2"
    />
  );
};
```

---

## Narrow Dependencies

Use primitives (e.g., `user.id`) in dependency arrays rather than full objects. This prevents unnecessary effect runs when unrelated properties change.

```tsx
// ❌ BAD - Re-runs when any user property changes
useEffect(() => {
  fetchUserPosts(user);
}, [user]);

// ✅ GOOD - Only re-runs when user.id changes
useEffect(() => {
  fetchUserPosts(user.id);
}, [user.id]);
```

---

## Functional State Updates

Use `setItems(curr => ...)` to ensure stable callbacks. This avoids the need to add state to dependency arrays.

```tsx
// ❌ BAD - items in dependency array
const handleAdd = useCallback(() => {
  setItems([...items, newItem]);
}, [items]);

// ✅ GOOD - No dependency on items
const handleAdd = useCallback(() => {
  setItems(curr => [...curr, newItem]);
}, []);
```

---

## startTransition for Non-Urgent Updates

Wrap non-urgent updates in `startTransition` to keep UI responsive. This allows React to prioritize urgent updates (like user input) over expensive re-renders.

```tsx
import { useTransition } from 'react';

const [isPending, startTransition] = useTransition();

const handleSearch = (value: string) => {
  setInputValue(value); // Urgent: keep input responsive
  startTransition(() => {
    setSearchResults(filterData(value)); // Non-urgent: can be deferred
  });
};
```

**When to Use:**
- Filtering/searching large datasets
- Updating complex visualizations
- Any update that doesn't need to be immediately visible

---

## Performance Checklist

- [ ] Memoize expensive computations with `useMemo`
- [ ] Memoize callbacks with `useCallback`
- [ ] Use `React.memo` for list items
- [ ] Debounce search/filter inputs
- [ ] Cleanup effects (abort, timeout, interval, listeners)
- [ ] Virtualize long lists (100+ items)
- [ ] Code split routes
- [ ] Colocate state
- [ ] Use Tailwind classes instead of inline styles
- [ ] Use narrow dependencies (primitives) in useEffect/useMemo/useCallback
- [ ] Use functional updates for state setters in callbacks
- [ ] Wrap non-urgent updates in startTransition
