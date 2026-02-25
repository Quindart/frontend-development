# Storybook Reference

Component-driven development, visual testing, and documentation with Storybook 8+.

## Setup (React + TypeScript + Vite)

### Installation

```bash
npx storybook@latest init
```

### Configuration (.storybook/main.ts)

```typescript
import type { StorybookConfig } from '@storybook/react-vite';

const config: StorybookConfig = {
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  addons: [
    '@storybook/addon-essentials',
    '@storybook/addon-a11y',
    '@storybook/addon-interactions',
    '@chromatic-com/storybook',
  ],
  framework: {
    name: '@storybook/react-vite',
    options: {},
  },
  docs: {
    autodocs: 'tag',
  },
  async viteFinal(config) {
    const { mergeConfig } = await import('vite');
    const { default: tailwindcss } = await import('@tailwindcss/vite');
    return mergeConfig(config, {
      plugins: [tailwindcss()],
    });
  },
};

export default config;
```

### Preview (.storybook/preview.ts)

```typescript
import type { Preview } from '@storybook/react';
import '../src/index.css';

const preview: Preview = {
  parameters: {
    controls: {
      matchers: {
        color: /(background|color)$/i,
        date: /Date$/i,
      },
    },
    layout: 'centered',
  },
  tags: ['autodocs'],
  decorators: [
    (Story) => (
      <div className="font-sans antialiased">
        <Story />
      </div>
    ),
  ],
};

export default preview;
```

---

## CSF3 Story Format

### Basic Story Structure

```typescript
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta = {
  component: Button,
  title: 'Components/Button',
  tags: ['autodocs'],
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = {
  args: {
    variant: 'primary',
    children: 'Click me',
  },
};

export const WithCustomRender: Story = {
  args: { variant: 'primary' },
  render: (args) => (
    <Button {...args}>
      <Icon name="check" />
      Submit
    </Button>
  ),
};
```

### TypeScript Pattern

```typescript
// Use `satisfies` for type inference + validation
const meta = {
  component: Button,
  title: 'Components/Button',
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary'] as const,
    },
  },
  args: {
    children: 'Button',
  },
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;
```

---

## Args and ArgTypes

### Control Types

| Type | Usage |
|------|-------|
| `boolean` | `{ control: 'boolean' }` |
| `number` | `{ control: { type: 'number', min: 0, max: 100 } }` |
| `range` | `{ control: { type: 'range', min: 0, max: 100 } }` |
| `text` | `{ control: 'text' }` |
| `color` | `{ control: 'color' }` |
| `date` | `{ control: 'date' }` |
| `object` | `{ control: 'object' }` |
| `select` | `{ control: 'select', options: ['a', 'b'] }` |
| `radio` | `{ control: 'radio', options: ['a', 'b'] }` |
| `file` | `{ control: { type: 'file', accept: '.png' } }` |

### ArgTypes Example

```typescript
import { fn } from '@storybook/test';

const meta = {
  component: Button,
  args: {
    onClick: fn(),
  },
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'outline', 'ghost'],
      description: 'Button variant style',
    },
    size: {
      control: 'radio',
      options: ['sm', 'md', 'lg'],
    },
    disabled: {
      control: 'boolean',
    },
    backgroundColor: {
      control: 'color',
      table: { category: 'Colors' },
    },
    className: {
      table: { disable: true }, // Hide from controls
    },
    onClick: {
      table: { category: 'Events' },
    },
  },
} satisfies Meta<typeof Button>;
```

---

## Decorators

### Global Decorators (.storybook/preview.ts)

```typescript
import type { Preview } from '@storybook/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient();

const preview: Preview = {
  decorators: [
    // Provider decorator
    (Story) => (
      <QueryClientProvider client={queryClient}>
        <Story />
      </QueryClientProvider>
    ),
    // Layout decorator
    (Story) => (
      <div className="p-4">
        <Story />
      </div>
    ),
  ],
};
```

### Theme Switching with Globals

```typescript
const preview: Preview = {
  globalTypes: {
    theme: {
      description: 'Global theme',
      toolbar: {
        title: 'Theme',
        icon: 'paintbrush',
        items: ['light', 'dark'],
        dynamicTitle: true,
      },
    },
  },
  initialGlobals: {
    theme: 'light',
  },
  decorators: [
    (Story, context) => {
      const theme = context.globals.theme;
      return (
        <div className={theme === 'dark' ? 'dark' : ''}>
          <Story />
        </div>
      );
    },
  ],
};
```

### Story-Level Decorator

```typescript
export const WithWrapper: Story = {
  decorators: [
    (Story) => (
      <div className="custom-wrapper">
        <Story />
      </div>
    ),
  ],
};
```

---

## Play Functions (Interaction Testing)

### Basic Interactions

```typescript
import { userEvent, within, expect } from '@storybook/test';

export const FilledForm: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);

    await userEvent.type(canvas.getByTestId('email'), 'test@example.com');
    await userEvent.type(canvas.getByTestId('password'), 'password123');
    await userEvent.click(canvas.getByRole('button'));

    await expect(canvas.getByText('Success!')).toBeInTheDocument();
  },
};
```

### With Steps and Mock Functions

```typescript
import { userEvent, waitFor, within, expect, fn } from '@storybook/test';

const meta = {
  component: Form,
  args: {
    onSubmit: fn(),
  },
} satisfies Meta<typeof Form>;

export const Submitted: Story = {
  play: async ({ args, canvasElement, step }) => {
    const canvas = within(canvasElement);

    await step('Enter credentials', async () => {
      await userEvent.type(canvas.getByTestId('email'), 'hi@example.com');
      await userEvent.type(canvas.getByTestId('password'), 'secret');
    });

    await step('Submit form', async () => {
      await userEvent.click(canvas.getByRole('button'));
    });

    await waitFor(() => expect(args.onSubmit).toHaveBeenCalled());
  },
};
```

---

## shadcn/ui Integration

### Button Story Example

```typescript
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from '@/components/ui/button';

const meta = {
  title: 'UI/Button',
  component: Button,
  parameters: { layout: 'centered' },
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: ['default', 'destructive', 'outline', 'secondary', 'ghost', 'link'],
    },
    size: {
      control: 'radio',
      options: ['default', 'sm', 'lg', 'icon'],
    },
  },
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Default: Story = {
  args: { children: 'Button', variant: 'default' },
};

export const Destructive: Story = {
  args: { children: 'Delete', variant: 'destructive' },
};

export const Outline: Story = {
  args: { children: 'Outline', variant: 'outline' },
};

export const AllVariants: Story = {
  render: () => (
    <div className="flex gap-2">
      <Button variant="default">Default</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="link">Link</Button>
      <Button variant="destructive">Destructive</Button>
    </div>
  ),
};
```

---

## Documentation (Autodocs and MDX)

### Enable Autodocs

```typescript
const meta = {
  component: Button,
  tags: ['autodocs'], // Enable auto-generated docs
} satisfies Meta<typeof Button>;
```

### Custom MDX Documentation

```mdx
{/* Button.mdx */}
import { Meta, Primary, Controls, Story } from '@storybook/blocks';
import * as ButtonStories from './Button.stories';

<Meta of={ButtonStories} />

# Button

A button triggers an action or event.

## Usage

<Primary />

## Props

<Controls />

## Variants

### Primary

<Story of={ButtonStories.Primary} />

### Secondary

<Story of={ButtonStories.Secondary} />
```

---

## Visual Testing (Chromatic)

### Installation

```bash
npx storybook@latest add @chromatic-com/storybook
```

### Story Configuration

```typescript
export const Primary: Story = {
  parameters: {
    chromatic: {
      viewports: [320, 768, 1200], // Multiple viewport snapshots
      delay: 300, // Wait before snapshot
      disableSnapshot: false,
    },
  },
};
```

---

## Accessibility (a11y)

### Installation

```bash
npx storybook add @storybook/addon-a11y
```

### Configuration

```typescript
const preview: Preview = {
  parameters: {
    a11y: {
      element: 'body',
      config: {
        rules: [
          { id: 'color-contrast', enabled: true },
          { id: 'image-alt', enabled: false }, // Disable specific rule
        ],
      },
    },
  },
};
```

---

## Folder Structure

```
src/
├── components/
│   ├── ui/                    # shadcn/ui components
│   │   ├── button.tsx
│   │   └── button.stories.tsx # Colocated stories
│   └── features/
│       └── LoginForm/
│           ├── LoginForm.tsx
│           ├── LoginForm.stories.tsx
│           └── LoginForm.mdx   # Custom docs
├── stories/
│   └── Introduction.mdx        # Documentation-only
└── .storybook/
    ├── main.ts
    ├── preview.ts
    └── manager.ts
```

---

## Naming Conventions

```typescript
// Hierarchical titles
const meta = {
  title: 'Design System/Atoms/Button', // Category/Subcategory/Component
  component: Button,
} satisfies Meta<typeof Button>;

// Descriptive story names
export const DefaultState: Story = {};
export const DisabledState: Story = { args: { disabled: true } };
export const LoadingState: Story = { args: { loading: true } };
export const WithLeftIcon: Story = {};
```

---

## Commands

```bash
# Development
npm run storybook

# Build static
npm run build-storybook

# Run interaction tests
npm run test-storybook

# Visual testing
npx chromatic --project-token=<token>

# Upgrade
npx storybook@latest upgrade

# Add addons
npx storybook add @storybook/addon-a11y
npx storybook add @storybook/addon-interactions
```

---

## Best Practices

### DO

- Use CSF3 format with `satisfies Meta<typeof Component>`
- Colocate stories with components
- Add `tags: ['autodocs']` for auto documentation
- Use `fn()` from `@storybook/test` for callback spies
- Write play functions for interactive testing
- Configure proper controls for each prop type
- Use hierarchical titles for organization

### DON'T

- Don't use legacy CSF2 format
- Don't skip accessibility addon
- Don't hardcode test data in stories
- Don't forget to import global styles in preview.ts
- Don't mix decorators responsibility (keep them focused)
