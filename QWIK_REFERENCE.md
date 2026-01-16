# Qwik Framework - Complete Reference Guide

> **Purpose**: This document serves as a comprehensive reference for building frontend applications with Qwik. Use this guide when working on Qwik projects to ensure zero issues and best practices.

---

## Table of Contents

1. [Core Concepts](#core-concepts)
2. [Components](#components)
3. [State Management](#state-management)
4. [Routing & Data Loading](#routing--data-loading)
5. [Server Actions](#server-actions)
6. [Form Validation](#form-validation)
7. [Lifecycle & Tasks](#lifecycle--tasks)
8. [Events](#events)
9. [Caching](#caching)
10. [QRL (Qwik URL)](#qrl-qwik-url)
11. [Qwikloader](#qwikloader)
12. [Serialization & $ Boundaries](#serialization--boundaries)
13. [Server Functions (server$)](#server-functions-server)
14. [Slots](#slots)
15. [Context API](#context-api)
16. [Layouts](#layouts)
17. [Middleware](#middleware)
18. [Endpoints](#endpoints)
19. [Error Handling](#error-handling)
20. [HTML Attributes](#html-attributes)
21. [Static Assets](#static-assets)
22. [Sitemaps](#sitemaps)
23. [Content Security Policy (CSP)](#content-security-policy-csp)
24. [Speculative Module Fetching](#speculative-module-fetching)
25. [Plugins](#plugins)
26. [Menus](#menus)
27. [ESLint Rules](#eslint-rules)
28. [Deployments](#deployments)
29. [Styling](#styling)
30. [Containers](#containers)
31. [The Dollar Sign ($)](#the-dollar-sign-)
32. [Library Mode](#library-mode)
33. [Vite Configuration](#vite-configuration)
34. [Project Structure](#project-structure)
35. [Best Practices](#best-practices)
36. [Common Patterns](#common-patterns)
37. [Deprecated Features](#deprecated-features)
38. [Quick Reference](#quick-reference)
39. [Troubleshooting](#troubleshooting)

---

## Core Concepts

### What is Qwik?

Qwik is a resumable framework that focuses on:
- **Zero JavaScript on initial load** - Only loads code when needed
- **Resumability** - Application state is serialized and can resume on the client without re-execution
- **Progressive Enhancement** - Works without JavaScript, enhances with it
- **Lazy Loading** - Code is split and loaded on-demand

### Key Principles

1. **Resumable**: Application can pause on server and resume on client
2. **Progressive**: Works without JS, enhanced with JS
3. **Lazy**: Code loaded only when needed
4. **Reactive**: Fine-grained reactivity with signals

---

## Components

### Basic Component

```typescript
import { component$ } from '@builder.io/qwik';

export const MyComponent = component$(() => {
  return (
    <div>
      <h1>Hello Qwik</h1>
    </div>
  );
});
```

### Component with Props

```typescript
import { component$, type PropsOf } from '@builder.io/qwik';

interface MyComponentProps {
  title: string;
  count?: number;
}

export const MyComponent = component$<MyComponentProps>(({ title, count = 0 }) => {
  return (
    <div>
      <h1>{title}</h1>
      <p>Count: {count}</p>
    </div>
  );
});
```

### Component Rules

- Always use `component$()` wrapper (note the `$` suffix)
- Components are lazy-loaded by default
- Props must be serializable
- Use JSX syntax for templates

---

## State Management

### Signals (Reactive State)

Signals are the primary way to manage reactive state in Qwik.

```typescript
import { component$, useSignal } from '@builder.io/qwik';

export const Counter = component$(() => {
  const count = useSignal(0);
  
  return (
    <div>
      <p>Count: {count.value}</p>
      <button onClick$={() => count.value++}>Increment</button>
    </div>
  );
});
```

**Key Points:**
- `useSignal(initialValue)` creates a reactive signal
- Access value with `.value` property
- Changes to `.value` trigger reactivity
- Signals are serializable and resumable

### Stores (Object State)

For complex state objects, use `useStore()`:

```typescript
import { component$, useStore } from '@builder.io/qwik';

interface UserState {
  name: string;
  email: string;
  age: number;
}

export const UserForm = component$(() => {
  const user = useStore<UserState>({
    name: '',
    email: '',
    age: 0
  });
  
  return (
    <form>
      <input 
        type="text" 
        value={user.name}
        onInput$={(e) => user.name = e.target.value}
      />
      <input 
        type="email" 
        value={user.email}
        onInput$={(e) => user.email = e.target.value}
      />
    </form>
  );
});
```

**Key Points:**
- `useStore()` creates a reactive object
- All properties are reactive
- Deep reactivity is supported
- Use for complex state objects

### Computed State (useComputed$)

Use `useComputed$()` to create memoized values derived synchronously from other state:

```typescript
import { component$, useSignal, useComputed$ } from '@builder.io/qwik';

export default component$(() => {
  const name = useSignal('Qwik');
  
  // Computed value - automatically re-executes when name.value changes
  const capitalizedName = useComputed$(() => {
    return name.value.toUpperCase();
  });
  
  return (
    <>
      <input type="text" bind:value={name} />
      <p>Name: {name.value}</p>
      <p>Capitalized: {capitalizedName.value}</p>
    </>
  );
});
```

**Key Points:**
- `useComputed$()` creates a memoized computed signal
- Only recomputes when input signals change
- Synchronous computation only (use `useResource$()` for async)
- Automatically tracks dependencies
- Returns a signal with `.value` property

**When to use:**
- Deriving values from existing state (e.g., fullName from firstName + lastName)
- Formatting/transforming data synchronously
- Filtering or sorting arrays based on state

**When NOT to use:**
- For async operations → use `useResource$()`
- For side effects → use `useTask$()`

### noSerialize()

Mark values that cannot be serialized (e.g., DOM references, third-party library instances):

```typescript
import { component$, useStore, useVisibleTask$, noSerialize, type NoSerialize } from '@builder.io/qwik';

interface EditorStore {
  monacoInstance: NoSerialize<Monaco>;
}

export default component$(() => {
  const editorRef = useSignal<HTMLElement>();
  const store = useStore<EditorStore>({
    monacoInstance: undefined,
  });
  
  useVisibleTask$(() => {
    const editor = monacoEditor.create(editorRef.value!, {
      value: 'Hello, world!',
    });
    
    // Monaco is not serializable, mark it as non-serializable
    store.monacoInstance = noSerialize(editor);
  });
  
  return <div ref={editorRef}>loading...</div>;
});
```

**Key Points:**
- `noSerialize()` marks values that can't be serialized
- Non-serializable values won't survive SSR → client hydration
- Must re-initialize on client using `useVisibleTask$()`
- Use `NoSerialize<T>` type for TypeScript
- Common use cases: DOM refs, third-party library instances, closures

### Two-Way Binding

```typescript
import { component$, useSignal } from '@builder.io/qwik';

export const InputExample = component$(() => {
  const text = useSignal('');
  
  return (
    <input 
      type="text" 
      bind:value={text}
    />
  );
});
```

---

## Styling

Qwik supports multiple styling approaches:

### CSS Modules (Recommended)

```typescript
// MyComponent.module.css
.container {
  background-color: red;
}

// MyComponent.tsx
import { component$ } from '@builder.io/qwik';
import styles from './MyComponent.module.css';

export default component$(() => {
  return <div class={styles.container}>Hello world</div>;
});
```

**Key Points:**
- Use `class` (not `className`) in Qwik
- CSS Modules are scoped automatically
- Supported out of the box via Vite
- Can use arrays/objects for multiple classes:

```typescript
<div class={[styles.container, 'p-8', props.isActive && 'active']} />
<div class={{ 'text-green-500': props.isHighAttention, 'p-4': true }} />
```

### Global Styles

```typescript
// Import in root component or layout
import './global.css';
```

**Note:** Qwik will inline CSS < 10KB in production, otherwise loads as separate file.

### Scoped Styles (useStylesScoped$)

For component-scoped CSS:

```typescript
import { component$, useStylesScoped$ } from '@builder.io/qwik';

export default component$(() => {
  useStylesScoped$(`
    .container {
      padding: 1rem;
    }
  `);
  
  return <div class="container">Content</div>;
});
```

**Key Points:**
- Styles are scoped to the component
- Lazy-loaded with the component
- Use for component-specific styles
- CSS Modules are generally preferred

### Tailwind CSS

Qwik supports Tailwind CSS. Install via:

```bash
npm run qwik add tailwind
```

---

## Routing & Data Loading

### File-Based Routing

Qwik uses file-system based routing (similar to Next.js, SvelteKit):

```
src/routes/
├── index.tsx              → /
├── about/
│   └── index.tsx          → /about
├── blog/
│   ├── index.tsx          → /blog
│   └── [id]/
│       └── index.tsx      → /blog/:id
└── layout.tsx             → Layout for all routes
```

### Route Loaders

Route loaders fetch data on the server before rendering:

```typescript
import { component$ } from '@builder.io/qwik';
import { routeLoader$ } from '@builder.io/qwik-city';

// Define loader (must be exported from layout.tsx or index.tsx)
export const useProductData = routeLoader$(async ({ params }) => {
  const productId = params.productId;
  const res = await fetch(`https://api.example.com/products/${productId}`);
  const product = await res.json();
  return product;
});

// Use in component
export default component$(() => {
  const productSignal = useProductData(); // Readonly<Signal<Product>>
  
  return (
    <div>
      <h1>{productSignal.value.name}</h1>
      <p>{productSignal.value.description}</p>
    </div>
  );
});
```

**Key Points:**
- `routeLoader$()` runs only on server
- Executes on every navigation (SPA/MPA)
- Must be exported from `layout.tsx` or `index.tsx`
- Returns a signal that's readonly
- Can access `requestEvent` with `params`, `url`, `headers`, etc.

### Multiple Loaders

You can have multiple loaders in the same file:

```typescript
export const useUserData = routeLoader$(async ({ requestEvent }) => {
  // Fetch user data
});

export const usePostsData = routeLoader$(async ({ requestEvent }) => {
  // Fetch posts data
});

export default component$(() => {
  const user = useUserData();
  const posts = usePostsData();
  // Use both...
});
```

### Re-exporting Loaders

To reuse loaders across routes, define them in a separate file and re-export:

```typescript
// src/routes/shared-loaders.ts
export const useCommonData = routeLoader$(async () => {
  // ...
});

// src/routes/layout.tsx
export { useCommonData } from './shared-loaders';
```

---

## Server Actions

### Route Actions

Actions handle form submissions and server-side mutations:

```typescript
import { component$, useSignal } from '@builder.io/qwik';
import { routeAction$, Form } from '@builder.io/qwik-city';

// Define action
export const useAddUser = routeAction$(async (data, requestEvent) => {
  // This runs only on server when form is submitted
  const userID = await db.users.add({
    firstName: data.firstName,
    lastName: data.lastName,
  });
  
  return {
    success: true,
    userID,
  };
});

// Use in component
export default component$(() => {
  const action = useAddUser();
  
  return (
    <>
      <Form action={action}>
        <input name="firstName" />
        <input name="lastName" />
        <button type="submit">Add user</button>
      </Form>
      
      {action.value?.success && (
        <p>User {action.value.userID} added successfully</p>
      )}
    </>
  );
});
```

**Key Points:**
- `routeAction$()` runs only on server
- Only executes when explicitly called (form submit or programmatic call)
- Can have side effects (database writes, emails, etc.)
- Returns data that can be accessed via `action.value`
- Use `<Form>` component for form submissions

### Action States

Actions have built-in state management:

```typescript
export default component$(() => {
  const action = useAddUser();
  
  // action.value - result of the action (undefined until action completes)
  // action.isRunning - boolean, true while action is executing
  // action.submit() - programmatically submit the action
  
  return (
    <Form action={action}>
      <button type="submit" disabled={action.isRunning}>
        {action.isRunning ? 'Submitting...' : 'Submit'}
      </button>
    </Form>
  );
});
```

### Global Actions

For actions that work across multiple routes:

```typescript
import { globalAction$ } from '@builder.io/qwik-city';

export const useGlobalAction = globalAction$(async (data) => {
  // Available across all routes
});
```

---

## Lifecycle & Tasks

### Lifecycle Stages

Qwik has 3 lifecycle stages:

1. **Task** (`useTask$`) - Runs before rendering, blocks rendering
2. **Render** - Runs after tasks complete
3. **VisibleTask** (`useVisibleTask$`) - Runs after render, only in browser

```
useTask$ → RENDER → useVisibleTask$
   |                    |
SERVER/BROWSER      BROWSER ONLY
```

### useTask$

Runs before rendering, can run on server or browser:

```typescript
import { component$, useTask$, useSignal } from '@builder.io/qwik';

export default component$(() => {
  const count = useSignal(0);
  
  useTask$(({ track }) => {
    // Runs before render
    // Can run on server or browser
    track(() => count.value); // Track signal changes
    
    // This will re-run when count.value changes
    console.log('Count changed:', count.value);
  });
  
  return <div>Count: {count.value}</div>;
});
```

**Key Points:**
- Runs before rendering
- Blocks rendering until complete
- Can run on server or browser
- Use `track()` to watch for changes
- Tasks run sequentially

### useVisibleTask$

Runs after rendering, only in browser:

```typescript
import { component$, useVisibleTask$, useSignal } from '@builder.io/qwik';

export default component$(() => {
  const count = useSignal(0);
  
  useVisibleTask$(() => {
    // Runs after render, only in browser
    // Good for DOM manipulation, timers, etc.
    const timer = setInterval(() => {
      count.value++;
    }, 1000);
    
    return () => {
      // Cleanup function
      clearInterval(timer);
    };
  });
  
  return <div>Count: {count.value}</div>;
});
```

**Key Points:**
- Runs after rendering
- Only runs in browser
- Good for DOM APIs, timers, event listeners
- Can return cleanup function
- Use `track()` to watch for changes

### useResource$

For async data fetching that doesn't block rendering:

```typescript
import { component$, useResource$, useSignal } from '@builder.io/qwik';

export default component$(() => {
  const userId = useSignal(1);
  
  const userResource = useResource$(({ track }) => {
    track(() => userId.value);
    
    return fetch(`/api/users/${userId.value}`)
      .then(res => res.json());
  });
  
  return (
    <div>
      {userResource.value ? (
        <p>User: {userResource.value.name}</p>
      ) : (
        <p>Loading...</p>
      )}
    </div>
  );
});
```

**Key Points:**
- Doesn't block rendering
- Automatically handles loading states
- Re-runs when tracked values change
- Good for client-side data fetching

---

## Events

### Event Handlers

Event handlers use the `on{EventName}$` pattern:

```typescript
import { component$, useSignal } from '@builder.io/qwik';

export default component$(() => {
  const count = useSignal(0);
  
  return (
    <button onClick$={() => count.value++}>
      Count: {count.value}
    </button>
  );
});
```

### Extracted Handlers

For reusable handlers, wrap in `$()`:

```typescript
import { component$, useSignal, $ } from '@builder.io/qwik';

export default component$(() => {
  const count = useSignal(0);
  
  const increment = $((event) => {
    count.value++;
    console.log('Clicked!', event);
  });
  
  return (
    <button onClick$={increment}>
      Count: {count.value}
    </button>
  );
});
```

**Key Points:**
- `$` suffix indicates lazy loading
- Extracted handlers must be wrapped in `$()`
- Handlers are lazy-loaded (not in initial bundle)
- Can access event object as parameter

### Common Events

- `onClick$` - Click events
- `onInput$` - Input changes
- `onSubmit$` - Form submission
- `onKeyDown$`, `onKeyUp$` - Keyboard events
- `onMouseOver$`, `onMouseOut$` - Mouse events
- `onFocus$`, `onBlur$` - Focus events

---

## Project Structure

### Standard Structure

```
my-qwik-app/
├── public/                 # Static assets
├── src/
│   ├── components/         # Reusable components
│   │   ├── ui/
│   │   └── layout/
│   ├── routes/             # File-based routing
│   │   ├── index.tsx       # Home page (/)
│   │   ├── layout.tsx      # Root layout
│   │   ├── about/
│   │   │   └── index.tsx   # /about
│   │   └── blog/
│   │       ├── index.tsx   # /blog
│   │       └── [id]/
│   │           └── index.tsx  # /blog/:id
│   ├── lib/                # Utilities, helpers
│   ├── entry.ssr.tsx       # SSR entry point
│   └── root.tsx            # Root component
├── package.json
└── vite.config.ts
```

### Route Files

- `index.tsx` - Page component
- `index.ts` - API endpoint
- `layout.tsx` - Layout component (wraps child routes)
- `[...catchall]/index.tsx` - Catch-all route

### Dynamic Routes

- `[param]/index.tsx` - Single dynamic segment
- `[...catchall]/index.tsx` - Catch-all (multiple segments)

Access params:

```typescript
import { component$ } from '@builder.io/qwik';
import { useLocation } from '@builder.io/qwik-city';

export default component$(() => {
  const location = useLocation();
  const id = location.params.id; // From [id] route
  
  return <div>ID: {id}</div>;
});
```

---

## Best Practices

### 1. Component Organization

- Keep components small and focused
- Use `component$()` for all components
- Extract reusable logic into composables

### 2. State Management

- Use `useSignal()` for simple values
- Use `useStore()` for objects
- Keep state close to where it's used
- Use route loaders for server data

### 3. Performance

- Leverage lazy loading (use `$` suffix)
- Use `routeLoader$` for server data
- Use `useResource$` for client-side async data
- Avoid unnecessary re-renders

### 4. Server vs Client

- Use `isServer` and `isBrowser` conditionals when needed:

```typescript
import { isServer, isBrowser } from '@builder.io/qwik/build';

if (isServer) {
  // Server-only code
}

if (isBrowser) {
  // Browser-only code
}
```

### 5. Serialization

- Only serializable data can be passed between server and client
- Functions, classes, and non-serializable objects won't work
- Use route loaders/actions for data transfer

### 6. Forms

- Always use `<Form>` component from `@builder.io/qwik-city`
- Use `routeAction$` for form submissions
- Access form data via action's data parameter

---

## Common Patterns

### Pattern 1: Counter Component

```typescript
import { component$, useSignal } from '@builder.io/qwik';

export const Counter = component$(() => {
  const count = useSignal(0);
  
  return (
    <div>
      <p>Count: {count.value}</p>
      <button onClick$={() => count.value++}>+</button>
      <button onClick$={() => count.value--}>-</button>
    </div>
  );
});
```

### Pattern 2: Form with Action

```typescript
import { component$ } from '@builder.io/qwik';
import { routeAction$, Form } from '@builder.io/qwik-city';

export const useSubmitForm = routeAction$(async (data) => {
  // Process form data
  return { success: true };
});

export default component$(() => {
  const action = useSubmitForm();
  
  return (
    <Form action={action}>
      <input name="email" type="email" />
      <button type="submit">Submit</button>
      {action.value?.success && <p>Success!</p>}
    </Form>
  );
});
```

### Pattern 3: Data Fetching with Loader

```typescript
import { component$ } from '@builder.io/qwik';
import { routeLoader$ } from '@builder.io/qwik-city';

export const usePosts = routeLoader$(async () => {
  const res = await fetch('https://api.example.com/posts');
  return res.json();
});

export default component$(() => {
  const posts = usePosts();
  
  return (
    <div>
      {posts.value.map(post => (
        <article key={post.id}>
          <h2>{post.title}</h2>
          <p>{post.content}</p>
        </article>
      ))}
    </div>
  );
});
```

### Pattern 4: Conditional Rendering

```typescript
import { component$, useSignal } from '@builder.io/qwik';

export default component$(() => {
  const isVisible = useSignal(false);
  
  return (
    <div>
      <button onClick$={() => isVisible.value = !isVisible.value}>
        Toggle
      </button>
      {isVisible.value && <p>Visible content</p>}
    </div>
  );
});
```

### Pattern 5: Context (Shared State)

```typescript
import { component$, createContextId, useContextProvider, useStore } from '@builder.io/qwik';

interface AppState {
  user: string | null;
}

export const AppContext = createContextId<AppState>('app-context');

export default component$(() => {
  const state = useStore<AppState>({ user: null });
  useContextProvider(AppContext, state);
  
  // Child components can access via useContext(AppContext)
});
```

---

## Form Validation

### Zod Validation

Qwik has built-in support for Zod schema validation with actions:

```typescript
import { routeAction$, zod$, z, Form } from '@builder.io/qwik-city';

export const useAddUser = routeAction$(
  async (data) => {
    // data is already validated by Zod
    return { success: true, userID: data.firstName };
  },
  zod$({
    firstName: z.string().min(2),
    lastName: z.string().min(2),
    email: z.string().email(),
  })
);

export default component$(() => {
  const action = useAddUser();
  
  return (
    <Form action={action}>
      <input name="firstName" />
      <input name="lastName" />
      <input name="email" type="email" />
      <button type="submit">Submit</button>
      
      {action.value?.failed && (
        <div>
          {Object.entries(action.value.fieldErrors).map(([field, error]) => (
            <p key={field}>{field}: {error}</p>
          ))}
        </div>
      )}
    </Form>
  );
});
```

**Key Points:**
- Use `zod$()` as second parameter to `routeAction$()`
- Validation happens on server before action executes
- Errors available in `action.value.fieldErrors`
- Supports nested objects and arrays

### Custom Validators

For custom validation logic, use `validator$()`:

```typescript
import { routeAction$, validator$ } from '@builder.io/qwik-city';

export const useAction = routeAction$(
  async (data) => {
    return { success: true };
  },
  validator$(async (ev, data) => {
    if (ev.query.get('secret') === '123') {
      return { success: true };
    }
    return {
      success: false,
      error: { message: 'secret is not correct' },
    };
  })
);
```

**Key Points:**
- `validator$()` runs before action execution
- Can access `requestEvent` for headers, query, etc.
- Return `{ success: true }` to pass, or `{ success: false, error }` to fail
- Validation errors appear in `action.value.failed`

### Complex Forms with Nested Data

For complex forms with nested objects and arrays:

```typescript
export const useAddPerson = routeAction$(
  async (person) => {
    return { success: true, person };
  },
  zod$({
    person: z.object({
      name: z.string().min(2),
      email: z.string().email(),
      address: z.object({
        street: z.string(),
        city: z.string(),
        state: z.string(),
        zip: z.coerce.number(),
      }),
      pets: z.array(z.string()),
    }),
  })
);
```

**Form Field Names:**
- Use dot notation: `person.name`, `person.email`
- Arrays: `person.pets[]` or `person[].name` for array of objects
- Field errors match input names for easy mapping

---

## Caching

### Cache Control

Set cache headers using `cacheControl()` in middleware:

```typescript
import type { RequestHandler } from '@builder.io/qwik-city';

export const onGet: RequestHandler = async ({ cacheControl }) => {
  cacheControl({
    // Always serve cached response, up to a week stale
    staleWhileRevalidate: 60 * 60 * 24 * 7,
    // Max once every 5 seconds, revalidate on server
    maxAge: 5,
    // Public cache
    public: true,
    // Shared cache (CDN) max age
    sMaxAge: 10,
  });
};
```

**Cache Options:**
- `maxAge` - Browser cache duration (seconds)
- `sMaxAge` - Shared/CDN cache duration (seconds)
- `staleWhileRevalidate` - Serve stale content while revalidating
- `public` - Allow public caching
- `private` - Only cache in browser, not CDN

### Per-Route Caching

Override caching for specific routes:

```typescript
// src/routes/dashboard/layout.tsx
export const onGet: RequestHandler = async ({ cacheControl }) => {
  // Disable caching for dashboard
  cacheControl({
    maxAge: 0,
    sMaxAge: 0,
    staleWhileRevalidate: 0,
  });
};
```

### CDN-Specific Headers

For CDNs like Vercel, Cloudflare:

```typescript
cacheControl(
  { maxAge: 5, staleWhileRevalidate: 3600 },
  'CDN-Cache-Control' // Custom header name
);
```

---

## The Dollar Sign ($)

The `$` suffix signals the Qwik Optimizer to extract code into separate lazy-loadable chunks.

### How It Works

Functions with `$` suffix are extracted by the optimizer:

```typescript
// Before optimization
export default component$(() => {
  return <button onClick$={() => console.log('clicked')}>Click</button>;
});

// After optimization - split into multiple files
// app.js - main component
// app_component_button_onclick_xxx.js - event handler
```

### Rules for $ Functions

**Allowed expressions in $ functions:**
- Primitive values (strings, numbers, booleans)
- Objects and arrays (must be serializable)
- Functions (must be serializable)
- Signals and stores
- QRLs (Qwik URLs)

**NOT allowed:**
- Closures over non-serializable values
- References to DOM elements (use refs instead)
- Third-party library instances (use `noSerialize()`)
- Complex objects with methods

### Creating Custom $ Functions

You can create your own `$` functions:

```typescript
export const myCustomFunction$ = $(async (data) => {
  // This will be extracted by the optimizer
  return processData(data);
});
```

**Key Points:**
- `$` tells optimizer which functions to extract
- Extracted functions are lazy-loaded
- Must follow serialization rules
- System is extendable - create custom `$` functions

---

## QRL (Qwik URL)

### What is QRL?

QRL (Qwik URL) is a serializable reference to JavaScript functions that can be lazy-loaded.

**Format:**
```
./path/to/chunk.js#SymbolName[0,1]
```

**Components:**
- URL path to JavaScript chunk
- Symbol name to retrieve from chunk
- Optional array of indexes for lexically scoped variables

### How QRL Works

```typescript
// Developer writes:
export const Counter = component$((props) => {
  const count = useSignal(0);
  return (
    <button onClick$={() => count.value += props.step || 1}>
      {count.value}
    </button>
  );
});

// Optimizer breaks into chunks:
// chunk-a.js - Component setup
// chunk-b.js - Render function
// chunk-c.js - Click handler

// HTML contains QRL:
// <button on:click="./chunk-c.js#Counter_onClick[0,1]">
```

**Key Points:**
- QRLs are embedded in HTML as attributes
- Browser lazy-loads chunks when needed
- Lexical scope variables are serialized and restored
- Uses `q:base` attribute for URL resolution

### useLexicalScope

Access captured variables in lazy-loaded functions:

```typescript
import { useLexicalScope } from '@builder.io/qwik';

// In a lazy-loaded handler
const [count, props] = useLexicalScope();
// count and props are restored from QRL
```

---

## Qwikloader

### What is Qwikloader?

Qwikloader is a tiny (~1kb) JavaScript that enables lazy loading:
- Registers global browser events
- Searches DOM for event attributes on interaction
- Lazy-loads and executes event handlers

### How It Works

1. Browser downloads HTML with inlined Qwikloader
2. Qwikloader sets up global event listeners
3. User interacts (e.g., clicks button)
4. Qwikloader searches event path for `on:click` attribute
5. Qwikloader fetches handler chunk and executes it

### Example HTML

```html
<html>
  <body q:base="/build/">
    <button on:click="./myHandler.js#clickHandler">Click me</button>
    <script>
      /* Qwikloader inline script */
    </script>
  </body>
</html>
```

**Key Points:**
- Qwikloader is inlined in HTML (no extra request)
- Executes in <5ms even on mobile
- Only loads code when events occur
- Uses `q:base` for resolving relative QRLs

---

## Serialization & $ Boundaries

### Serialization Rules

Only serializable data can cross `$` boundaries:
- ✅ Primitives (string, number, boolean)
- ✅ Plain objects and arrays
- ✅ Promises (serialized)
- ❌ Functions
- ❌ Class instances
- ❌ Non-serializable objects

### $ Boundary Example

```typescript
export const Greeter = component$(() => {
  // ✅ Top-level exports are always allowed
  console.log(topLevel); // OK
  
  const serializable = 'serializable data';
  const promise = Promise.resolve('Qwik serializes promises');
  const nonSerializable = new MyCustomClass('non serializable'); // ❌ Error
  
  return (
    <button
      onClick$={() => {
        // ✅ Can reference top-level exports
        console.log(topLevel); // OK
        
        // ✅ Can capture serializable variables
        console.log(serializable); // OK
        
        // ❌ Cannot capture non-serializable
        console.log(nonSerializable); // Error
      }}
    >
      Click
    </button>
  );
});
```

### Serialization Boundary

A serialization boundary occurs when crossing lexical scope of a `$` function:
- `component$()` - Component boundary
- `onClick$()` - Event handler boundary
- `useTask$()` - Task boundary
- `routeAction$()` - Action boundary

---

## Server Functions (server$)

### What is server$?

`server$()` creates functions that execute exclusively on the server:

```typescript
import { server$ } from '@builder.io/qwik-city';

const getServerData = server$(async (userId: number) => {
  // This code ONLY runs on server
  const user = await db.users.findById(userId);
  return user;
});

export default component$(() => {
  useVisibleTask$(async () => {
    // Call from client, executes on server
    const user = await getServerData(123);
    console.log(user);
  });
  
  return <div>...</div>;
});
```

**Key Points:**
- Functions marked with `server$()` run only on server
- Can be called from client code
- Arguments and return values must be serializable
- Useful for database access, API calls, file operations

### Error Handling with server$

```typescript
import { ServerError } from '@builder.io/qwik-city';

const getPrices = server$(() => {
  if (!isAuthenticated()) {
    throw new ServerError(401, { code: 401 });
  }
  return fetch('api/product/1/prices');
});

useVisibleTask$(() => {
  getPrices()
    .then()
    .catch(err => {
      if (err.code === 401) {
        // Navigate to login
      }
    });
});
```

---

## Slots

### Basic Slots

Project JSX children into components:

```typescript
import { Slot, component$ } from '@builder.io/qwik';

const Button = component$(() => {
  return (
    <button>
      <Slot />
    </button>
  );
});

export default component$(() => {
  return (
    <Button>
      Click me {/* Renders inside <button> */}
    </Button>
  );
});
```

### Named Slots

```typescript
import { Slot, component$ } from '@builder.io/qwik';

const Card = component$(() => {
  return (
    <div class="card">
      <div class="header">
        <Slot name="header" />
      </div>
      <div class="body">
        <Slot /> {/* Default slot */}
      </div>
    </div>
  );
});

export default component$(() => {
  return (
    <Card>
      <span q:slot="header">Title</span>
      <p>Body content</p>
    </Card>
  );
});
```

---

## Context API

### Creating Context

```typescript
import { createContextId, useContextProvider, useContext } from '@builder.io/qwik';
import type { Signal } from '@builder.io/qwik';

export const ThemeContext = createContextId<Signal<string>>('theme-context');

export default component$(() => {
  const theme = useSignal('dark');
  useContextProvider(ThemeContext, theme);
  
  return <Child />;
});

const Child = component$(() => {
  const theme = useContext(ThemeContext);
  return <div>Theme: {theme.value}</div>;
});
```

**Key Points:**
- `createContextId()` creates a unique context identifier
- `useContextProvider()` provides value to children
- `useContext()` accesses value in child components
- Avoids prop drilling

---

## Layouts

### Nested Layouts

```typescript
// src/routes/layout.tsx
import { component$, Slot } from '@builder.io/qwik';

export default component$(() => {
  return (
    <>
      <Header />
      <Menu />
      <Slot /> {/* Child routes render here */}
      <Footer />
    </>
  );
});

// src/routes/dashboard/layout.tsx
export default component$(() => {
  return (
    <>
      <DashboardNav />
      <Slot /> {/* Dashboard pages render here */}
    </>
  );
});
```

### Layout with Middleware

```typescript
// src/routes/layout.tsx
import type { RequestHandler } from '@builder.io/qwik-city';

export const onRequest: RequestHandler = async ({ next }) => {
  // Runs before all routes
  await next();
  // Runs after all routes
};

export default component$(() => {
  return <Slot />;
});
```

---

## Middleware

### Request Handlers

```typescript
import type { RequestHandler } from '@builder.io/qwik-city';

// Runs on all requests
export const onRequest: RequestHandler = async ({ next, url }) => {
  console.log('Before:', url.pathname);
  await next();
  console.log('After:', url.pathname);
};

// Runs only on GET requests
export const onGet: RequestHandler = async ({ json, cacheControl }) => {
  cacheControl({ maxAge: 60 });
  json(200, { message: 'Hello' });
};

// Runs only on POST requests
export const onPost: RequestHandler = async ({ request, json }) => {
  const data = await request.json();
  json(200, { received: data });
};
```

**Handler Order:**
1. `onRequest` (all methods)
2. `onGet`, `onPost`, etc. (method-specific)
3. Route handler

### Request Event Properties

```typescript
export const onRequest: RequestHandler = async (requestEvent) => {
  const {
    url,           // URL object
    params,        // Route parameters
    query,         // URL query parameters
    headers,       // Request headers
    request,       // Fetch Request object
    response,      // Response helpers (json, html, etc.)
    cacheControl, // Cache control helper
    redirect,     // Redirect helper
    error,         // Error helper
    next,          // Continue to next handler
  } = requestEvent;
};
```

---

## Endpoints

### JSON Endpoint

```typescript
// src/routes/api/users/index.ts
import type { RequestHandler } from '@builder.io/qwik-city';

export const onGet: RequestHandler = async ({ json }) => {
  const users = await db.users.findAll();
  json(200, users);
};
```

### Reverse Proxy

```typescript
export const onGet: RequestHandler = async ({ request, send }) => {
  const response = await fetch('https://api.example.com/data', {
    headers: request.headers,
  });
  send(response);
};
```

### Streaming Response

```typescript
export const onGet: RequestHandler = async ({ send }) => {
  const stream = new ReadableStream({
    start(controller) {
      controller.enqueue(new TextEncoder().encode('Hello'));
      controller.close();
    },
  });
  
  send(new Response(stream, {
    headers: { 'Content-Type': 'text/plain' },
  }));
};
```

---

## Error Handling

### ServerError in Loaders

```typescript
import { routeLoader$, ServerError } from '@builder.io/qwik-city';

export const useProduct = routeLoader$(async (ev) => {
  const product = await fetch(`api/product/${ev.params.id}`);
  if (!product) {
    throw new ServerError(404, 'Product not found');
    // Or use helper:
    throw ev.error(404, 'Product not found');
  }
  return product;
});
```

### Error Handling in Components

```typescript
export default component$(() => {
  const product = useProduct();
  
  if (!product.value) {
    return <div>Product not found</div>;
  }
  
  return <div>{product.value.name}</div>;
});
```

---

## HTML Attributes

### Container Attributes

Set attributes on `<html>` tag:

```typescript
// src/entry.ssr.tsx
export default function (opts: RenderToStreamOptions) {
  return renderToStream(<Root />, {
    manifest,
    ...opts,
    containerAttributes: {
      lang: 'en-us',
      dir: 'ltr',
      ...opts.containerAttributes,
    },
  });
}
```

### Dynamic Attributes

```typescript
export default function (opts: RenderToStreamOptions) {
  const isRTL = opts.serverData?.qwikcity?.params?.locale === 'ar';
  
  return renderToStream(<Root />, {
    manifest,
    ...opts,
    containerAttributes: {
      dir: isRTL ? 'rtl' : 'ltr',
      lang: opts.serverData?.qwikcity?.params?.locale || 'en',
    },
  });
}
```

---

## Static Assets

### Public Folder

Place static assets in `public/` directory:
```
public/
├── images/
│   └── logo.png
├── favicon.ico
└── robots.txt
```

Access via root path:
```html
<img src="/images/logo.png" alt="Logo" />
```

### Asset Optimization

Qwik automatically:
- Optimizes images
- Minifies CSS/JS
- Generates hashed filenames for cache busting
- Preloads critical assets

---

## Sitemaps

### Generating Sitemaps

```typescript
// src/routes/sitemap.xml.ts
import type { RequestHandler } from '@builder.io/qwik-city';

export const onGet: RequestHandler = async ({ xml }) => {
  const urls = [
    { loc: 'https://example.com/', changefreq: 'daily', priority: 1.0 },
    { loc: 'https://example.com/about', changefreq: 'monthly', priority: 0.8 },
  ];
  
  xml(200, {
    urlset: {
      '@xmlns': 'http://www.sitemaps.org/schemas/sitemap/0.9',
      url: urls,
    },
  });
};
```

---

## Content Security Policy (CSP)

### Setting CSP Headers

```typescript
// src/routes/layout.tsx
export const onRequest: RequestHandler = async ({ headers }) => {
  headers.set(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self' 'unsafe-inline';"
  );
};
```

---

## Speculative Module Fetching

### Prefetching

Qwik automatically prefetches modules on link hover:

```html
<a href="/about" data-prefetch>About</a>
```

Or programmatically:
```typescript
import { useNavigate } from '@builder.io/qwik-city';

const nav = useNavigate();
nav('/about', { prefetch: true });
```

---

## Plugins

### Creating Plugins

```typescript
// src/plugins/my-plugin.ts
import type { Plugin } from '@builder.io/qwik-city';

export const myPlugin: Plugin = () => {
  return {
    name: 'my-plugin',
    hooks: {
      'request': async (requestEvent) => {
        // Plugin logic
      },
    },
  };
};
```

### Using Plugins

```typescript
// vite.config.ts
import { qwikVite } from '@builder.io/qwik/optimizer';

export default defineConfig({
  plugins: [
    qwikVite({
      plugins: [myPlugin()],
    }),
  ],
});
```

---

## Menus

### Creating Menus

```typescript
// src/routes/menu.ts
import type { Menu } from '@builder.io/qwik-city';

export const menu: Menu = [
  {
    text: 'Home',
    href: '/',
  },
  {
    text: 'About',
    href: '/about',
  },
];
```

---

## ESLint Rules

Qwik provides ESLint rules for best practices:

```json
// .eslintrc.json
{
  "plugins": ["qwik"],
  "rules": {
    "qwik/use-method-usage": "error",
    "qwik/valid-lexical-scope": "error",
    "qwik/no-react-props": "error",
    "qwik/no-react-jsx": "error"
  }
}
```

---

## Deployments

### Vercel

```json
// vercel.json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist"
}
```

### Netlify

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"
```

### Cloudflare Pages

```toml
# wrangler.toml
[build]
  command = "npm run build"
```

---

## Library Mode

Build reusable Qwik component libraries:

### Creating a Library

```bash
npm create qwik library my-library
```

### Library Structure

```
my-library/
├── package.json
├── vite.config.ts
├── src/
│   ├── index.ts          # Main export
│   ├── components/
│   │   └── counter/
│   │       └── counter.tsx
│   └── root.tsx
└── tsconfig.json
```

### package.json Configuration

```json
{
  "name": "my-qwik-library",
  "main": "./lib/index.qwik.mjs",
  "qwik": "./lib/index.qwik.mjs",
  "types": "./lib-types/index.d.ts",
  "exports": {
    ".": {
      "import": "./lib/index.qwik.mjs",
      "require": "./lib/index.qwik.cjs",
      "types": "./lib-types/index.d.ts"
    }
  }
}
```

### vite.config.ts for Libraries

```typescript
import { defineConfig } from 'vite';
import { qwikVite } from '@builder.io/qwik/optimizer';

export default defineConfig({
  plugins: [qwikVite()],
  build: {
    lib: {
      entry: './src/index.ts',
      formats: ['es', 'cjs'],
      fileName: (format) => `index.qwik.${format === 'es' ? 'mjs' : 'cjs'}`,
    },
  },
});
```

### Exporting Components

```typescript
// src/index.ts
export { Counter } from './components/counter/counter';
export { Button } from './components/button/button';
```

**Key Points:**
- Libraries must be recognized by Qwik Optimizer
- Use Vite's library mode
- Export components and utilities
- Can be published to npm
- Must have proper `package.json` configuration

---

## Vite Configuration

Qwik uses Vite as its build tool. Configure via `vite.config.ts`:

### Basic Configuration

```typescript
import { defineConfig } from 'vite';
import { qwikVite } from '@builder.io/qwik/optimizer';
import { qwikCity } from '@builder.io/qwik-city/vite';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [
    qwikCity(),
    qwikVite(),
    tsconfigPaths({ root: '.' }),
  ],
});
```

### Common Options

```typescript
export default defineConfig({
  plugins: [qwikCity(), qwikVite()],
  
  // Build options
  build: {
    outDir: 'dist',
    minify: 'esbuild',
    sourcemap: true,
  },
  
  // Server options (dev)
  server: {
    port: 5173,
    open: true,
  },
  
  // Preview options
  preview: {
    port: 4173,
  },
  
  // Resolve options
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

### Custom Build Directory

```typescript
import { defineConfig } from 'vite';
import { qwikVite } from '@builder.io/qwik/optimizer';

export default defineConfig({
  plugins: [qwikVite()],
  build: {
    outDir: 'custom-build-dir',
  },
});
```

### Environment Variables

```typescript
export default defineConfig({
  define: {
    'process.env.API_URL': JSON.stringify(process.env.API_URL),
  },
});
```

**Key Points:**
- Qwik requires `qwikVite()` and `qwikCity()` plugins
- Use `tsconfigPaths` for path aliases
- Build output goes to `dist/` by default
- Vite handles HMR, code splitting, and optimization

---

## Deprecated Features

Avoid these deprecated APIs:

- `useWatch$` → Use `useTask$`
- `useMount$` → Use `useTask$`
- `useServerMount` → Use `useTask$` + `isServer`
- `useClientMount` → Use `useTask$` + `isBrowser`
- `loader$` → Use `routeLoader$`
- `action$` → Use `routeAction$`

---

## Quick Reference

### Imports

```typescript
// Core
import { 
  component$, 
  useSignal, 
  useStore, 
  useComputed$,
  useTask$, 
  useVisibleTask$, 
  useResource$, 
  $,
  Slot,
  useLexicalScope,
  noSerialize,
  type NoSerialize
} from '@builder.io/qwik';

// Routing & Actions
import { 
  routeLoader$, 
  routeAction$, 
  globalAction$, 
  Form, 
  useLocation,
  zod$,
  validator$,
  server$,
  ServerError
} from '@builder.io/qwik-city';

// Context
import { 
  createContextId, 
  useContextProvider, 
  useContext 
} from '@builder.io/qwik';

// Middleware
import type { RequestHandler } from '@builder.io/qwik-city';

// Environment
import { isServer, isBrowser } from '@builder.io/qwik/build';

// Validation
import { z } from 'zod';
```

### Common Hooks & Functions

**State:**
- `useSignal(initial)` - Create reactive signal
- `useStore(initial)` - Create reactive store
- `useComputed$()` - Create computed/memoized value
- `noSerialize(value)` - Mark value as non-serializable

**Lifecycle:**
- `useTask$()` - Lifecycle task (before render)
- `useVisibleTask$()` - Lifecycle task (after render, browser only)
- `useResource$()` - Async resource (non-blocking)

**Routing:**
- `routeLoader$()` - Server-side data loading
- `routeAction$()` - Server-side form actions
- `globalAction$()` - Global server actions
- `useLocation()` - Get current route location

**Context:**
- `createContextId()` - Create context identifier
- `useContextProvider()` - Provide context value
- `useContext()` - Access context value

**Validation:**
- `zod$()` - Zod schema validation
- `validator$()` - Custom validation function

**Server:**
- `server$()` - Server-only functions
- `ServerError` - Custom error with status code

**Other:**
- `$()` - Wrap functions for lazy loading
- `useLexicalScope()` - Access captured variables
- `Slot` - Project children into components

### File Naming

- `component$` - Component functions
- `routeLoader$` - Data loaders
- `routeAction$` - Form actions
- `useTask$` - Lifecycle tasks
- `onClick$` - Event handlers

---

## Troubleshooting

### Issue: Component not updating

**Solution**: Ensure you're accessing `.value` for signals:
```typescript
// ❌ Wrong
<p>{count}</p>

// ✅ Correct
<p>{count.value}</p>
```

### Issue: Action not working

**Solution**: Make sure you're using `<Form>` component:
```typescript
// ❌ Wrong
<form onSubmit$={...}>

// ✅ Correct
<Form action={action}>
```

### Issue: Loader not running

**Solution**: Ensure loader is exported from `layout.tsx` or `index.tsx`:
```typescript
// ✅ Correct - in layout.tsx or index.tsx
export const useMyLoader = routeLoader$(async () => {
  // ...
});
```

### Issue: State not persisting

**Solution**: Use route loaders for server data, signals for client state:
```typescript
// Server data
export const useData = routeLoader$(async () => { /* ... */ });

// Client state
const state = useSignal(0);
```

---

## Additional Resources

- Official Docs: https://qwik.dev
- API Reference: https://qwik.dev/api/
- GitHub: https://github.com/QwikDev/qwik
- Discord: https://qwik.dev/chat

---

**Last Updated**: Based on Qwik documentation analysis
**Version**: Compatible with Qwik 1.x
