# 🔧 Custom Hooks

> A custom hook is a **JavaScript function whose name starts with `use`** that calls other hooks — it lets you extract and reuse stateful logic across components.

---

## 🧠 Why Custom Hooks?

When multiple components share the same logic (fetching, timers, form handling), copy-pasting that logic breaks the DRY principle. Custom hooks let you **extract it once and use it anywhere**.

---

## 📡 `useFetch` — Data Fetching Hook

```jsx
// hooks/useFetch.js
import { useState, useEffect } from 'react';

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    setLoading(true);
    fetch(url, { signal: controller.signal })
      .then(res => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then(json => { setData(json); setLoading(false); })
      .catch(err => {
        if (err.name !== 'AbortError') {
          setError(err.message);
          setLoading(false);
        }
      });

    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}

export default useFetch;
```

```jsx
// Using it
function UserProfile({ id }) {
  const { data: user, loading, error } = useFetch(`/api/users/${id}`);

  if (loading) return <Spinner />;
  if (error)   return <p>Error: {error}</p>;
  return <h1>{user.name}</h1>;
}
```

---

## 🕐 `useLocalStorage` — Persistent State

```jsx
// hooks/useLocalStorage.js
import { useState } from 'react';

function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  const setValue = (value) => {
    try {
      setStoredValue(value);
      localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error(error);
    }
  };

  return [storedValue, setValue];
}

export default useLocalStorage;
```

```jsx
// Using it — just like useState, but persists!
const [theme, setTheme] = useLocalStorage('theme', 'light');
```

---

## ⌨️ `useDebounce` — Delay Execution

```jsx
// hooks/useDebounce.js
import { useState, useEffect } from 'react';

function useDebounce(value, delay = 500) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

export default useDebounce;
```

```jsx
function SearchBar() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 400);

  useEffect(() => {
    if (debouncedQuery) fetchSearchResults(debouncedQuery);
  }, [debouncedQuery]);

  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

---

## 🖱️ `useToggle` — Boolean Toggle

```jsx
// hooks/useToggle.js
import { useState, useCallback } from 'react';

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  const toggle = useCallback(() => setValue(v => !v), []);
  return [value, toggle];
}

export default useToggle;
```

```jsx
const [isOpen, toggleOpen] = useToggle();
<button onClick={toggleOpen}>{isOpen ? 'Close' : 'Open'}</button>
```

---

## 📏 Custom Hook Rules

1. Name must start with **`use`** (e.g. `useFetch`, `useAuth`)
2. Can call other hooks — `useState`, `useEffect`, etc.
3. Must follow the [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks) — no conditional calls
4. Returns whatever the consuming component needs

---

## ✅ Summary

Custom hooks are the cleanest way to share logic in React:

| Hook | Purpose |
|------|---------|
| `useFetch` | Data fetching with loading/error states |
| `useLocalStorage` | Persistent state via localStorage |
| `useDebounce` | Delay a value update |
| `useToggle` | Boolean toggle helper |
| `useAuth` | Auth state from a provider |
| `useWindowSize` | Reactive window dimensions |

---

> ⬅️ Previous: [useMemo & useCallback](./06-useMemo-useCallback.md) | ➡️ Next: [State Management →](../04-State-Management/01-lifting-state-up.md)
