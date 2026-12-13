# 📌 useRef

> `useRef` returns a mutable object whose `.current` property persists across renders — without triggering re-renders when it changes.

---

## 📌 Two Primary Uses

1. **DOM reference** — access a real DOM element
2. **Persistent value** — store a value that doesn't cause re-renders

---

## 🏗️ Accessing DOM Elements

```jsx
import { useRef, useEffect } from 'react';

function SearchInput() {
  const inputRef = useRef(null);

  // Auto-focus the input on mount
  useEffect(() => {
    inputRef.current.focus();
  }, []);

  return <input ref={inputRef} type="text" placeholder="Search..." />;
}
```

The `ref` prop connects `inputRef.current` to the real DOM `<input>` element.

---

## 🔧 Common DOM Ref Uses

```jsx
// Focus an input
inputRef.current.focus();

// Get scroll position
const scrollY = divRef.current.scrollTop;

// Get element dimensions
const { width, height } = boxRef.current.getBoundingClientRect();

// Trigger a media play/pause
videoRef.current.play();
videoRef.current.pause();
```

---

## 💾 Storing Persistent Values (without re-render)

```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);
  const intervalRef = useRef(null); // stores the interval ID

  function start() {
    intervalRef.current = setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);
  }

  function stop() {
    clearInterval(intervalRef.current);
  }

  return (
    <div>
      <p>{seconds}s</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

> `intervalRef.current = ...` does **not** trigger a re-render. Perfect for storing IDs, previous values, flags.

---

## 🔄 Storing Previous Value

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const prevCountRef = useRef(0);

  useEffect(() => {
    prevCountRef.current = count; // update AFTER render
  });

  return (
    <p>
      Now: {count} | Before: {prevCountRef.current}
    </p>
  );
}
```

---

## 🆚 useRef vs useState

| | `useRef` | `useState` |
|--|---------|-----------|
| Triggers re-render? | ❌ No | ✅ Yes |
| Read via | `.current` | variable directly |
| Use for | DOM, timers, flags | UI-visible values |
| Mutable? | ✅ Yes | ❌ (use setter) |

---

## ✅ Summary

- `useRef(null)` → attach to a DOM element via `ref={myRef}`
- `ref.current` holds the real DOM node
- Changing `ref.current` does **not** re-render the component
- Use for: DOM access, timer IDs, previous values, instance variables

---

> ⬅️ Previous: [useEffect](./02-useEffect.md) | ➡️ Next: [useContext →](./04-useContext.md)
