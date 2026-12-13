# 🧠 Todo App — Concepts Deep Dive

> Every important React concept this project uses, explained clearly with why it matters.

---

## 1️⃣ State Lives in the Closest Common Parent

The todo list is used in `TodoList`, the counter, and the filter. All three components need the same data. So where does state live?

**Rule:** State lives in the closest component that is a parent of all components that need it.

```
App  ← state lives here (todos, filter, inputValue)
 ├── TodoInput     (needs: inputValue, setInput, handleAdd)
 ├── FilterBar     (needs: filter, setFilter)
 ├── TodoList      (needs: todos, handleToggle, handleDelete)
 └── counter <p>   (needs: remaining count — derived from todos)
```

> This is called **lifting state up**. You will use this pattern in every React app.

---

## 2️⃣ Arrays in State — Never Mutate

This is the most common beginner mistake. React only re-renders when it sees a **new reference**.

```jsx
// ❌ Mutation — React sees the same array reference, does NOT re-render
todos.push({ id: 1, text: 'New todo' });
setTodos(todos);  // same array object! React skips re-render

// ✅ New array — React sees a new reference, re-renders correctly
setTodos(prev => [...prev, { id: 1, text: 'New todo' }]);
```

The same rule applies to **updating** and **deleting**:

```jsx
// ✅ Update: map creates a new array
setTodos(prev => prev.map(t =>
  t.id === id ? { ...t, completed: !t.completed } : t
));

// ✅ Delete: filter creates a new array
setTodos(prev => prev.filter(t => t.id !== id));
```

**Mental model:** Every `setState` for arrays = spread or map or filter = new array.

---

## 3️⃣ Controlled Input

The input's value is always driven by React state — React is in control.

```jsx
const [inputValue, setInput] = useState('');

<input
  value={inputValue}             // ← React controls what's displayed
  onChange={e => setInput(e.target.value)}  // ← React updates on every keystroke
/>
```

**Why?** Because you need to read the input value when the user clicks Add. With a controlled input, `inputValue` always has the current text — no need to reach into the DOM.

After adding a todo, resetting the input is just:
```jsx
setInput('');  // ← simple, clean, no DOM manipulation
```

---

## 4️⃣ Derived State — Don't Store What You Can Calculate

The `remaining` count and `visibleTodos` list are **not** stored in state. They are **calculated** from existing state.

```jsx
// ❌ Storing derived data in state — causes sync bugs
const [remaining, setRemaining] = useState(0);
// You'd have to remember to call setRemaining every time todos changes

// ✅ Calculate it from the source of truth
const remaining = todos.filter(t => !t.completed).length;
// Always in sync. No bugs. Recalculates on every render automatically.
```

**Rule:** If a value can be calculated from existing state, do not store it in state.

---

## 5️⃣ The `key` Prop and Why it Matters

```jsx
{todos.map(todo => (
  <TodoItem key={todo.id} todo={todo} ... />
))}
```

Each `key` must be:
- **Unique** among siblings
- **Stable** — same item should have the same key across renders

```jsx
// ❌ Index as key — causes bugs when items are deleted or reordered
{todos.map((todo, index) => <TodoItem key={index} ... />)}

// ✅ Unique ID as key
{todos.map(todo => <TodoItem key={todo.id} ... />)}
```

**Why does it matter?** When you delete item #2, without keys React might keep the wrong DOM node. With keys, React knows exactly which DOM node to remove.

---

## 6️⃣ Passing Functions as Props (Callbacks)

Data flows down via props. Changes flow back up via callback functions.

```
App (owns handleDelete)
  └── TodoList (receives onDelete)
        └── TodoItem (receives onDelete, calls it on click)
```

```jsx
// App passes the function down
<TodoList todos={visibleTodos} onDelete={handleDelete} />

// TodoList passes it further down
<TodoItem todo={todo} onDelete={onDelete} />

// TodoItem calls it with the specific todo's ID
<button onClick={() => onDelete(todo.id)}>🗑️</button>
```

This is React's one-way data flow in action. `TodoItem` doesn't know about state — it just calls a function. `App` doesn't know about the button — it just provides the function.

---

## 7️⃣ Conditional Rendering in Practice

```jsx
// Show empty message only when list is empty
if (todos.length === 0) return <p>No tasks! 🎉</p>;

// Show counter only when there are todos
{todos.length > 0 && (
  <p>{remaining} tasks remaining</p>
)}

// Apply completed style conditionally
<li className={`todo-item ${todo.completed ? 'completed' : ''}`}>
```

---

## 🔁 Data Flow Summary

```
User types in input
       ↓
onChange → setInput(value)
       ↓
inputValue state updates
       ↓
Input re-renders with new value

User clicks "Add"
       ↓
handleAdd() runs
       ↓
setTodos([...todos, newTodo])
       ↓
todos state updates
       ↓
App re-renders
       ↓
TodoList receives new todos prop
       ↓
New <TodoItem> appears on screen
```

---

## ✅ Key Takeaways

| Pattern | What You Learned |
|---------|-----------------|
| Lifting state up | Put state where all consumers can reach it |
| Immutable array updates | Spread / map / filter — never push/splice |
| Controlled input | `value` + `onChange` = React owns the input |
| Derived state | Calculate, don't store duplicate data |
| `key` prop | Use unique IDs, never array index |
| Callback props | Pass functions down, call them from children |

---

> ⬅️ Previous: [Step-by-Step](./02-step-by-step.md) | ➡️ Next Project: [Weather App →](../02-weather-app/01-overview.md)
