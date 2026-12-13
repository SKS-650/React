# 🔁 useEffect

> `useEffect` runs **side effects** after a component renders — things like fetching data, subscribing to events, or updating the document title.

---

## 📌 Syntax

```jsx
useEffect(() => {
  // side effect here

  return () => {
    // cleanup (optional)
  };
}, [dependencies]);
```

---

## 🔄 Dependency Array Behavior

| Dependency Array | When Effect Runs |
|-----------------|-----------------|
| Omitted | After **every** render |
| `[]` (empty) | Only on **mount** (once) |
| `[a, b]` | On mount, and when `a` or `b` changes |

```jsx
// Runs after every render
useEffect(() => { ... });

// Runs once on mount
useEffect(() => { ... }, []);

// Runs when count changes
useEffect(() => { ... }, [count]);
```

---

## 📡 Fetching Data

```jsx
import { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    setLoading(true);
    fetch(`https://api.example.com/users/${userId}`)
      .then(res => res.json())
      .then(data => {
        setUser(data);
        setLoading(false);
      });
  }, [userId]); // re-fetch when userId changes

  if (loading) return <p>Loading...</p>;
  return <h1>{user.name}</h1>;
}
```

---

## 🧹 Cleanup Function

The function returned from `useEffect` runs **before the next effect** and on **unmount**:

```jsx
// Event listener cleanup
useEffect(() => {
  window.addEventListener('resize', handleResize);

  return () => {
    window.removeEventListener('resize', handleResize); // cleanup
  };
}, []);

// Timer cleanup
useEffect(() => {
  const timer = setInterval(() => setCount(c => c + 1), 1000);

  return () => clearInterval(timer); // cleanup on unmount
}, []);
```

---

## 🚿 Abort Fetch on Cleanup

```jsx
useEffect(() => {
  const controller = new AbortController();

  fetch(url, { signal: controller.signal })
    .then(res => res.json())
    .then(setData)
    .catch(err => {
      if (err.name === 'AbortError') return; // ignore abort
    });

  return () => controller.abort(); // cancel on unmount/re-run
}, [url]);
```

---

## ⚠️ Common Mistakes

### Missing dependency

```jsx
// ❌ ESLint will warn: 'count' used but not in deps
useEffect(() => {
  document.title = `Count: ${count}`;
}, []); // stale value!

// ✅ Include all used values
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]);
```

### Infinite loop

```jsx
// ❌ setData triggers re-render → effect runs → setData → infinite loop
useEffect(() => {
  setData(transform(data));
}, [data]); // 'data' changes every render

// ✅ Derive instead of setData
const transformedData = useMemo(() => transform(data), [data]);
```

---

## 🧠 Lifecycle Mapping

```
componentDidMount    → useEffect(() => { ... }, [])
componentDidUpdate  → useEffect(() => { ... }, [dep])
componentWillUnmount → useEffect(() => { return cleanup }, [])
```

---

## ✅ Summary

- Use `useEffect` for side effects: fetch, subscriptions, DOM manipulation, timers
- Always return a cleanup function when subscribing or creating timers
- Include all variables from the component scope that the effect uses in the dependency array
- Empty `[]` = run once on mount

---

> ⬅️ Previous: [useState](./01-useState.md) | ➡️ Next: [useRef →](./03-useRef.md)
