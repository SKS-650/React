# 🔨 Expense Tracker — Step-by-Step Build Guide

> Follow every step in order. This project introduces `useReducer` and Context — the building blocks of real app-level state management.

---

## 🚀 Step 0 — Project Setup

```bash
npm create vite@latest expense-tracker -- --template react
cd expense-tracker
npm install
npm run dev
```

Create the folder structure inside `src/`:
```
src/
├── context/        ← create this
└── components/     ← create this
```

---

## Step 1 — Design the State Shape

Before writing any code, design exactly what the state looks like.

```js
// The only state in this whole app:
{
  transactions: [
    {
      id: 1703001234567,
      description: 'Freelance project',
      amount: 8000,
      type: 'income',       // 'income' | 'expense'
      category: 'Work',
      date: '2024-01-15'
    },
    {
      id: 1703001239999,
      description: 'Groceries',
      amount: 1200,
      type: 'expense',
      category: 'Food & Dining',
      date: '2024-01-16'
    }
  ]
}
```

Everything else — balance, totals, category sums — is **calculated** from this array.

---

## Step 2 — Build the Context + Reducer

This is the heart of the app. All state lives here.

```jsx
// src/context/TransactionContext.jsx
import { createContext, useContext, useReducer, useEffect } from 'react';

// ── Reducer ────────────────────────────────────────────────
function transactionReducer(state, action) {
  switch (action.type) {

    case 'ADD_TRANSACTION':
      return {
        ...state,
        transactions: [action.payload, ...state.transactions], // newest first
      };

    case 'DELETE_TRANSACTION':
      return {
        ...state,
        transactions: state.transactions.filter(t => t.id !== action.payload),
      };

    case 'LOAD_TRANSACTIONS':
      return { ...state, transactions: action.payload };

    default:
      return state;
  }
}

// ── Initial State ──────────────────────────────────────────
const initialState = { transactions: [] };

// ── Context ────────────────────────────────────────────────
const TransactionContext = createContext(null);

// ── Provider ───────────────────────────────────────────────
export function TransactionProvider({ children }) {
  const [state, dispatch] = useReducer(transactionReducer, initialState);

  // Load from localStorage on first mount
  useEffect(() => {
    const saved = localStorage.getItem('transactions');
    if (saved) {
      dispatch({ type: 'LOAD_TRANSACTIONS', payload: JSON.parse(saved) });
    }
  }, []);

  // Save to localStorage whenever transactions change
  useEffect(() => {
    localStorage.setItem('transactions', JSON.stringify(state.transactions));
  }, [state.transactions]);

  return (
    <TransactionContext.Provider value={{ state, dispatch }}>
      {children}
    </TransactionContext.Provider>
  );
}

// ── Custom Hook ────────────────────────────────────────────
export function useTransactions() {
  const context = useContext(TransactionContext);
  if (!context) throw new Error('useTransactions must be used within TransactionProvider');
  return context;
}
```

---

## Step 3 — Wrap the App in the Provider

```jsx
// src/main.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';
import { TransactionProvider } from './context/TransactionContext.jsx';
import './index.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <TransactionProvider>
      <App />
    </TransactionProvider>
  </React.StrictMode>
);
```

---

## Step 4 — Build `App.jsx`

```jsx
// src/App.jsx
import SummaryCards         from './components/SummaryCards';
import AddTransactionForm   from './components/AddTransactionForm';
import TransactionList      from './components/TransactionList';
import CategoryBreakdown    from './components/CategoryBreakdown';
import { useTransactions }  from './context/TransactionContext';
import { useMemo }          from 'react';
import './App.css';

function App() {
  const { state } = useTransactions();
  const { transactions } = state;

  // ── Derived values (calculated, not stored in state) ──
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

  const balance = income - expenses;

  return (
    <div className="app">
      <h1>💰 Expense Tracker</h1>

      <SummaryCards balance={balance} income={income} expenses={expenses} />

      <AddTransactionForm />

      <TransactionList />

      <CategoryBreakdown totalExpenses={expenses} />
    </div>
  );
}

export default App;
```

---

## Step 5 — Build `SummaryCards.jsx`

```jsx
// src/components/SummaryCards.jsx
function SummaryCards({ balance, income, expenses }) {
  const fmt = (n) => `₹${n.toLocaleString('en-IN')}`;

  return (
    <div className="summary-cards">
      <div className={`card balance ${balance >= 0 ? 'positive' : 'negative'}`}>
        <p className="card-label">Balance</p>
        <p className="card-value">{fmt(balance)}</p>
      </div>
      <div className="card income">
        <p className="card-label">📈 Income</p>
        <p className="card-value green">{fmt(income)}</p>
      </div>
      <div className="card expense">
        <p className="card-label">📉 Expenses</p>
        <p className="card-value red">{fmt(expenses)}</p>
      </div>
    </div>
  );
}

export default SummaryCards;
```

---

## Step 6 — Build `AddTransactionForm.jsx`

```jsx
// src/components/AddTransactionForm.jsx
import { useState } from 'react';
import { useTransactions } from '../context/TransactionContext';

const CATEGORIES = {
  expense: ['Food & Dining 🍔', 'Housing 🏠', 'Transport 🚌', 'Entertainment 🎮', 'Health 💊', 'Other 📦'],
  income:  ['Salary 💼', 'Freelance 💻', 'Investment 📈', 'Gift 🎁', 'Other 💰'],
};

function AddTransactionForm() {
  const { dispatch } = useTransactions();

  const [form, setForm] = useState({
    description: '',
    amount: '',
    type: 'expense',
    category: CATEGORIES.expense[0],
  });
  const [error, setError] = useState('');

  function handleChange(e) {
    const { name, value } = e.target;
    setForm(prev => {
      const updated = { ...prev, [name]: value };
      // Reset category when type changes
      if (name === 'type') {
        updated.category = CATEGORIES[value][0];
      }
      return updated;
    });
  }

  function handleSubmit(e) {
    e.preventDefault();

    if (!form.description.trim()) { setError('Please enter a description.'); return; }
    if (!form.amount || Number(form.amount) <= 0) { setError('Please enter a valid amount.'); return; }

    setError('');

    dispatch({
      type: 'ADD_TRANSACTION',
      payload: {
        id:          Date.now(),
        description: form.description.trim(),
        amount:      Number(form.amount),
        type:        form.type,
        category:    form.category,
        date:        new Date().toLocaleDateString('en-IN'),
      },
    });

    // Reset form
    setForm({ description: '', amount: '', type: 'expense', category: CATEGORIES.expense[0] });
  }

  return (
    <div className="form-card">
      <h2>Add Transaction</h2>
      {error && <p className="form-error">{error}</p>}

      <form onSubmit={handleSubmit}>
        <div className="form-row">
          <label>Description</label>
          <input
            name="description"
            value={form.description}
            onChange={handleChange}
            placeholder="e.g. Groceries"
          />
        </div>

        <div className="form-row">
          <label>Amount (₹)</label>
          <input
            name="amount"
            type="number"
            value={form.amount}
            onChange={handleChange}
            placeholder="0"
            min="0"
          />
        </div>

        <div className="form-row type-row">
          <label>
            <input type="radio" name="type" value="income"  checked={form.type === 'income'}  onChange={handleChange} />
            Income
          </label>
          <label>
            <input type="radio" name="type" value="expense" checked={form.type === 'expense'} onChange={handleChange} />
            Expense
          </label>
        </div>

        <div className="form-row">
          <label>Category</label>
          <select name="category" value={form.category} onChange={handleChange}>
            {CATEGORIES[form.type].map(cat => (
              <option key={cat} value={cat}>{cat}</option>
            ))}
          </select>
        </div>

        <button type="submit" className="submit-btn">
          + Add Transaction
        </button>
      </form>
    </div>
  );
}

export default AddTransactionForm;
```

---

## Step 7 — Build `TransactionList.jsx` & `TransactionItem.jsx`

```jsx
// src/components/TransactionList.jsx
import { useTransactions } from '../context/TransactionContext';
import TransactionItem from './TransactionItem';

function TransactionList() {
  const { state } = useTransactions();
  const { transactions } = state;

  if (transactions.length === 0) {
    return (
      <div className="list-card">
        <h2>Recent Transactions</h2>
        <p className="empty-msg">No transactions yet. Add one above! 👆</p>
      </div>
    );
  }

  return (
    <div className="list-card">
      <h2>Recent Transactions</h2>
      <ul className="transaction-list">
        {transactions.map(t => (
          <TransactionItem key={t.id} transaction={t} />
        ))}
      </ul>
    </div>
  );
}

export default TransactionList;
```

```jsx
// src/components/TransactionItem.jsx
import { useTransactions } from '../context/TransactionContext';

function TransactionItem({ transaction }) {
  const { dispatch } = useTransactions();
  const { id, description, amount, type, category, date } = transaction;

  const sign = type === 'income' ? '+' : '-';
  const amountClass = type === 'income' ? 'amount-income' : 'amount-expense';
  const fmt = (n) => `₹${n.toLocaleString('en-IN')}`;

  return (
    <li className="transaction-item">
      <div className="transaction-info">
        <span className="transaction-desc">{description}</span>
        <span className="transaction-meta">{category} · {date}</span>
      </div>
      <span className={`transaction-amount ${amountClass}`}>
        {sign}{fmt(amount)}
      </span>
      <button
        className="delete-btn"
        onClick={() => dispatch({ type: 'DELETE_TRANSACTION', payload: id })}
        aria-label="Delete transaction"
      >
        🗑️
      </button>
    </li>
  );
}

export default TransactionItem;
```

---

## Step 8 — Build `CategoryBreakdown.jsx`

```jsx
// src/components/CategoryBreakdown.jsx
import { useTransactions } from '../context/TransactionContext';
import { useMemo } from 'react';

function CategoryBreakdown({ totalExpenses }) {
  const { state } = useTransactions();

  // Calculate spending per category
  const breakdown = useMemo(() => {
    const map = {};
    state.transactions
      .filter(t => t.type === 'expense')
      .forEach(t => {
        map[t.category] = (map[t.category] || 0) + t.amount;
      });

    return Object.entries(map)
      .map(([category, amount]) => ({ category, amount }))
      .sort((a, b) => b.amount - a.amount); // highest first
  }, [state.transactions]);

  if (breakdown.length === 0) return null;

  const fmt = (n) => `₹${n.toLocaleString('en-IN')}`;

  return (
    <div className="breakdown-card">
      <h2>Spending by Category</h2>
      <div className="breakdown-list">
        {breakdown.map(({ category, amount }) => {
          const percent = totalExpenses > 0
            ? Math.round((amount / totalExpenses) * 100)
            : 0;

          return (
            <div key={category} className="breakdown-item">
              <div className="breakdown-header">
                <span>{category}</span>
                <span>{fmt(amount)} ({percent}%)</span>
              </div>
              <div className="progress-bar">
                <div
                  className="progress-fill"
                  style={{ width: `${percent}%` }}
                />
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

export default CategoryBreakdown;
```

---

## Step 9 — Add Styles

```css
/* src/App.css */
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: 'Segoe UI', sans-serif;
  background: #f0f4f8;
  min-height: 100vh;
  padding: 32px 16px;
}

.app {
  max-width: 600px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

h1 { font-size: 2rem; color: #1a202c; text-align: center; }
h2 { font-size: 1.1rem; color: #2d3748; margin-bottom: 16px; }

/* Summary Cards */
.summary-cards { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
.card { background: white; border-radius: 12px; padding: 16px; box-shadow: 0 2px 8px rgba(0,0,0,0.07); }
.card-label { font-size: 12px; color: #718096; margin-bottom: 6px; }
.card-value { font-size: 1.4rem; font-weight: 700; color: #1a202c; }
.card-value.green { color: #38a169; }
.card-value.red   { color: #e53e3e; }
.balance.positive { border-left: 4px solid #38a169; }
.balance.negative { border-left: 4px solid #e53e3e; }

/* Forms */
.form-card, .list-card, .breakdown-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.07);
}
.form-row { display: flex; flex-direction: column; gap: 4px; margin-bottom: 14px; }
.form-row label { font-size: 13px; color: #4a5568; font-weight: 500; }
.form-row input[type="text"],
.form-row input[type="number"],
.form-row select {
  padding: 9px 12px;
  border: 1.5px solid #e2e8f0;
  border-radius: 8px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}
.form-row input:focus, .form-row select:focus { border-color: #667eea; }
.type-row { flex-direction: row; gap: 24px; }
.type-row label { flex-direction: row; align-items: center; gap: 6px; display: flex; cursor: pointer; }
.form-error { color: #e53e3e; font-size: 13px; margin-bottom: 10px; }
.submit-btn {
  width: 100%;
  padding: 11px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}
.submit-btn:hover { background: #5a67d8; }

/* Transaction List */
.transaction-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
.transaction-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: 8px;
  background: #f7fafc;
  transition: background 0.15s;
}
.transaction-item:hover { background: #edf2f7; }
.transaction-info { flex: 1; }
.transaction-desc { display: block; font-size: 14px; color: #2d3748; font-weight: 500; }
.transaction-meta { display: block; font-size: 12px; color: #718096; margin-top: 2px; }
.transaction-amount { font-size: 15px; font-weight: 700; min-width: 90px; text-align: right; }
.amount-income  { color: #38a169; }
.amount-expense { color: #e53e3e; }
.delete-btn { background: none; border: none; font-size: 15px; cursor: pointer; opacity: 0; transition: opacity 0.2s; }
.transaction-item:hover .delete-btn { opacity: 1; }
.empty-msg { color: #a0aec0; text-align: center; padding: 16px 0; }

/* Category Breakdown */
.breakdown-list { display: flex; flex-direction: column; gap: 12px; }
.breakdown-item { display: flex; flex-direction: column; gap: 6px; }
.breakdown-header { display: flex; justify-content: space-between; font-size: 13px; color: #4a5568; }
.progress-bar { height: 8px; background: #e2e8f0; border-radius: 999px; overflow: hidden; }
.progress-fill { height: 100%; background: linear-gradient(90deg, #667eea, #764ba2); border-radius: 999px; transition: width 0.4s ease; }
```

---

## Step 10 — Test Your App

```bash
npm run dev
```

Test each feature:

- [ ] Add an income transaction → balance goes up, green income card updates
- [ ] Add an expense transaction → balance goes down, red expense card updates
- [ ] Add multiple expenses with different categories → breakdown bars appear
- [ ] Delete a transaction → balance recalculates instantly
- [ ] Refresh the page → all data is still there (localStorage)
- [ ] Add a transaction with empty description → validation error appears
- [ ] Add a transaction with amount 0 → validation error appears

✅ All 7 work? Expense Tracker complete!

---

## 🏆 Bonus Challenges

| Challenge | Hint |
|-----------|------|
| 📅 Filter by month | Add a month selector, filter transactions before rendering |
| 📤 Export to CSV | Use `Blob` and `URL.createObjectURL` to download a file |
| 🏷️ Custom categories | Add an "Add category" input, store categories in state |
| 📊 Pie chart | Use the `recharts` library or draw SVG arcs manually |
| 🔍 Search transactions | Filter the list by description text |

---

> ⬅️ Previous: [Overview](./01-overview.md) | ➡️ Next: [Concepts →](./03-concepts.md)
