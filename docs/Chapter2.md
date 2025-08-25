# Chapter 2: State Composition and Data Flow — Beyond Local State

In Chapter 1, we explored React’s rendering engine, `useState`, and effects. That gave us the ability to build single components with local memory and side effects. But modern applications are not single components. They are *trees of components* that depend on each other, share state, and sometimes compete for performance budgets.  

Angular developers know this problem well. Angular offers `@Input`/`@Output` for parent-child communication, services for cross-cutting state, and NgRx for explicit, testable transitions. React has equivalents, but they emerge from a different philosophy. Instead of dependency injection and services, React relies on *composition* and *closures*. Instead of Zone.js and global change detection, React depends on *explicit state updates* and *reconciliation*.  

This chapter is about those patterns: lifting state, reducers, and context. More importantly, it’s about **when** to use each, **why** React’s design enforces them, and **how** to avoid scaling pitfalls.  

---

## 1. One-Way Data Flow and State Ownership

React’s mental model is brutally simple: *state lives in one place, and it flows downward as props.* If a child needs to change it, the parent must provide a callback.  

Angular provides syntactic sugar (`[(ngModel)]`) but under the hood does the same thing: one property bound downward, one event emitted upward. The Angular compiler hides the plumbing; React makes you write it out.  

**Why React insists on this**:  
- It makes state ownership explicit. You always know which component “owns” the truth.  
- It keeps rendering predictable under concurrent mode. There’s no implicit two-way binding that might desync.  
- It simplifies debugging: you can trace data changes by following the prop chain.  

**Summary:**  
- React’s one-way data flow is the same as Angular’s, but explicit.  
- This explicitness is deliberate: it’s what makes React concurrent-safe and debuggable.  

---

## 2. Lifting State Up

Imagine a directory page with a search box and a results list. Both depend on the query string. If the search box owns it, the list won’t know when to update. If the list owns it, the box can’t display the current value. The natural solution is for the parent to own it.  

In Angular:  

```ts
@Component({
  selector: 'app-directory',
  template: `
    <app-search-box [query]="query" (queryChange)="query=$event"></app-search-box>
    <app-results-list [query]="query"></app-results-list>
  `
})
export class DirectoryPage {
  query = '';
}
```

In React:  

```tsx
function DirectoryPage() {
  const [query, setQuery] = useState('');

  return (
    <>
      <SearchBox query={query} onChange={setQuery} />
      <ResultsList query={query} />
    </>
  );
}
```

**Under the hood:**  
When `setQuery` is called, React marks the `DirectoryPage` fiber as needing an update. On the next render pass, React re-calls `DirectoryPage` with the new state, producing new props for `SearchBox` and `ResultsList`. Both children are reconciled; only parts of the DOM that changed are committed.  

**Trade-off:**  
- If you lift state too far up, every small change re-renders a large subtree. This is called “over-lifting.”  
- Keep state as close to where it’s needed as possible, and only lift when multiple siblings depend on it.  

**Summary:**  
- “Lift state up” = React’s version of Angular’s `@Input/@Output`.  
- Under the hood, lifting marks the parent fiber dirty and re-renders children.  
- Over-lifting can cause performance issues; balance locality vs sharing.  

---

## 3. When State Gets Complex: `useReducer`

`useState` works well for a handful of fields. But when several values change together, or when you want transitions to be explicit, `useReducer` is better.  

Angular’s NgRx reducers solve the same problem: instead of changing values arbitrarily, you define a set of **actions** that describe how state evolves.  

React’s `useReducer` works the same way:  

```tsx
type State = { query: string; sortBy: 'name' | 'country' };
type Action =
  | { type: 'setQuery'; payload: string }
  | { type: 'setSort'; payload: 'name' | 'country' };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'setQuery': return { ...state, query: action.payload };
    case 'setSort': return { ...state, sortBy: action.payload };
  }
}
```

**Under the hood:**  
- `useReducer` is implemented on top of the same hook system as `useState`.  
- Instead of giving you a setter directly, React wraps it with a `dispatch` function that runs your reducer first.  
- This guarantees immutability (you return a new state object each time) and enforces explicit transitions.  

**Trade-off:**  
- `useReducer` adds ceremony compared to `useState`. Use it when the clarity of explicit transitions outweighs the cost.  
- Don’t replace every `useState` with a reducer. For a single boolean, `useState` is simpler.  

**Summary:**  
- `useReducer` = local NgRx.  
- Pure, immutable transitions keep rendering predictable.  
- Great for complex state; overkill for trivial state.  

---

## 4. Sharing State Beyond Parents: Context

Sometimes lifting state isn’t enough. Authentication, themes, user preferences—these are “ambient” values needed by many components. Passing them down as props creates “prop drilling.”  

Angular solves this with dependency injection: any component can inject a service. React provides **Context**:  

```tsx
const AuthContext = createContext(null);

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  return (
    <AuthContext.Provider value={{ user, setUser }}>
      {children}
    </AuthContext.Provider>
  );
}

function Profile() {
  const { user } = useContext(AuthContext);
  return <p>{user ? `Hello ${user.name}` : 'Not logged in'}</p>;
}
```

**Under the hood:**  
- React walks the fiber tree looking for the nearest matching `Provider`.  
- When the `value` prop changes, all consumers re-render.  
- This can be expensive: a single context update can re-render dozens of components.  

**Trade-offs:**  
- ✅ Great for global concerns (auth, theme).  
- ⚠️ Bad for frequently changing data (like chat messages) — causes widespread re-renders.  
- 🚀 Scaling strategy: split contexts (AuthContext, ThemeContext) or build selector hooks that subscribe only to slices.  

**Summary:**  
- Context = React’s DI analogue.  
- All consumers re-render on value change.  
- Use for global concerns, but split or optimize for performance.  

---

## 5. Derived State and `useMemo`

In Chapter 1, we briefly mentioned `useMemo` as a way to cache expensive calculations. Let’s take a closer look now, because it plays a central role in how we handle **derived state** in React.  

Derived state means values that can be **calculated** from existing state rather than stored separately. For example, filtering a user list by query or sorting results by name. If you store those derived lists in state, you risk bugs: React may re-render with stale data because updates are batched. Instead, you compute them directly during render.  

Here’s where `useMemo` comes in. It tells React: *“Only recompute this value when its dependencies change.”*  

```tsx
const visibleUsers = useMemo(() => {
  return users
    .filter(u => u.name.includes(query))
    .sort((a, b) => a.name.localeCompare(b.name));
}, [users, query]);
```

**Quick refresher:**  
- `useMemo(fn, deps)` runs `fn` and caches the result.  
- On the next render, if `deps` haven’t changed, React reuses the cached value.  
- This improves performance for expensive computations and stabilizes references (useful when passing arrays/objects to memoized children).  

**Under the hood:**  
React stores the memoized value on the fiber node. During render, it compares the dependency array with the previous render’s dependencies. If they’re the same, it skips recomputation and returns the cached value. If they differ, it recomputes and stores the new result.  

**Angular analogy:** this is like memoizing a derived selector in NgRx or caching an RxJS computation so it only re-runs when inputs change.  

**Trade-offs:**  
- Inline computation is often fine; don’t memoize prematurely.  
- Use `useMemo` for expensive computations or when stable references prevent child re-renders.  
- Avoid overuse: `useMemo` itself adds overhead if the function is trivial.  

**Summary:**  
- Keep state minimal; derive the rest.  
- `useMemo` caches derived values until dependencies change.  
- Use it for expensive computations or stable references, not everything.  

---

## 6. Scaling Considerations

Senior developers must think about scaling from 3 components to 300. React provides primitives, but you decide how to scale them.  

**Problems you’ll hit:**  
- Context updates causing global re-renders.  
- Over-lifting state leading to render bombs.  
- Too many reducers making code noisy.  

**Strategies:**  
- Split contexts by domain (AuthContext, ThemeContext, DirectoryContext).  
- Expose custom hooks that return only slices of context.  
- For very large apps, adopt a state library: Redux Toolkit, Zustand, Jotai. These libraries provide selector subscriptions so only the components that care re-render.  

**Summary:**  
- React primitives scale surprisingly far, but not infinitely.  
- Split contexts and memoize slices for performance.  
- Graduate to a store library when multiple teams touch the same state.  

---

## 7. Exercise: People Directory with Shared State

Now that you understand lifting state, reducers, context, and memoization, apply them to extend the Random User exercise into a **People Directory**.  

**Requirements:**  
- Parent lifts `query` and `filters` state so multiple components share it.  
- Use a reducer to manage people list and actions (`appendPeople`, `toggleFavorite`, `setSort`).  
- Wrap components in a Context provider so deeply nested components (like a FavoritesBar) can access state without prop drilling.  
- Compute filtered and sorted results in render with `useMemo`.  
- Favorites stored immutably as IDs (`login.uuid`).  

This exercise isn’t about wiring a UI; it’s about practicing **state ownership**, **explicit transitions**, and **shared access**.  

---

## ✅ Chapter Recap

- React’s one-way data flow mirrors Angular’s, but React makes it explicit.  
- “Lift state up” keeps shared state in the nearest common ancestor; over-lifting can cause render bombs.  
- `useReducer` makes state transitions explicit and testable, like NgRx but local.  
- Context replaces DI services but re-renders all consumers—split contexts for scale.  
- Always derive values instead of storing duplicates; use `useMemo` for expensive derivations.  
- Scaling requires thought: split providers, memoize slices, or adopt a state library.  
