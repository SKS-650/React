# ✅ Project 1 — Todo App

> Build a complete todo list application with add, complete, delete, and filter — using only React's core features.

---

## 🎯 What You Will Build

A clean, functional todo app that works like this:

```
┌─────────────────────────────────────────┐
│           ✅  My Todo App               │
├─────────────────────────────────────────┤
│  ┌─────────────────────────┐  [+ Add]  │
│  │  What needs to be done? │           │
│  └─────────────────────────┘           │
│                                         │
│  [ All ]  [ Active ]  [ Completed ]    │
│                                         │
│  ☐  Learn React                         │
│  ☑  Install VS Code          🗑️         │
│  ☐  Build a project                     │
│  ☑  Read the docs            🗑️         │
│                                         │
│  2 tasks remaining                      │
└─────────────────────────────────────────┘
```

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| ➕ Add todo | Type a task and press Enter or click Add |
| ✅ Complete todo | Click the checkbox to mark done (strikethrough) |
| 🗑️ Delete todo | Remove a task with the delete button |
| 🔍 Filter todos | Switch between All / Active / Completed views |
| 🔢 Task counter | Shows how many tasks are left |
| ⌨️ Enter key support | Press Enter to add instead of clicking the button |
| 🚫 Empty validation | Cannot add a blank task |

---

## 🧠 React Concepts This Project Teaches

| Concept | Where You Use It |
|---------|-----------------|
| `useState` | Storing the todo list and input value |
| Array state | Adding, updating, deleting items without mutation |
| Controlled input | Binding the text input to state |
| `.map()` | Rendering the list of todos |
| `.filter()` | Filtering by All / Active / Completed |
| `key` prop | Identifying each todo in the list |
| Conditional rendering | Strikethrough on completed, empty state message |
| Event handling | `onClick`, `onChange`, `onKeyDown` |
| Component splitting | Breaking into `TodoInput`, `TodoList`, `TodoItem`, `FilterBar` |

---

## 🗂️ Final File Structure

```
todo-app/
└── src/
    ├── App.jsx                  ← Root: holds all state
    ├── components/
    │   ├── TodoInput.jsx        ← Input + Add button
    │   ├── FilterBar.jsx        ← All / Active / Completed buttons
    │   ├── TodoList.jsx         ← Renders the filtered list
    │   └── TodoItem.jsx         ← Single todo row
    ├── App.css
    └── main.jsx
```

---

## 📦 Dependencies

**None.** This project uses only React — no external libraries.

```bash
npm create vite@latest todo-app -- --template react
cd todo-app
npm install
npm run dev
```

---

## 🏁 End Result

By the end you will have:
- A working todo app you built yourself
- Understanding of how state drives UI in React
- Confidence with arrays in state (the trickiest part for beginners)
- A reusable pattern for any CRUD app

---

## 📚 Files in This Project

| File | What it covers |
|------|---------------|
| 📄 [01-overview.md](./01-overview.md) | This file — what you'll build |
| 📄 [02-step-by-step.md](./02-step-by-step.md) | Full code, built piece by piece |
| 📄 [03-concepts.md](./03-concepts.md) | Deep dive on the concepts used |

---

> ➡️ Ready to build? [Start the step-by-step guide →](./02-step-by-step.md)
