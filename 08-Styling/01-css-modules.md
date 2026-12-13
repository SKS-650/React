# 🎨 CSS Modules

> CSS Modules scope styles to the component that imports them — no class name collisions, ever.

---

## 🏗️ Setup (Vite supports it natively)

```
Button.module.css    ← the CSS module
Button.jsx           ← the component
```

```css
/* Button.module.css */
.button {
  padding: 8px 16px;
  border-radius: 4px;
  font-size: 14px;
}

.primary {
  background-color: #0070f3;
  color: white;
}

.danger {
  background-color: #e53e3e;
  color: white;
}
```

```jsx
// Button.jsx
import styles from './Button.module.css';

function Button({ label, variant = 'primary' }) {
  return (
    <button className={`${styles.button} ${styles[variant]}`}>
      {label}
    </button>
  );
}
```

---

## 🔧 Composing Classes

```jsx
import styles from './Card.module.css';

// Method 1: template literal
<div className={`${styles.card} ${isActive ? styles.active : ''}`}>

// Method 2: clsx library (recommended for complex cases)
import clsx from 'clsx';

<div className={clsx(styles.card, { [styles.active]: isActive, [styles.featured]: isFeatured })}>
```

Install clsx:
```bash
npm install clsx
```

---

## ✅ Benefits

| Benefit | Description |
|---------|-------------|
| 🔒 Scoped | Classes are unique per file (no collisions) |
| 📦 Colocated | CSS lives next to the component |
| ✅ Zero config | Works out of the box with Vite/CRA |
| 🤝 Plain CSS | No new syntax to learn |

---

## ✅ Summary

- Name files `Component.module.css`
- Import as `styles` object: `import styles from './Component.module.css'`
- Use as `className={styles.className}`
- Use `clsx` for conditional class composition

---

> ➡️ Next: [Tailwind CSS →](./02-tailwind.md)
