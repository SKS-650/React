# 🔁 useReducer Patterns

> Advanced patterns for structuring reducers in real applications.

---

## 🏪 Reducer + Context Pattern (Mini Redux)

```jsx
// store/todoStore.jsx
import { createContext, useContext, useReducer } from 'react';

// --- State shape ---
const initialState = {
  todos: [],
  filter: 'all', // 'all' | 'active' | 'completed'
};

// --- Reducer ---
function todoReducer(state, action) {
  switch (action.type) {
    case 'ADD_TODO':
      return {
        ...state,
        todos: [...state.todos, {
          id: Date.now(),
          text: action.payload,
          done: false,
        }],
      };

    case 'TOGGLE_TODO':
      return {
        ...state,
        todos: state.todos.map(todo =>
          todo.id === action.payload
            ? { ...todo, done: !todo.done }
            : todo
        ),
      };

    case 'DELETE_TODO':
      return {
        ...state,
        todos: state.todos.filter(t => t.id !== action.payload),
      };

    case 'SET_FILTER':
      return { ...state, filter: action.payload };

    default:
      return state;
  }
}

// --- Context ---
const TodoContext = createContext(null);

export function TodoProvider({ children }) {
  const [state, dispatch] = useReducer(todoReducer, initialState);
  return (
    <TodoContext.Provider value={{ state, dispatch }}>
      {children}
    </TodoContext.Provider>
  );
}

export const useTodos = () => useContext(TodoContext);
```

```jsx
// components/TodoList.jsx
function TodoList() {
  const { state, dispatch } = useTodos();

  const visible = state.todos.filter(t => {
    if (state.filter === 'active')    return !t.done;
    if (state.filter === 'completed') return t.done;
    return true;
  });

  return (
    <ul>
      {visible.map(todo => (
        <li key={todo.id}>
          <input
            type="checkbox"
            checked={todo.done}
            onChange={() => dispatch({ type: 'TOGGLE_TODO', payload: todo.id })}
          />
          {todo.text}
          <button onClick={() => dispatch({ type: 'DELETE_TODO', payload: todo.id })}>
            🗑️
          </button>
        </li>
      ))}
    </ul>
  );
}
```

---

## 🎯 Action Creators (keep dispatch clean)

```jsx
// actions/todoActions.js
export const addTodo    = (text) => ({ type: 'ADD_TODO', payload: text });
export const toggleTodo = (id)   => ({ type: 'TOGGLE_TODO', payload: id });
export const deleteTodo = (id)   => ({ type: 'DELETE_TODO', payload: id });
export const setFilter  = (f)    => ({ type: 'SET_FILTER', payload: f });
```

```jsx
// Now dispatch reads clearly
dispatch(addTodo('Learn React'));
dispatch(toggleTodo(42));
```

---

## ✅ Summary

- `useReducer` + Context = lightweight global state
- Keep reducers pure and predictable
- Use action creators for type-safe, readable dispatches
- For large apps with complex async logic, consider Zustand or Redux Toolkit

---

> ➡️ Next: [Zustand & Redux Toolkit →](./04-zustand-redux-toolkit.md)
