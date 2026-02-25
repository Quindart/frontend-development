# Advanced React Hooks Patterns

Advanced hook patterns from Vercel React best practices for avoiding stale closures, preventing unnecessary re-renders, and writing performant React code.

---

## useLatest Hook

Store latest values in refs to access current values in effects without adding them to dependency arrays. Prevents stale closure issues in callbacks and effects.

### Implementation

```tsx
import { useRef, useLayoutEffect } from 'react';

/**
 * Returns a ref that always holds the latest value.
 * Use this to access current values in effects without adding to deps.
 */
export function useLatest<T>(value: T): React.MutableRefObject<T> {
  const ref = useRef(value);

  useLayoutEffect(() => {
    ref.current = value;
  }, [value]);

  return ref;
}
```

### Usage

```tsx
import { useEffect, useState } from 'react';
import { useLatest } from '@/shared/hooks/useLatest';

interface ChatProps {
  onMessage: (message: string) => void;
}

export const Chat: React.FC<ChatProps> = ({ onMessage }) => {
  const [messages, setMessages] = useState<string[]>([]);

  // Store latest callback in ref - no stale closure issues
  const onMessageRef = useLatest(onMessage);

  useEffect(() => {
    const socket = new WebSocket('wss://chat.example.com');

    socket.onmessage = (event) => {
      const message = event.data;
      setMessages((prev) => [...prev, message]);
      // Always calls the latest onMessage, even if prop changed
      onMessageRef.current(message);
    };

    return () => socket.close();
  }, []); // No need to add onMessage to deps

  return (
    <div className="space-y-2">
      {messages.map((msg, i) => (
        <div key={i} className="p-2 bg-muted rounded">{msg}</div>
      ))}
    </div>
  );
};
```

**Benefits:**
- Access current values without adding to dependency arrays
- Avoids stale closures in long-running effects
- Prevents unnecessary effect re-runs when callbacks change

---

## Ref-Based Event Handlers

Store event callbacks in refs to avoid re-subscribing when handlers change. Alternative to `useCallback` with many dependencies.

### Pattern

```tsx
import { useRef, useLayoutEffect, useCallback } from 'react';

/**
 * Creates a stable callback that always calls the latest handler.
 * Useful when handler has many dependencies or changes frequently.
 */
export function useEventCallback<T extends (...args: any[]) => any>(
  handler: T
): T {
  const handlerRef = useRef(handler);

  useLayoutEffect(() => {
    handlerRef.current = handler;
  });

  return useCallback((...args: Parameters<T>) => {
    return handlerRef.current(...args);
  }, []) as T;
}
```

### Usage

```tsx
interface FormProps {
  values: FormValues;
  errors: FormErrors;
  onSubmit: (values: FormValues) => void;
}

export const Form: React.FC<FormProps> = ({ values, errors, onSubmit }) => {
  // Without useEventCallback: would need all deps
  // const handleSubmit = useCallback(() => {
  //   if (Object.keys(errors).length === 0) {
  //     onSubmit(values);
  //   }
  // }, [values, errors, onSubmit]);

  // With useEventCallback: stable reference, always latest values
  const handleSubmit = useEventCallback(() => {
    if (Object.keys(errors).length === 0) {
      onSubmit(values);
    }
  });

  // handleSubmit reference never changes, safe to pass to children
  return (
    <form onSubmit={(e) => { e.preventDefault(); handleSubmit(); }}>
      <ExpensiveChildComponent onSubmit={handleSubmit} />
    </form>
  );
};
```

**When to Use:**
- Callbacks with many dependencies
- Handlers passed to memoized children
- Event subscriptions that shouldn't re-register

---

## useEffectEvent (React 19+)

Official React pattern for non-reactive event handlers. Allows reading props/state without adding them to effect dependencies.

### React 19+ Native Usage

```tsx
import { useEffectEvent, useEffect } from 'react';

interface AnalyticsProps {
  url: string;
  userId: string;
}

export const Analytics: React.FC<AnalyticsProps> = ({ url, userId }) => {
  // useEffectEvent creates a "non-reactive" function
  // It always reads latest values but doesn't trigger effect re-runs
  const onVisit = useEffectEvent((visitedUrl: string) => {
    logVisit(visitedUrl, userId); // userId is always current
  });

  useEffect(() => {
    onVisit(url);
  }, [url]); // Only re-runs when url changes, not userId

  return null;
};
```

### React 18 Polyfill/Workaround

```tsx
import { useRef, useLayoutEffect, useCallback } from 'react';

/**
 * Polyfill for useEffectEvent in React 18.
 * Creates a stable function that reads latest values.
 */
export function useEffectEvent<T extends (...args: any[]) => any>(
  handler: T
): T {
  const handlerRef = useRef<T>(handler);

  useLayoutEffect(() => {
    handlerRef.current = handler;
  });

  return useCallback((...args: Parameters<T>) => {
    const fn = handlerRef.current;
    return fn(...args);
  }, []) as T;
}

// Usage in React 18
export const Analytics: React.FC<AnalyticsProps> = ({ url, userId }) => {
  const onVisit = useEffectEvent((visitedUrl: string) => {
    logVisit(visitedUrl, userId);
  });

  useEffect(() => {
    onVisit(url);
  }, [url]);

  return null;
};
```

**Key Difference from useCallback:**
- `useCallback`: Re-creates function when deps change
- `useEffectEvent`: Stable reference that reads latest values

---

## Functional State Updates

Use `setItems(curr => ...)` to ensure stable callbacks and prevent stale closures. Avoids need to add state to dependency arrays.

### Pattern

```tsx
import { useState, useCallback } from 'react';

interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

export const TodoList: React.FC = () => {
  const [todos, setTodos] = useState<Todo[]>([]);

  // BAD - stale closure, needs todos in deps
  // const toggleTodo = useCallback((id: string) => {
  //   setTodos(todos.map(todo =>
  //     todo.id === id ? { ...todo, completed: !todo.completed } : todo
  //   ));
  // }, [todos]); // Must include todos

  // GOOD - functional update, no deps needed
  const toggleTodo = useCallback((id: string) => {
    setTodos((currentTodos) =>
      currentTodos.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  }, []); // Empty deps, callback is stable

  const addTodo = useCallback((text: string) => {
    setTodos((currentTodos) => [
      ...currentTodos,
      { id: crypto.randomUUID(), text, completed: false },
    ]);
  }, []);

  const removeTodo = useCallback((id: string) => {
    setTodos((currentTodos) => currentTodos.filter((todo) => todo.id !== id));
  }, []);

  return (
    <div className="space-y-4">
      {todos.map((todo) => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onToggle={toggleTodo}
          onRemove={removeTodo}
        />
      ))}
    </div>
  );
};
```

**Benefits:**
- Callbacks remain stable (empty dependency arrays)
- No stale closure issues
- Safe to pass to memoized children
- Works with React.memo optimization

---

## Lazy State Initialization

Pass a function to `useState` for expensive initial values. Function only runs on first render.

### Pattern

```tsx
import { useState } from 'react';

// BAD - runs on every render
const BadComponent: React.FC = () => {
  const [data] = useState(expensiveComputation()); // Runs every render!
  return <div>{data}</div>;
};

// GOOD - lazy initialization
const GoodComponent: React.FC = () => {
  const [data] = useState(() => expensiveComputation()); // Runs once
  return <div>{data}</div>;
};
```

### Real-World Examples

```tsx
interface EditorProps {
  documentId: string;
}

export const Editor: React.FC<EditorProps> = ({ documentId }) => {
  // Lazy: Parse stored draft only on mount
  const [content, setContent] = useState(() => {
    const stored = localStorage.getItem(`draft-${documentId}`);
    return stored ? JSON.parse(stored) : { blocks: [] };
  });

  // Lazy: Initialize complex state structure
  const [editorState, setEditorState] = useState(() =>
    createEditorState({ content, plugins: defaultPlugins })
  );

  return <EditorComponent state={editorState} onChange={setEditorState} />;
};

// Lazy initialization for form with defaults
interface FormProps {
  defaultValues?: Partial<FormData>;
}

export const RegistrationForm: React.FC<FormProps> = ({ defaultValues }) => {
  const [formData, setFormData] = useState<FormData>(() => ({
    name: '',
    email: '',
    preferences: getDefaultPreferences(),
    ...defaultValues,
  }));

  return <form>{/* ... */}</form>;
};
```

**When to Use:**
- Reading from localStorage/sessionStorage
- Parsing JSON data
- Complex object initialization
- Computing derived initial state

---

## Narrow Dependencies

Use primitives (e.g., `user.id`) in dependency arrays rather than full objects. Prevents unnecessary effect runs when object reference changes but relevant data hasn't.

### Pattern

```tsx
import { useEffect } from 'react';

interface User {
  id: string;
  name: string;
  avatar: string;
  lastLogin: Date;
  settings: UserSettings;
}

// BAD - effect runs whenever ANY user property changes
const BadUserProfile: React.FC<{ user: User }> = ({ user }) => {
  useEffect(() => {
    fetchUserPosts(user.id);
  }, [user]); // Runs when lastLogin updates, avatar changes, etc.

  return <div>{user.name}</div>;
};

// GOOD - effect only runs when user.id changes
const GoodUserProfile: React.FC<{ user: User }> = ({ user }) => {
  useEffect(() => {
    fetchUserPosts(user.id);
  }, [user.id]); // Only runs when ID actually changes

  return <div>{user.name}</div>;
};
```

### Advanced Example

```tsx
interface DashboardProps {
  config: DashboardConfig;
  filters: FilterState;
}

export const Dashboard: React.FC<DashboardProps> = ({ config, filters }) => {
  // Extract only what the effect needs
  const { refreshInterval, endpoints } = config;
  const { dateRange, category } = filters;

  // Narrow: use specific values, not entire objects
  useEffect(() => {
    const interval = setInterval(() => {
      fetchData(endpoints.main, dateRange, category);
    }, refreshInterval);

    return () => clearInterval(interval);
  }, [refreshInterval, endpoints.main, dateRange, category]);

  // For useMemo, same principle applies
  const chartData = useMemo(() => {
    return processDataForChart(data, category);
  }, [data, category]); // Not [data, filters]

  return <Chart data={chartData} />;
};
```

**Best Practices:**
- Extract primitive values from objects for deps
- Use `id` fields instead of entire objects
- Destructure early if using multiple properties
- Consider if you really need the whole object

---

## Derived State Subscription

Subscribe to boolean results (e.g., `isMobile`) rather than rapidly changing values (e.g., window width). Reduces re-renders by only updating when the derived value changes.

### Pattern

```tsx
import { useSyncExternalStore, useCallback } from 'react';

const MOBILE_BREAKPOINT = 768;

// BAD - re-renders on every pixel change during resize
function useBadWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    const handleResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return width; // Changes rapidly during resize
}

// GOOD - only re-renders when crossing breakpoint
function useIsMobile(): boolean {
  const subscribe = useCallback((callback: () => void) => {
    const handleResize = () => callback();
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  const getSnapshot = useCallback(() => {
    return window.innerWidth < MOBILE_BREAKPOINT;
  }, []);

  const getServerSnapshot = useCallback(() => false, []);

  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}

// Usage
export const ResponsiveNav: React.FC = () => {
  const isMobile = useIsMobile();

  return isMobile ? <MobileNav /> : <DesktopNav />;
};
```

### General Pattern for Derived Subscriptions

```tsx
/**
 * Subscribe to a derived value from an external source.
 * Only re-renders when the derived value changes.
 */
function useDerivedSubscription<T>(
  subscribe: (callback: () => void) => () => void,
  derive: () => T,
  serverValue: T
): T {
  return useSyncExternalStore(
    subscribe,
    derive,
    () => serverValue
  );
}

// Example: Subscribe to scroll direction, not scroll position
function useScrollDirection(): 'up' | 'down' | null {
  const lastScrollY = useRef(0);

  return useDerivedSubscription(
    (callback) => {
      window.addEventListener('scroll', callback);
      return () => window.removeEventListener('scroll', callback);
    },
    () => {
      const currentY = window.scrollY;
      const direction = currentY > lastScrollY.current ? 'down' : 'up';
      lastScrollY.current = currentY;
      return currentY > 0 ? direction : null;
    },
    null
  );
}
```

**Benefits:**
- Fewer re-renders during rapid changes
- Only updates when meaningful state changes
- Better performance for resize/scroll handlers

---

## Defer State Reads

Access values like `searchParams` inside callbacks rather than subscribing at component level. Prevents unnecessary re-renders when you only need the value at interaction time.

### Pattern

```tsx
import { useSearchParams } from 'react-router-dom';

// BAD - component re-renders on every searchParams change
const BadComponent: React.FC = () => {
  const [searchParams] = useSearchParams();
  const page = searchParams.get('page') || '1';

  const handleLoadMore = () => {
    const nextPage = parseInt(page) + 1;
    fetchItems(nextPage);
  };

  return <button onClick={handleLoadMore}>Load More</button>;
};

// GOOD - read searchParams only when needed
const GoodComponent: React.FC = () => {
  const handleLoadMore = () => {
    // Read current params at click time, not render time
    const params = new URLSearchParams(window.location.search);
    const currentPage = parseInt(params.get('page') || '1');
    fetchItems(currentPage + 1);
  };

  return <button onClick={handleLoadMore}>Load More</button>;
};
```

### Advanced Example with Refs

```tsx
interface FilteredListProps {
  initialFilters: Filters;
}

export const FilteredList: React.FC<FilteredListProps> = ({ initialFilters }) => {
  // Store filters in ref to avoid re-renders
  const filtersRef = useRef(initialFilters);

  // Update ref without causing re-render
  const updateFilters = useCallback((newFilters: Partial<Filters>) => {
    filtersRef.current = { ...filtersRef.current, ...newFilters };
  }, []);

  // Read current filters only when fetching
  const handleFetch = useCallback(() => {
    const currentFilters = filtersRef.current;
    return fetchWithFilters(currentFilters);
  }, []);

  // Only the filter UI needs to track filter state for display
  return (
    <div>
      <FilterPanel onChange={updateFilters} />
      <button onClick={handleFetch}>Apply Filters</button>
      <ResultsList />
    </div>
  );
};
```

### Using with External State

```tsx
import { useStore } from '@/shared/store';

// BAD - subscribes to entire store, re-renders on any change
const BadExport: React.FC = () => {
  const { items, filters, settings } = useStore();

  const handleExport = () => {
    exportData(items, filters, settings);
  };

  return <button onClick={handleExport}>Export</button>;
};

// GOOD - read from store only at export time
const GoodExport: React.FC = () => {
  const handleExport = () => {
    // Access store directly in callback
    const state = useStore.getState();
    exportData(state.items, state.filters, state.settings);
  };

  return <button onClick={handleExport}>Export</button>;
};
```

**When to Use:**
- Values only needed during user interactions
- Data used only for side effects (analytics, exports)
- Avoiding subscription to frequently-changing state
- Reading URL params at action time

---

## Advanced Hooks Checklist

- [ ] Use `useLatest` to avoid stale closures in effects
- [ ] Store event handlers in refs when they have many deps
- [ ] Use `useEffectEvent` pattern for non-reactive callbacks
- [ ] Apply functional updates (`setState(prev => ...)`) for stable callbacks
- [ ] Use lazy initialization for expensive initial state
- [ ] Extract primitives for dependency arrays (use `user.id` not `user`)
- [ ] Subscribe to derived booleans, not raw values (use `isMobile` not `width`)
- [ ] Defer state reads to callbacks when subscription not needed
- [ ] Consider `useSyncExternalStore` for external subscriptions
- [ ] Profile with React DevTools to verify render optimizations
