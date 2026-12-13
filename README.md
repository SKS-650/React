# ⚛️ React JS — Complete Learning Repository

> **A structured, hands-on guide to mastering React from zero to advanced.**
> Every concept is broken into focused, digestible markdown files — learn at your own pace, in your own order.

---

## 🗺️ Table of Contents

| # | Module | Topics Covered |
|---|--------|----------------|
| 0 | 🛠️ [Installation & Setup](#0--installation--setup) | Node.js, VS Code, Vite, DevTools — step by step |
| 1 | 🏗️ [Foundations](#1--foundations) | What is React, JSX, Setup, Babel, Vite |
| 2 | 🧱 [Core Concepts](#2--core-concepts) | Components, Props, State, Events, Lists, Forms |
| 3 | 🪝 [Hooks](#3--hooks) | useState, useEffect, useRef, useContext, Custom Hooks |
| 4 | 🗃️ [State Management](#4--state-management) | Context API, useReducer, Zustand, Redux Toolkit |
| 5 | 🧭 [Routing](#5--routing) | React Router v6, Nested Routes, Protected Routes |
| 6 | ⚡ [Performance](#6--performance) | Memoization, Lazy Loading, Code Splitting |
| 7 | 🎨 [Patterns](#7--patterns) | HOC, Render Props, Compound Components, Portals |
| 8 | 💅 [Styling](#8--styling) | CSS Modules, Tailwind, Styled Components, Emotion |
| 9 | 🧪 [Testing](#9--testing) | Jest, React Testing Library, Vitest |
| 10 | 🚀 [Advanced](#10--advanced) | Server Components, Suspense, Error Boundaries, TypeScript |
| 🏗️ | 🔨 [Mini Projects](#-mini-projects) | Todo App, Weather App, Expense Tracker |

---

## ✨ What Is This Repository?

This repo is a **self-contained React JS curriculum** — not documentation, not a tutorial copy-paste, but a **study system**. Each module is a folder. Each folder contains focused `.md` files that explain one concept at a time with:

- 📖 **Clear explanations** in plain English
- 💡 **Code examples** with syntax-highlighted blocks
- 🧠 **Mental models** and diagrams (ASCII/Mermaid)
- ⚠️ **Common mistakes** and how to avoid them
- 🔁 **Comparisons** between approaches
- ✅ **Quick-reference cheat sheets**

---

## 🏗️ Folder Structure

```
D:\React\
│
├── 📄 README.md                        ← You are here
│
├── 📁 00-Installation-and-Setup/
│   └── README.md                       ← 🌟 START HERE if brand new
│
├── 📁 01-Foundations/
│   ├── 01-what-is-react.md
│   ├── 02-jsx.md
│   ├── 03-setup-and-tooling.md
│   └── 04-react-dom.md
│
├── 📁 02-Core-Concepts/
│   ├── 01-components.md
│   ├── 02-props.md
│   ├── 03-state.md
│   ├── 04-events.md
│   ├── 05-conditional-rendering.md
│   ├── 06-lists-and-keys.md
│   └── 07-forms.md
│
├── 📁 03-Hooks/
│   ├── 01-useState.md
│   ├── 02-useEffect.md
│   ├── 03-useRef.md
│   ├── 04-useContext.md
│   ├── 05-useReducer.md
│   ├── 06-useMemo-useCallback.md
│   └── 07-custom-hooks.md
│
├── 📁 04-State-Management/
│   ├── 01-lifting-state-up.md
│   ├── 02-context-api.md
│   ├── 03-useReducer-patterns.md
│   └── 04-zustand-redux-toolkit.md
│
├── 📁 05-Routing/
│   ├── 01-react-router-basics.md
│   ├── 02-nested-routes.md
│   └── 03-protected-routes.md
│
├── 📁 06-Performance/
│   ├── 01-react-memo.md
│   ├── 02-useMemo-useCallback.md
│   └── 03-lazy-loading.md
│
├── 📁 07-Patterns/
│   ├── 01-hoc.md
│   ├── 02-render-props.md
│   ├── 03-compound-components.md
│   └── 04-portals.md
│
├── 📁 08-Styling/
│   ├── 01-css-modules.md
│   ├── 02-tailwind.md
│   └── 03-styled-components.md
│
├── 📁 09-Testing/
│   ├── 01-jest-basics.md
│   ├── 02-react-testing-library.md
│   └── 03-vitest.md
│
├── 📁 10-Advanced/
│   ├── 01-error-boundaries.md
│   ├── 02-suspense.md
│   ├── 03-server-components.md
│   └── 04-typescript-with-react.md
│
└── 📁 assets/                          ← Diagrams, images, references
│
└── 📁 miniprojects/
    ├── 📄 README.md                    ← Projects overview
    ├── 📁 01-todo-app/
    │   ├── 01-overview.md
    │   ├── 02-step-by-step.md
    │   └── 03-concepts.md
    ├── 📁 02-weather-app/
    │   ├── 01-overview.md
    │   ├── 02-step-by-step.md
    │   └── 03-concepts.md
    └── 📁 03-expense-tracker/
        ├── 01-overview.md
        ├── 02-step-by-step.md
        └── 03-concepts.md
```

---

## 🧭 How to Use This Repo

```
📌 Brand new?    → Start at 00-Installation-and-Setup → 01-Foundations
📌 Beginner?     → Start at 01-Foundations → 02-Core-Concepts → 03-Hooks
📌 Intermediate? → Jump to 04-State-Management → 05-Routing → 06-Performance
📌 Advanced?     → Go straight to 07-Patterns → 10-Advanced
```

> 💡 Each `.md` file is **self-contained** — you can open any file at any time without losing context.

---

## 🔄 React Mental Model

```
┌─────────────────────────────────────────────────────┐
│                     React App                        │
│                                                      │
│   ┌──────────┐     ┌──────────┐     ┌──────────┐   │
│   │Component │────▶│Component │────▶│Component │   │
│   │  (Root)  │     │  (Page)  │     │   (UI)   │   │
│   └──────────┘     └──────────┘     └──────────┘   │
│        │                 │                │          │
│      State            Props           Events        │
│        │                 │                │          │
│        └────────── Re-render ────────────┘          │
│                      (Virtual DOM diff)              │
└─────────────────────────────────────────────────────┘
```

---

## ⚛️ React Data Flow

```
         Parent Component
              │
              │  props (down) ↓
              ▼
         Child Component
              │
              │  events/callbacks (up) ↑
              ▼
         Parent Component
              │
           setState()
              │
         Re-render tree ↓
```

> React is **unidirectional** — data flows **down** via props, actions flow **up** via callbacks.

---

## 🧩 Core Concepts at a Glance

| Concept | One-liner |
|---------|-----------|
| ⚛️ Component | A reusable function that returns UI (JSX) |
| 📦 Props | Read-only inputs passed from parent to child |
| 🔄 State | Internal mutable data that triggers re-renders |
| 🪝 Hook | A function that lets you use React features inside components |
| 🌳 Virtual DOM | React's in-memory copy of the real DOM, used for diffing |
| 🔁 Reconciliation | The process React uses to update only what changed |
| 📡 Context | Global state that any component can access without prop drilling |
| 🧭 Router | Maps URL paths to components |

---

## 📅 Suggested Study Plan

```
Week 0 ──▶ Installation & Setup (do this first!)
Week 1 ──▶ Foundations + Core Concepts
Week 2 ──▶ Hooks (all 7 files)
Week 3 ──▶ State Management + Routing
Week 4 ──▶ Performance + Patterns
Week 5 ──▶ Styling + Testing
Week 6 ──▶ Advanced (TypeScript, Suspense, Server Components)
Week 7 ──▶ Mini Projects (Todo → Weather → Expense Tracker)
```

---

## 🛠️ Prerequisites

| Tool | Purpose |
|------|---------|
| 🟢 Node.js (v18+) | JavaScript runtime |
| 📦 npm / pnpm / yarn | Package manager |
| ⚡ Vite | Modern React project scaffolding |
| 🖊️ VS Code | Recommended editor |
| 🔌 ESLint + Prettier | Code quality |

---

## 🚀 Quick Start (New React Project)

```bash
# Using Vite (recommended)
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

```bash
# Using Create React App (legacy)
npx create-react-app my-app
cd my-app
npm start
```

---

## 📚 Official Resources

| Resource | Link |
|----------|------|
| 📖 React Docs | https://react.dev |
| ⚡ Vite | https://vitejs.dev |
| 🧭 React Router | https://reactrouter.com |
| 🗃️ Redux Toolkit | https://redux-toolkit.js.org |
| 🧪 Testing Library | https://testing-library.com/react |

---

## 🏆 Module Details

### 0 🛠️ Installation & Setup
> *Everything you need to do before writing a single line of React.*

- Install Node.js (with screenshots and checks)
- Install VS Code + 3 essential extensions
- Configure Prettier auto-format on save
- Create a React app with Vite — step by step
- Understand every file in the project
- Run the dev server and see your app live
- Install React DevTools browser extension
- Write your very first component
- 10 common errors and how to fix them
- Full setup checklist

---

### 1 🏗️ Foundations
> *Everything before you write your first component.*

- What React is and why it exists
- JSX syntax and how Babel transforms it
- Setting up with Vite vs Create React App
- How ReactDOM mounts your app

---

### 2 🧱 Core Concepts
> *The building blocks every React app is made of.*

- Functional components
- Props: passing data, default props, prop types
- State: `useState`, how re-renders work
- Handling events: onClick, onChange, onSubmit
- Conditional rendering: `&&`, ternary, early return
- Rendering lists: `.map()`, the `key` prop
- Controlled forms

---

### 3 🪝 Hooks
> *React's superpower — functions that give components memory, side effects, and more.*

- `useState` — local state
- `useEffect` — side effects and lifecycle
- `useRef` — DOM refs and persistent values
- `useContext` — consume context
- `useReducer` — complex state logic
- `useMemo` / `useCallback` — memoization
- Custom Hooks — composing logic

---

### 4 🗃️ State Management
> *When local state isn't enough.*

- Lifting state up
- Context API for global state
- `useReducer` for action-based updates
- Zustand and Redux Toolkit for large apps

---

### 5 🧭 Routing
> *Mapping URLs to components.*

- `<BrowserRouter>`, `<Routes>`, `<Route>`
- `useNavigate`, `useParams`, `useLocation`
- Nested routes and layouts
- Protected/authenticated routes

---

### 6 ⚡ Performance
> *Making your app fast.*

- `React.memo` — skip re-renders
- `useMemo` — cache computed values
- `useCallback` — stable function references
- `React.lazy` + `Suspense` — code splitting

---

### 7 🎨 Patterns
> *Professional-grade component design.*

- Higher-Order Components (HOC)
- Render Props
- Compound Components
- Portals (render outside root)

---

### 8 💅 Styling
> *Styling React the right way.*

- CSS Modules (scoped styles)
- Tailwind CSS (utility-first)
- Styled Components (CSS-in-JS)
- Emotion

---

### 9 🧪 Testing
> *Confidence through tests.*

- Jest unit tests
- React Testing Library (component tests)
- Vitest (Vite-native testing)
- What to test, what not to test

---

### 10 🚀 Advanced
> *Senior-level React topics.*

- Error Boundaries
- Suspense & concurrent features
- React Server Components (RSC)
- TypeScript with React

---

### 🔨 Mini Projects
> *Apply everything you've learned — three real projects, built from scratch.*

| Project | Difficulty | Core Skill |
|---------|-----------|-----------|
| ✅ Todo App | 🟢 Beginner | useState, arrays, CRUD |
| 🌤️ Weather App | 🟡 Beginner–Intermediate | useEffect, API fetch, async |
| 💰 Expense Tracker | 🟠 Intermediate | useReducer, Context, derived state |

Each project has:
- An **overview** (what you'll build, features, file structure)
- A **step-by-step build guide** (full working code)
- A **concepts deep dive** (why things work the way they do)

---

<div align="center">

---

⚛️ **Built to Learn React — Seriously.**

*Open any module. Read. Code. Understand. Repeat.*

---

</div>
