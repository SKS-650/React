# 🧠 Expense Tracker — Concepts Deep Dive

> This project introduces the patterns used in professional React apps. Understand these and you understand how most real codebases are structured.

---

## 1️⃣ Why `useReducer` Instead of `useState`?

Compare how the two approaches handle adding a transaction:

```jsx
// ── With useState ────────────────────────────────────────
function App() {
  const [transactions, setTransactions] = useState([]);

  function addTransaction(tx) {
    setTransactions(prev => [tx, ...prev]);
  }

  function deleteTransaction(id) {
    setTransactions(prev => prev.filter(t => t.id !== id));
  }

  // ← 2 operations, spread across the component
}

// ── With useReducer ──────────────────────────────────────
function reducer(state, action) {
  switch (action.type) {
    case 'ADD_TRANSACTION':
      return { ...state, transactions: [action.payload, ...state.transactions] };
    case 'DELETE_TRANSACTION':
      return { ...state, transactions: state.transactions.filter(t => t.id !== action.payload) };
  }
}

function App() {
  const [state, dispatch] = useReducer(reducer, { transactions: [] });
  // ← all logic lives in reducer, component is clean
}
```

With `useReducer`:
- All state logic is in **one place** (the reducer)
- The component only calls `dispatch` — it doesn't know the details
- The reducer is a **pure function** — easy to test and reason about
- Adding a new operation means adding one `case` — not a new function in every component

**Rule of thumb:** Use `useReducer` when state has 3+ operations, or when multiple components dispatch the same actions.

---

## 2️⃣ Context + useReducer = Global Store

This pattern is React's built-in answer to Redux:

```jsx
// context/TransactionContext.jsx

// 1. Reducer — all logic
function transactionReducer(state, action) { ... }

// 2. Provider — wraps the app, holds state
export function TransactionProvider({ children }) {
  const [state, dispatch] = useReducer(transactionReducer, initialState);

  return (
    <TransactionContext.Provider value={{ state, dispatch }}>
      {children}
    </TransactionContext.Provider>
  );
}

// 3. Custom hook — clean access from anywhere
export function useTransactions() {
  return useContext(TransactionContext);
}
```

Now any component can:
- **Read** state: `const { state } = useTransactions()`
- **Change** state: `dispatch({ type: 'ADD_TRANSACTION', payload: tx })`

Without passing props through every layer. This is the same mental model as Redux, without the extra library.

---

## 3️⃣ Derived State with `useMemo`

The balance, income total, expense total, and category breakdown are **never stored**. They are calculated from `transactions` every time:

```jsx
// ✅ Calculated on the fly — always in sync, impossible to get stale
const income = useMemo(
  () => transactions
    .filter(t => t.type === 'income')
    .reduce((sum, t) => sum + t.amount, 0),
  [transactions]
);

const expenses = useMemo(
  () => transactions
    .filter(t => t.type === 'expense')
    .reduce((sum, t) => sum + t.amount, 0),
  [transactions]
);

const balance = income - expenses; // ← derived from derived values
```

The `useMemo` dependency `[transactions]` means: "recalculate only when `transactions` changes." This is an optimization — the calculation itself is a simple `.reduce()`, but `useMemo` prevents recalculating on unrelated re-renders.

**Why is this better than storing `balance` in state?**
```
❌ Stored balance approach:
   - You must remember to call setBalance after EVERY transaction add/delete
   - If you forget once → balance is wrong
   - Two pieces of state can go out of sync

✅ Derived balance:
   - One source of truth: transactions
   - Balance is always mathematically correct
   - No sync bugs possible
```

---

## 4️⃣ Persistence with `useEffect` + localStorage

The app uses two `useEffect` calls for persistence:

```jsx
// Effect 1: Load saved data on first mount
useEffect(() => {
  const saved = localStorage.getItem('transactions');
  if (saved) {
    dispatch({ type: 'LOAD_TRANSACTIONS', payload: JSON.parse(saved) });
  }
}, []); // ← empty array = run once on mount

// Effect 2: Save whenever transactions change
useEffect(() => {
  localStorage.setItem('transactions', JSON.stringify(state.transactions));
}, [state.transactions]); // ← run whenever transactions array changes
```

**Why two effects?** Each effect has a single responsibility:
- Effect 1 = initialization (run once)
- Effect 2 = sync (run on change)

Combining them into one effect would require extra logic to skip the save on the first load.

---

## 5️⃣ The Action Pattern

Every `dispatch` call sends an **action object** with a `type` and optional `payload`:

```jsx
// Add a transaction
dispatch({
  type: 'ADD_TRANSACTION',
  payload: { id: 123, description: 'Groceries', amount: 1200, type: 'expense' }
});

// Delete a transaction  
dispatch({
  type: 'DELETE_TRANSACTION',
  payload: 123   // just the ID
});
```

**Why string action types?**
- They are readable in the React DevTools
- They make the data flow visible: you can search the codebase for `'DELETE_TRANSACTION'` and find every place that triggers it
- The reducer's `switch` reads like a list of everything the state can do

---

## 6️⃣ Component Responsibilities

Notice how each component in this app has exactly one job:

| Component | Only responsible for |
|-----------|---------------------|
| `TransactionContext` | State, reducer, persistence |
| `App` | Layout, derived values |
| `SummaryCards` | Displaying 3 numbers |
| `AddTransactionForm` | Collecting new transaction data |
| `TransactionList` | Rendering the list |
| `TransactionItem` | Rendering one row + delete |
| `CategoryBreakdown` | Computing and showing the chart |

No component does two jobs. This is the **single responsibility principle** applied to React components. When a bug appears, you know exactly which file to open.

---

## 🔁 Full Data Flow

```
User fills form → clicks "Add Transaction"
        ↓
AddTransactionForm calls:
  dispatch({ type: 'ADD_TRANSACTION', payload: newTx })
        ↓
transactionReducer receives ADD_TRANSACTION
  → returns new state with transaction prepended
        ↓
React re-renders every Context consumer:
  → App recalculates income, expenses, balance via useMemo
  → TransactionList shows new item at top
  → CategoryBreakdown bar widens for that category
  → SummaryCards shows new balance
        ↓
useEffect [state.transactions] fires
  → localStorage updated
```

One action. Everything stays in sync. No manual synchronization.

---

## ✅ Key Takeaways

| Pattern | What You Learned |
|---------|-----------------|
| `useReducer` | Centralize all state logic in a pure function |
| Context + Reducer | Global store without Redux |
| Derived state + `useMemo` | Calculate from truth, never store duplicates |
| Two `useEffect`s | One to load, one to save — single responsibility |
| Action objects | Readable, traceable, centralized state changes |
| Component responsibilities | One job per component |

---

> ⬅️ Previous: [Step-by-Step](./02-step-by-step.md) | ➡️ Back to: [Miniprojects Overview](../README.md)

---

🎉 **You have completed all three mini projects!**

```
✅ Project 1 — Todo App        (useState, arrays, CRUD)
✅ Project 2 — Weather App     (useEffect, fetch, async)
✅ Project 3 — Expense Tracker (useReducer, Context, derived state)
```

You now have the core skills to build real React applications. 🚀
