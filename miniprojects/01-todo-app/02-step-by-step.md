# 🔨 Todo App — Step-by-Step Build Guide

> Follow every step in order. Each step adds one piece to the app. By Step 7 you have a fully working todo app.

---

## 🚀 Step 0 — Project Setup

```bash
npm create vite@latest todo-app -- --template react
cd todo-app
npm install
npm run dev
```

Then open the project in VS Code:
```bash
code .
```

Create the components folder:
```
src/
└── components/      ← create this folder manually
```

---

## Step 1 — Plan the State

Before writing code, decide what data the app needs to track.

The app needs to know:
1. The list of todos
2. What the user is currently typing
3. Which filter is active (All / Active / Completed)

```jsx
// All state lives in App.jsx
const [todos, setTodos]       = useState([]);        // array of todo objects
const [inputValue, setInput]  = useState('');         // current text in input
const [filter, setFilter]     = useState('all');      // 'all' | 'active' | 'completed'
```

Each todo object looks like this:
```js
{
  id: 1703001234567,   // Date.now() — unique ID
  text: 'Learn React', // the task text
  completed: false     // is it done?
}
```

---

## Step 2 — Build `App.jsx`

This is the brain of the app. It owns all state and all the functions that change state.

```jsx
// src/App.jsx
import { useState } from 'react';
import TodoInput  from './components/TodoInput';
import FilterBar  from './components/FilterBar';
import TodoList   from './components/TodoList';
import './App.css';

function App() {
  const [todos,      setTodos]  = useState([]);
  const [inputValue, setInput]  = useState('');
  const [filter,     setFilter] = useState('all');

  // ── Add a new todo ──────────────────────────────
  function handleAdd() {
    const trimmed = inputValue.trim();
    if (!trimmed) return; // block empty todos

    setTodos(prev => [
      ...prev,
      { id: Date.now(), text: trimmed, completed: false }
    ]);
    setInput(''); // clear the input
  }

  // ── Toggle completed ────────────────────────────
  function handleToggle(id) {
    setTodos(prev =>
      prev.map(todo =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  }

  // ── Delete a todo ───────────────────────────────
  function handleDelete(id) {
    setTodos(prev => prev.filter(todo => todo.id !== id));
  }

  // ── Filtered list ───────────────────────────────
  const visibleTodos = todos.filter(todo => {
    if (filter === 'active')    return !todo.completed;
    if (filter === 'completed') return  todo.completed;
    return true; // 'all'
  });

  const remaining = todos.filter(t => !t.completed).length;

  return (
    <div className="app">
      <h1>✅ My Todo App</h1>

      <TodoInput
        value={inputValue}
        onChange={setInput}
        onAdd={handleAdd}
      />

      <FilterBar
        current={filter}
        onChange={setFilter}
      />

      <TodoList
        todos={visibleTodos}
        onToggle={handleToggle}
        onDelete={handleDelete}
      />

      {todos.length > 0 && (
        <p className="counter">
          {remaining} task{remaining !== 1 ? 's' : ''} remaining
        </p>
      )}
    </div>
  );
}

export default App;
```

---

## Step 3 — Build `TodoInput.jsx`

The input field + Add button.

```jsx
// src/components/TodoInput.jsx
function TodoInput({ value, onChange, onAdd }) {

  // Allow pressing Enter to add
  function handleKeyDown(e) {
    if (e.key === 'Enter') onAdd();
  }

  return (
    <div className="todo-input">
      <input
        type="text"
        placeholder="What needs to be done?"
        value={value}
        onChange={e => onChange(e.target.value)}
        onKeyDown={handleKeyDown}
      />
      <button onClick={onAdd}>+ Add</button>
    </div>
  );
}

export default TodoInput;
```

---

## Step 4 — Build `FilterBar.jsx`

Three buttons: All, Active, Completed.

```jsx
// src/components/FilterBar.jsx
function FilterBar({ current, onChange }) {
  const filters = ['all', 'active', 'completed'];

  return (
    <div className="filter-bar">
      {filters.map(f => (
        <button
          key={f}
          className={current === f ? 'active' : ''}
          onClick={() => onChange(f)}
        >
          {f.charAt(0).toUpperCase() + f.slice(1)}
        </button>
      ))}
    </div>
  );
}

export default FilterBar;
```

---

## Step 5 — Build `TodoList.jsx` and `TodoItem.jsx`

#### `TodoList.jsx` — renders the list

```jsx
// src/components/TodoList.jsx
import TodoItem from './TodoItem';

function TodoList({ todos, onToggle, onDelete }) {
  if (todos.length === 0) {
    return <p className="empty">No tasks here! 🎉</p>;
  }

  return (
    <ul className="todo-list">
      {todos.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onToggle={onToggle}
          onDelete={onDelete}
        />
      ))}
    </ul>
  );
}

export default TodoList;
```

#### `TodoItem.jsx` — single todo row

```jsx
// src/components/TodoItem.jsx
function TodoItem({ todo, onToggle, onDelete }) {
  return (
    <li className={`todo-item ${todo.completed ? 'completed' : ''}`}>
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => onToggle(todo.id)}
      />
      <span className="todo-text">{todo.text}</span>
      <button
        className="delete-btn"
        onClick={() => onDelete(todo.id)}
        aria-label="Delete todo"
      >
        🗑️
      </button>
    </li>
  );
}

export default TodoItem;
```

---

## Step 6 — Add Styles

Replace the contents of `src/App.css` with these styles:

```css
/* src/App.css */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Segoe UI', sans-serif;
  background: #f0f2f5;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 40px 16px;
}

.app {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.1);
  padding: 32px;
  width: 100%;
  max-width: 520px;
}

h1 {
  font-size: 1.8rem;
  color: #1a1a2e;
  margin-bottom: 24px;
  text-align: center;
}

/* Input */
.todo-input {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.todo-input input {
  flex: 1;
  padding: 10px 14px;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 15px;
  outline: none;
  transition: border-color 0.2s;
}

.todo-input input:focus {
  border-color: #667eea;
}

.todo-input button {
  padding: 10px 18px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 15px;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.2s;
}

.todo-input button:hover {
  background: #5a67d8;
}

/* Filter Bar */
.filter-bar {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.filter-bar button {
  flex: 1;
  padding: 8px;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  background: white;
  font-size: 14px;
  cursor: pointer;
  color: #64748b;
  transition: all 0.2s;
}

.filter-bar button.active {
  border-color: #667eea;
  background: #667eea;
  color: white;
  font-weight: 600;
}

/* Todo List */
.todo-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 14px;
  background: #f8fafc;
  border-radius: 8px;
  border: 2px solid transparent;
  transition: border-color 0.2s;
}

.todo-item:hover {
  border-color: #e2e8f0;
}

.todo-item input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
  accent-color: #667eea;
}

.todo-text {
  flex: 1;
  font-size: 15px;
  color: #1a1a2e;
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #94a3b8;
}

.delete-btn {
  background: none;
  border: none;
  font-size: 16px;
  cursor: pointer;
  opacity: 0;
  transition: opacity 0.2s;
  padding: 4px;
}

.todo-item:hover .delete-btn {
  opacity: 1;
}

/* Counter & Empty */
.counter {
  margin-top: 16px;
  font-size: 13px;
  color: #64748b;
  text-align: center;
}

.empty {
  text-align: center;
  color: #94a3b8;
  font-size: 15px;
  padding: 24px 0;
}
```

---

## Step 7 — Test Your App

Run the dev server if it isn't already running:

```bash
npm run dev
```

Open **http://localhost:5173** and test each feature:

- [ ] Type a task and click **+ Add** → appears in the list
- [ ] Press **Enter** instead of clicking → also adds the task
- [ ] Try adding an empty task → nothing happens
- [ ] Click the checkbox → task gets a strikethrough
- [ ] Click **Active** filter → shows only uncompleted tasks
- [ ] Click **Completed** filter → shows only completed tasks
- [ ] Hover a task → delete button appears
- [ ] Click 🗑️ → task is removed
- [ ] Counter at the bottom updates correctly

✅ If all 9 work — your todo app is complete!

---

## 🏆 Bonus Challenges

Once the base app works, try extending it:

| Challenge | Hint |
|-----------|------|
| 🌙 Dark mode toggle | Add a boolean state, toggle a CSS class on `.app` |
| 💾 Save to localStorage | Use `useEffect` to save `todos` on change, load on mount |
| ✏️ Edit a todo | Add an `editing` state, show an input when true |
| 🧹 Clear completed button | Filter out all todos where `completed === true` |
| ↕️ Drag to reorder | Look into the `dnd-kit` library |

---

> ⬅️ Previous: [Overview](./01-overview.md) | ➡️ Next: [Concepts →](./03-concepts.md)
