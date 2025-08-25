# Chapter 1: Rendering, Lifecycle, and Hooks — The Fundamentals

The heart of React is simple: components are functions of state and props. But to use React effectively, you need to understand its **rendering model**, how **hooks** expose the lifecycle, and what belongs where. This chapter builds that foundation and maps it to the Angular lifecycle you already know.

---

## Render Phase vs. Commit Phase

Angular uses Zone.js to track async events and run change detection. It “scans” the tree for changes and updates bindings. React doesn’t scan—it re-renders components when their **state**, **props**, or **context** change.

React separates work into two steps:

- **Render phase:** Your component function is called. It returns JSX, describing what the UI *should* look like. This must be pure—no side effects.
- **Commit phase:** React diffs the new JSX against the previous one, updates the DOM, and runs effects. This is when subscriptions, timers, or DOM interactions are safe.

👉 Think of render as Angular’s template evaluation, and commit as the point when Angular lifecycle hooks would run.

---

## `useState`: Local Memory Across Renders

In Angular, you might write:

```ts
@Component({
  selector: 'app-user-search',
  template: `
    <input [(ngModel)]="query" (ngModelChange)="queryChange.emit($event)" />
  `
})
export class UserSearch {
  @Input() query: string = '';
  @Output() queryChange = new EventEmitter<string>();
}
```

Here, `query` is bound to the input, and `queryChange` notifies the parent when it changes.

In React, you use `useState` for local memory and props for communication:

```tsx
'use client';
import { useState } from 'react';

export function UserSearch({ onQuery }: { onQuery: (q: string) => void }) {
  const [query, setQuery] = useState('');

  return (
    <input
      value={query}                          // local state
      onChange={e => {
        setQuery(e.target.value);            // update state
        onQuery(e.target.value);             // call parent callback
      }}
      placeholder="Search users..."
      className="border rounded px-2 py-1 w-full"
    />
  );
}
```

- `query` is local state.  
- `setQuery` is the setter React provides.  
- `onQuery` is a **prop**—a function passed by the parent, just like Angular’s `@Output`.

---

## `useEffect`: Side Effects After Commit

In Angular, you’d open a WebSocket in `ngOnInit` and close it in `ngOnDestroy`. React does this with `useEffect`.

```tsx
'use client';
import { useState, useEffect } from 'react';

export function NotificationsPanel() {
  const [messages, setMessages] = useState<string[]>([]);

  useEffect(() => {
    const ws = new WebSocket('wss://example.com/notifications');
    ws.onmessage = (event) => {
      setMessages(prev => [...prev, event.data]); // append immutably
    };

    return () => ws.close(); // cleanup like ngOnDestroy
  }, []);

  return <ul>{messages.map((m, i) => <li key={i}>{m}</li>)}</ul>;
}
```

- Effects are for **side effects only**: subscriptions, timers, DOM APIs.  
- They run after commit and clean up on unmount.  
- Never put derived values or initial server fetches in effects.

---

## `useLayoutEffect`: For Precise DOM Work

Sometimes you need to measure DOM before paint (e.g., tooltip positioning). `useLayoutEffect` runs synchronously after DOM updates but before paint.

```tsx
const tooltipRef = useRef<HTMLDivElement>(null);
const [tooltipPos, setTooltipPos] = useState({ top: 0, left: 0 });

useLayoutEffect(() => {
  if (tooltipRef.current) {
    const rect = tooltipRef.current.getBoundingClientRect();
    setTooltipPos({ top: rect.bottom, left: rect.left });
  }
}, []);
```

This is React’s version of `ngAfterViewInit`, but with stricter use. Avoid unless necessary; it blocks paint.

---

## Best vs. Bad Practices

- ✅ Keep render pure: no side effects inside the component function.  
- ✅ Keep state minimal and immutable: store sources of truth, not every derived value.  
- ✅ Use effects for side effects only: subscriptions, timers, DOM APIs.  
- ❌ Don’t fetch initial route data in `useEffect`—do it in Next.js Server Components.  
- ❌ Don’t mutate arrays/objects in place—React may skip updates.  
- ❌ Don’t treat `useEffect` like `ngOnInit` dumping ground.

---

## Angular ↔ React Lifecycle Mapping

- `ngOnInit` → `useEffect(..., [])`  
- `ngOnChanges` → `useEffect(..., [dep])`  
- `ngOnDestroy` → cleanup in `useEffect`  
- `ngAfterViewInit` → `useLayoutEffect`

---

## Exercise: Users Page with Pagination

**Build:**  
- Fetch 20 users from [randomuser.me](https://randomuser.me) (page=1, fixed `seed`) in a **Server Component**.  
- Render a list with name + email.  
- Add a **Load more** button in a client component.  
- On click: fetch next page, append immutably, handle loading/error.  

**Key identifiers:**  
- `users`: client state array.  
- `setUsers`: appends results immutably.  
- `page`: state tracking current page.  
- `setPage`: functional updater (`p => p+1`).  

**Constraints:**  
- Don’t fetch initial data in `useEffect`.  
- Disable button while loading.  
- Use stable keys (`login.uuid`).  

---

## Reflection Questions

1. How does React’s render/commit split compare to Angular’s change detection?  
2. Why is immutability more critical in React than Angular?  
3. What belongs in render vs in effects?  
4. Why avoid fetching initial route data in `useEffect` in Next.js?  
5. How do functional updaters prevent stale state bugs?
