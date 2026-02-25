# Waterfall Elimination

Patterns for eliminating waterfall requests and maximizing parallel data fetching in React applications.

---

## Defer Await Pattern

Move `await` inside conditional branches so it only blocks when actually needed:

```tsx
// BAD - Blocks immediately, even if condition might be false
async function loadData(userId: string, includeDetails: boolean) {
  const user = await fetchUser(userId);        // Always waits
  const details = await fetchDetails(userId);  // Always waits

  if (includeDetails) {
    return { user, details };
  }
  return { user };
}

// GOOD - Start promise early, await only when needed
async function loadData(userId: string, includeDetails: boolean) {
  const userPromise = fetchUser(userId);       // Start immediately
  const detailsPromise = fetchDetails(userId); // Start immediately

  const user = await userPromise;

  if (includeDetails) {
    const details = await detailsPromise;      // Only await if needed
    return { user, details };
  }
  return { user };
}
```

**Key Insight:** Start promises as early as possible, defer `await` until the value is actually needed.

---

## Concurrent Execution with Promise.all

Use `Promise.all()` for independent operations to reduce total latency:

```tsx
// BAD - Sequential (waterfall) - Total time: T1 + T2 + T3
async function getDashboardData() {
  const stats = await fetchStats();           // Wait 200ms
  const users = await fetchActiveUsers();     // Wait 300ms
  const activity = await fetchRecentActivity(); // Wait 250ms
  return { stats, users, activity };
}
// Total: ~750ms

// GOOD - Parallel - Total time: max(T1, T2, T3)
async function getDashboardData() {
  const [stats, users, activity] = await Promise.all([
    fetchStats(),           // 200ms
    fetchActiveUsers(),     // 300ms
    fetchRecentActivity(),  // 250ms
  ]);
  return { stats, users, activity };
}
// Total: ~300ms (3x faster!)
```

**When to Use:**
- Operations are independent (no data dependencies)
- All operations must complete for the result
- You want to reduce total round-trip time

---

## Parallel API Calls Pattern

Start independent promises immediately, await them later or concurrently:

```tsx
// BAD - Waterfall auth then config
async function initializeApp() {
  const auth = await getAuthStatus();   // Wait first
  const config = await getAppConfig();  // Then wait second
  return { auth, config };
}

// GOOD - Parallel initialization
async function initializeApp() {
  // Start both immediately
  const authPromise = getAuthStatus();
  const configPromise = getAppConfig();

  // Await in parallel
  const [auth, config] = await Promise.all([authPromise, configPromise]);
  return { auth, config };
}

// React component pattern
export const AppInitializer: React.FC<{ children: React.ReactNode }> = ({
  children,
}) => {
  const [authQuery, configQuery] = useSuspenseQueries({
    queries: [
      {
        queryKey: ['auth', 'status'],
        queryFn: () => authApi.getStatus(),
      },
      {
        queryKey: ['config', 'app'],
        queryFn: () => configApi.getAppConfig(),
      },
    ],
  });

  return (
    <AppContext.Provider
      value={{
        auth: authQuery.data,
        config: configQuery.data,
      }}
    >
      {children}
    </AppContext.Provider>
  );
};
```

---

## Dependency-Based Parallelization

When some operations depend on others, parallelize what you can while respecting dependencies:

```tsx
// BAD - Everything sequential
async function loadUserDashboard(userId: string) {
  const user = await fetchUser(userId);
  const posts = await fetchPosts(userId);
  const followers = await fetchFollowers(userId);
  const notifications = await fetchNotifications(userId);
  return { user, posts, followers, notifications };
}

// GOOD - Parallel where independent, sequential only when needed
async function loadUserDashboard(userId: string) {
  // All these are independent - fetch in parallel
  const [user, posts, followers, notifications] = await Promise.all([
    fetchUser(userId),
    fetchPosts(userId),
    fetchFollowers(userId),
    fetchNotifications(userId),
  ]);
  return { user, posts, followers, notifications };
}

// GOOD - When there ARE dependencies
async function loadUserWithOrders(userId: string) {
  // First, get user (required for orders)
  const user = await fetchUser(userId);

  // Then fetch dependent + independent data in parallel
  const [orders, recommendations] = await Promise.all([
    fetchOrders(user.customerId),  // Depends on user
    fetchRecommendations(userId),  // Independent
  ]);

  return { user, orders, recommendations };
}
```

**Pattern for Complex Dependencies:**

```tsx
// Use a dependency graph approach
async function loadCompleteProfile(userId: string) {
  // Wave 1: No dependencies
  const [user, settings] = await Promise.all([
    fetchUser(userId),
    fetchSettings(userId),
  ]);

  // Wave 2: Depends on Wave 1
  const [orders, preferences, activity] = await Promise.all([
    fetchOrders(user.customerId),      // Needs user.customerId
    fetchPreferences(settings.region), // Needs settings.region
    fetchActivity(userId),             // Independent (could be Wave 1)
  ]);

  return { user, settings, orders, preferences, activity };
}
```

---

## Suspense Boundaries for Streaming

Use Suspense to display wrapper UI immediately while streaming data:

```tsx
// BAD - Single Suspense blocks entire layout
export const Dashboard: React.FC = () => (
  <SuspenseLoader>
    <DashboardStats />     {/* 200ms */}
    <UserList />           {/* 500ms */}
    <ActivityFeed />       {/* 300ms */}
  </SuspenseLoader>
);
// User sees nothing for 500ms (slowest component)

// GOOD - Independent Suspense boundaries
export const Dashboard: React.FC = () => (
  <div className="space-y-6">
    {/* Stats appear after 200ms */}
    <SuspenseLoader>
      <DashboardStats />
    </SuspenseLoader>

    <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
      {/* Each section loads independently */}
      <SuspenseLoader>
        <UserList />
      </SuspenseLoader>

      <SuspenseLoader>
        <ActivityFeed />
      </SuspenseLoader>
    </div>
  </div>
);
// Stats visible at 200ms, Activity at 300ms, UserList at 500ms
```

**Nested Suspense with Priority:**

```tsx
// Critical content loads first, secondary content streams in
export const ProductPage: React.FC<{ id: string }> = ({ id }) => (
  <div className="space-y-8">
    {/* Critical: Product info - load first */}
    <SuspenseLoader>
      <ProductDetails id={id} />
    </SuspenseLoader>

    {/* Secondary: Can stream in after */}
    <SuspenseLoader fallback={<ReviewsSkeleton />}>
      <ProductReviews id={id} />
    </SuspenseLoader>

    {/* Tertiary: Nice to have */}
    <SuspenseLoader fallback={<RecommendationsSkeleton />}>
      <RelatedProducts id={id} />
    </SuspenseLoader>
  </div>
);
```

---

## TanStack Query Parallel Fetching

Use `useSuspenseQueries` for parallel data fetching with Suspense:

```tsx
import { useSuspenseQueries } from '@tanstack/react-query';

// BAD - Sequential queries (waterfall)
export const UserDashboard: React.FC<{ userId: number }> = ({ userId }) => {
  const { data: user } = useSuspenseQuery({
    queryKey: ['user', userId],
    queryFn: () => userApi.getUser(userId),
  });

  // This waits for user query to complete first!
  const { data: posts } = useSuspenseQuery({
    queryKey: ['posts', userId],
    queryFn: () => postApi.getUserPosts(userId),
  });

  return <div>...</div>;
};

// GOOD - Parallel queries
export const UserDashboard: React.FC<{ userId: number }> = ({ userId }) => {
  const [userQuery, postsQuery, statsQuery] = useSuspenseQueries({
    queries: [
      {
        queryKey: ['user', userId],
        queryFn: () => userApi.getUser(userId),
      },
      {
        queryKey: ['posts', userId],
        queryFn: () => postApi.getUserPosts(userId),
      },
      {
        queryKey: ['stats', userId],
        queryFn: () => statsApi.getUserStats(userId),
      },
    ],
  });

  return (
    <div className="space-y-6">
      <UserProfile user={userQuery.data} />
      <UserStats stats={statsQuery.data} />
      <PostList posts={postsQuery.data} />
    </div>
  );
};
```

**Dynamic Parallel Queries:**

```tsx
// Fetch multiple items in parallel based on IDs
export const MultiUserDisplay: React.FC<{ userIds: number[] }> = ({
  userIds,
}) => {
  const userQueries = useSuspenseQueries({
    queries: userIds.map((id) => ({
      queryKey: ['user', id],
      queryFn: () => userApi.getUser(id),
    })),
  });

  return (
    <div className="grid grid-cols-3 gap-4">
      {userQueries.map((query, index) => (
        <UserCard key={userIds[index]} user={query.data} />
      ))}
    </div>
  );
};
```

---

## Prefetching to Eliminate Waterfalls

Prefetch data before navigation to eliminate perceived load time:

```tsx
import { useQueryClient } from '@tanstack/react-query';
import { Link, useNavigate } from 'react-router-dom';

export const UserListItem: React.FC<{ user: User }> = ({ user }) => {
  const queryClient = useQueryClient();

  // Prefetch on hover - data ready before click
  const handleMouseEnter = () => {
    queryClient.prefetchQuery({
      queryKey: ['user', user.id, 'details'],
      queryFn: () => userApi.getUserDetails(user.id),
      staleTime: 5 * 60 * 1000, // 5 minutes
    });
  };

  return (
    <Link
      to={`/users/${user.id}`}
      onMouseEnter={handleMouseEnter}
      className="block p-4 hover:bg-accent rounded-lg transition-colors"
    >
      <span className="font-medium">{user.name}</span>
      <span className="text-muted-foreground ml-2">{user.email}</span>
    </Link>
  );
};
```

---

## Waterfall Elimination Checklist

- [ ] Identify sequential `await` statements that could be parallel
- [ ] Use `Promise.all()` for independent async operations
- [ ] Start promises early, await only when values are needed
- [ ] Use `useSuspenseQueries` for multiple TanStack Query fetches
- [ ] Wrap independent sections in separate Suspense boundaries
- [ ] Don't block entire layout for one slow data source
- [ ] Prefetch data on hover/focus for instant navigation
- [ ] Group operations by dependency - parallelize each wave
- [ ] Measure and profile to verify waterfall elimination
- [ ] Consider skeleton UIs for progressive loading experience
