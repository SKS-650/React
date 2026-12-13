# 🪝 useState

> `useState` is the most fundamental hook — it adds local, reactive state to a functional component.

---

## 📌 Syntax

```jsx
const [state, setState] = useState(initialValue);
```

- `state` — the current value
- `setState` — function to update it (triggers re-render)
- `initialValue` — the starting value (only used on first render)

---

## 🔢 Primitive State

```jsx
const [count, setCount] = useState(0);
const [name, setName] = useState('');
const [visible, setVisible] = useState(false);
```

---

## 🗂️ Object State

```jsx
const [user, setUser] = useState({ name: 'Shyam', age: 25 });

// ✅ Always spread to create a new object
setUser(prev => ({ ...prev, age: 26 }));
```

---

## 📋 Array State

```jsx
const [items, setItems] = useState([]);

// Add
setItems(prev => [...prev, newItem]);

// Remove
setItems(prev => prev.filter(item => item.id !== id));

// Update
setItems(prev => prev.map(item =>
  item.id === id ? { ...item, done: true } : item
));
```

---

## ⚡ Functional Updates

When new state depends on old state, use the updater function:

```jsx
// ❌ Stale closure risk
setCount(count + 1);

// ✅ Always fresh value
setCount(prev => prev + 1);
```

---

## 🏋️ Lazy Initialization

For expensive initial values, pass a function:

```jsx
// ❌ Runs on every render
const [data, setData] = useState(expensiveCompute());

// ✅ Runs only on first render
const [data, setData] = useState(() => expensiveCompute());
```

---

## 🔄 State Batching (React 18)

React 18 batches multiple `setState` calls into a single re-render, even inside timeouts and promises:

```jsx
function handleClick() {
  setCount(c => c + 1);
  setName('new');
  setVisible(true);
  // React 18: 1 re-render total ✅
}
```

---

## ✅ Summary

| Task | Code |
|------|------|
| Read state | `count` |
| Update state | `setCount(newValue)` |
| Functional update | `setCount(prev => prev + 1)` |
| Update object | `setUser(prev => ({ ...prev, age: 26 }))` |
| Lazy init | `useState(() => compute())` |

---

> ➡️ Next: [useEffect →](./02-useEffect.md)
