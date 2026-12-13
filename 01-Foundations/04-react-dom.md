# 🌐 ReactDOM — Rendering to the Browser

> `react-dom` is the package that connects React's virtual world to the browser's real DOM.

---

## 📦 Two Packages, One App

| Package | Purpose |
|---------|---------|
| `react` | Core library — components, hooks, JSX logic |
| `react-dom` | Renderer — bridges React to the browser DOM |

React itself is platform-agnostic. `react-dom` is what makes it work in browsers. For mobile, `react-native` is used instead.

---

## 🚀 React 18: `createRoot`

```jsx
// main.jsx
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

`createRoot` enables **React 18 concurrent features** (Suspense, transitions, etc.)

---

## 🔄 The Render Cycle

```
root.render(<App />)
        │
        ▼
  React calls App()
        │
        ▼
  Returns JSX → Virtual DOM
        │
        ▼
  ReactDOM diffs vs current DOM
        │
        ▼
  Updates only changed real DOM nodes
```

---

## ⚠️ React.StrictMode

```jsx
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

In **development only**, StrictMode:
- Renders each component **twice** to detect side effects
- Warns about deprecated APIs
- Helps find bugs before production

> It has **zero effect in production**.

---

## 🖥️ `index.html` — The Shell

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>React App</title>
  </head>
  <body>
    <div id="root"></div>          <!-- React mounts here -->
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

React takes over the `<div id="root">` and manages everything inside it.

---

## 🔀 ReactDOM Portals

Portals let you render a component **outside** its parent's DOM hierarchy — useful for modals, tooltips, and overlays:

```jsx
import { createPortal } from 'react-dom';

function Modal({ children }) {
  return createPortal(
    <div className="modal">{children}</div>,
    document.getElementById('modal-root')  // renders outside #root
  );
}
```

---

## ✅ Summary

- `react-dom/client` renders your React tree to the browser
- Use `ReactDOM.createRoot()` (React 18+), not the old `ReactDOM.render()`
- StrictMode is a development tool — use it
- Portals let components render anywhere in the DOM

---

> ⬅️ Previous: [Setup & Tooling](./03-setup-and-tooling.md) | ➡️ Next: [Components →](../02-Core-Concepts/01-components.md)
