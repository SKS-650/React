# 🦥 Lazy Loading & Code Splitting

> Load components only when they're needed — reduces initial bundle size and speeds up page load.

---

## 🏗️ React.lazy + Suspense

```jsx
import { lazy, Suspense } from 'react';

// ✅ Component is loaded only when it's first rendered
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings  = lazy(() => import('./pages/Settings'));

function App() {
  return (
    <Suspense fallback={<div>Loading... ⏳</div>}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings"  element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```

---

## 🎯 Route-Based Code Splitting

Lazy-load every page component — the most impactful use:

```jsx
const Home      = lazy(() => import('./pages/Home'));
const About     = lazy(() => import('./pages/About'));
const Products  = lazy(() => import('./pages/Products'));
const Dashboard = lazy(() => import('./pages/Dashboard'));

// All routes wrapped in one Suspense
<Suspense fallback={<PageLoader />}>
  <Routes>
    <Route path="/"          element={<Home />} />
    <Route path="/about"     element={<About />} />
    <Route path="/products"  element={<Products />} />
    <Route path="/dashboard" element={<Dashboard />} />
  </Routes>
</Suspense>
```

---

## 🎨 Custom Loading Fallback

```jsx
function PageLoader() {
  return (
    <div className="page-loader">
      <div className="spinner" />
      <p>Loading page...</p>
    </div>
  );
}
```

---

## ⚙️ Dynamic Import (without React.lazy)

For non-component code (libraries, utilities):

```jsx
// Load a heavy library only when needed
async function handleExport() {
  const { default: jsPDF } = await import('jspdf');
  const doc = new jsPDF();
  doc.save('export.pdf');
}
```

---

## 📦 What Gets Split?

```
Before code splitting:
bundle.js → 2.5 MB (loads everything upfront)

After code splitting:
main.js        → 150 KB  (critical path)
dashboard.js   → 300 KB  (loaded when /dashboard is visited)
settings.js    → 100 KB  (loaded when /settings is visited)
```

---

## ✅ Summary

- `React.lazy(() => import('./Component'))` creates a lazy component
- Wrap lazy components in `<Suspense fallback={...}>`
- Route-level splitting gives the biggest wins
- Use Vite's build output to verify chunks are created

---

> ⬅️ Previous: [useMemo & useCallback](./02-useMemo-useCallback.md) | ➡️ Next: [Patterns →](../07-Patterns/01-hoc.md)
