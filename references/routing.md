# Routing

TanStack Router and React Router DOM patterns for React applications.

---

## TanStack Router

Type-safe, file-based routing with first-class TypeScript support.

### Setup

```bash
npm install @tanstack/react-router
```

### Basic Route

```tsx
// routes/posts/index.tsx
import { createFileRoute } from '@tanstack/react-router';
import { lazy } from 'react';

const PostsList = lazy(() =>
  import('@/features/posts/ui/PostsList').then(
    (module) => ({ default: module.PostsList })
  )
);

export const Route = createFileRoute('/posts/')({
  component: PostsPage,
  loader: () => ({
    crumb: 'Posts',
  }),
});

function PostsPage() {
  return <PostsList title="All Posts" />;
}
```

### Dynamic Routes

```tsx
// routes/posts/$postId.tsx
import { createFileRoute } from '@tanstack/react-router';

export const Route = createFileRoute('/posts/$postId')({
  component: PostDetailPage,
  loader: ({ params }) => ({
    crumb: `Post ${params.postId}`,
  }),
});

function PostDetailPage() {
  const { postId } = Route.useParams();
  return <PostDetail id={Number(postId)} />;
}
```

### Search Params

```tsx
// routes/posts/index.tsx
import { createFileRoute } from '@tanstack/react-router';
import { z } from 'zod';

const searchSchema = z.object({
  page: z.number().default(1),
  limit: z.number().default(20),
  search: z.string().optional(),
  category: z.string().optional(),
});

export const Route = createFileRoute('/posts/')({
  component: PostsPage,
  validateSearch: searchSchema,
});

function PostsPage() {
  const { page, limit, search, category } = Route.useSearch();
  return <PostsList page={page} limit={limit} search={search} />;
}
```

### Navigation

```tsx
import { useNavigate, Link } from '@tanstack/react-router';

// Declarative
<Link to="/posts">All Posts</Link>
<Link to="/posts/$postId" params={{ postId: '123' }}>Post 123</Link>
<Link to="/posts" search={{ category: 'tech' }}>Tech Posts</Link>

// Programmatic
const navigate = useNavigate();

navigate({ to: '/posts/$postId', params: { postId: '123' } });
navigate({ to: '/posts', search: { page: 2 } });
navigate({ to: '/', replace: true });
```

### Protected Routes

```tsx
// routes/_authenticated.tsx
import { createFileRoute, Outlet, redirect } from '@tanstack/react-router';

export const Route = createFileRoute('/_authenticated')({
  beforeLoad: async ({ context }) => {
    if (!context.auth.isAuthenticated) {
      throw redirect({
        to: '/login',
        search: { redirect: location.pathname },
      });
    }
  },
  component: () => <Outlet />,
});
```

### File Structure

```
routes/
├── __root.tsx              # Root layout
├── index.tsx               # Home (/)
├── login.tsx               # /login
├── _authenticated.tsx      # Protected layout
├── _authenticated/
│   ├── dashboard.tsx       # /dashboard
│   └── settings.tsx        # /settings
└── posts/
    ├── index.tsx           # /posts
    └── $postId.tsx         # /posts/:postId
```

---

## React Router DOM v6

Declarative routing for React applications.

### Setup

```bash
npm install react-router-dom
```

### Router Configuration

```tsx
// app/router/index.tsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import { lazy, Suspense } from 'react';

const HomePage = lazy(() => import('@/pages/home'));
const PostsPage = lazy(() => import('@/pages/posts'));
const PostDetailPage = lazy(() => import('@/pages/posts/[id]'));

const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    errorElement: <ErrorPage />,
    children: [
      { index: true, element: <HomePage /> },
      {
        path: 'posts',
        children: [
          { index: true, element: <PostsPage /> },
          { path: ':postId', element: <PostDetailPage /> },
        ],
      },
    ],
  },
]);

export const AppRouter = () => (
  <Suspense fallback={<LoadingSpinner />}>
    <RouterProvider router={router} />
  </Suspense>
);
```

### Root Layout

```tsx
// layouts/RootLayout.tsx
import { Outlet, ScrollRestoration } from 'react-router-dom';
import { Header } from '@/widgets/header';
import { Sidebar } from '@/widgets/sidebar';

export const RootLayout: React.FC = () => (
  <div className="min-h-screen">
    <Header />
    <div className="flex">
      <Sidebar />
      <main className="flex-1 p-6">
        <Outlet />
      </main>
    </div>
    <ScrollRestoration />
  </div>
);
```

### useParams

```tsx
import { useParams } from 'react-router-dom';

export const PostDetailPage: React.FC = () => {
  const { postId } = useParams<{ postId: string }>();
  return <PostDetail id={Number(postId)} />;
};
```

### useSearchParams

```tsx
import { useSearchParams } from 'react-router-dom';

export const PostsPage: React.FC = () => {
  const [searchParams, setSearchParams] = useSearchParams();

  const page = Number(searchParams.get('page')) || 1;
  const search = searchParams.get('search') || '';

  const handlePageChange = (newPage: number) => {
    setSearchParams({ page: String(newPage), search });
  };

  return <PostsList page={page} search={search} onPageChange={handlePageChange} />;
};
```

### Navigation

```tsx
import { useNavigate, Link, NavLink } from 'react-router-dom';

// Declarative
<Link to="/posts">All Posts</Link>
<Link to={`/posts/${postId}`}>Post Detail</Link>
<Link to="/posts" state={{ from: 'home' }}>With State</Link>

// Active styling
<NavLink
  to="/posts"
  className={({ isActive }) =>
    cn('px-4 py-2', isActive && 'bg-primary text-white')
  }
>
  Posts
</NavLink>

// Programmatic
const navigate = useNavigate();

navigate('/posts');
navigate(`/posts/${postId}`);
navigate('/posts', { replace: true });
navigate(-1); // Go back
navigate('/login', { state: { from: location.pathname } });
```

### Protected Routes

```tsx
// components/ProtectedRoute.tsx
import { Navigate, useLocation } from 'react-router-dom';
import { useAuth } from '@/features/auth';

interface ProtectedRouteProps {
  children: React.ReactNode;
}

export const ProtectedRoute: React.FC<ProtectedRouteProps> = ({ children }) => {
  const { isAuthenticated } = useAuth();
  const location = useLocation();

  if (!isAuthenticated) {
    return <Navigate to="/login" state={{ from: location.pathname }} replace />;
  }

  return <>{children}</>;
};

// Usage in router config
{
  path: 'dashboard',
  element: (
    <ProtectedRoute>
      <DashboardPage />
    </ProtectedRoute>
  ),
}
```

### Data Loading (Loaders)

```tsx
// With loaders (React Router v6.4+)
const router = createBrowserRouter([
  {
    path: '/posts/:postId',
    element: <PostDetailPage />,
    loader: async ({ params }) => {
      const post = await postApi.getPost(params.postId!);
      return { post };
    },
  },
]);

// In component
import { useLoaderData } from 'react-router-dom';

export const PostDetailPage: React.FC = () => {
  const { post } = useLoaderData() as { post: Post };
  return <PostDetail post={post} />;
};
```

### Actions (Form Submissions)

```tsx
// Router config
{
  path: '/posts/new',
  element: <CreatePostPage />,
  action: async ({ request }) => {
    const formData = await request.formData();
    const title = formData.get('title') as string;
    const content = formData.get('content') as string;
    await postApi.createPost({ title, content });
    return redirect('/posts');
  },
}

// In component
import { Form } from 'react-router-dom';

export const CreatePostPage: React.FC = () => (
  <Form method="post">
    <input name="title" />
    <textarea name="content" />
    <button type="submit">Create</button>
  </Form>
);
```

---

## When to Use Each

### TanStack Router
- Type-safe routing needed
- File-based routing preferred
- Complex search params validation
- First-class TypeScript support
- New projects

### React Router DOM
- Existing project using React Router
- Simpler routing needs
- Team familiarity
- More mature ecosystem
- Data loaders/actions pattern

---

## Common Patterns

### Breadcrumbs (Both)

```tsx
// TanStack Router
import { useMatches } from '@tanstack/react-router';

export function useBreadcrumbs() {
  const matches = useMatches();
  return matches
    .filter((match) => match.loaderData?.crumb)
    .map((match) => ({
      label: match.loaderData.crumb,
      path: match.pathname,
    }));
}

// React Router DOM
import { useMatches } from 'react-router-dom';

export function useBreadcrumbs() {
  const matches = useMatches();
  return matches
    .filter((match) => match.handle?.crumb)
    .map((match) => ({
      label: match.handle.crumb,
      path: match.pathname,
    }));
}
```

### Route Guards

```tsx
// Check permissions before route access
const checkPermission = (permission: string) => {
  return ({ context }: { context: RouterContext }) => {
    if (!context.auth.permissions.includes(permission)) {
      throw redirect({ to: '/unauthorized' });
    }
  };
};

// TanStack Router
export const Route = createFileRoute('/admin')({
  beforeLoad: checkPermission('admin'),
  component: AdminPage,
});
```

---

## Routing Checklist

- [ ] Choose router (TanStack Router or React Router DOM)
- [ ] Set up route configuration
- [ ] Implement protected routes
- [ ] Add error boundaries
- [ ] Configure lazy loading
- [ ] Set up breadcrumbs (if needed)
- [ ] Handle 404 pages
- [ ] Implement scroll restoration
