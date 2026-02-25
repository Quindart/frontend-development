---
name: frontend-development
description: Build React/TypeScript frontends with modern patterns. Use for components, Suspense, lazy loading, useSuspenseQuery, MUI v7 styling, TanStack Router, performance optimization.
user-invocable: false
---

# Frontend Development Skill

Modern React 18+ development with Feature Sliced Design, TypeScript, and enterprise-grade patterns.

## When to Use

- Creating React components with TypeScript
- Building pages and features following FSD
- Implementing REST APIs (TanStack Query) or GraphQL (Apollo Client)
- Implementing routing (TanStack Router or React Router DOM)
- Managing state (Zustand, Context)
- Building forms (React Hook Form + Zod)
- Styling with Tailwind CSS and shadcn/ui
- Writing tests (Vitest, React Testing Library)
- Building component documentation (Storybook)

## Technology Stack

| Category | Technologies |
|----------|--------------|
| Framework | React 18+ with TypeScript (strict mode) |
| Architecture | Feature Sliced Design (FSD) |
| Styling | Tailwind CSS, cn() utility, cva() |
| UI Libraries | shadcn/ui (custom), Ant Design (enterprise) |
| Routing | TanStack Router (type-safe), React Router DOM v6 |
| REST Data | TanStack Query (useSuspenseQuery) |
| GraphQL | Apollo Client 3.8+ (useSuspenseQuery) |
| Client State | Zustand (global), React Context (shared) |
| Forms | React Hook Form + Zod validation |
| Testing | Vitest, React Testing Library, MSW |
| Component Dev | Storybook 8+, CSF3, Chromatic |
| Meta-Framework | Next.js (App Router, Server Components) |

## Resource Navigation

### Architecture
- `references/fsd-architecture.md` - Feature Sliced Design layers, principles, structure

### Styling & UI
- `references/tailwind-css.md` - Tailwind patterns, cn() utility, responsive design
- `references/ui-libraries.md` - shadcn/ui and Ant Design components

### Routing
- `references/routing.md` - TanStack Router and React Router DOM patterns

### Data Fetching
- `references/data-fetching.md` - TanStack Query for REST APIs
- `references/graphql-apollo.md` - Apollo Client for GraphQL, fragments, subscriptions

### State & Forms
- `references/state-management.md` - Zustand stores, React Context patterns
- `references/forms.md` - React Hook Form + Zod validation

### Quality & Patterns
- `references/react-patterns.md` - React.FC, lazy loading, Suspense, hooks order
- `references/typescript-standards.md` - Strict mode, types, interfaces
- `references/performance.md` - Memoization, code splitting, optimization
- `references/testing.md` - Vitest, React Testing Library, MSW
- `references/accessibility.md` - WCAG, ARIA, keyboard navigation

### Component Development
- `references/storybook.md` - Storybook 8+, CSF3, visual testing, documentation
- `references/component-patterns.md` - Component development patterns

### Performance & Optimization
- `references/bundle-optimization.md` - Barrel avoidance, dynamic imports, intent-based preloading
- `references/waterfall-elimination.md` - Async patterns, Promise.all, parallel fetching
- `references/js-performance.md` - Loop caching, Set/Map lookups, DOM batching
- `references/rendering-optimization.md` - Hoist JSX, content-visibility, startTransition

### Advanced Patterns
- `references/advanced-hooks.md` - useLatest, useEffectEvent, functional updates

### Next.js
- `references/nextjs-server.md` - Server Components, React.cache, after(), streaming

## Best Practices Summary

### Component Pattern (ALWAYS USE)

```tsx
interface MyComponentProps {
  /** User ID to display */
  userId: number;
  /** Optional callback */
  onAction?: () => void;
  /** Additional CSS classes */
  className?: string;
}

export const MyComponent: React.FC<MyComponentProps> = ({
  userId,
  onAction,
  className,
}) => {
  const { data } = useSuspenseQuery({...});

  return (
    <div className={cn('p-4', className)}>
      {data.name}
    </div>
  );
};
```

### Data Fetching Decision

| Backend | Library | Hook |
|---------|---------|------|
| REST API | TanStack Query | `useSuspenseQuery` |
| GraphQL | Apollo Client | `useSuspenseQuery` |

### State Decision

| Need | Solution | Location |
|------|----------|----------|
| Server state (REST) | TanStack Query | `*/api/` |
| Server state (GraphQL) | Apollo Client | `*/api/` |
| Global client state | Zustand | `shared/store/` or `features/*/model/` |
| Shared UI state | React Context | `app/providers/` |
| Form state | React Hook Form | Component level |
| Local UI state | useState | Component level |

## FSD Layer Summary

```
src/
├── app/        # Initialization, providers, routing
├── pages/      # Page components (route compositions)
├── widgets/    # Large UI blocks (Header, Sidebar)
├── features/   # User interactions (LoginForm, CreatePost)
├── entities/   # Business objects (User, Post)
└── shared/     # Utilities, UI kit, API client
```

**Dependencies flow:** `app → pages → widgets → features → entities → shared` (never reverse)

## Key Patterns

### ✅ DO

- Use `React.FC` with typed props and JSDoc
- Use `useSuspenseQuery` (no `isLoading` checks)
- Wrap lazy components with `<SuspenseLoader>`
- Use `cn()` for conditional Tailwind classes
- Use `cva()` for component variants
- Colocate fragments with components (GraphQL)
- Use Zod schemas with React Hook Form
- Write tests with MSW for API mocking
- Implement keyboard navigation
- Use semantic HTML and ARIA attributes

### ❌ DON'T

- No early returns for loading states
- No `any` types
- No inline styles (use Tailwind)
- No cross-layer FSD imports
- No direct API calls in components (use hooks)
- No ignoring accessibility
- No skipping form validation
- No untested critical paths

## Implementation Checklist

**Component:**
1. Define props interface with JSDoc
2. Use React.FC pattern
3. Fetch data with useSuspenseQuery
4. Style with Tailwind + cn()
5. Export from index.ts

**Feature (FSD):**
1. Create slice folder with api/, model/, ui/
2. Define types and Zod schemas
3. Implement API hooks
4. Build UI components
5. Export public API via index.ts

**Form:**
1. Define Zod schema
2. Infer TypeScript type
3. Use useForm with zodResolver
4. Implement field components
5. Handle submission and errors

**GraphQL Feature:**
1. Define fragments close to components
2. Write queries/mutations in .graphql files
3. Run codegen for types
4. Use useSuspenseQuery/useMutation
5. Configure cache policies

## Code Style

- **Indentation:** 2 spaces
- **Quotes:** Single quotes
- **Semicolons:** Always
- **Trailing Commas:** Always
- **Import Order:** React → Third-party → FSD layers → Types → Relative

## Summary Checklist

✅ Feature Sliced Design architecture
✅ React.FC with typed props
✅ useSuspenseQuery for data fetching
✅ Apollo Client for GraphQL
✅ Tailwind CSS with cn()
✅ shadcn/ui components
✅ Zustand for global state
✅ React Hook Form + Zod
✅ TypeScript strict mode
✅ Vitest + RTL tests
✅ Storybook with CSF3
✅ Accessible (WCAG AA)
✅ Error boundaries

❌ No any types
❌ No inline styles
❌ No cross-layer imports
❌ No loading early returns
❌ No untested features
❌ No inaccessible components
