# 🧠 React.memo

> `React.memo` is a higher-order component that **skips re-rendering** a component if its props haven't changed.

---

## 🔄 The Problem

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>
      <ExpensiveChild name="Shyam" />  {/* re-renders every time! */}
    </>
  );
}
```

`ExpensiveChild` re-renders on every click even though its `name` prop never changes.

---

## ✅ React.memo Fix

```jsx
const ExpensiveChild = React.memo(function ExpensiveChild({ name }) {
  console.log('ExpensiveChild rendered');
  return <div>Hello, {name}!</div>;
});
```

Now `ExpensiveChild` only re-renders when `name` changes.

---

## ⚠️ Object/Function Props Break Memo

```jsx
// ❌ New object reference on every render — memo won't help
<MemoChild config={{ theme: 'dark' }} />  // new object each render

// ✅ Define outside component or memoize
const config = { theme: 'dark' }; // outside component (static)

// ✅ Or use useMemo for dynamic values
const config = useMemo(() => ({ theme }), [theme]);
```

Same problem with functions — use `useCallback` for handlers passed to memoized children.

---

## 🧠 Custom Comparison

```jsx
const Child = React.memo(
  function Child({ user }) { ... },
  (prevProps, nextProps) => {
    // Return true to SKIP re-render (props are "equal")
    return prevProps.user.id === nextProps.user.id;
  }
);
```

---

## 📏 When to Use React.memo

✅ Use when:
- Component renders often
- Component is expensive to render
- Props rarely change

❌ Skip when:
- Component is cheap (simple divs/spans)
- Props change frequently anyway
- You're pre-optimizing without profiling

---

## ✅ Summary

- `React.memo(Component)` skips re-render when props are shallowly equal
- Combine with `useCallback` for function props, `useMemo` for object props
- Profile first — don't add memo everywhere blindly

---

> ➡️ Next: [useMemo & useCallback (Performance)](./02-useMemo-useCallback.md)
