# Next.js Server Patterns

Modern Next.js 14/15+ patterns with React Server Components (RSC) and App Router.

---

## React Server Components Basics

Server Components run on the server and send HTML to the client. They are the default in the App Router.

### Server vs Client Components

```tsx
// app/users/page.tsx - SERVER COMPONENT (default)
// Can use async/await, access database directly, use fs, etc.
import { db } from '@/lib/db';

export default async function UsersPage() {
  // Direct database access - no API layer needed
  const users = await db.user.findMany();

  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">Users</h1>
      <UserList users={users} />
    </div>
  );
}
```

```tsx
// components/counter.tsx - CLIENT COMPONENT
'use client'; // This directive makes it a Client Component

import { useState } from 'react';

export const Counter: React.FC = () => {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)} className="px-4 py-2 bg-primary text-white rounded">
      Count: {count}
    </button>
  );
};
```

### When to Use Each

| Use Server Components When | Use Client Components When |
|---------------------------|---------------------------|
| Fetching data | Using React hooks (useState, useEffect) |
| Accessing backend resources directly | Adding interactivity and event listeners |
| Keeping sensitive info on server | Using browser-only APIs |
| Reducing client-side JavaScript | Using React Context |

### The "use client" Directive

```tsx
'use client'; // MUST be at the top of the file, before imports

import { useState } from 'react';
// Everything in this file and its imports becomes client-side
```

**Key Rules:**
- Only add `'use client'` when you NEED client-side features
- Client Components can import Server Components as children
- Server Components cannot import Client Components directly (use composition)

---

## React.cache() for Request Deduplication

Wrap database queries in `React.cache()` to deduplicate calls within a single request.

### Implementation

```tsx
// lib/data/users.ts
import { cache } from 'react';
import { db } from '@/lib/db';

// Deduplicate calls within the same request
export const getUser = cache(async (userId: string) => {
  console.log('Fetching user:', userId); // Only logs once per request
  return db.user.findUnique({ where: { id: userId } });
});

export const getCurrentUser = cache(async () => {
  const session = await getSession();
  if (!session?.userId) return null;
  return getUser(session.userId);
});
```

### Usage Pattern

```tsx
// app/dashboard/page.tsx
import { getCurrentUser } from '@/lib/data/users';
import { UserHeader } from './user-header';
import { UserStats } from './user-stats';

export default async function DashboardPage() {
  // Both components call getCurrentUser() but DB is hit only ONCE
  return (
    <div>
      <UserHeader />
      <UserStats />
    </div>
  );
}

// app/dashboard/user-header.tsx
import { getCurrentUser } from '@/lib/data/users';

export async function UserHeader() {
  const user = await getCurrentUser(); // Deduped!
  return <h1>Welcome, {user?.name}</h1>;
}

// app/dashboard/user-stats.tsx
import { getCurrentUser } from '@/lib/data/users';

export async function UserStats() {
  const user = await getCurrentUser(); // Same cached result
  return <div>Stats for {user?.email}</div>;
}
```

**Key Points:**
- `React.cache()` deduplicates within a single request/render pass
- Cache is automatically cleared after each request
- Works only in Server Components
- Does NOT cache across different requests

---

## Cross-Request LRU Caching

Use LRU caches for data shared across sequential requests.

> **Note:** `React.cache()` is limited to a single request. For cross-request caching, use an LRU cache.

### Implementation with lru-cache

```tsx
// lib/cache/lru.ts
import { LRUCache } from 'lru-cache';

// Generic LRU cache factory
export function createLRUCache<T>(options?: {
  max?: number;
  ttl?: number;
}) {
  return new LRUCache<string, T>({
    max: options?.max ?? 500,
    ttl: options?.ttl ?? 1000 * 60 * 5, // 5 minutes default
  });
}
```

```tsx
// lib/data/products.ts
import { cache } from 'react';
import { createLRUCache } from '@/lib/cache/lru';
import { db } from '@/lib/db';

// LRU cache persists across requests
const productCache = createLRUCache<Product>({
  max: 1000,
  ttl: 1000 * 60 * 10, // 10 minutes
});

// Wrap with React.cache for request deduplication
export const getProduct = cache(async (productId: string) => {
  // Check LRU cache first
  const cached = productCache.get(productId);
  if (cached) return cached;

  // Fetch from database
  const product = await db.product.findUnique({
    where: { id: productId },
  });

  // Store in LRU cache
  if (product) {
    productCache.set(productId, product);
  }

  return product;
});

// Invalidate cache when product is updated
export async function invalidateProduct(productId: string) {
  productCache.delete(productId);
}
```

**When to Use LRU Cache:**
- Static or infrequently changing data
- Expensive database queries
- Data shared across many users
- Configuration or reference data

---

## after() for Non-Blocking Operations

> **Requires: Next.js 15+**

Use `after()` to schedule background tasks (logging, analytics) without blocking the HTTP response.

### Implementation

```tsx
// app/api/orders/route.ts
import { after } from 'next/server';
import { db } from '@/lib/db';
import { analytics } from '@/lib/analytics';
import { sendEmail } from '@/lib/email';

export async function POST(request: Request) {
  const orderData = await request.json();

  // Create order - this blocks the response
  const order = await db.order.create({
    data: orderData,
  });

  // Schedule non-blocking tasks AFTER response is sent
  after(async () => {
    // These run after the response is sent to the client
    await analytics.track('order_created', {
      orderId: order.id,
      userId: order.userId,
      total: order.total,
    });

    await sendEmail({
      to: order.email,
      subject: 'Order Confirmation',
      template: 'order-confirmation',
      data: order,
    });

    console.log(`Post-response tasks completed for order ${order.id}`);
  });

  // Response sent immediately, before after() tasks complete
  return Response.json({ orderId: order.id }, { status: 201 });
}
```

### Usage in Server Components

```tsx
// app/posts/[id]/page.tsx
import { after } from 'next/server';
import { getPost, incrementViewCount } from '@/lib/data/posts';

export default async function PostPage({ params }: { params: { id: string } }) {
  const post = await getPost(params.id);

  // Increment view count without blocking render
  after(async () => {
    await incrementViewCount(params.id);
  });

  return (
    <article className="prose max-w-none">
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  );
}
```

**Ideal Use Cases:**
- Analytics tracking
- Logging and auditing
- Sending notifications/emails
- Updating view/hit counters
- Cache warming

---

## Minimize Serialization

Pass only necessary primitive fields to Client Components to reduce the serialized payload size across the RSC boundary.

### Problem: Over-Serialization

```tsx
// BAD - Passing entire object with unnecessary fields
// app/users/page.tsx
import { db } from '@/lib/db';
import { UserCard } from './user-card';

export default async function UsersPage() {
  const users = await db.user.findMany({
    include: {
      profile: true,
      posts: true,
      settings: true, // Not needed by UserCard
      auditLog: true,  // Not needed by UserCard
    },
  });

  return (
    <div>
      {users.map((user) => (
        // Serializing entire user object including unneeded data
        <UserCard key={user.id} user={user} />
      ))}
    </div>
  );
}
```

### Solution: Pass Only What's Needed

```tsx
// GOOD - Pass only required primitive fields
// app/users/page.tsx
import { db } from '@/lib/db';
import { UserCard } from './user-card';

export default async function UsersPage() {
  const users = await db.user.findMany({
    select: {
      id: true,
      name: true,
      email: true,
      avatarUrl: true,
    },
  });

  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      {users.map((user) => (
        // Only serializing necessary primitives
        <UserCard
          key={user.id}
          id={user.id}
          name={user.name}
          email={user.email}
          avatarUrl={user.avatarUrl}
        />
      ))}
    </div>
  );
}
```

```tsx
// components/user-card.tsx
'use client';

interface UserCardProps {
  id: string;
  name: string;
  email: string;
  avatarUrl: string | null;
}

export const UserCard: React.FC<UserCardProps> = ({
  id,
  name,
  email,
  avatarUrl,
}) => {
  // Interactive client component with minimal props
  return (
    <div className="p-4 border rounded-lg hover:shadow-md transition-shadow">
      <img src={avatarUrl ?? '/default-avatar.png'} alt={name} className="w-12 h-12 rounded-full" />
      <h3 className="font-medium">{name}</h3>
      <p className="text-muted-foreground text-sm">{email}</p>
    </div>
  );
};
```

**Best Practices:**
- Use `select` in database queries to fetch only needed fields
- Pass primitives (string, number, boolean) instead of objects
- Avoid passing functions (they cannot be serialized)
- Keep Date objects as ISO strings

---

## Parallel Data Fetching in Components

Use component composition (rendering siblings) to fetch data in parallel rather than nesting fetching components in waterfall.

### Problem: Waterfall Pattern

```tsx
// BAD - Sequential/waterfall fetching
// app/dashboard/page.tsx
export default async function DashboardPage() {
  const user = await getUser();        // Wait...
  const stats = await getStats();       // Wait...
  const activity = await getActivity(); // Wait...
  // Total time = sum of all fetch times

  return (
    <div>
      <UserInfo user={user} />
      <Stats stats={stats} />
      <Activity activity={activity} />
    </div>
  );
}
```

### Solution 1: Parallel Promises

```tsx
// BETTER - Promise.all for parallel fetching
export default async function DashboardPage() {
  const [user, stats, activity] = await Promise.all([
    getUser(),
    getStats(),
    getActivity(),
  ]);
  // Total time = max of all fetch times

  return (
    <div>
      <UserInfo user={user} />
      <Stats stats={stats} />
      <Activity activity={activity} />
    </div>
  );
}
```

### Solution 2: Component Composition with Suspense (Best)

```tsx
// BEST - Sibling components fetch independently
// app/dashboard/page.tsx
import { Suspense } from 'react';
import { UserInfoSection } from './user-info-section';
import { StatsSection } from './stats-section';
import { ActivitySection } from './activity-section';
import { Skeleton } from '@/shared/ui/skeleton';

export default function DashboardPage() {
  // Each section fetches its own data in parallel
  return (
    <div className="space-y-6">
      <Suspense fallback={<Skeleton className="h-24" />}>
        <UserInfoSection />
      </Suspense>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        <Suspense fallback={<Skeleton className="h-48" />}>
          <StatsSection />
        </Suspense>

        <Suspense fallback={<Skeleton className="h-48" />}>
          <ActivitySection />
        </Suspense>
      </div>
    </div>
  );
}
```

```tsx
// app/dashboard/user-info-section.tsx
import { getCurrentUser } from '@/lib/data/users';

export async function UserInfoSection() {
  const user = await getCurrentUser();
  return (
    <div className="p-6 bg-card rounded-lg">
      <h2 className="text-xl font-semibold">{user?.name}</h2>
      <p className="text-muted-foreground">{user?.email}</p>
    </div>
  );
}
```

**Benefits of Component Composition:**
- Each component fetches independently (parallel by default)
- Progressive loading with Suspense boundaries
- Better user experience (content appears as it loads)
- Easier to test and maintain

---

## Server Actions Patterns

Server Actions allow you to run server code directly from Client Components.

### Form Handling with Server Actions

```tsx
// app/contact/actions.ts
'use server';

import { z } from 'zod';
import { db } from '@/lib/db';
import { revalidatePath } from 'next/cache';

const contactSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  message: z.string().min(10),
});

export async function submitContactForm(formData: FormData) {
  const result = contactSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
    message: formData.get('message'),
  });

  if (!result.success) {
    return { error: 'Invalid form data', issues: result.error.issues };
  }

  await db.contactMessage.create({
    data: result.data,
  });

  revalidatePath('/contact');
  return { success: true };
}
```

```tsx
// app/contact/contact-form.tsx
'use client';

import { useActionState } from 'react';
import { submitContactForm } from './actions';
import { Button } from '@/shared/ui/button';
import { Input } from '@/shared/ui/input';
import { Textarea } from '@/shared/ui/textarea';

export const ContactForm: React.FC = () => {
  const [state, formAction, isPending] = useActionState(submitContactForm, null);

  return (
    <form action={formAction} className="space-y-4 max-w-md">
      <Input name="name" placeholder="Your name" required />
      <Input name="email" type="email" placeholder="Your email" required />
      <Textarea name="message" placeholder="Your message" required />

      {state?.error && (
        <p className="text-destructive text-sm">{state.error}</p>
      )}

      {state?.success && (
        <p className="text-green-600 text-sm">Message sent successfully!</p>
      )}

      <Button type="submit" disabled={isPending}>
        {isPending ? 'Sending...' : 'Send Message'}
      </Button>
    </form>
  );
};
```

### Optimistic Updates with useOptimistic

```tsx
// app/posts/[id]/comments.tsx
'use client';

import { useOptimistic, useRef } from 'react';
import { addComment } from './actions';
import { Button } from '@/shared/ui/button';
import { Input } from '@/shared/ui/input';

interface Comment {
  id: string;
  text: string;
  pending?: boolean;
}

interface CommentsProps {
  postId: string;
  comments: Comment[];
}

export const Comments: React.FC<CommentsProps> = ({ postId, comments }) => {
  const formRef = useRef<HTMLFormElement>(null);

  const [optimisticComments, addOptimisticComment] = useOptimistic(
    comments,
    (state, newComment: string) => [
      ...state,
      { id: crypto.randomUUID(), text: newComment, pending: true },
    ]
  );

  async function handleSubmit(formData: FormData) {
    const text = formData.get('comment') as string;
    if (!text.trim()) return;

    // Optimistically add comment immediately
    addOptimisticComment(text);
    formRef.current?.reset();

    // Actually save to server
    await addComment(postId, text);
  }

  return (
    <div className="space-y-4">
      <form ref={formRef} action={handleSubmit} className="flex gap-2">
        <Input name="comment" placeholder="Add a comment..." className="flex-1" />
        <Button type="submit">Post</Button>
      </form>

      <div className="space-y-2">
        {optimisticComments.map((comment) => (
          <div
            key={comment.id}
            className={`p-3 bg-muted rounded ${comment.pending ? 'opacity-60' : ''}`}
          >
            {comment.text}
            {comment.pending && <span className="text-xs ml-2">(sending...)</span>}
          </div>
        ))}
      </div>
    </div>
  );
};
```

---

## Streaming with Suspense

Progressive rendering with nested Suspense boundaries provides better UX by showing content as it becomes available.

### Using loading.tsx

```tsx
// app/dashboard/loading.tsx
// Automatically wraps page.tsx in Suspense
import { Loader2 } from 'lucide-react';

export default function DashboardLoading() {
  return (
    <div className="flex items-center justify-center min-h-[400px]">
      <Loader2 className="h-8 w-8 animate-spin text-primary" />
    </div>
  );
}
```

### Nested Suspense for Progressive Loading

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';
import { Header } from './header';
import { QuickStats } from './quick-stats';
import { DetailedAnalytics } from './detailed-analytics';
import { RecentActivity } from './recent-activity';
import { Skeleton } from '@/shared/ui/skeleton';

export default function DashboardPage() {
  return (
    <div className="space-y-6">
      {/* Header loads first (fast query) */}
      <Suspense fallback={<Skeleton className="h-16" />}>
        <Header />
      </Suspense>

      {/* Quick stats load next */}
      <Suspense fallback={<QuickStatsSkeleton />}>
        <QuickStats />
      </Suspense>

      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* These load in parallel, show independently */}
        <Suspense fallback={<Skeleton className="h-96" />}>
          <DetailedAnalytics />
        </Suspense>

        <Suspense fallback={<Skeleton className="h-96" />}>
          <RecentActivity />
        </Suspense>
      </div>
    </div>
  );
}

function QuickStatsSkeleton() {
  return (
    <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
      {[...Array(4)].map((_, i) => (
        <Skeleton key={i} className="h-24" />
      ))}
    </div>
  );
}
```

### Custom Suspense Wrapper

```tsx
// shared/ui/async-boundary.tsx
import { Suspense } from 'react';
import { ErrorBoundary } from './error-boundary';
import { Skeleton } from './skeleton';

interface AsyncBoundaryProps {
  children: React.ReactNode;
  fallback?: React.ReactNode;
  errorFallback?: React.ReactNode;
}

export const AsyncBoundary: React.FC<AsyncBoundaryProps> = ({
  children,
  fallback = <Skeleton className="h-32" />,
  errorFallback,
}) => {
  return (
    <ErrorBoundary fallback={errorFallback}>
      <Suspense fallback={fallback}>{children}</Suspense>
    </ErrorBoundary>
  );
};
```

**Streaming Best Practices:**
- Put expensive data fetches in their own Suspense boundary
- Show meaningful loading states (skeletons > spinners)
- Group related content in the same boundary
- Use nested boundaries for progressive enhancement

---

## Next.js Server Patterns Checklist

**Core Concepts:**
- [ ] Understand Server vs Client Components distinction
- [ ] Use `'use client'` directive only when needed
- [ ] Keep sensitive logic in Server Components

**Caching & Deduplication:**
- [ ] Wrap data fetches in `React.cache()` for request deduplication
- [ ] Use LRU cache for cross-request data sharing
- [ ] Implement cache invalidation strategy

**Performance:**
- [ ] Use `after()` for non-blocking background tasks (Next.js 15+)
- [ ] Minimize serialization payload to Client Components
- [ ] Pass primitives instead of objects to Client Components

**Data Fetching:**
- [ ] Use component composition for parallel data fetching
- [ ] Avoid waterfall patterns with `Promise.all` or sibling components
- [ ] Implement proper error handling for async operations

**Server Actions:**
- [ ] Use Server Actions for form handling
- [ ] Implement `useOptimistic` for instant UI updates
- [ ] Validate input with Zod schemas

**Streaming & Suspense:**
- [ ] Use `loading.tsx` for route-level loading states
- [ ] Implement nested Suspense boundaries for progressive loading
- [ ] Create meaningful skeleton components

**Version Requirements:**
- `after()` - Next.js 15+
- `useOptimistic` - React 19+
- `useActionState` - React 19+ (replaces `useFormState`)
