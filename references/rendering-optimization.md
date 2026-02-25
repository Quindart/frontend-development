# Rendering Optimization

React rendering performance patterns based on Vercel best practices for efficient component rendering and optimal user experience.

---

## Hoist Static JSX

Define static elements outside components to prevent re-creation on every render:

```tsx
// BAD - Static elements recreated every render
export const ProductCard: React.FC<{ product: Product }> = ({ product }) => {
  return (
    <div className="p-4 border rounded">
      <span className="text-xs text-muted-foreground">Featured</span>
      <h3 className="font-semibold">{product.name}</h3>
      <p className="text-sm">{product.description}</p>
    </div>
  );
};

// GOOD - Static JSX hoisted outside component
const FeaturedBadge = <span className="text-xs text-muted-foreground">Featured</span>;

export const ProductCard: React.FC<{ product: Product }> = ({ product }) => {
  return (
    <div className="p-4 border rounded">
      {FeaturedBadge}
      <h3 className="font-semibold">{product.name}</h3>
      <p className="text-sm">{product.description}</p>
    </div>
  );
};
```

**When to Apply:**
- Static decorative elements (badges, icons, labels)
- Unchanging layout wrappers
- Fixed text content that never changes

---

## Content Visibility for Long Lists

Apply `content-visibility: auto` to defer rendering of off-screen content:

```tsx
// CSS-only approach for lightweight list optimization
// styles.css or Tailwind config
.list-item-deferred {
  content-visibility: auto;
  contain-intrinsic-size: 0 80px; /* estimated height */
}
```

```tsx
// React component usage
export const LongList: React.FC<{ items: Item[] }> = ({ items }) => {
  return (
    <div className="space-y-2">
      {items.map((item) => (
        <div
          key={item.id}
          className="p-4 border rounded"
          style={{
            contentVisibility: 'auto',
            containIntrinsicSize: '0 80px',
          }}
        >
          <h3 className="font-medium">{item.title}</h3>
          <p className="text-sm text-muted-foreground">{item.description}</p>
        </div>
      ))}
    </div>
  );
};
```

**Note:** TanStack Virtual is preferred for complex lists with dynamic heights, but `content-visibility` is a lightweight CSS alternative for simple cases.

**Browser Support:**
- Chrome 85+, Edge 85+, Opera 71+
- Firefox 124+ (partial support)
- Safari: Not supported (falls back gracefully)

---

## Prevent Hydration Mismatch

Use synchronous inline scripts to set initial states (like themes) based on localStorage to prevent flickering on page load:

```tsx
// In your HTML head or _document.tsx (Next.js)
// This script runs BEFORE React hydration
<script
  dangerouslySetInnerHTML={{
    __html: `
      (function() {
        try {
          var theme = localStorage.getItem('theme');
          if (theme === 'dark' || (!theme && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
            document.documentElement.classList.add('dark');
          }
        } catch (e) {}
      })();
    `,
  }}
/>
```

```tsx
// Theme provider that reads from already-set class
export const ThemeProvider: React.FC<{ children: React.ReactNode }> = ({
  children,
}) => {
  const [theme, setTheme] = useState<'light' | 'dark'>(() => {
    // Read from DOM to match what inline script set
    if (typeof document !== 'undefined') {
      return document.documentElement.classList.contains('dark') ? 'dark' : 'light';
    }
    return 'light';
  });

  const toggleTheme = useCallback(() => {
    const newTheme = theme === 'dark' ? 'light' : 'dark';
    setTheme(newTheme);
    localStorage.setItem('theme', newTheme);
    document.documentElement.classList.toggle('dark', newTheme === 'dark');
  }, [theme]);

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};
```

**Why This Works:**
- Inline script runs synchronously before React hydration
- No flash of wrong theme during initial render
- Server HTML matches client initial state

---

## startTransition for Non-Urgent Updates

Wrap non-urgent updates in `startTransition` to keep UI responsive during expensive state updates:

```tsx
import { useState, useTransition, useDeferredValue } from 'react';

export const SearchableList: React.FC<{ items: Item[] }> = ({ items }) => {
  const [searchTerm, setSearchTerm] = useState('');
  const [isPending, startTransition] = useTransition();

  // Deferred value for expensive filtering
  const deferredSearch = useDeferredValue(searchTerm);

  const filteredItems = useMemo(() => {
    return items.filter((item) =>
      item.name.toLowerCase().includes(deferredSearch.toLowerCase())
    );
  }, [items, deferredSearch]);

  const handleSearchChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value;

    // Input update is urgent - happens immediately
    setSearchTerm(value);

    // Heavy filtering can be deferred
    startTransition(() => {
      // Any expensive state updates here
    });
  };

  return (
    <div className="space-y-4">
      <input
        type="text"
        value={searchTerm}
        onChange={handleSearchChange}
        placeholder="Search..."
        className="w-full border rounded px-3 py-2"
      />

      {isPending && (
        <div className="text-sm text-muted-foreground">Updating...</div>
      )}

      <div className={cn('space-y-2', isPending && 'opacity-70')}>
        {filteredItems.map((item) => (
          <div key={item.id} className="p-2 border rounded">
            {item.name}
          </div>
        ))}
      </div>
    </div>
  );
};
```

**When to Use:**
- Search/filter with large datasets
- Tab switching with heavy content
- Navigation state changes
- Any update that doesn't need immediate visual feedback

---

## Explicit Conditionals

Use ternary operators to prevent rendering falsy values like `0`:

```tsx
// BAD - Renders "0" when count is 0
export const NotificationBadge: React.FC<{ count: number }> = ({ count }) => {
  return (
    <div>
      {count && <span className="badge">{count}</span>}
    </div>
  );
};
// When count = 0, this renders: <div>0</div>

// GOOD - Explicit ternary prevents rendering falsy values
export const NotificationBadge: React.FC<{ count: number }> = ({ count }) => {
  return (
    <div>
      {count > 0 ? <span className="badge">{count}</span> : null}
    </div>
  );
};

// GOOD - Boolean conversion
export const NotificationBadge: React.FC<{ count: number }> = ({ count }) => {
  return (
    <div>
      {!!count && <span className="badge">{count}</span>}
    </div>
  );
};
```

**Common Pitfalls with `&&` Operator:**

```tsx
// These render unexpected values:
{0 && <Component />}           // Renders: 0
{'' && <Component />}          // Renders: (empty string - OK)
{NaN && <Component />}         // Renders: NaN
{null && <Component />}        // Renders: null (OK - React ignores)
{undefined && <Component />}   // Renders: undefined (OK - React ignores)

// Safe patterns:
{count > 0 && <Component />}   // Explicit comparison
{!!count && <Component />}     // Boolean conversion
{count ? <Component /> : null} // Ternary
{Boolean(count) && <Component />} // Explicit Boolean
```

---

## Animate Wrappers, Not SVG

Apply CSS animations to wrapper `div` rather than SVG elements to enable GPU hardware acceleration:

```tsx
// BAD - Animation on SVG element (CPU-bound)
export const LoadingSpinner: React.FC = () => {
  return (
    <svg
      className="animate-spin h-8 w-8"
      viewBox="0 0 24 24"
    >
      <circle
        cx="12"
        cy="12"
        r="10"
        stroke="currentColor"
        strokeWidth="4"
        fill="none"
      />
    </svg>
  );
};

// GOOD - Animation on wrapper div (GPU-accelerated)
export const LoadingSpinner: React.FC = () => {
  return (
    <div className="animate-spin h-8 w-8">
      <svg viewBox="0 0 24 24" className="h-full w-full">
        <circle
          cx="12"
          cy="12"
          r="10"
          stroke="currentColor"
          strokeWidth="4"
          fill="none"
        />
      </svg>
    </div>
  );
};
```

**Why This Works:**
- CSS transforms on `div` elements use GPU acceleration
- SVG animations often fall back to CPU rendering
- Reduces main thread work during animations

**Best Practices:**
- Use `transform` and `opacity` for animations (GPU-friendly)
- Avoid animating `width`, `height`, `top`, `left` (trigger layout)
- Apply `will-change` sparingly for complex animations

---

## SVG Optimization

Reduce coordinate precision in SVGs to 1 decimal place for significant file size reduction:

```tsx
// BAD - High precision coordinates (larger file size)
<svg viewBox="0 0 100 100">
  <path d="M 12.847362 45.928471 L 67.192847 23.847291 C 89.284719 12.384729..." />
</svg>

// GOOD - Reduced precision (smaller file size, same visual quality)
<svg viewBox="0 0 100 100">
  <path d="M 12.8 45.9 L 67.2 23.8 C 89.3 12.4..." />
</svg>
```

**Optimization Tools:**
- SVGO (CLI/Node): `svgo input.svg -o output.svg --precision=1`
- SVGOMG (online): https://jakearchibald.github.io/svgomg/
- Vite/Webpack plugins: `vite-plugin-svgo`, `svgo-loader`

**SVGO Configuration Example:**

```javascript
// svgo.config.js
module.exports = {
  plugins: [
    {
      name: 'preset-default',
      params: {
        overrides: {
          cleanupNumericValues: {
            floatPrecision: 1,
          },
          convertPathData: {
            floatPrecision: 1,
          },
        },
      },
    },
    'removeXMLNS',
    'removeDimensions',
  ],
};
```

**File Size Impact:**
- Typical reduction: 20-40% smaller SVG files
- No visible quality difference at normal viewing sizes
- Especially effective for complex illustrations and icons

---

## Activity Component (React 19+)

Use `<Activity>` to toggle visibility while preserving component state, as an alternative to conditional rendering that destroys state:

```tsx
import { Activity } from 'react';

// BAD - Conditional rendering destroys state
export const TabPanel: React.FC<{ activeTab: string }> = ({ activeTab }) => {
  return (
    <div>
      {activeTab === 'dashboard' && <Dashboard />}
      {activeTab === 'settings' && <Settings />}
      {activeTab === 'profile' && <Profile />}
    </div>
  );
};
// Each tab remounts when switching, losing internal state

// GOOD - Activity preserves state (React 19+)
export const TabPanel: React.FC<{ activeTab: string }> = ({ activeTab }) => {
  return (
    <div>
      <Activity mode={activeTab === 'dashboard' ? 'visible' : 'hidden'}>
        <Dashboard />
      </Activity>
      <Activity mode={activeTab === 'settings' ? 'visible' : 'hidden'}>
        <Settings />
      </Activity>
      <Activity mode={activeTab === 'profile' ? 'visible' : 'hidden'}>
        <Profile />
      </Activity>
    </div>
  );
};
// Tabs maintain their internal state when hidden
```

**Activity Modes:**
- `visible`: Component renders normally
- `hidden`: Component stays mounted but hidden (CSS display: none)

**When to Use:**
- Tab interfaces where state should persist
- Multi-step forms with back navigation
- Toggle panels with form inputs
- Any UI where users expect state to persist when switching views

**Fallback for React 18:**

```tsx
// CSS-based visibility toggle (maintains state)
export const TabPanel: React.FC<{ activeTab: string }> = ({ activeTab }) => {
  return (
    <div>
      <div className={cn(activeTab !== 'dashboard' && 'hidden')}>
        <Dashboard />
      </div>
      <div className={cn(activeTab !== 'settings' && 'hidden')}>
        <Settings />
      </div>
      <div className={cn(activeTab !== 'profile' && 'hidden')}>
        <Profile />
      </div>
    </div>
  );
};
```

**Note:** All hidden components still exist in the DOM and React tree, so use sparingly for memory-intensive components.

---

## Rendering Optimization Checklist

### Static Content
- [ ] Hoist static JSX elements outside components
- [ ] Move unchanging arrays/objects to module scope
- [ ] Use constants for static configuration

### List Performance
- [ ] Apply `content-visibility: auto` for simple long lists
- [ ] Use TanStack Virtual for complex/dynamic lists (100+ items)
- [ ] Set `contain-intrinsic-size` for content-visibility

### Hydration
- [ ] Use inline scripts for initial state (theme, locale)
- [ ] Match server HTML with client initial state
- [ ] Avoid localStorage reads during SSR

### Transitions
- [ ] Wrap non-urgent updates in `startTransition`
- [ ] Use `useDeferredValue` for expensive derived state
- [ ] Show pending indicators for deferred updates

### Conditionals
- [ ] Use explicit ternaries for numeric conditions
- [ ] Convert to boolean with `!!` or `Boolean()` when needed
- [ ] Avoid `&&` with values that could be `0` or `NaN`

### Animations
- [ ] Apply animations to wrapper divs, not SVG elements
- [ ] Use GPU-friendly properties (`transform`, `opacity`)
- [ ] Avoid animating layout properties (`width`, `height`)

### Assets
- [ ] Optimize SVG coordinate precision (1 decimal place)
- [ ] Use SVGO for automated SVG optimization
- [ ] Remove unnecessary SVG attributes

### State Preservation
- [ ] Use `<Activity>` for tab/panel visibility (React 19+)
- [ ] Fall back to CSS visibility for React 18
- [ ] Consider memory impact of hidden mounted components
