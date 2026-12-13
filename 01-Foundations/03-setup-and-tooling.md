# 🛠️ Setup & Tooling

> Getting a React project running from scratch — the right way in 2024/2025.

---

## 🏆 Recommended: Vite

[Vite](https://vitejs.dev) is the modern standard for React project setup. It's fast, lightweight, and uses native ES modules.

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

Your app runs at **http://localhost:5173** ⚡

---

## 📁 Vite Project Structure

```
my-app/
├── public/              ← Static assets (favicon, etc.)
├── src/
│   ├── App.jsx          ← Root component
│   ├── App.css
│   ├── main.jsx         ← Entry point (ReactDOM.createRoot)
│   └── index.css
├── index.html           ← HTML shell
├── vite.config.js       ← Vite config
└── package.json
```

---

## 📄 Entry Point: `main.jsx`

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';
import './index.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

- `ReactDOM.createRoot` — React 18+ way to mount the app
- `React.StrictMode` — enables extra warnings in development
- `document.getElementById('root')` — the `<div id="root">` in `index.html`

---

## 🧰 Essential VS Code Extensions

| Extension | Purpose |
|-----------|---------|
| ⚛️ ES7+ React/Redux snippets | Fast component scaffolding |
| 🎨 Prettier | Auto-format on save |
| 🔍 ESLint | Catch errors early |
| 🌈 Tailwind CSS IntelliSense | Tailwind autocomplete |
| 🔵 TypeScript (built-in) | Type checking |

---

## 📦 Useful npm Commands

```bash
npm run dev       # Start dev server
npm run build     # Production build → dist/
npm run preview   # Preview production build
npm run lint      # Run ESLint
```

---

## ⚙️ Vite vs Create React App

| | Vite | Create React App |
|--|------|-----------------|
| Speed | ⚡ Instant HMR | 🐌 Slower |
| Bundle | ESBuild (dev), Rollup (prod) | Webpack |
| Config | Minimal, easy | Hidden (eject to expose) |
| Status | ✅ Actively maintained | ⚠️ Deprecated |
| Use today? | ✅ Yes | ❌ Avoid |

---

## 🗂️ Recommended Folder Structure (Real Projects)

```
src/
├── components/          ← Reusable UI components
│   ├── Button/
│   │   ├── Button.jsx
│   │   ├── Button.module.css
│   │   └── index.js
├── pages/               ← Route-level components
│   ├── Home.jsx
│   └── About.jsx
├── hooks/               ← Custom hooks
│   └── useAuth.js
├── context/             ← Context providers
│   └── AuthContext.jsx
├── services/            ← API calls
│   └── api.js
├── utils/               ← Helper functions
│   └── formatDate.js
├── assets/              ← Images, icons
├── App.jsx
└── main.jsx
```

---

## 🔌 React DevTools

Install the browser extension for debugging:
- [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools)
- [Firefox](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)

Features:
- 🌳 Inspect component tree
- 🔍 View props and state
- ⚡ Profiler for performance analysis

---

## ✅ Summary

1. Use **Vite** to create new React projects
2. Entry point is `main.jsx` → mounts `<App />` to `#root`
3. Use **React DevTools** to inspect your running app
4. Structure your `src/` folder by feature/type from the start

---

> ⬅️ Previous: [JSX](./02-jsx.md) | ➡️ Next: [ReactDOM →](./04-react-dom.md)
