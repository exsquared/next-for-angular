# Chapter 6: Forms & User Input

Forms are one of the biggest mental shifts for Angular developers moving into React. Angular treats forms as a **first-class citizen**: you get Reactive Forms (`FormGroup`, `FormControl`) and Template-Driven Forms (`ngModel`), validators, async checks, and a declarative API—all built into the framework. React, by contrast, gives you the DOM and event system, and leaves the rest up to you.  

This is not a weakness—it’s a difference in philosophy. Angular says *forms are too important not to standardize*. React says *forms are too diverse to standardize*. As a result, React developers compose forms from primitives (controlled/uncontrolled inputs, state hooks, refs) or bring in lightweight libraries like `react-hook-form`.  

Understanding this difference is crucial: if you carry Angular’s expectations straight into React, you may be frustrated. But once you see how React’s approach works, you’ll gain finer control and performance options than Angular sometimes allows.

---

## 1. Under the Hood — How React Handles Inputs

React uses a **synthetic event system** to normalize browser quirks. When you type into an input in React, here’s what happens:  

1. Browser raises an `input` or `change` event.  
2. React intercepts it through event delegation (registered at the document root).  
3. Your `onChange` handler runs with a synthetic event.  
4. If you’re using a controlled input, React updates component state.  
5. On the next render, React sets the `value` prop on the DOM input.  

This cycle makes controlled inputs predictable: React state is the *single source of truth*.  

Angular mapping:  
- **Controlled input** = Angular Reactive Forms (`FormControl` owns value).  
- **Uncontrolled input** = Angular Template-Driven Forms (`ngModel` or DOM owns value).  

---

## 2. Controlled vs Uncontrolled Inputs

**Controlled inputs**: every keystroke updates React state.  

```tsx
'use client';
import { useState } from 'react';

export default function ControlledExample() {
  const [email, setEmail] = useState('');
  return (
    <input
      type="email"
      value={email}
      onChange={e => setEmail(e.target.value)}
      className="border p-2"
    />
  );
}
```

- Pros: one source of truth, easy validation, predictable state.  
- Cons: every keystroke re-renders the component → can lag in very large forms.  

**Uncontrolled inputs**: value lives in the DOM until you read it via `ref`.  

```tsx
'use client';
import { useRef } from 'react';

export default function UncontrolledExample() {
  const ref = useRef<HTMLInputElement>(null);

  function handleSubmit() {
    alert(ref.current?.value);
  }

  return (
    <>
      <input type="text" ref={ref} className="border p-2" />
      <button onClick={handleSubmit}>Submit</button>
    </>
  );
}
```

- Pros: fewer re-renders, better for performance in large forms.  
- Cons: less immediate control and validation.  

---

## 3. Managing Form State

In Angular, you typically use `FormGroup` to aggregate controls. In React, you build this yourself.  

**Option 1: Local State per Field**  
```tsx
const [name, setName] = useState('');
const [email, setEmail] = useState('');
```

**Option 2: Single Object + Reducer**  
```tsx
'use client';
import { useReducer } from 'react';

function reducer(state: any, action: any) {
  return { ...state, [action.field]: action.value };
}

export default function FormReducer() {
  const [form, dispatch] = useReducer(reducer, { name: '', email: '' });
  return (
    <>
      <input
        value={form.name}
        onChange={e => dispatch({ field: 'name', value: e.target.value })}
      />
      <input
        value={form.email}
        onChange={e => dispatch({ field: 'email', value: e.target.value })}
      />
    </>
  );
}
```

This feels like Angular’s `FormGroup`, where each field is a control and the group aggregates them.  

**Option 3: Context for Multi-Step Forms**  
For multi-step forms (wizard flows), React Context can persist form state across routes—similar to Angular services that store form state globally.  

---

## 4. Validation Strategies

Validation in React is not built-in—you decide where and how it runs:  

- **Inline onChange**: validate while typing (fast checks only).  
- **OnBlur**: validate when the user leaves a field.  
- **OnSubmit**: run full validation before sending.  

**Cross-field validation**  
```tsx
if (form.password !== form.confirmPassword) {
  setError('Passwords do not match');
}
```

**Async validation** (like Angular’s `AsyncValidator`)  
```tsx
async function validateEmail(email: string) {
  const res = await fetch(`/api/check-email?email=${email}`);
  const { available } = await res.json();
  return available;
}
```

Best practice: debounce async checks to avoid hitting the server on every keystroke.  

---

## 5. Libraries for Scale

Building forms by hand is fine for small apps. For enterprise-scale, use libraries.  

- **React Hook Form**  
  - Optimized for performance.  
  - Registers inputs via refs, avoiding re-renders on keystrokes.  
  - Perfect for large or complex forms.  

```tsx
'use client';
import { useForm } from 'react-hook-form';

export default function RegisterForm() {
  const { register, handleSubmit, formState: { errors } } = useForm();
  const onSubmit = (data: any) => console.log(data);

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email', { required: true })} />
      {errors.email && <p>Email is required</p>}
      <button type="submit">Submit</button>
    </form>
  );
}
```

- **Formik**  
  - More structured and declarative.  
  - Stores state in React, heavier than React Hook Form.  

- **Zod/Yup**  
  - Schema-based validation libraries.  
  - Integrate with React Hook Form or Formik for clean validation logic.  

---

## 6. Advanced Inputs

- **File inputs**: always uncontrolled; React doesn’t hold file objects in state.  
- **Checkboxes**: controlled via `checked` prop.  
- **Radio groups**: controlled via `checked` and `onChange`.  
- **Selects**: controlled with `value` and `onChange`.  
- **Date pickers**: often rely on third-party libraries (React doesn’t ship one).  

Angular mapping: Angular ships wrappers for these; in React, you rely on HTML elements or ecosystem packages.  

---

## 7. Forms in Next.js

In Next.js, forms can take advantage of **progressive enhancement**:  

- HTML forms still work → server receives POST.  
- Next.js **Server Actions** let you call server functions directly from form submissions.  

Example:  
```tsx
// app/register/page.tsx
export default function RegisterPage() {
  async function registerUser(formData: FormData) {
    'use server';
    const email = formData.get('email');
    // server-side validation and persistence
  }

  return (
    <form action={registerUser}>
      <input name="email" />
      <button type="submit">Register</button>
    </form>
  );
}
```

This is powerful: no client fetch is needed for simple forms. Angular developers will see this as similar to Angular services—but server actions cut boilerplate by colocating mutations directly with UI.  

---

## 8. Best Practices & Pitfalls

✅ Keep form state as local as possible.  
✅ Use `react-hook-form` for large or performance-critical forms.  
✅ Validate inline for simple rules, async/debounced for server checks.  
✅ Always validate again on the server (security).  
✅ Split large forms into subcomponents to isolate re-renders.  

❌ Don’t put every keystroke into a global store—it kills performance.  
❌ Don’t rely solely on client validation.  
❌ Don’t re-render the whole form on every field update—use libraries to avoid this.  

---

## 9. Exercise — Registration & Multi-Step Form

**Part 1: Registration Form**  
- Email, password, confirm password.  
- Inline validation: required fields.  
- Async email availability check.  
- Cross-field validation: password matches confirm.  

**Part 2: Multi-Step Form**  
- Step 1: account info.  
- Step 2: profile details (name, avatar).  
- Persist state across steps using Context.  
- Submit to a Next.js Server Action for final persistence.  

Angular mapping:  
- Angular FormGroup with validators → React Hook Form + Zod schema.  
- Angular async validator → debounced fetch to API.  
- Angular multi-step wizard → React Context + layouts.  

---

## ✅ Chapter Recap

- Angular: forms are framework features; React: forms are built from primitives or libraries.  
- Controlled inputs = React state; Uncontrolled = DOM state.  
- Performance: controlled inputs can lag; libraries like React Hook Form optimize.  
- Validation: inline, cross-field, async, schema-based.  
- Next.js adds Server Actions for direct server-side persistence.  
- Exercise: registration + multi-step form.  
