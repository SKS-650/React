# ⚙️ useReducer

> `useReducer` is an alternative to `useState` for managing **complex state logic** — state that involves multiple sub-values or where the next state depends on the previous one.

---

## 📌 Syntax

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

- `reducer` — a pure function: `(state, action) => newState`
- `initialState` — the starting state
- `state` — current state
- `dispatch` — function to send actions

---

## 🏗️ Basic Counter Example

```jsx
import { useReducer } from 'react';

// 1. Define the reducer
function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'decrement': return { count: state.count - 1 };
    case 'reset':     return { count: 0 };
    default:          return state;
  }
}

// 2. Use it in a component
function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

---

## 📦 Actions with Payload

```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'add_item':
      return { ...state, items: [...state.items, action.payload] };

    case 'remove_item':
      return {
        ...state,
        items: state.items.filter(item => item.id !== action.payload)
      };

    case 'update_quantity':
      return {
        ...state,
        items: state.items.map(item =>
          item.id === action.payload.id
            ? { ...item, qty: action.payload.qty }
            : item
        )
      };

    default:
      return state;
  }
}

// Dispatching with payload
dispatch({ type: 'add_item', payload: { id: 1, name: 'Apple', qty: 2 } });
dispatch({ type: 'remove_item', payload: 1 });
dispatch({ type: 'update_quantity', payload: { id: 1, qty: 5 } });
```

---

## 🆚 useState vs useReducer

| | `useState` | `useReducer` |
|--|-----------|-------------|
| Best for | Simple values | Complex state objects |
| Update logic | Inline | Centralized in reducer |
| Multiple updates | Multiple setters | Single dispatch |
| Testability | Medium | High (pure function) |
| Readability | Simple cases | Complex cases |

**Rule of thumb:**
- Fewer than 3 related values → `useState`
- Complex state shape or many ways to update → `useReducer`

---

## 🏪 useReducer + Context = Mini Redux

```jsx
// store/cartContext.jsx
const CartContext = createContext(null);

function cartReducer(state, action) {
  switch (action.type) {
    case 'ADD':    return [...state, action.item];
    case 'REMOVE': return state.filter(i => i.id !== action.id);
    default:       return state;
  }
}

export function CartProvider({ children }) {
  const [cart, dispatch] = useReducer(cartReducer, []);

  return (
    <CartContext.Provider value={{ cart, dispatch }}>
      {children}
    </CartContext.Provider>
  );
}

export const useCart = () => useContext(CartContext);
```

---

## ✅ Summary

- `useReducer(reducer, initialState)` → `[state, dispatch]`
- Reducer is a pure function: `(state, action) => newState`
- Dispatch actions: `dispatch({ type: 'ACTION', payload: data })`
- Use when state has multiple fields or complex update logic
- Combine with Context for global state management

---

> ⬅️ Previous: [useContext](./04-useContext.md) | ➡️ Next: [useMemo & useCallback →](./06-useMemo-useCallback.md)
