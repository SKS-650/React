# 🌀 Portals

> Portals let you render a component's output into a **different DOM node** than its parent — while keeping it in the React tree.

---

## 🏗️ Creating a Portal

```jsx
import { createPortal } from 'react-dom';

function Modal({ isOpen, onClose, children }) {
  if (!isOpen) return null;

  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-box" onClick={e => e.stopPropagation()}>
        {children}
      </div>
    </div>,
    document.getElementById('modal-root')  // ← renders outside #root
  );
}
```

```html
<!-- index.html -->
<body>
  <div id="root"></div>
  <div id="modal-root"></div>  <!-- portal target -->
</body>
```

---

## 🔄 Usage

```jsx
function App() {
  const [showModal, setShowModal] = useState(false);

  return (
    <div>
      <button onClick={() => setShowModal(true)}>Open Modal</button>

      <Modal isOpen={showModal} onClose={() => setShowModal(false)}>
        <h2>🎉 Portal Modal</h2>
        <p>This renders outside the React root!</p>
        <button onClick={() => setShowModal(false)}>Close</button>
      </Modal>
    </div>
  );
}
```

---

## 🧠 Why Portals?

Without portals, modals/tooltips inside deeply nested components can be **clipped by `overflow: hidden`** or **z-index issues** from parent elements. Portals escape the DOM hierarchy while keeping React event bubbling intact.

---

## ✅ Common Use Cases

| Use Case | Why Portal |
|----------|-----------|
| 🗔 Modals | Avoid z-index stacking |
| 💬 Tooltips | Render on top of everything |
| 🍞 Toast notifications | Fixed position, independent of layout |
| 📋 Dropdown menus | Overflow-visible at root level |

---

## ✅ Summary

- `createPortal(jsx, domNode)` renders JSX into any DOM node
- React events still bubble through the React tree (not DOM tree)
- Ideal for modals, tooltips, and overlays that need to escape CSS constraints

---

> ⬅️ Previous: [Compound Components](./03-compound-components.md) | ➡️ Next: [Styling →](../08-Styling/01-css-modules.md)
