# Chapter 5: Routing and Navigation in Next.js vs Angular

Routing is one of the places where Angular and Next.js differ most significantly. Angular uses a centralized Router configuration and modules, while Next.js adopts a file-system-based approach: the folder structure under `/app` *is* the routing configuration. For Angular developers, this means no `Routes` arrays or `loadChildren` declarations—the code tree itself becomes the map of the application.

In this chapter, we will explore how Next.js handles pages, layouts, dynamic routes, navigation, data loading, and lazy loading. We will also see how middleware acts as a counterpart to Angular’s route guards. Finally, we’ll look at some advanced routing features unique to Next.js, and close with a hands-on exercise building a Users directory with a detail page.

---

## 1. Pages and Layouts — the basics

Angular routing begins with a `Routes` array that maps paths to components or lazy modules. For example:

```ts
const routes: Routes = [
  { path: 'dashboard', loadChildren: () => import('./dashboard/dashboard.module').then(m => m.DashboardModule) }
];
```

In Next.js (App Router), you don’t configure routes in code—you define them in the folder structure:

```
app/
  layout.tsx          ← root layout
  page.tsx            ← home page: /
  dashboard/
    layout.tsx        ← dashboard shell
    page.tsx          ← /dashboard
    reports/
      page.tsx        ← /dashboard/reports
```

- `page.tsx` defines what is rendered at a route.  
- `layout.tsx` persists across child routes, like an Angular parent component with a `router-outlet`.  
- Nested layouts create section-specific shells.  

**Summary:**  
- Angular centralizes route config; Next.js distributes it across the file tree.  
- Layouts act like Angular’s persistent `router-outlet` wrappers.  

---

## 2. Dynamic Routes

Angular expresses route params with `:id` (e.g., `path: 'users/:id'`). In Next.js, dynamic segments are encoded by square brackets in folder names:

```
app/
  users/
    [id]/
      page.tsx     ← matches /users/123 with params.id = '123'
```

- Catch-all routes: `[...slug]`.  
- Params are passed into Server Components as `params`, and into Client Components via `useParams()` from `next/navigation`.  

**Summary:**  
- Angular: `:id`.  
- Next.js: `[id]` folders.  
- Both frameworks compile these into matchers; Next.js does it at build time.  

---

## 3. Navigation

Angular provides `[routerLink]` in templates and `Router.navigate()` imperatively. Next.js has two equivalents:  

- `<Link>`: declarative, preferred, and automatically prefetches the target route when visible in the viewport.  
- `useRouter()`: imperative hook for programmatic navigation.  

```tsx
import Link from 'next/link';
<Link href="/dashboard/reports">Reports</Link>
```

```tsx
'use client';
import { useRouter } from 'next/navigation';

const router = useRouter();
router.push(`/users/${id}`);
```

**Summary:**  
- Use `<Link>` for navigation (it prefetches).  
- Use `useRouter()` for imperative navigation.  

---

## 4. Data Loading — resolvers vs server-first

In Angular, resolvers fetch data before activating a route. Next.js takes a server-first approach: Server Components are async by default, so you can `await fetch()` right in your route component:

```tsx
// app/users/page.tsx
export default async function UsersPage() {
  const res = await fetch('https://randomuser.me/api/?results=20', { next: { revalidate: 300 } });
  const data = await res.json();
  return <UsersTable initialUsers={data.results} />;
}
```

This means the server fetches data, renders HTML, and streams it to the browser. You can then hand data to a Client Component for interactivity.

**Summary:**  
- Angular: separate resolver classes.  
- Next.js: data loading built into Server Components.  
- Avoid fetching initial route data in `useEffect`—it delays rendering and harms SEO.  

---

## 5. Lazy Loading — routes and components

Angular requires explicit lazy modules (`loadChildren`). Next.js is lazy by default:

- Each route segment (`page.tsx`, `layout.tsx`) is **code-split** automatically. Visiting `/dashboard` only loads its chunk.  
- `<Link>` prefetches assets in the viewport, similar to Angular’s preloading strategies.  

### Component-level lazy loading

For heavy widgets (charts, editors), you can lazy load with `next/dynamic`:

```tsx
import dynamic from 'next/dynamic';
const HeavyChart = dynamic(() => import('./HeavyChart'), {
  ssr: false,
  loading: () => <p>Loading chart…</p>,
});

export default function ReportsPage() {
  return <HeavyChart />;
}
```

Or with React’s built-in `lazy` + `Suspense`:

```tsx
'use client';
import { Suspense, lazy } from 'react';

const Editor = lazy(() => import('./Editor'));

export default function ArticleEditor() {
  return (
    <Suspense fallback={<p>Loading editor…</p>}>
      <Editor />
    </Suspense>
  );
}
```

### Route-level loading states

Place a `loading.tsx` in a segment to show a skeleton while that segment loads:

```
app/
  dashboard/
    loading.tsx     ← skeleton during server fetch or code split
    page.tsx
```

This is the Next.js analogue to Angular’s route-level loading indicators.

**Summary:**  
- Route-level lazy loading: automatic.  
- Component-level: `next/dynamic` or `React.lazy` + `Suspense`.  
- `loading.tsx` provides UX skeletons while segments load.  

---

## 6. Middleware — route guards

Angular has guards like `canActivate` and `canLoad`. Next.js uses `middleware.ts` at the root or inside a route group. Middleware runs before the request resolves—at the edge or server—so you can redirect or block.

```ts
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(req: NextRequest) {
  const isLoggedIn = Boolean(req.cookies.get('auth'));
  if (!isLoggedIn && req.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', req.url));
  }
  return NextResponse.next();
}
```

**Summary:**  
- Middleware ≈ Angular route guards.  
- Runs server-side; can’t access React state, but can read cookies/headers.  

---

## 7. Advanced Routing Patterns

Next.js goes beyond Angular with advanced patterns:

- **Parallel routes**: render multiple independent slots at one URL (e.g., inbox + preview).  
- **Intercepting routes**: show a route as a modal overlay without leaving the current page (like Angular auxiliary routes).  

These patterns are powerful but should be used intentionally—they can complicate state flow.  

---

## 8. Exercise — Users directory with detail page

**Goal:** Build a users area using the Random User API.  

**Requirements:**  
1. `app/users/layout.tsx`: sidebar + nested outlet.  
2. `app/users/page.tsx` (Server Component): fetch first 20 users, show list with links to `/users/[uuid]`.  
3. `app/users/[uuid]/page.tsx` (Server Component): fetch single user by UUID (or filter list), show details.  
4. `app/users/loading.tsx`: skeleton while list or detail loads.  
5. Add a heavy widget (chart, editor) on detail page using `next/dynamic`.  
6. Add `middleware.ts`: redirect to `/login` if no `auth` cookie for `/users/...`.  

**Angular mapping:**  
- Resolver → Server Component fetch.  
- `canLoad`/`canActivate` → Middleware.  
- Lazy module → automatic code split + `next/dynamic`.  

---

## ✅ Chapter Recap

- Angular Router: centralized config; Next.js Router: file system.  
- Layouts in Next.js are persistent shells, like Angular parents with `router-outlet`.  
- Dynamic routes: `:id` in Angular vs `[id]` in Next.js.  
- Navigation: Angular’s `[routerLink]` vs Next.js `<Link>`; `Router.navigate()` vs `useRouter()`.  
- Data loading: Angular resolvers vs Next.js Server Components.  
- Lazy loading: explicit modules in Angular vs automatic per route in Next.js.  
- Component lazy: `next/dynamic` or `React.lazy` + `Suspense`.  
- Middleware: guards at the server/edge level.  
- Advanced: parallel and intercepting routes.  
- Exercise: Users directory with detail page, skeletons, middleware, and lazy widget.  

---

ℹ️ **Note:** Next.js also optimizes images and static assets (`next/image`, CDN caching). These are crucial for production polish, but we will cover them in the Capstone chapter alongside performance, SEO, and deployment considerations.
