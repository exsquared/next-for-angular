# Chapter 7: Animations & Transitions

Angular gives you a batteries-included animation DSL (`trigger`, `state`, `transition`) that compiles down to performant CSS transforms. React and Next.js, by contrast, don’t prescribe an animation system. Instead, you pick the right tool for the job: **plain CSS** for simple transitions, or **Framer Motion** for declarative, state-driven animations.  

This chapter maps Angular’s mental model to React’s options, shows how **page transitions** work in the App Router, and goes deep on **custom animations**—from hand-rolled CSS keyframes to bespoke Framer Motion orchestration.

---

## 1. Philosophy and Performance Fundamentals

Animations are not just decoration; they shape perceived performance. Both Angular and React emphasize the same principle: keep animations cheap by animating **GPU-friendly properties** (`transform` and `opacity`) instead of layout properties (`width`, `height`, `top`, `left`).

Golden rules:  
- Stick to `transform` and `opacity` for smooth 60fps animations.  
- Use short durations (150–250ms) to avoid sluggishness.  
- Respect `prefers-reduced-motion` so users can opt out.  
- Don’t mask slow loads with long animations—fix load performance first.  

Angular mapping:  
- Angular `trigger` states ≈ Framer Motion’s `variants`.  
- Angular reusable animations ≈ React motion presets (CSS classes or Framer variant objects).  

---

## 2. CSS Transitions and Keyframes

For micro-interactions (hover, focus, button presses), plain CSS is still the lightest solution.  

**CSS transition (hover):**  
```css
.button {
  transition: transform .15s ease, opacity .15s ease;
}
.button:hover { transform: translateY(-2px); }
.button:active { transform: translateY(0) scale(.98); }
```

**CSS keyframes (pop-in):**  
```css
@keyframes pop-in {
  from { transform: scale(.9); opacity: 0; }
  to   { transform: scale(1);  opacity: 1; }
}

.card-enter {
  animation: pop-in .18s cubic-bezier(.2,.8,.2,1);
}
```

**Reduced motion fallback:**  
```css
@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; transition: none !important; }
}
```

When to stop at CSS: hover effects, skeleton shimmer, or anything simple that doesn’t need orchestration.

---

## 3. Framer Motion — Angular-Style DSL for React

For state-driven animations, **Framer Motion** is the de facto choice. Its **variants** feel a lot like Angular’s animation states.

```tsx
'use client';
import { motion } from 'framer-motion';

const item = {
  hidden:  { opacity: 0, y: 8 },
  visible: { opacity: 1, y: 0, transition: { type: 'spring', stiffness: 400, damping: 30 } }
};

export function MenuItem({ children }) {
  return <motion.li variants={item} initial="hidden" animate="visible">{children}</motion.li>;
}
```

- `variants` ≈ Angular states.  
- `initial`, `animate`, and `exit` ≈ enter/leave transitions.  
- `transition` supports **spring** or **tween** easings.  

You can also **stagger children** easily:  

```tsx
const list = { visible: { transition: { staggerChildren: .05 } } };
<motion.ul initial="hidden" animate="visible" variants={list}>…</motion.ul>
```

---

## 4. Next.js Page Transitions

In Angular, you might animate `router-outlet`. In Next.js, you wrap a **client layout** with Framer’s `AnimatePresence` and animate child routes.

```tsx
// app/layout.tsx
'use client';
import { AnimatePresence, motion } from 'framer-motion';
import { usePathname } from 'next/navigation';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  const pathname = usePathname();
  return (
    <AnimatePresence mode="wait">
      <motion.main
        key={pathname}
        initial={{ opacity: 0, y: 6 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: -6 }}
        transition={{ duration: 0.18, ease: [0.2, 0.8, 0.2, 1] }}
      >
        {children}
      </motion.main>
    </AnimatePresence>
  );
}
```

Key points:  
- Layout must be `"use client"`.  
- `key={pathname}` forces animations on route changes.  
- Keep transitions short for snappy navigation.

---

## 5. Custom Animations

Sometimes you need motion beyond presets. React gives you full freedom.

### 5.1 Custom CSS
- **Custom easing**:  
  ```css
  cubic-bezier(0.23, 1, 0.32, 1); /* easeOutQuint */
  ```
- **Keyframes with CSS variables**:  
  ```css
  @keyframes slide-in {
    from { transform: translateY(var(--y, 8px)); opacity: 0; }
    to   { transform: translateY(0); opacity: 1; }
  }
  .panel { --y: 12px; animation: slide-in .2s cubic-bezier(.2,.8,.2,1); }
  ```

### 5.2 Framer Motion Customization
- **Keyframe arrays:**  
  ```tsx
  <motion.div animate={{ scale: [0.98, 1.02, 1] }} transition={{ duration: .28 }} />
  ```
- **Custom springs:**  
  ```tsx
  <motion.div transition={{ type: 'spring', stiffness: 520, damping: 32 }} />
  ```
- **Variant functions with props:**  
  ```tsx
  const item = {
    visible: (i: number) => ({ opacity: 1, transition: { delay: i * 0.05 } }),
    hidden: { opacity: 0 }
  };
  ```

### 5.3 Orchestration
- Manual control with `useAnimation()`.  
- Gesture-driven motion (`whileHover`, `whileTap`, `drag`).  
- Scroll-linked animations with `useScroll` and `useTransform`.  

```tsx
const { scrollYProgress } = useScroll();
const scale = useTransform(scrollYProgress, [0, 1], [1, 0.96]);
<motion.header style={{ scale }} />;
```

### 5.4 Layout Animations (FLIP)
Framer supports FLIP-style transitions with the `layout` prop. Perfect for animating reordering lists.

```tsx
<motion.li layout transition={{ type: 'spring', stiffness: 500, damping: 40 }} />
```

---

## 6. Reusable Animation Architecture

Angular encourages reusable animations; React can too.  

- Define motion presets in `motionPresets.ts`.  
- Provide defaults with a `MotionConfig` wrapper.  

```tsx
'use client';
import { MotionConfig } from 'framer-motion';

export function MotionProvider({ children }: { children: React.ReactNode }) {
  return (
    <MotionConfig transition={{ duration: .18, ease: [0.2, 0.8, 0.2, 1] }}>
      {children}
    </MotionConfig>
  );
}
```

---

## 7. Accessibility & Reduced Motion

- Respect `prefers-reduced-motion` (`useReducedMotion()` in Framer).  
- Keep focus order intact during page transitions.  
- Favor short durations and meaningful transitions.  

```tsx
const shouldReduce = useReducedMotion();
<motion.div animate={shouldReduce ? { opacity: 1 } : { opacity: 1, y: 0 }} />;
```

---

## 8. Performance Checklist

- Animate `transform`/`opacity`, not layout.  
- Avoid animating expensive properties (shadows, gradients).  
- Use `will-change` sparingly.  
- Test with DevTools (paint flashing, FPS).  

---

## 9. Exercise — Route & List Motion

**Part A: Page transitions**  
- Wrap root layout with `AnimatePresence`.  
- Animate fade/translate on route changes.  
- Respect reduced-motion preference.  

**Part B: List reordering**  
- Build a draggable user list (Random User API).  
- Animate reordering with `layout` prop.  
- Add a “favorite pulse” custom keyframe animation.  

Stretch: add scroll-linked header shrink using `useScroll` + `useTransform`.

---

## ✅ Chapter Recap

- CSS for simple micro-interactions; Framer Motion for complex state-driven animations.  
- Angular `trigger` states ≈ Framer `variants`.  
- Next.js page transitions live in a client layout with `AnimatePresence`.  
- Custom animations: keyframes, springs, scroll-linked motion, FLIP.  
- Reuse variants with shared presets.  
- Always respect reduced motion and measure performance.  
