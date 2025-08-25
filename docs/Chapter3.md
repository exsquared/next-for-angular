# Chapter 3: Next.js Data Fetching and the Server-First Model

In the first two chapters, we lived entirely in the client world. We built components, managed state, shared it across siblings, and optimized derived values. That taught us the mental model of React as a UI library. But Next.js changes the game: it says **fetch data on the server first, and only move to the client when you must**.

This is the sharpest departure for Angular developers. With Angular Universal, everything is still Angular: your resolvers run on the server, the app renders, and then the same Angular application boots on the client. In Next.js, however, **the world is split**. Some components run only on the server, others only on the client, and you choose where each belongs.

---

## 1. Server Components: The Default

Every component in Next.js 13+ is a **Server Component** by default. This means you can write asynchronous code directly inside them and fetch data without worrying about shipping JavaScript to the browser.  

Server Components:  
- Can use `fetch()` to load data.  
- Cannot hold state or event handlers.  
- Never ship their JavaScript to the browser.  
- Render HTML that the client can hydrate around.  

For Angular developers, you can think of them as a combination of **resolvers** (which fetch data before rendering) and templates (which render the HTML). But instead of being separate classes, the same React component does both.

**Example:**

```tsx
// app/posts/page.tsx
export default async function PostsPage() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  const posts = await res.json();

  return (
    <ul>
      {posts.slice(0, 10).map(p => (
        <li key={p.id}>{p.title}</li>
      ))}
    </ul>
  );
}
```

Here, `fetch()` runs on the server, long before any JavaScript reaches the client. The client only receives HTML for the first 10 posts.

**Under the hood:** Server Components don’t render directly to HTML. Instead, they produce a special serialized tree called **React Flight**, which is then streamed to the browser. The browser stitches this into the client-side React tree, hydrating only where interactivity is needed.  

**Summary:**  
- Server Components are the default in Next.js.  
- They fetch data and never ship JS to the browser.  
- Think of them as Angular resolvers merged with templates.  

---

## 2. Client Components: Adding Interactivity

Server Components are powerful, but they can’t handle state or events. If you need a button click, an input field, or anything interactive, you must mark the component with `"use client"`.  

Client Components:  
- Can use `useState`, `useEffect`, and other hooks.  
- Can handle events (`onClick`, `onChange`).  
- Receive props from Server Components.  
- Ship JavaScript to the browser and hydrate into React.  

In Angular terms, this is closer to what happens after bootstrap: the static HTML exists, and Angular attaches interactivity by wiring up components.

**Example:**

```tsx
"use client";

export function SearchBox({ onSearch }: { onSearch: (q: string) => void }) {
  return (
    <input
      placeholder="Search posts..."
      onChange={e => onSearch(e.target.value)}
      className="border p-2 rounded"
    />
  );
}
```

**Summary:**  
- Client Components add interactivity.  
- They must be marked with `"use client"`.  
- They hydrate in the browser, like Angular components attaching after bootstrap.  

---

## 3. Data Fetching Strategies: SSR, SSG, ISR

One of the most powerful aspects of Next.js is its **cache-aware fetch API**. Every `fetch` in a Server Component has a caching strategy. This means you don’t need to write custom interceptors like in Angular — caching is built into the framework.

Three main strategies:  

- **SSR (Server-Side Rendering)**: Always fetch fresh data.  
```tsx
await fetch(url, { cache: "no-store" });
```

- **SSG (Static Site Generation)**: Fetch once at build time, cache forever.  
```tsx
await fetch(url, { cache: "force-cache" });
```

- **ISR (Incremental Static Regeneration)**: Cache, but revalidate every N seconds.  
```tsx
await fetch(url, { next: { revalidate: 60 } });
```

Angular comparison:  
- Resolver with no cache = SSR.  
- Prebuilt Angular Universal pages = SSG.  
- A custom caching interceptor with expiry = ISR.

**Summary:**  
- Next.js makes cache strategies explicit in `fetch`.  
- SSR, SSG, and ISR replace custom caching boilerplate.  
- Angular mapping: resolvers + interceptors; Next.js bakes it in.  

---

## 4. Mixing Server and Client Components

Most real pages mix both kinds. The server fetches the data and renders the skeleton. The client adds interactivity like searching, filtering, or pagination.  

Example:

```tsx
// app/posts/page.tsx
import { SearchClient } from "./SearchClient";

export default async function PostsPage() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts", {
    next: { revalidate: 60 }, // ISR: revalidate every 60s
  });
  const posts = await res.json();

  return (
    <div>
      <h1>Posts</h1>
      <SearchClient posts={posts} />
    </div>
  );
}
```

```tsx
// app/posts/SearchClient.tsx
"use client";
import { useState } from "react";

export function SearchClient({ posts }: { posts: any[] }) {
  const [query, setQuery] = useState("");
  const visible = posts.filter(p =>
    p.title.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <div>
      <input
        placeholder="Search posts..."
        value={query}
        onChange={e => setQuery(e.target.value)}
        className="border p-2 rounded"
      />
      <ul>
        {visible.map(p => (
          <li key={p.id}>{p.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

**Under the hood:** The server renders the full list of posts into HTML. The client receives that HTML immediately. Then the client hydrates the `SearchClient` component, making the search box interactive.  

**Summary:**  
- Server fetches, client interacts.  
- This keeps initial load fast (server-rendered HTML) while adding UX improvements in the browser.  

---

## 5. Best Practices and Pitfalls

- ✅ Fetch on the server unless you truly need client fetching.  
- ✅ Use route handlers (`/app/api/.../route.ts`) as proxies when hitting external APIs.  
- ✅ Keep Client Components lean; treat them as widgets.  
- ❌ Don’t fetch initial page data in `useEffect`. It causes flashes and bad SEO.  
- ❌ Don’t mark everything `"use client"` — it bloats your JS bundle.  
- ❌ Don’t reimplement server logic in the client.  

---

## 6. Exercise: Blog List Page

**Task:** Build a blog list page using [JSONPlaceholder `/posts`](https://jsonplaceholder.typicode.com/posts).  

**Requirements:**  
1. Server Component fetches posts from the API.  
2. Use ISR (`revalidate: 60`).  
3. Display the first 20 posts with their titles.  
4. Add a Client Component with a search box to filter posts by title.  
5. Stretch: Add a filter for `userId` (posts belong to users 1–10).  

**Angular mapping:**  
- Server fetch = Angular Resolver.  
- Cache strategies = Angular interceptors.  
- Client search = Angular `@Input` binding + filtering.  

---

## ✅ Chapter Recap

- Angular Universal and Next.js both do SSR, but Next.js splits components into **server** and **client**.  
- Server Components fetch data and never ship JavaScript.  
- Client Components add interactivity with state and events.  
- Caching strategies are built into Next.js fetch (`no-store`, `force-cache`, `revalidate`).  
- Best practice: keep logic server-first, with small client widgets.  
- Exercise: Blog list with server fetch + client-side search.  
