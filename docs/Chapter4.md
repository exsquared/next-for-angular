# Chapter 4: Performance and Rendering Strategies

By now, you’ve seen how React manages state, context, and server-first data fetching in Next.js. But as applications grow, another dimension becomes critical: **performance**. Senior Angular developers already know the importance of performance tuning. Angular gives you tools like `ChangeDetectionStrategy.OnPush`, `trackBy` for `*ngFor`, and the Angular DevTools profiler. React approaches performance from a different angle.  

Angular optimizes *when to check for changes* by controlling the change detection cycle. React, by contrast, always re-renders components when their state or props change, but optimizes *how updates are applied* through its reconciliation algorithm. To master React performance, you need to understand what causes re-renders, how React decides what to commit to the DOM, and how you can intervene when necessary.  

---

## 1. Angular OnPush vs React’s Re-Render Model

Angular applications run on a zone-based change detection system. By default, Angular will check every component in the tree when something changes. You can optimize this with `OnPush`, which tells Angular to only check a component when its inputs change.  

React takes a different path. React’s default behavior is to **re-render a component whenever its state or props change**. At first glance this sounds wasteful. But React’s reconciliation engine compares the new render output with the previous virtual DOM, and only updates the real DOM where differences exist. In other words, Angular minimizes *checks*, React minimizes *commits*.  

**Summary:**  
- Angular: avoids unnecessary checks with `OnPush`.  
- React: embraces re-renders but minimizes DOM mutations through reconciliation.  
- Both aim for the same goal: fast UI updates, but with different philosophies.  

---

## 2. Why Re-Renders Happen in React

In React, every call to `setState` (or `dispatch` from a reducer) schedules a re-render of that component. Re-rendering means the function component runs again, returning new JSX. If props change, child components re-render too.  

**Under the hood:** React tracks components as fibers in a tree. When a component updates, React marks its fiber as “dirty.” During reconciliation, React walks the tree, re-running render functions and comparing the resulting virtual DOM with the previous snapshot. Only differences are committed to the real DOM. This is why React can afford frequent re-renders — the DOM, not your component function, is the expensive part.  

But while re-rendering is cheap, it’s not free. A poorly optimized tree, or state lifted too high, can cause large portions of the app to re-render unnecessarily. This is where performance tools come in.  

**Summary:**  
- Every state/prop change re-renders the component.  
- Reconciliation ensures only differences hit the DOM.  
- Fiber scheduling can batch, pause, or drop renders to keep the UI responsive.  

---

## 3. Preventing Unnecessary Re-Renders

Sometimes re-rendering is harmless. But in large apps, or when rendering heavy components (tables, lists, charts), preventing wasted work matters. React provides three main tools:  

1. **`React.memo`**  
Wraps a component so it only re-renders if its props have changed shallowly.  
Angular analogy: `OnPush` change detection.  

```tsx
const UserRow = React.memo(function UserRow({ user, onSelect }) {
  return <li onClick={() => onSelect(user.id)}>{user.name}</li>;
});
```

2. **`useCallback`**  
Memoizes a function so it has a stable reference across renders. Prevents children wrapped in `React.memo` from re-rendering due to prop identity changes.  

```tsx
const onSelect = useCallback((id) => setSelected(id), [setSelected]);
```

3. **`useMemo`**  
Caches expensive calculations or stabilizes object/array references.  

```tsx
const visible = useMemo(() => users.filter(u => u.active), [users]);
```

**Trade-offs:**  
- Memoization itself has overhead. Wrapping every component in `React.memo` is an anti-pattern.  
- Use profiling to decide where these tools make sense.  

**Summary:**  
- `React.memo`: avoid re-renders when props don’t change.  
- `useCallback`: memoize functions passed to children.  
- `useMemo`: memoize computed values.  
- Angular analogy: `OnPush` + `trackBy`.  

---

## 4. Large Lists and Virtualization

Rendering a list of 500 or 5,000 items can overwhelm even React’s efficient reconciliation. Angular developers know this too, which is why Angular CDK provides `*cdkVirtualFor`.  

React has libraries like **`react-window`** and **`react-virtualized`**, which only render the rows visible in the viewport. Offscreen items are recycled or unmounted.  

**Under the hood:** Instead of a DOM node for every item, virtualization creates a fixed “window” of DOM nodes and reuses them as you scroll. This dramatically reduces memory and improves scroll performance.  

**Summary:**  
- Large lists require virtualization.  
- React-window and react-virtualized are popular solutions.  
- Angular CDK offers a similar feature with `*cdkVirtualFor`.  

---

## 5. Measuring Performance: React Profiler

Optimization without measurement is guesswork. Both Angular and React have profiler tools. Angular DevTools shows change detection cycles; React DevTools includes a **Profiler tab**.  

The React Profiler lets you:  
- See which components rendered and why.  
- Highlight re-renders in real time.  
- Measure wasted renders before/after applying `memo`.  

**Summary:**  
- Profiling is the only reliable way to know if optimization is needed.  
- React Profiler shows render counts, timings, and causes.  
- Always measure before optimizing.  

---

## 6. Best Practices and Anti-Patterns

✅ Keep state local whenever possible.  
✅ Use `memo`, `useCallback`, and `useMemo` only where profiling shows benefit.  
✅ Split contexts to prevent global re-renders.  
✅ Derive data in render; don’t duplicate it in state.  

❌ Don’t prematurely optimize.  
❌ Don’t pass new object/array literals inline as props.  
❌ Don’t over-lift state into a global container without reason.  

---

## 7. Exercise: Optimizing a Large List

**Task:** Start with a naïve list of 500 random users (using the RandomUser API). Each row displays name, email, and a “favorite” star toggle.  

1. Implement the list without optimizations. Notice how toggling a favorite causes all rows to re-render.  
2. Wrap each row in `React.memo`.  
3. Use `useCallback` to stabilize the `onToggleFavorite` function.  
4. Profile the difference in React DevTools.  
5. Stretch: integrate `react-window` to virtualize the list for smooth scrolling.  

**Angular mapping:**  
- Naïve list = `*ngFor` without `trackBy`.  
- Optimized with `React.memo` + `useCallback` = `OnPush` + `trackBy`.  
- Virtualization = Angular CDK’s `*cdkVirtualFor`.  

---

## ✅ Chapter Recap

- Angular optimizes *when* to check; React optimizes *how* to update.  
- React re-renders freely, but reconciliation makes DOM updates cheap.  
- Prevent wasted work with `React.memo`, `useCallback`, and `useMemo`.  
- Large lists require virtualization for smooth performance.  
- Profiling is essential: optimize based on evidence, not guesses.  
