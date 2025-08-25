# Chapter 8: Testing React & Next.js Apps

Testing is one of the most noticeable cultural differences between Angular and React. Angular applications are scaffolded with testing in mind: the CLI generates spec files alongside components, `TestBed` provides dependency injection mocks, and Jasmine/Karma offer defaults. React, by contrast, provides no testing framework at all. You must choose your tools and testing strategy.  

This is not a weakness—it reflects React’s philosophy of **freedom of composition**. Instead of enforcing one testing stack, React encourages you to test behavior, not internals, with whichever combination of tools fits your team.  

In this chapter we’ll explore:  
1. **Unit testing components** with Jest + React Testing Library (RTL).  
2. **Integration testing** with Context, state, and API mocks.  
3. **Mocking network calls** with MSW (Mock Service Worker).  
4. **E2E testing** with Playwright.  
5. **Next.js-specific testing**: Server Components, Server Actions, Route Handlers.  
6. **Best practices and pitfalls**.  
7. **Exercise**: applying all levels of testing to the Users Directory app.  

---

## 1. Unit Testing Components

Angular: The CLI generates spec files; `TestBed` bootstraps a module and lets you assert the DOM.  

React: There is no TestBed. Instead, you test components as functions of props/state. The key tools are:  
- **Jest**: test runner + assertions.  
- **React Testing Library (RTL)**: renders components and queries the DOM like a user would.  

### Example: Testing a simple component
```tsx
// UserCard.tsx
export function UserCard({ user }: { user: { name: string; email: string } }) {
  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}
```

```tsx
// UserCard.test.tsx
import { render, screen } from '@testing-library/react';
import { UserCard } from './UserCard';

test('renders user name and email', () => {
  render(<UserCard user={{ name: 'Alice', email: 'alice@test.com' }} />);
  expect(screen.getByText('Alice')).toBeInTheDocument();
  expect(screen.getByText('alice@test.com')).toBeInTheDocument();
});
```

Key difference: In Angular you’d assert via `fixture.debugElement.query`. In React, you query the DOM as a user would (`getByText`, `getByRole`).  

---

## 2. Integration Testing: State and Context

Unit tests check isolated components. Integration tests ensure components work together, especially when Context or state management is involved.  

Angular: `TestBed` provides mock providers for services.  
React: wrap components in Context providers or mock stores.  

### Example: Testing Context
```tsx
// UserContext.tsx
'use client';
import { createContext, useContext, useState } from 'react';

const UserContext = createContext<any>(null);

export function UserProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState({ name: 'Alice' });
  return (
    <UserContext.Provider value={{ user, setUser }}>
      {children}
    </UserContext.Provider>
  );
}
export function useUser() { return useContext(UserContext); }
```

```tsx
// Greeting.tsx
import { useUser } from './UserContext';
export function Greeting() {
  const { user } = useUser();
  return <h1>Hello {user.name}</h1>;
}
```

```tsx
// Greeting.test.tsx
import { render, screen } from '@testing-library/react';
import { Greeting } from './Greeting';
import { UserProvider } from './UserContext';

test('greets user from context', () => {
  render(<UserProvider><Greeting /></UserProvider>);
  expect(screen.getByText(/Hello Alice/)).toBeInTheDocument();
});
```

---

## 3. Mocking Network Calls

Angular: TestBed + HttpClientTestingModule intercepts HTTP calls.  
React: common practice is **MSW (Mock Service Worker)**, which intercepts fetch/XHR at the network layer.  

```tsx
// users.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import { setupServer } from 'msw/node';
import { rest } from 'msw';
import UsersPage from './UsersPage';

const server = setupServer(
  rest.get('https://randomuser.me/api/', (req, res, ctx) =>
    res(ctx.json({ results: [{ name: { first: 'Alice' } }] }))
  )
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('renders users from API', async () => {
  render(<UsersPage />);
  await waitFor(() => screen.getByText(/Alice/));
});
```

This is equivalent to Angular’s mocked HttpClient responses.

---

## 4. End-to-End (E2E) Testing with Playwright

Angular: Protractor was standard (deprecated), many now use Cypress.  
React/Next: Playwright or Cypress are common.  

E2E tests run against the actual app in a browser.  

```ts
// users.e2e.ts
import { test, expect } from '@playwright/test';

test('navigates from users list to detail page', async ({ page }) => {
  await page.goto('/users');
  await page.click('text=Alice');
  await expect(page.locator('h2')).toHaveText('Alice');
});
```

Key benefit: verifies SSR content, routing, and integration with backend.  

---

## 5. Testing Next.js Specifics

### Server Components
Server Components don’t run in the browser. Instead, test them by rendering their HTML output.  

```tsx
// UsersPage.test.tsx
import UsersPage from './page';

test('renders server-side users list', async () => {
  const html = await UsersPage(); // call directly, returns JSX/HTML
  expect(html).toMatch(/Users/);
});
```

### Server Actions
Test as async functions:  

```tsx
// actions.test.ts
import { registerUser } from './actions';

test('registers user with valid data', async () => {
  const formData = new FormData();
  formData.set('email', 'test@test.com');
  const result = await registerUser(formData);
  expect(result.success).toBe(true);
});
```

### Route Handlers
Test them as pure functions:  

```tsx
import { GET } from './route';

test('GET returns JSON', async () => {
  const res = await GET();
  const body = await res.json();
  expect(body.results).toBeDefined();
});
```

---

## 6. Best Practices & Pitfalls

✅ Test behavior, not internals.  
✅ Mock network with MSW, not manual stubs.  
✅ Use Jest/RTL for unit/integration, Playwright for E2E.  
✅ Always test critical flows (auth, forms, navigation).  
✅ Test Server Actions and Route Handlers directly.  

❌ Don’t snapshot everything; snapshot only stable HTML.  
❌ Don’t over-test trivial components.  
❌ Don’t test hook internals; test the observable behavior.  

---

## 7. Exercise — Testing the Users Directory

**Unit test:**  
- Write a test for `UserCard` to render name/email.  

**Integration test:**  
- Mock API with MSW.  
- Render `UsersPage`, assert users list displays.  

**E2E test:**  
- Use Playwright: navigate from `/users` list to `/users/[id]` detail.  
- Assert that SSR content renders before hydration.  

**Next.js specific:**  
- Write a unit test for a Server Action handling registration.  
- Write a test for a Route Handler returning mocked JSON.  

---

## ✅ Chapter Recap

- Angular scaffolds testing; React/Next.js requires assembling Jest, RTL, MSW, Playwright.  
- Unit tests focus on behavior of components.  
- Integration tests handle state/Context and API mocking.  
- MSW provides a TestBed-equivalent for HTTP.  
- E2E tests ensure navigation and SSR work correctly.  
- Next.js-specific pieces (Server Components, Actions, Route Handlers) can be tested directly as functions.  
- Best practice: test behavior, not implementation details.  
