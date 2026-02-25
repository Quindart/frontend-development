# TypeScript Standards

Strict TypeScript practices for type-safe, maintainable frontend code.

---

## Strict Mode Required

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true
  }
}
```

---

## No `any` Type

```typescript
// ❌ NEVER use any
function handleData(data: any) {
    return data.something;
}

// ✅ Use specific types
interface MyData {
    something: string;
}

function handleData(data: MyData) {
    return data.something;
}

// ✅ Use unknown for truly unknown data
function handleUnknown(data: unknown) {
    if (typeof data === 'object' && data !== null && 'something' in data) {
        return (data as MyData).something;
    }
    return null;
}
```

---

## Type Imports

```typescript
// ✅ Use import type for types
import type { User, UserRole } from '@/entities/user';
import type { SxProps, Theme } from '@mui/material';
import type { FC, ReactNode } from 'react';

// ✅ Combined import
import React, { useState, useCallback } from 'react';
import type { MouseEvent } from 'react';
```

---

## Prop Interfaces with JSDoc

```typescript
interface MyComponentProps {
    /** User ID to fetch data for */
    userId: number;
    
    /** Display variant */
    variant?: 'compact' | 'full';
    
    /** Callback when save completes */
    onSave?: (data: SaveResult) => void;
    
    /** Child elements to render */
    children?: React.ReactNode;
}

export const MyComponent: React.FC<MyComponentProps> = ({
    userId,
    variant = 'full',
    onSave,
    children,
}) => {...};
```

---

## Explicit Return Types

```typescript
// ✅ Explicit return type for public functions
function calculateTotal(items: Item[]): number {
    return items.reduce((sum, item) => sum + item.price, 0);
}

// ✅ Explicit return type for async functions
async function fetchUser(id: string): Promise<User> {
    const response = await apiClient.get(`/users/${id}`);
    return response.data;
}

// ✅ Explicit return type for hooks
function useCounter(initial: number): {
    count: number;
    increment: () => void;
    decrement: () => void;
} {
    const [count, setCount] = useState(initial);
    return {
        count,
        increment: () => setCount(c => c + 1),
        decrement: () => setCount(c => c - 1),
    };
}
```

---

## Utility Types

```typescript
// Partial - all properties optional
type PartialUser = Partial<User>;

// Required - all properties required
type RequiredUser = Required<User>;

// Pick - select specific properties
type UserPreview = Pick<User, 'id' | 'name' | 'avatar'>;

// Omit - exclude specific properties
type UserWithoutPassword = Omit<User, 'password'>;

// Record - key-value mapping
type UserMap = Record<string, User>;

// Parameters - function parameter types
type FetchParams = Parameters<typeof fetchUser>;

// ReturnType - function return type
type FetchResult = ReturnType<typeof fetchUser>;

// Awaited - unwrap Promise
type User = Awaited<ReturnType<typeof fetchUser>>;
```

---

## Type Guards

```typescript
// Type predicate
function isUser(value: unknown): value is User {
    return (
        typeof value === 'object' &&
        value !== null &&
        'id' in value &&
        'email' in value
    );
}

// Usage
function handleValue(value: unknown) {
    if (isUser(value)) {
        // value is User here
        console.log(value.email);
    }
}

// Discriminated unions
interface SuccessResult {
    status: 'success';
    data: User;
}

interface ErrorResult {
    status: 'error';
    error: string;
}

type Result = SuccessResult | ErrorResult;

function handleResult(result: Result) {
    if (result.status === 'success') {
        // result.data is available
        console.log(result.data);
    } else {
        // result.error is available
        console.error(result.error);
    }
}
```

---

## Generic Types

```typescript
// Generic function
function getFirst<T>(items: T[]): T | undefined {
    return items[0];
}

// Generic with constraint
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

// Generic component
interface ListProps<T> {
    items: T[];
    renderItem: (item: T) => React.ReactNode;
}

export function List<T>({ items, renderItem }: ListProps<T>) {
    return <ul>{items.map(renderItem)}</ul>;
}

// Generic hook
function useLocalStorage<T>(key: string, initialValue: T): [T, (value: T) => void] {
    const [stored, setStored] = useState<T>(() => {
        const item = localStorage.getItem(key);
        return item ? JSON.parse(item) : initialValue;
    });
    
    const setValue = (value: T) => {
        setStored(value);
        localStorage.setItem(key, JSON.stringify(value));
    };
    
    return [stored, setValue];
}
```

---

## Null/Undefined Handling

```typescript
// Nullish coalescing
const value = input ?? defaultValue;  // Only null/undefined

// Optional chaining
const name = user?.profile?.name;
const first = items?.[0];
const result = callback?.();

// Non-null assertion (use sparingly!)
const element = document.getElementById('root')!;

// Type narrowing
function process(value: string | null) {
    if (value === null) {
        return 'No value';
    }
    // value is string here
    return value.toUpperCase();
}
```

---

## Event Types

```typescript
// Form events
const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
};

// Input events
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setValue(e.target.value);
};

// Click events
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
    e.stopPropagation();
};

// Keyboard events
const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === 'Enter') submit();
};
```

---

## API Types

```typescript
// Request/Response types
interface CreateUserRequest {
    email: string;
    name: string;
    password: string;
}

interface CreateUserResponse {
    id: string;
    email: string;
    name: string;
    createdAt: string;
}

// API function
async function createUser(data: CreateUserRequest): Promise<CreateUserResponse> {
    const response = await apiClient.post<CreateUserResponse>('/users', data);
    return response.data;
}

// Infer types from API
type CreateUserParams = Parameters<typeof createUser>[0];
type CreateUserResult = Awaited<ReturnType<typeof createUser>>;
```

---

## Enums vs Union Types

```typescript
// ❌ Avoid enums (can cause bundle bloat)
enum Status {
    Pending = 'pending',
    Active = 'active',
    Done = 'done',
}

// ✅ Prefer union types
type Status = 'pending' | 'active' | 'done';

// ✅ Or const object for values
const STATUS = {
    PENDING: 'pending',
    ACTIVE: 'active',
    DONE: 'done',
} as const;

type Status = typeof STATUS[keyof typeof STATUS];
```

---

## TypeScript Checklist

- [ ] Strict mode enabled in tsconfig
- [ ] No `any` types
- [ ] Use `import type` for type imports
- [ ] Explicit return types on public functions
- [ ] JSDoc on prop interfaces
- [ ] Type guards for runtime checks
- [ ] Proper null/undefined handling
- [ ] Generic types where appropriate
- [ ] Union types over enums

