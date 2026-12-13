# 🗃️ Zustand & Redux Toolkit

> When Context + useReducer isn't enough — external state management libraries for large-scale apps.

---

## ⚖️ Comparison

| | Context + Reducer | Zustand | Redux Toolkit |
|--|-----------------|---------|--------------|
| Setup | Minimal | Minimal | Medium |
| Boilerplate | Medium | Very Low | Low (vs classic Redux) |
| Performance | Requires splitting | ✅ Selector-based | ✅ Selector-based |
| DevTools | ❌ | ✅ (redux devtools) | ✅ |
| Async | Manual | Built-in | `createAsyncThunk` |
| Best for | Small-medium apps | Medium apps | Large apps |

---

## 🐻 Zustand

Zustand is a tiny, fast state management library with a minimal API.

### Install
```bash
npm install zustand
```

### Create a Store

```jsx
// store/useCounterStore.js
import { create } from 'zustand';

const useCounterStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}));

export default useCounterStore;
```

### Use in Components

```jsx
function Counter() {
  const count     = useCounterStore(state => state.count);
  const increment = useCounterStore(state => state.increment);

  return (
    <div>
      <p>{count}</p>
      <button onClick={increment}>+</button>
    </div>
  );
}
```

> Components only re-render when the **selected slice** changes — no need to split context!

---

### Zustand: Cart Store Example

```jsx
// store/useCartStore.js
import { create } from 'zustand';

const useCartStore = create((set, get) => ({
  items: [],

  addItem: (item) => set(state => ({
    items: [...state.items, item]
  })),

  removeItem: (id) => set(state => ({
    items: state.items.filter(i => i.id !== id)
  })),

  total: () => get().items.reduce((sum, i) => sum + i.price, 0),
  count: () => get().items.length,
}));

export default useCartStore;
```

---

## 🔧 Redux Toolkit (RTK)

RTK is the official, modern way to write Redux. It eliminates boilerplate with `createSlice`.

### Install
```bash
npm install @reduxjs/toolkit react-redux
```

### Create a Slice

```jsx
// store/counterSlice.js
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1; },  // immer handles immutability
    decrement: (state) => { state.value -= 1; },
    incrementBy: (state, action) => { state.value += action.payload; },
  },
});

export const { increment, decrement, incrementBy } = counterSlice.actions;
export default counterSlice.reducer;
```

### Configure Store

```jsx
// store/store.js
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

### Provide Store

```jsx
// main.jsx
import { Provider } from 'react-redux';
import { store } from './store/store';

ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

### Use in Components

```jsx
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement } from './store/counterSlice';

function Counter() {
  const count    = useSelector(state => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
    </div>
  );
}
```

---

## ✅ Which to Choose?

```
Small app (1-5 components share state)  → Context + useState
Medium app (global auth, theme, cart)   → Zustand 🐻
Large app (teams, complex async, devtools) → Redux Toolkit
```

---

> ⬅️ Previous: [useReducer Patterns](./03-useReducer-patterns.md) | ➡️ Next: [Routing →](../05-Routing/01-react-router-basics.md)
