# Introduction

If you’ve spent years building Angular applications, React and Next.js may at first seem strange. Angular surrounds you with structure: decorators, modules, dependency injection, services, RxJS, and lifecycle hooks. React greets you with something that looks deceptively plain—just JavaScript functions returning HTML-like markup. Next.js then adds its own conventions: file-based routing, server components, and a server-first mindset.

This difference in “feel” is not because React lacks fundamentals. Both Angular and React/Next.js solve the same problems: how to build large, maintainable single-page applications. Both use components as building blocks. Both support state management, routing, lazy loading, and server-side rendering. What changes is **philosophy**:

- Angular is a **framework**: complete, prescriptive, with rules for how you structure and scale.
- React is a **library**: minimal, unopinionated, focused only on rendering UI.
- Next.js is a **framework on top of React**: it adds back routing, SSR, layouts, and conventions.

For Angular developers, React may feel like stepping into open terrain after living in a city with strict zoning. It can feel liberating—no modules, no DI container, no templates—but also unsettling. Where do things go? When do they run? What about performance?

The goal of this book is to help you re-map what you already know from Angular into the React/Next.js mindset. You will see that:

- **The fundamentals are the same.** Components, state, and one-way data flow are universal.
- **The differences are in style.** Angular relies on change detection and lifecycles; React uses explicit state updates and pure rendering.
- **Next.js adds structure back.** With server components, layouts, and routing, Next.js feels closer to Angular in completeness.

---

## How to Read This Book

Each chapter follows a rhythm:

1. **Explain the concept in React/Next.js terms.**
2. **Map it to Angular concepts you already know.**
3. **Show a meaningful example with code.**
4. **Provide best practices and common pitfalls.**
5. **Give you an exercise** to solidify the idea.

The book starts with fundamentals—rendering, state, and hooks. Later, we’ll explore composition patterns, performance, server-side rendering, and advanced features like concurrent rendering and server components.

---

## What’s Ahead

- **Chapter 1**: Rendering, lifecycle, and hooks—understanding what React does under the hood and where to put your code.
- **Chapter 2**: State composition—lifting state up, using `useReducer`, and managing shared state.
- **Chapter 3**: Next.js server-first mindset—data fetching, routing, and layouts.
- **Advanced chapters**: memoization, performance tuning, context vs global state, and production-ready patterns.

---

**Key message before we begin:** You already know most of what you need. Don’t be intimidated by the differences. React/Next.js is not a new world—it’s a familiar one seen through a different lens. This book will help you adjust the focus.
