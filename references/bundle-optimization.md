# Bundle Optimization

Techniques for reducing JavaScript bundle size and improving load performance based on Vercel React best practices.

---

## Avoid Barrel Files

Barrel files (`index.ts` that re-exports everything) force bundlers to load ALL exports even when you use only one.

```tsx
// BAD - Barrel import loads entire icon library (~200KB+)
import { Check } from 'lucide-react';

// GOOD - Direct path import loads only the Check icon (~1KB)
import { Check } from 'lucide-react/dist/esm/icons/check';
```

### Common Offenders

```tsx
// BAD - Barrel imports
import { Button, Input, Card } from '@/shared/ui';
import { formatDate, formatCurrency } from '@/shared/utils';
import { useAuth, useUser } from '@/features/auth';

// GOOD - Direct imports
import { Button } from '@/shared/ui/button';
import { Input } from '@/shared/ui/input';
import { Card } from '@/shared/ui/card';
import { formatDate } from '@/shared/utils/date';
import { formatCurrency } from '@/shared/utils/currency';
import { useAuth } from '@/features/auth/hooks/useAuth';
```

**Why it matters:**
- Tree-shaking can fail with barrel files
- Bundlers may include unused code
- Initial bundle size increases significantly
- Slower page loads, especially on mobile

---

## Dynamic Imports

Use dynamic imports for heavy components that are not needed immediately.

### Next.js Dynamic Import

```tsx
import dynamic from 'next/dynamic';
import { Loader2 } from 'lucide-react';

// Heavy component loaded on demand
const CodeEditor = dynamic(
  () => import('@/features/editor/ui/CodeEditor'),
  {
    ssr: false, // Disable SSR for client-only components
    loading: () => (
      <div className="flex items-center justify-center h-64">
        <Loader2 className="h-8 w-8 animate-spin text-muted-foreground" />
      </div>
    ),
  }
);

const ChartComponent = dynamic(
  () => import('@/shared/ui/chart').then((mod) => mod.Chart),
  { ssr: false }
);

export const EditorPage: React.FC = () => {
  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">Code Editor</h1>
      <CodeEditor />
    </div>
  );
};
```

### React.lazy (Non-Next.js)

```tsx
import { lazy, Suspense } from 'react';
import { Loader2 } from 'lucide-react';

// Lazy load heavy components
const RichTextEditor = lazy(() => import('./RichTextEditor'));
const DataVisualization = lazy(() => import('./DataVisualization'));

export const ContentPage: React.FC = () => {
  return (
    <div className="space-y-6">
      <Suspense
        fallback={
          <div className="flex items-center justify-center h-48">
            <Loader2 className="h-6 w-6 animate-spin" />
          </div>
        }
      >
        <RichTextEditor />
      </Suspense>
    </div>
  );
};
```

**When to use dynamic imports:**
- Code editors (Monaco, CodeMirror)
- Chart libraries (Recharts, Chart.js, D3)
- Rich text editors (TipTap, Slate, Quill)
- PDF viewers
- Map components (Mapbox, Google Maps)
- Heavy data tables
- Modals and dialogs not immediately visible

---

## Defer Third-Party Scripts

Load analytics, logging, and non-critical scripts after hydration to avoid blocking the main thread.

### Using next/dynamic

```tsx
import dynamic from 'next/dynamic';

// Load analytics after hydration
const Analytics = dynamic(
  () => import('@/shared/lib/analytics').then((mod) => mod.AnalyticsProvider),
  { ssr: false }
);

const ErrorTracking = dynamic(
  () => import('@/shared/lib/error-tracking').then((mod) => mod.ErrorBoundary),
  { ssr: false }
);

export const App: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  return (
    <ErrorTracking>
      <Analytics>{children}</Analytics>
    </ErrorTracking>
  );
};
```

### Using useEffect for Deferred Loading

```tsx
import { useEffect } from 'react';

export const DeferredAnalytics: React.FC = () => {
  useEffect(() => {
    // Load after component mounts (post-hydration)
    const loadAnalytics = async () => {
      const { initAnalytics } = await import('@/shared/lib/analytics');
      initAnalytics({
        apiKey: process.env.NEXT_PUBLIC_ANALYTICS_KEY,
      });
    };

    // Delay non-critical scripts
    const timeoutId = setTimeout(loadAnalytics, 2000);

    return () => clearTimeout(timeoutId);
  }, []);

  return null;
};

// Usage in layout
export const RootLayout: React.FC<{ children: React.ReactNode }> = ({
  children,
}) => {
  return (
    <>
      {children}
      <DeferredAnalytics />
    </>
  );
};
```

### Using requestIdleCallback

```tsx
import { useEffect } from 'react';

export const useDeferredScript = (loadFn: () => Promise<void>) => {
  useEffect(() => {
    // Use requestIdleCallback for truly non-blocking load
    if ('requestIdleCallback' in window) {
      const idleCallbackId = requestIdleCallback(
        () => {
          loadFn();
        },
        { timeout: 5000 }
      );

      return () => cancelIdleCallback(idleCallbackId);
    } else {
      // Fallback for Safari
      const timeoutId = setTimeout(loadFn, 2000);
      return () => clearTimeout(timeoutId);
    }
  }, [loadFn]);
};

// Usage
const loadHotjar = async () => {
  const { initHotjar } = await import('@/shared/lib/hotjar');
  initHotjar();
};

export const AnalyticsLoader: React.FC = () => {
  useDeferredScript(loadHotjar);
  return null;
};
```

---

## Intent-Based Preloading

Trigger imports on hover or focus to reduce perceived latency when user is likely to interact.

### Preload on Hover

```tsx
import { useState, useCallback } from 'react';
import { Button } from '@/shared/ui/button';

// Module-level promise to avoid multiple imports
let modalPromise: Promise<typeof import('./SettingsModal')> | null = null;

const preloadSettingsModal = () => {
  if (!modalPromise) {
    modalPromise = import('./SettingsModal');
  }
  return modalPromise;
};

export const SettingsButton: React.FC = () => {
  const [SettingsModal, setSettingsModal] = useState<React.ComponentType | null>(
    null
  );
  const [isOpen, setIsOpen] = useState(false);

  const handleMouseEnter = useCallback(() => {
    // Preload on hover - user likely to click
    preloadSettingsModal();
  }, []);

  const handleClick = useCallback(async () => {
    const module = await preloadSettingsModal();
    setSettingsModal(() => module.SettingsModal);
    setIsOpen(true);
  }, []);

  return (
    <>
      <Button
        onMouseEnter={handleMouseEnter}
        onFocus={handleMouseEnter}
        onClick={handleClick}
      >
        Settings
      </Button>
      {SettingsModal && isOpen && (
        <SettingsModal onClose={() => setIsOpen(false)} />
      )}
    </>
  );
};
```

### Preload with Custom Hook

```tsx
import { useCallback, useRef } from 'react';

type ModuleLoader<T> = () => Promise<{ default: T }>;

export const usePreloadedComponent = <T extends React.ComponentType<any>>(
  loader: ModuleLoader<T>
) => {
  const moduleRef = useRef<T | null>(null);
  const promiseRef = useRef<Promise<{ default: T }> | null>(null);

  const preload = useCallback(() => {
    if (!promiseRef.current) {
      promiseRef.current = loader();
      promiseRef.current.then((mod) => {
        moduleRef.current = mod.default;
      });
    }
  }, [loader]);

  const load = useCallback(async () => {
    if (moduleRef.current) {
      return moduleRef.current;
    }
    preload();
    const mod = await promiseRef.current!;
    return mod.default;
  }, [preload]);

  return { preload, load, Component: moduleRef.current };
};

// Usage
export const CreateUserButton: React.FC = () => {
  const { preload, load } = usePreloadedComponent(
    () => import('./CreateUserModal')
  );
  const [Modal, setModal] = useState<React.ComponentType<any> | null>(null);
  const [isOpen, setIsOpen] = useState(false);

  const handleClick = async () => {
    const LoadedModal = await load();
    setModal(() => LoadedModal);
    setIsOpen(true);
  };

  return (
    <>
      <Button onMouseEnter={preload} onFocus={preload} onClick={handleClick}>
        Create User
      </Button>
      {Modal && isOpen && <Modal onClose={() => setIsOpen(false)} />}
    </>
  );
};
```

### Link Prefetching

```tsx
import Link from 'next/link';

// Next.js automatically prefetches links in viewport
// Use prefetch={false} for low-priority routes
export const Navigation: React.FC = () => {
  return (
    <nav className="flex gap-4">
      {/* High priority - prefetch by default */}
      <Link href="/dashboard">Dashboard</Link>

      {/* Low priority - disable prefetch */}
      <Link href="/admin/settings" prefetch={false}>
        Admin Settings
      </Link>

      {/* Manual prefetch on hover */}
      <Link
        href="/reports"
        prefetch={false}
        onMouseEnter={(e) => {
          const link = e.currentTarget;
          link.setAttribute('data-prefetch', 'true');
        }}
      >
        Reports
      </Link>
    </nav>
  );
};
```

---

## Conditional Loading

Only load features when they are actually needed. Avoid bundling unused functionality.

### Feature-Based Loading

```tsx
import { useEffect, useState } from 'react';

interface FeatureFlags {
  enableAdvancedEditor: boolean;
  enableAnalyticsDashboard: boolean;
  enableExport: boolean;
}

export const EditorWithFeatures: React.FC<{ features: FeatureFlags }> = ({
  features,
}) => {
  const [AdvancedToolbar, setAdvancedToolbar] = useState<React.ComponentType | null>(null);
  const [ExportPanel, setExportPanel] = useState<React.ComponentType | null>(null);

  useEffect(() => {
    // Only load if feature is enabled
    if (features.enableAdvancedEditor) {
      import('./AdvancedToolbar').then((mod) => {
        setAdvancedToolbar(() => mod.AdvancedToolbar);
      });
    }
  }, [features.enableAdvancedEditor]);

  useEffect(() => {
    if (features.enableExport) {
      import('./ExportPanel').then((mod) => {
        setExportPanel(() => mod.ExportPanel);
      });
    }
  }, [features.enableExport]);

  return (
    <div className="space-y-4">
      {AdvancedToolbar && <AdvancedToolbar />}
      <MainEditor />
      {ExportPanel && <ExportPanel />}
    </div>
  );
};
```

### Role-Based Loading

```tsx
import { useEffect, useState } from 'react';
import { useAuthStore } from '@/features/auth';

export const AdminDashboard: React.FC = () => {
  const { user } = useAuthStore();
  const [AdminPanel, setAdminPanel] = useState<React.ComponentType | null>(null);

  useEffect(() => {
    // Only load admin components for admin users
    if (user?.role === 'admin') {
      import('./AdminPanel').then((mod) => {
        setAdminPanel(() => mod.AdminPanel);
      });
    }
  }, [user?.role]);

  return (
    <div className="space-y-6">
      <UserDashboard />
      {AdminPanel && <AdminPanel />}
    </div>
  );
};
```

### Device-Based Loading

```tsx
import { useEffect, useState } from 'react';

export const ResponsiveTable: React.FC<{ data: any[] }> = ({ data }) => {
  const [TableComponent, setTableComponent] = useState<React.ComponentType<any> | null>(null);

  useEffect(() => {
    const isMobile = window.innerWidth < 768;

    if (isMobile) {
      // Load lightweight mobile list
      import('./MobileList').then((mod) => {
        setTableComponent(() => mod.MobileList);
      });
    } else {
      // Load full-featured data table
      import('./DataTable').then((mod) => {
        setTableComponent(() => mod.DataTable);
      });
    }
  }, []);

  if (!TableComponent) {
    return <div className="animate-pulse h-64 bg-muted rounded" />;
  }

  return <TableComponent data={data} />;
};
```

---

## Analyzing Bundle Size

### Using Next.js Bundle Analyzer

```bash
# Install
npm install @next/bundle-analyzer

# next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});

module.exports = withBundleAnalyzer({
  // your config
});

# Run analysis
ANALYZE=true npm run build
```

### Import Cost Visualization

```tsx
// Use VSCode extension "Import Cost" to see import sizes inline

// Shows: 245KB (gzipped: 78KB) - TOO BIG
import moment from 'moment';

// Shows: 2KB (gzipped: 0.8KB) - Much better
import { format } from 'date-fns';

// Shows: 180KB - Entire library
import * as Yup from 'yup';

// Shows: 12KB - Only what you need
import { object, string, number } from 'yup';
```

---

## Bundle Optimization Checklist

- [ ] Import from specific paths, not barrel files
- [ ] Use `next/dynamic` with `ssr: false` for heavy components
- [ ] Defer third-party scripts until after hydration
- [ ] Preload modals and heavy features on hover/focus
- [ ] Conditionally load features based on flags/roles/device
- [ ] Analyze bundle with `@next/bundle-analyzer`
- [ ] Check import sizes with Import Cost extension
- [ ] Replace heavy libraries with lighter alternatives (moment -> date-fns)
- [ ] Split routes into separate chunks
- [ ] Lazy load images and below-fold content
