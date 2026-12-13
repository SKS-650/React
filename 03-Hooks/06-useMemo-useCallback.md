# ⚡ useMemo & useCallback

> Both hooks **memoize** (cache) values to avoid unnecessary recalculation or recreation on every render.

---

## 🧮 useMemo — Cache a Computed Value

```jsx
import { useMemo } from 'react';

const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
```

- Runs the function and **caches the result**
- Recalculates only when dependencies change
- Returns the **value** itself

### Example

```jsx
function ProductList({ products, filter }) {
  // ✅ Only recalculates when products or filter changes
  const filtered = useMemo(() => {
    return products.filter(p =>
      p.name.toLowerCase().includes(filter.toLowerCase())
    );
  }, [products, filter]);

  return (
    <ul>
      {filtered.map(p => <li key={p.id}>{p.name}</li>)}
    </ul>
  );
}
```

Without `useMemo`, the filter runs on every render (even when unrelated state changes).

---

## 🔗 useCallback — Cache a Function

```jsx
import { useCallback } from 'react';

const memoizedFn = useCallback(() => {
  doSomething(a, b);
}, [a, b]);
```

- Returns a **stable function reference**
- Useful when passing callbacks to child components wrapped in `React.memo`

### Example

```jsx
function Parent() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState('');

  // ✅ handleClick won't be recreated unless count changes
  const handleClick = useCallback(() => {
    console.log('Count:', count);
  }, [count]);

  return (
    <>
      <input value={text} onChange={e => setText(e.target.value)} />
      <Child onClick={handleClick} />
    </>
  );
}

const Child = React.memo(({ onClick }) => {
  console.log('Child rendered');
  return <button onClick={onClick}>Click</button>;
});
```

Without `useCallback`, `handleClick` is recreated on every render → `Child` re-renders every time `text` changes (even though it doesn't use `text`).

---

## 🆚 useMemo vs useCallback

| | `useMemo` | `useCallback` |
|--|----------|-------------|
| Returns | A **value** | A **function** |
| Use for | Expensive calculations | Stable function references |
| Equivalent | `useMemo(() => fn, deps)` | `useCallback(fn, deps)` |

> `useCallback(fn, deps)` is exactly `useMemo(() => fn, deps)`

---

## ⚠️ Don't Over-Memoize

```jsx
// ❌ Overkill — this calculation is trivial
const double = useMemo(() => count * 2, [count]);

// ✅ Just calculate inline
const double = count * 2;
```

Memoization has overhead too. Only use it when:
- The computation is **genuinely expensive** (sorting thousands of items, complex math)
- You're passing functions to `React.memo`-wrapped children
- You need **referential equality** in dependencies of other hooks

---

## ✅ Summary

| Hook | Purpose | Returns |
|------|---------|---------|
| `useMemo` | Cache expensive computed value | The value |
| `useCallback` | Cache function reference | The function |

---

> ⬅️ Previous: [useReducer](./05-useReducer.md) | ➡️ Next: [Custom Hooks →](./07-custom-hooks.md)
