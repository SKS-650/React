# 🏗️ React Mini Projects

> Three beginner-friendly projects, each chosen to teach a different core skill.
> Every project has its own folder with three files: an overview, a step-by-step build guide, and a concepts reference.

---

## 🎯 Why These Three?

| # | Project | Core Skill You Learn |
|---|---------|---------------------|
| 1 | ✅ [Todo App](#1--todo-app) | State, lists, forms, CRUD operations |
| 2 | 🌤️ [Weather App](#2--weather-app) | API fetching, useEffect, conditional rendering |
| 3 | 💰 [Expense Tracker](#3--expense-tracker) | useReducer, derived state, charts, Context |

Each project builds on the previous one — do them in order.

---

## 📁 Folder Structure

```
miniprojects/
│
├── 📄 README.md                        ← You are here
│
├── 📁 01-todo-app/
│   ├── 📄 01-overview.md               ← What you will build + features
│   ├── 📄 02-step-by-step.md           ← Full build guide with code
│   └── 📄 03-concepts.md               ← Concepts this project teaches
│
├── 📁 02-weather-app/
│   ├── 📄 01-overview.md
│   ├── 📄 02-step-by-step.md
│   └── 📄 03-concepts.md
│
└── 📁 03-expense-tracker/
    ├── 📄 01-overview.md
    ├── 📄 02-step-by-step.md
    └── 📄 03-concepts.md
```

---

## 🗺️ Learning Path

```
Project 1: Todo App
  → You learn: useState, arrays, forms, CRUD
        ↓
Project 2: Weather App
  → You learn: API calls, useEffect, async/await, loading states
        ↓
Project 3: Expense Tracker
  → You learn: useReducer, Context, derived values, data visualization
```

---

## 1 ✅ Todo App

**Difficulty:** 🟢 Beginner
**Time:** ~2–3 hours
**New skills:** `useState`, arrays in state, controlled forms, list rendering, filtering

The classic first React project. You build a fully working todo list where you can add, complete, delete, and filter tasks. Simple enough to finish in one sitting, rich enough to teach the most important React patterns.

📂 [`01-todo-app/`](./01-todo-app/01-overview.md)

---

## 2 🌤️ Weather App

**Difficulty:** 🟡 Beginner–Intermediate
**Time:** ~3–4 hours
**New skills:** `useEffect`, `fetch` API, async/await, loading & error states, environment variables

You build a weather dashboard that fetches real live data from the OpenWeatherMap API. Type a city name, hit search, see the temperature, humidity, and conditions. This teaches you the most important skill in real React apps — talking to an API.

📂 [`02-weather-app/`](./02-weather-app/01-overview.md)

---

## 3 💰 Expense Tracker

**Difficulty:** 🟠 Intermediate
**Time:** ~4–5 hours
**New skills:** `useReducer`, Context API, derived state, data aggregation, visual progress bars

You build a personal finance tracker where you log income and expenses, see a live balance, and view category breakdowns. This project is where you stop thinking in simple `useState` and start managing real application state.

📂 [`03-expense-tracker/`](./03-expense-tracker/01-overview.md)

---

## 🛠️ Before You Start

Make sure you have completed the setup:
```bash
# Check Node.js is installed
node --version   # should show v18 or higher

# Create a fresh React app for each project
npm create vite@latest todo-app -- --template react
cd todo-app
npm install
npm run dev
```

> 💡 Create a **separate Vite project** for each mini project so they stay independent.

---

> ⬅️ Back to: [Main README](../README.md)
