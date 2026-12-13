# 🔄 State

> State is **data that belongs to a component** and can change over time. When state changes, React re-renders the component with the new values.

---

## 🪝 `useState` Hook

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0); // initial value = 0

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(count - 1)}>-</button>
    </div>
  );
}
```

`useState` returns an array with two items:
1. **The current value** (`count`)
2. **A setter function** (`setCount`)

---

## ⚙️ How Re-renders Work

```
1. User clicks button
2. setCount(count + 1) is called
3. React schedules a re-render
4. Counter() runs again
5. count now has the new value
6. React updates the DOM with new JSX
```

> React **does not mutate** the old value — it creates a new render with the updated state.

---

## 📋 State Rules

### Rule 1: Never mutate state directly

```jsx
// ❌ Mutation — React won't detect this
count = count + 1;
state.name = 'new name';

// ✅ Use the setter function
setCount(count + 1);
setName('new name');
```

### Rule 2: State updates are asynchronous

```jsx
// ❌ This won't work as expected
setCount(count + 1);
setCount(count + 1); // still uses old count!
// Result: count only increases by 1

// ✅ Use updater function to get the latest value
setCount(prev => prev + 1);
setCount(prev => prev + 1);
// Result: count increases by 2 ✓
```

### Rule 3: State is local to each component instance

```jsx
// Two independent counters — state is not shared
<Counter />  // count = 0 (its own)
<Counter />  // count = 0 (its own)
```

---

## 🗂️ Object State

```jsx
const [user, setUser] = useState({ name: 'Shyam', age: 25 });

// ❌ Mutating the object
user.age = 26;
setUser(user); // won't trigger re-render (same reference)

// ✅ Spread to create a new object
setUser({ ...user, age: 26 });
```

---

## 📋 Array State

```jsx
const [items, setItems] = useState(['Apple', 'Banana']);

// ✅ Add item
setItems([...items, 'Cherry']);

// ✅ Remove item
setItems(items.filter(item => item !== 'Banana'));

// ✅ Update item
setItems(items.map(item =>
  item === 'Apple' ? 'Mango' : item
));

// ❌ Direct mutation — don't do this
items.push('Cherry');
items.splice(0, 1);
```

---

## 🧩 Multiple State Variables

```jsx
function Form() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [loading, setLoading] = useState(false);

  // Each has its own setter
}
```

---

## 🧮 Derived State

Don't store values in state that can be computed from other state:

```jsx
// ❌ Redundant state
const [items, setItems] = useState([...]);
const [itemCount, setItemCount] = useState(0); // don't store this

// ✅ Derive it
const itemCount = items.length;
```

---

## 🧠 State vs Props

| | State | Props |
|--|-------|-------|
| Owned by | The component itself | Parent component |
| Mutable? | ✅ Yes (via setter) | ❌ No (read-only) |
| Triggers re-render? | ✅ Yes | ✅ Yes (when parent re-renders) |
| Passed down? | Via props | — |

---

## 🏗️ Lifting State Up

When two components need the same state, move it to their **closest common parent**:

```jsx
function App() {
  const [count, setCount] = useState(0); // shared state lives here

  return (
    <>
      <Display count={count} />
      <Controls setCount={setCount} />
    </>
  );
}
```

---

## ✅ Summary

- `useState(initial)` returns `[value, setter]`
- Calling the setter triggers a re-render
- Never mutate state — always replace with a new value
- Use functional updates `prev => prev + 1` when new state depends on old state
- Lift state up when multiple components need to share it

---

> ⬅️ Previous: [Props](./02-props.md) | ➡️ Next: [Events →](./04-events.md)
