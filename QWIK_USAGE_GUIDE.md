# Qwik Framework - Usage Guide for Different Projects

This guide explains how to utilize the Qwik reference documentation (`QWIK_REFERENCE.md`) for different types of projects.

---

## How to Use This Documentation

### For New Projects

1. **Start with Core Concepts** - Read the Core Concepts section to understand Qwik's philosophy
2. **Set Up Project Structure** - Follow the Project Structure section
3. **Build Components** - Use the Components section as reference
4. **Add State Management** - Refer to State Management for reactive state
5. **Implement Routing** - Use Routing & Data Loading for pages and data fetching
6. **Add Interactivity** - Use Events section for user interactions

### For Existing Projects

1. **Quick Reference** - Use the Quick Reference section for API lookups
2. **Common Patterns** - Check Common Patterns for solutions to typical problems
3. **Best Practices** - Review Best Practices to ensure code quality
4. **Troubleshooting** - Use Troubleshooting section for common issues

---

## Project Type: Static Website

### Use Cases
- Marketing sites
- Documentation sites
- Landing pages
- Blogs (static content)

### Key Sections to Focus On

1. **Components** - Build reusable UI components
2. **Routing** - Set up file-based routing
3. **Route Loaders** - Fetch static data at build time
4. **Project Structure** - Organize pages and layouts

### Example Implementation

```typescript
// src/routes/index.tsx
import { component$ } from '@builder.io/qwik';
import { routeLoader$ } from '@builder.io/qwik-city';

export const useHomeData = routeLoader$(async () => {
  // Fetch static data
  return {
    title: 'Welcome',
    description: 'Static website built with Qwik'
  };
});

export default component$(() => {
  const data = useHomeData();
  
  return (
    <div>
      <h1>{data.value.title}</h1>
      <p>{data.value.description}</p>
    </div>
  );
});
```

### Checklist
- [ ] Set up file-based routing
- [ ] Create layout components
- [ ] Use route loaders for static data
- [ ] Optimize for zero JS on initial load
- [ ] Implement SEO-friendly structure

---

## Project Type: Dynamic Web Application

### Use Cases
- Dashboards
- Admin panels
- E-commerce sites
- Social media apps

### Key Sections to Focus On

1. **State Management** - Signals and stores for reactive state
2. **Server Actions** - Handle form submissions and mutations
3. **Route Loaders** - Fetch dynamic data per route
4. **Lifecycle & Tasks** - Manage component lifecycle
5. **Events** - Handle user interactions

### Example Implementation

```typescript
// src/routes/dashboard/index.tsx
import { component$ } from '@builder.io/qwik';
import { routeLoader$, routeAction$, Form } from '@builder.io/qwik-city';

// Load dashboard data
export const useDashboardData = routeLoader$(async ({ requestEvent }) => {
  const userId = requestEvent.cookie.get('userId')?.value;
  const res = await fetch(`/api/dashboard/${userId}`);
  return res.json();
});

// Handle form submission
export const useUpdateSettings = routeAction$(async (data) => {
  // Update settings in database
  return { success: true };
});

export default component$(() => {
  const dashboard = useDashboardData();
  const updateAction = useUpdateSettings();
  
  return (
    <div>
      <h1>Dashboard</h1>
      <div>{/* Display dashboard data */}</div>
      
      <Form action={updateAction}>
        <input name="setting" />
        <button type="submit">Update</button>
      </Form>
    </div>
  );
});
```

### Checklist
- [ ] Set up authentication (use route loaders)
- [ ] Implement CRUD operations (use route actions)
- [ ] Manage client-side state (use signals/stores)
- [ ] Handle real-time updates (use useResource$)
- [ ] Optimize data fetching (use route loaders)

---

## Project Type: E-commerce Site

### Use Cases
- Product catalogs
- Shopping carts
- Checkout flows
- Order management

### Key Sections to Focus On

1. **Route Loaders** - Fetch products, categories
2. **Server Actions** - Add to cart, checkout, payment
3. **State Management** - Shopping cart state
4. **Forms** - Checkout forms, search
5. **Dynamic Routes** - Product pages, category pages

### Example Implementation

```typescript
// src/routes/products/[id]/index.tsx
import { component$ } from '@builder.io/qwik';
import { routeLoader$, routeAction$, Form } from '@builder.io/qwik-city';

export const useProduct = routeLoader$(async ({ params }) => {
  const product = await fetch(`/api/products/${params.id}`);
  return product.json();
});

export const useAddToCart = routeAction$(async (data) => {
  // Add product to cart
  return { success: true, cartId: '123' };
});

export default component$(() => {
  const product = useProduct();
  const addToCart = useAddToCart();
  
  return (
    <div>
      <h1>{product.value.name}</h1>
      <p>{product.value.price}</p>
      
      <Form action={addToCart}>
        <input type="hidden" name="productId" value={product.value.id} />
        <button type="submit">Add to Cart</button>
      </Form>
    </div>
  );
});
```

### Checklist
- [ ] Product listing pages (route loaders)
- [ ] Product detail pages (dynamic routes)
- [ ] Shopping cart (useStore for client state)
- [ ] Checkout flow (route actions)
- [ ] Search functionality (route loaders with query params)
- [ ] Payment processing (route actions)

---

## Project Type: Blog/Content Site

### Use Cases
- Personal blogs
- News sites
- Documentation
- Content management

### Key Sections to Focus On

1. **Routing** - Blog post routes, category routes
2. **Route Loaders** - Fetch posts, categories
3. **Layouts** - Consistent page structure
4. **Static Generation** - Pre-render content

### Example Implementation

```typescript
// src/routes/blog/[slug]/index.tsx
import { component$ } from '@builder.io/qwik';
import { routeLoader$ } from '@builder.io/qwik-city';

export const usePost = routeLoader$(async ({ params }) => {
  const post = await fetch(`/api/posts/${params.slug}`);
  if (!post.ok) throw new Error('Post not found');
  return post.json();
});

export default component$(() => {
  const post = usePost();
  
  return (
    <article>
      <h1>{post.value.title}</h1>
      <div dangerouslySetInnerHTML={post.value.content} />
    </article>
  );
});
```

### Checklist
- [ ] Blog post routes (dynamic routes)
- [ ] Category/tag pages
- [ ] RSS feed (endpoints)
- [ ] Search functionality
- [ ] Related posts (route loaders)
- [ ] Comments system (route actions)

---

## Project Type: Dashboard/Admin Panel

### Use Cases
- Admin dashboards
- Analytics dashboards
- Data visualization
- Management interfaces

### Key Sections to Focus On

1. **State Management** - Complex state with stores
2. **Lifecycle Tasks** - Data polling, real-time updates
3. **Server Actions** - CRUD operations
4. **Route Loaders** - Fetch dashboard data
5. **Events** - Interactive charts, filters

### Example Implementation

```typescript
// src/routes/admin/users/index.tsx
import { component$, useSignal, useTask$ } from '@builder.io/qwik';
import { routeLoader$, routeAction$, Form } from '@builder.io/qwik-city';

export const useUsers = routeLoader$(async () => {
  const users = await fetch('/api/users');
  return users.json();
});

export const useDeleteUser = routeAction$(async (data) => {
  await fetch(`/api/users/${data.userId}`, { method: 'DELETE' });
  return { success: true };
});

export default component$(() => {
  const users = useUsers();
  const deleteAction = useDeleteUser();
  const searchTerm = useSignal('');
  
  useTask$(({ track }) => {
    track(() => searchTerm.value);
    // Filter users based on search term
  });
  
  return (
    <div>
      <input 
        type="text" 
        bind:value={searchTerm}
        placeholder="Search users..."
      />
      <table>
        {users.value.map(user => (
          <tr key={user.id}>
            <td>{user.name}</td>
            <td>
              <Form action={deleteAction}>
                <input type="hidden" name="userId" value={user.id} />
                <button type="submit">Delete</button>
              </Form>
            </td>
          </tr>
        ))}
      </table>
    </div>
  );
});
```

### Checklist
- [ ] Data tables with pagination (route loaders)
- [ ] CRUD operations (route actions)
- [ ] Real-time updates (useResource$)
- [ ] Filters and search (signals + route loaders)
- [ ] Charts and visualizations (useVisibleTask$)
- [ ] Bulk operations (route actions)

---

## Project Type: API-First Application

### Use Cases
- Headless CMS frontend
- API consumers
- Microservices frontend
- Third-party integrations

### Key Sections to Focus On

1. **Route Loaders** - API data fetching
2. **Server Actions** - API mutations
3. **Endpoints** - Create API routes
4. **Error Handling** - Handle API errors
5. **State Management** - Cache API responses

### Example Implementation

```typescript
// src/routes/api/users/index.ts
import type { RequestHandler } from '@builder.io/qwik-city';

export const onGet: RequestHandler = async ({ json }) => {
  const users = await fetch('https://external-api.com/users');
  json(200, await users.json());
};

// src/routes/users/index.tsx
import { component$ } from '@builder.io/qwik';
import { routeLoader$ } from '@builder.io/qwik-city';

export const useUsers = routeLoader$(async () => {
  const res = await fetch('/api/users');
  if (!res.ok) throw new Error('Failed to fetch users');
  return res.json();
});

export default component$(() => {
  const users = useUsers();
  
  return (
    <div>
      {users.value.map(user => (
        <div key={user.id}>{user.name}</div>
      ))}
    </div>
  );
});
```

### Checklist
- [ ] API endpoint routes (endpoints)
- [ ] Data fetching (route loaders)
- [ ] Error handling
- [ ] Authentication headers
- [ ] Response caching
- [ ] API rate limiting

---

## Project Type: Single Page Application (SPA)

### Use Cases
- Interactive web apps
- Games
- Tools and utilities
- Rich client applications

### Key Sections to Focus On

1. **State Management** - Heavy use of signals and stores
2. **Events** - Extensive user interactions
3. **Lifecycle Tasks** - Client-side logic
4. **useResource$** - Client-side data fetching
5. **Components** - Complex component trees

### Example Implementation

```typescript
// src/components/game-board.tsx
import { component$, useSignal, useStore, useTask$ } from '@builder.io/qwik';

export const GameBoard = component$(() => {
  const score = useSignal(0);
  const gameState = useStore({
    board: Array(9).fill(null),
    currentPlayer: 'X',
    winner: null
  });
  
  useTask$(({ track }) => {
    track(() => gameState.board);
    // Check for winner
  });
  
  const handleCellClick = $((index: number) => {
    if (gameState.board[index] || gameState.winner) return;
    gameState.board[index] = gameState.currentPlayer;
    gameState.currentPlayer = gameState.currentPlayer === 'X' ? 'O' : 'X';
  });
  
  return (
    <div>
      <div>Score: {score.value}</div>
      <div class="board">
        {gameState.board.map((cell, index) => (
          <button 
            key={index}
            onClick$={() => handleCellClick(index)}
          >
            {cell}
          </button>
        ))}
      </div>
    </div>
  );
});
```

### Checklist
- [ ] Client-side state management (signals/stores)
- [ ] Event handling (onClick$, etc.)
- [ ] Component composition
- [ ] Client-side routing (Qwik City)
- [ ] Local storage integration (useVisibleTask$)
- [ ] Real-time updates (useResource$)

---

## Common Integration Patterns

### Pattern: Authentication

```typescript
// src/routes/layout.tsx
import { component$ } from '@builder.io/qwik';
import { routeLoader$ } from '@builder.io/qwik-city';

export const useUser = routeLoader$(async ({ cookie, redirect }) => {
  const token = cookie.get('auth-token')?.value;
  if (!token) {
    throw redirect(302, '/login');
  }
  const user = await fetch(`/api/user?token=${token}`);
  return user.json();
});

export default component$(() => {
  const user = useUser();
  // Layout with user context
});
```

### Pattern: Error Handling

```typescript
// src/routes/error-handling/index.tsx
import { component$ } from '@builder.io/qwik';
import { routeLoader$ } from '@builder.io/qwik-city';

export const useData = routeLoader$(async () => {
  try {
    const res = await fetch('/api/data');
    if (!res.ok) throw new Error('Failed to fetch');
    return res.json();
  } catch (error) {
    return { error: error.message };
  }
});

export default component$(() => {
  const data = useData();
  
  if (data.value.error) {
    return <div>Error: {data.value.error}</div>;
  }
  
  return <div>{/* Render data */}</div>;
});
```

### Pattern: Loading States

```typescript
import { component$ } from '@builder.io/qwik';
import { useResource$ } from '@builder.io/qwik';

export default component$(() => {
  const resource = useResource$(async () => {
    return fetch('/api/data').then(r => r.json());
  });
  
  return (
    <div>
      {resource.value ? (
        <div>{/* Data loaded */}</div>
      ) : (
        <div>Loading...</div>
      )}
    </div>
  );
});
```

---

## Migration Guide

### From React

1. Replace `useState` → `useSignal` or `useStore`
2. Replace `useEffect` → `useTask$` or `useVisibleTask$`
3. Replace `useCallback` → `$()` wrapper
4. Replace `fetch` in components → `routeLoader$` or `useResource$`
5. Replace form handling → `<Form>` with `routeAction$`

### From Vue

1. Replace `ref()` → `useSignal()`
2. Replace `reactive()` → `useStore()`
3. Replace `onMounted` → `useVisibleTask$`
4. Replace `watch` → `useTask$` with `track()`
5. Replace `computed` → `useResource$` or derived signals

### From Next.js

1. Replace `getServerSideProps` → `routeLoader$`
2. Replace API routes → Qwik endpoints or `routeAction$`
3. Replace `useRouter` → `useLocation` from `@builder.io/qwik-city`
4. Replace `Link` → `<a q:link>` or `Link` from `@builder.io/qwik-city`
5. File structure is similar (file-based routing)

---

## Quick Decision Tree

**Need to fetch data?**
- Server-side (on route load) → `routeLoader$`
- Client-side (on interaction) → `useResource$`
- Form submission → `routeAction$`

**Need reactive state?**
- Simple value → `useSignal()`
- Object/array → `useStore()`
- Shared across components → Context

**Need lifecycle?**
- Before render (server/browser) → `useTask$`
- After render (browser only) → `useVisibleTask$`
- Async without blocking → `useResource$`

**Need user interaction?**
- Click/input events → `onClick$`, `onInput$`
- Form submission → `<Form>` with `routeAction$`
- Reusable handler → Wrap in `$()`

---

## Best Practices Summary

1. **Always use `component$()`** for components
2. **Use `routeLoader$`** for server data
3. **Use `routeAction$`** for mutations
4. **Leverage lazy loading** with `$` suffix
5. **Keep components small** and focused
6. **Use TypeScript** for type safety
7. **Follow file-based routing** conventions
8. **Optimize for zero JS** on initial load

---

## Getting Help

1. **Check QWIK_REFERENCE.md** - Comprehensive API reference
2. **Review Common Patterns** - Solutions to typical problems
3. **Check Troubleshooting** - Common issues and fixes
4. **Official Docs** - https://qwik.dev
5. **Community** - Discord, GitHub discussions

---

**Remember**: Qwik's strength is in its resumability and zero-JS approach. Always think about what can be done on the server vs. what needs to run in the browser.
