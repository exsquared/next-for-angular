# Chapter 10: Architecture Choices — Next.js, BFF, and Backend APIs

When you build applications with React or Angular, the architecture usually follows a familiar pattern. The frontend is responsible for rendering the user interface and orchestrating client-side state. A Backend-for-Frontend (BFF) layer, often built in Node.js or Nest.js, sits in the middle. Its job is to adapt backend APIs into a client-friendly shape, enforce policies, and standardize error handling. Finally, one or more backend services provide the actual domain logic, data integrity, and persis...

This **three-tier structure** — frontend → BFF → backend — has become the standard because it scales well across teams. The BFF protects the frontend from backend changes, gives mobile and web apps a shared contract, and centralizes concerns like authentication, rate-limiting, and caching.  

But Next.js complicates this picture. Unlike a plain React SPA, a Next.js application is not just a frontend. It runs on the server, too. With features like **Route Handlers**, **Server Actions**, **middleware**, and **data caching with revalidation**, Next.js allows you to perform tasks that traditionally lived in the BFF layer. Suddenly, your frontend project can authenticate users, call third-party APIs from the server, normalize responses, and even manage caching policies — all without leaving the Next.js repo.  

This raises important architectural questions. Should you continue to maintain a separate BFF when Next.js seems to offer many of the same capabilities? Is it a good practice to embed BFF logic directly in Next.js, or is it safer to keep responsibilities separate?  

In this chapter, we’ll explore those questions. We’ll look at:  

- How the **traditional React/Angular + BFF architecture** works and why it became the norm.  
- What **Next.js adds to the picture** with its server-side features.  
- The pros and cons of putting BFF logic directly in Next.js.  
- A pragmatic hybrid model that balances flexibility with clear separation of concerns.  

By the end, you’ll have a framework for deciding when to lean on Next.js’s built-in server capabilities, and when to keep a dedicated BFF in Node.js.  

---

## When Next.js Is Enough as a BFF

For page-scoped logic, Next.js Route Handlers and Server Actions are an excellent fit.  

Imagine a dashboard page that needs data from two upstream APIs, with some light transformation and an auth check. In Angular, you would call a BFF endpoint to aggregate these. In Next.js, you can colocate the aggregation right next to the page:

```tsx
// app/api/dashboard/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  const [users, stats] = await Promise.all([
    fetch('https://api.example.com/users').then(r => r.json()),
    fetch('https://api.example.com/stats').then(r => r.json())
  ]);
  return NextResponse.json({ users, stats });
}
```

This approach reduces boilerplate. The **Next.js app becomes its own mini BFF**, shaping the response for its own pages.  
It works especially well when:  
- Only the web frontend consumes this data.  
- The transformation is lightweight and tightly coupled to UI needs.  
- You want to leverage Next.js’s cache and revalidation directly.  

---

## When to Keep a Separate BFF in Node.js

But not all logic belongs in Next.js. Consider scenarios where:  

- **Multiple clients need the same contract** (web, mobile, partner apps).  
- **Business rules or compliance** must be enforced consistently (quotas, pricing, approvals).  
- **Long-running tasks** (file processing, queues, WebSockets) exceed the limits of serverless runtimes.  
- **Organization boundaries** require APIs to be versioned, audited, or deployed independently.  

In these cases, a dedicated BFF is still the right home. Next.js should act as the *consumer* of the BFF, not its replacement.  

Angular developers will recognize this separation: just like Angular would not embed business rules directly in a component, Next.js should not absorb all backend logic.  

---

## A Pragmatic Hybrid Model

The most effective architecture for many teams is a **hybrid**:  

- **Next.js** handles rendering and page-scoped glue. It can aggregate a couple of APIs, add auth headers, and set cache tags.  
- **BFF (Node.js)** provides stable, versioned contracts for all frontends. It owns cross-cutting concerns: auth, validation, rate-limiting, and error normalization.  
- **Backend APIs** remain authoritative for domain logic and persistence.  

This way, Next.js is empowered to move quickly without turning into a “backend in disguise,” and the BFF continues to provide stability and reuse.

---

## Example Flow

Let’s trace a user list request in this hybrid world:

1. **Next.js page** fetches `/api/users` (Route Handler).  
2. The Route Handler calls the **BFF** (`/v1/users`) with the user’s auth token.  
3. The **BFF** aggregates from the user service and metadata service, applies policies, and normalizes errors.  
4. The **backend services** provide raw data (users, metadata).  

The frontend enjoys a fast, cacheable API that speaks exactly the shape it needs. The BFF ensures consistent rules across all clients. The backend remains clean, focused on domain invariants.

---

## Anti-Patterns to Avoid

It’s easy to misuse Next.js’s server features. Common pitfalls include:

- **Pushing business rules into Route Handlers** “just for now” — they never move and soon mobile needs them.  
- **Skipping a BFF entirely** and letting the frontend call every backend directly — leading to brittle UIs and duplicated logic.  
- **Overloading Next.js** with long-running jobs, WebSockets, or background tasks — stretching it beyond its runtime limits.  

Angular veterans know the danger of bloated components. In Next.js, bloated Route Handlers are the same trap.

---

## Recommended Repo Structure

For teams that want a clear separation, a monorepo layout works well:

```
/apps
  /web-next        # Next.js frontend (Route Handlers only for page glue)
  /bff             # Node/Nest.js service
  /mobile          # (if you have React Native)
/packages
  /contracts       # OpenAPI/GraphQL schema + generated clients
  /ui              # shared UI components
```

- Frontends import typed clients from `/packages/contracts`.  
- The BFF owns the contract and normalizes errors.  
- Next.js consumes BFF APIs and adds page-scoped caching/revalidation.  

---

## Recap

Next.js’s server features are powerful, but they are not a wholesale replacement for a dedicated BFF. The right approach is contextual:

- Use **Next.js Route Handlers/Server Actions** for page-scoped glue and UI-focused caching.  
- Keep a **separate Node.js BFF** for shared contracts, business rules, and multiple clients.  
- Let **Backend APIs** own the domain.  

In short: Next.js is an excellent adapter; Node.js BFF remains the contract keeper; backend services are the source of truth. Keeping these boundaries clear helps you scale systems — and teams — without losing control.  
