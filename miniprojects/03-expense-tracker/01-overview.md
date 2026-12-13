# 💰 Project 3 — Expense Tracker

> Build a personal finance tracker that logs income and expenses, shows a live balance, and breaks down spending by category — using `useReducer` and Context API.

---

## 🎯 What You Will Build

```
┌────────────────────────────────────────────────┐
│              💰  Expense Tracker               │
├────────────────────────────────────────────────┤
│                                                │
│  ┌─────────────┐ ┌─────────────┐ ┌──────────┐ │
│  │  Balance    │ │   Income    │ │ Expenses │ │
│  │  ₹ 15,500   │ │  ₹ 25,000   │ │ ₹ 9,500  │ │
│  └─────────────┘ └─────────────┘ └──────────┘ │
│                                                │
│  ── Add Transaction ───────────────────────── │
│  Description  [Groceries          ]            │
│  Amount       [1200               ]            │
│  Type         ( ) Income  (•) Expense          │
│  Category     [Food & Dining  ▾  ]             │
│               [      Add         ]             │
│                                                │
│  ── Recent Transactions ─────────────────────  │
│  🍔 Groceries          -₹1,200   [🗑️]          │
│  💼 Freelance project  +₹8,000   [🗑️]          │
│  🚌 Bus pass           -₹500     [🗑️]          │
│                                                │
│  ── Spending by Category ────────────────────  │
│  🍔 Food        ████████░░  ₹2,400  (38%)     │
│  🏠 Housing     █████░░░░░  ₹3,000  (47%)     │
│  🚌 Transport   ██░░░░░░░░  ₹500    (8%)      │
│  🎮 Fun         █░░░░░░░░░  ₹400    (6%)      │
└────────────────────────────────────────────────┘
```

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| ➕ Add transaction | Description, amount, type (income/expense), category |
| 🗑️ Delete transaction | Remove any entry instantly |
| 💹 Live balance | Updates immediately as you add/remove |
| 📊 Summary cards | Total income and total expense at a glance |
| 🏷️ Categories | Pre-defined categories with emoji icons |
| 📉 Spending breakdown | Visual progress bars per category |
| ✅ Validation | Blocks empty descriptions and zero/negative amounts |
| 💾 Persisted data | Transactions saved in localStorage |

---

## 🧠 React Concepts This Project Teaches

| Concept | Where You Use It |
|---------|-----------------|
| `useReducer` | All transaction state changes via dispatch |
| Context API | Global access to transactions without prop drilling |
| Derived state | Balance, totals, and category sums — all calculated |
| `useEffect` | Syncing state to localStorage |
| `useMemo` | Efficiently computing totals and category breakdowns |
| Controlled form | Multi-field transaction form |
| Component composition | Cards, list, form, chart all as separate components |

---

## 🗂️ Final File Structure

```
expense-tracker/
└── src/
    ├── App.jsx                        ← Root component
    ├── context/
    │   └── TransactionContext.jsx     ← useReducer + Context + Provider
    ├── components/
    │   ├── SummaryCards.jsx           ← Balance / Income / Expense cards
    │   ├── AddTransactionForm.jsx     ← The form to add entries
    │   ├── TransactionList.jsx        ← List of recent transactions
    │   ├── TransactionItem.jsx        ← Single transaction row
    │   └── CategoryBreakdown.jsx      ← Progress bar chart
    ├── App.css
    └── main.jsx
```

---

## 📦 Dependencies

**None external.** Pure React — no charting library needed.

```bash
npm create vite@latest expense-tracker -- --template react
cd expense-tracker
npm install
npm run dev
```

---

## 🏁 End Result

By the end you will understand:
- When and why to use `useReducer` instead of `useState`
- How to combine Context + useReducer to create a global store
- Why derived state is better than stored state
- How to build visual data representations with plain CSS

---

## 📚 Files in This Project

| File | What it covers |
|------|---------------|
| 📄 [01-overview.md](./01-overview.md) | This file |
| 📄 [02-step-by-step.md](./02-step-by-step.md) | Full code, built piece by piece |
| 📄 [03-concepts.md](./03-concepts.md) | useReducer + Context patterns explained deeply |

---

> ➡️ Ready to build? [Start the step-by-step guide →](./02-step-by-step.md)
