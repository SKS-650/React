# ⚡ Performance: useMemo & useCallback

> See [Hooks: useMemo & useCallback](../03-Hooks/06-useMemo-useCallback.md) for the full reference.
> This file focuses on **performance-specific patterns**.

---

## 🧮 useMemo for Expensive Calculations

```jsx
// Sorting 10,000 items — expensive
const sortedList = useMemo(() => {
  return [...items].sort((a, b) => a.price - b.price);
}, [items]);
```

---

## 🔗 useCallback to Stabilize Props

```jsx
// Without useCallback — new function reference = memo child re-renders
const handleDelete = useCallback((id) => {
  setItems(prev => prev.filter(item => item.id !== id));
}, []); // stable — never recreated

// MemoizedRow only re-renders when its own data changes
{items.map(item => (
  <MemoizedRow key={item.id} item={item} onDelete={handleDelete} />
))}
```

---

## 🛠️ Profiling Before Optimizing

Use React DevTools Profiler to find actual bottlenecks:

1. Open DevTools → Profiler tab
2. Record an interaction
3. Find which components take the most time
4. Apply `memo`/`useMemo`/`useCallback` to those specific components

> **Never optimize blind.** The overhead of memoization can outweigh its benefit for cheap components.

---

## ✅ Performance Checklist

- [ ] Profile first — find the actual slow components
- [ ] `React.memo` on expensive leaf components with stable props
- [ ] `useCallback` for functions passed as props to memoized children
- [ ] `useMemo` for derived data from expensive calculations
- [ ] Avoid creating objects/arrays inline in JSX (they break memo)

---

> ➡️ Next: [Lazy Loading →](./03-lazy-loading.md)
