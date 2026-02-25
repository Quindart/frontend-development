# React Patterns

Modern React 18+ patterns with TypeScript, Tailwind CSS, and best practices.

---

## React.FC Pattern (ALWAYS USE)

```tsx
import { cn } from '@/shared/lib/utils';

interface MyComponentProps {
  /** User ID to display */
  userId: number;
  /** Optional callback when action occurs */
  onAction?: () => void;
  /** Additional CSS classes */
  className?: string;
}

export const MyComponent: React.FC<MyComponentProps> = ({
  userId,
  onAction,
  className,
}) => {
  return (
    <div className={cn('p-4 bg-card rounded-lg', className)}>
      User: {userId}
    </div>
  );
};

export default MyComponent;
```

**Benefits:**
- Explicit return type
- Props are typed
- JSDoc support for intellisense
- Consistent across codebase

---

## Lazy Loading

```tsx
import { lazy, Suspense } from 'react';

// Named export pattern
const HeavyComponent = lazy(() =>
  import('./HeavyComponent').then(
    (module) => ({ default: module.HeavyComponent })
  )
);

// Default export pattern
const OtherComponent = lazy(() => import('./OtherComponent'));

export const ParentComponent: React.FC = () => {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <HeavyComponent />
    </Suspense>
  );
};
```

**When to Lazy Load:**
- Large components (>50KB)
- Route-level components
- Modals and dialogs
- Heavy charts/tables
- Features not immediately visible

---

## Suspense Boundaries

```tsx
// shared/ui/suspense-loader.tsx
import { Suspense } from 'react';
import { Loader2 } from 'lucide-react';

interface SuspenseLoaderProps {
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export const SuspenseLoader: React.FC<SuspenseLoaderProps> = ({
  children,
  fallback = (
    <div className="flex items-center justify-center p-8">
      <Loader2 className="h-8 w-8 animate-spin text-primary" />
    </div>
  ),
}) => {
  return <Suspense fallback={fallback}>{children}</Suspense>;
};
```

**Usage:**

```tsx
// Multiple independent sections
export const Dashboard: React.FC = () => (
  <div className="space-y-6">
    <SuspenseLoader>
      <UserStats />
    </SuspenseLoader>

    <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
      <SuspenseLoader>
        <UserList />
      </SuspenseLoader>
      <SuspenseLoader>
        <ActivityFeed />
      </SuspenseLoader>
    </div>
  </div>
);
```

---

## Component Structure Template

```tsx
/**
 * MyComponent - Brief description
 * @module features/my-feature/ui
 */
import { useState, useCallback, useMemo } from 'react';
import { useSuspenseQuery } from '@tanstack/react-query';
import { cn } from '@/shared/lib/utils';
import { Button } from '@/shared/ui/button';
import { Card, CardHeader, CardTitle, CardContent } from '@/shared/ui/card';
import { myFeatureApi } from '../api/myFeatureApi';
import type { MyType } from '../model/types';

interface MyComponentProps {
  /** Entity ID to fetch */
  id: number;
  /** Callback when action completes */
  onAction?: () => void;
  /** Additional CSS classes */
  className?: string;
}

export const MyComponent: React.FC<MyComponentProps> = ({
  id,
  onAction,
  className,
}) => {
  // State hooks
  const [isOpen, setIsOpen] = useState(false);

  // Data fetching hooks
  const { data } = useSuspenseQuery({
    queryKey: ['entity', id],
    queryFn: () => myFeatureApi.getEntity(id),
  });

  // Memoized values
  const activeItems = useMemo(() => {
    return data.items.filter((item) => item.active);
  }, [data.items]);

  // Event handlers
  const handleClick = useCallback(() => {
    setIsOpen(true);
    onAction?.();
  }, [onAction]);

  return (
    <Card className={cn('', className)}>
      <CardHeader>
        <CardTitle>{data.title}</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="space-y-4">
          {activeItems.map((item) => (
            <div key={item.id} className="p-2 border rounded">
              {item.name}
            </div>
          ))}
        </div>
        <Button onClick={handleClick} className="mt-4">
          Take Action
        </Button>
      </CardContent>
    </Card>
  );
};

export default MyComponent;
```

---

## Component Organization

### Single File (<200 lines)
Keep everything in one file for small components.

### Split Files (>200 lines)

```
MyComponent/
├── MyComponent.tsx       # Main component
├── MyComponent.hooks.ts  # Component-specific hooks
├── MyComponent.types.ts  # Types (optional)
└── index.ts              # Re-export
```

---

## Props Patterns

### Required vs Optional

```tsx
interface ButtonProps {
  // Required
  children: React.ReactNode;
  onClick: () => void;

  // Optional with defaults
  variant?: 'default' | 'outline' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  className?: string;
}
```

### Extending HTML Elements

```tsx
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'default' | 'outline' | 'ghost';
}

export const Button: React.FC<ButtonProps> = ({
  variant = 'default',
  className,
  children,
  ...props
}) => (
  <button
    className={cn(
      'px-4 py-2 rounded-md font-medium',
      variant === 'default' && 'bg-primary text-white',
      variant === 'outline' && 'border border-input',
      variant === 'ghost' && 'hover:bg-accent',
      className
    )}
    {...props}
  >
    {children}
  </button>
);
```

### Children Pattern

```tsx
interface CardProps {
  children: React.ReactNode;
  header?: React.ReactNode;
  footer?: React.ReactNode;
  className?: string;
}

export const Card: React.FC<CardProps> = ({
  children,
  header,
  footer,
  className,
}) => (
  <div className={cn('rounded-lg border bg-card', className)}>
    {header && <div className="border-b p-4">{header}</div>}
    <div className="p-4">{children}</div>
    {footer && <div className="border-t p-4">{footer}</div>}
  </div>
);
```

---

## Hooks Order Convention

```tsx
export const MyComponent: React.FC<Props> = ({ id }) => {
  // 1. Context hooks
  const { theme } = useTheme();
  const { user } = useAuthStore();

  // 2. State hooks
  const [isOpen, setIsOpen] = useState(false);
  const [searchTerm, setSearchTerm] = useState('');

  // 3. Derived/debounced values
  const [debouncedSearch] = useDebounce(searchTerm, 300);

  // 4. Data fetching hooks
  const { data } = useSuspenseQuery({...});
  const mutation = useMutation({...});

  // 5. Memoized values
  const filteredData = useMemo(() => {...}, [data, debouncedSearch]);

  // 6. Callbacks
  const handleClick = useCallback(() => {...}, []);

  // 7. Effects
  useEffect(() => {...}, []);

  // 8. Render
  return (...);
};
```

---

## Error Boundaries

```tsx
// shared/ui/error-boundary.tsx
import { Component, ErrorInfo, ReactNode } from 'react';
import { Button } from './button';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('Error caught:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback ?? (
          <div className="flex flex-col items-center justify-center p-8 text-center">
            <h2 className="text-lg font-semibold text-destructive">
              Something went wrong
            </h2>
            <p className="text-muted-foreground mt-2">
              {this.state.error?.message}
            </p>
            <Button
              variant="outline"
              className="mt-4"
              onClick={() => this.setState({ hasError: false })}
            >
              Try again
            </Button>
          </div>
        )
      );
    }
    return this.props.children;
  }
}
```

---

## Conditional Rendering

```tsx
// ✅ Good - Clear conditions
export const UserProfile: React.FC<{ user: User | null }> = ({ user }) => {
  if (!user) return null;

  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">{user.name}</h1>
      {user.isAdmin && (
        <span className="px-2 py-1 bg-primary text-white text-sm rounded">
          Admin
        </span>
      )}
      {user.bio ? (
        <p className="text-muted-foreground">{user.bio}</p>
      ) : (
        <p className="text-muted-foreground italic">No bio available</p>
      )}
    </div>
  );
};

// ❌ Bad - Complex ternaries
const Component = () => (
  <div>
    {isLoading ? <Spinner /> : error ? <Error /> : data ? <Data /> : null}
  </div>
);
```

---

## Import Order

```tsx
// 1. React
import { useState, useCallback, useMemo } from 'react';

// 2. Third-party (alphabetical)
import { useSuspenseQuery } from '@tanstack/react-query';
import { Loader2 } from 'lucide-react';

// 3. FSD layers (top to bottom)
import { cn } from '@/shared/lib/utils';
import { Button } from '@/shared/ui/button';
import { Card } from '@/shared/ui/card';
import { UserCard } from '@/entities/user';
import { useAuthStore } from '@/features/auth';

// 4. Type imports
import type { User } from '@/entities/user';

// 5. Relative imports (same slice)
import { useMyFeature } from '../model/useMyFeature';
import type { MyType } from '../model/types';
```

---

## React Patterns Checklist

- [ ] Use React.FC with typed props
- [ ] Add JSDoc comments to props
- [ ] Use cn() for conditional classes
- [ ] Lazy load heavy components
- [ ] Wrap with SuspenseLoader
- [ ] Follow hooks order convention
- [ ] Add error boundaries
- [ ] Memoize expensive computations
