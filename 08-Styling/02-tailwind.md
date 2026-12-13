# 🌊 Tailwind CSS

> Tailwind is a utility-first CSS framework — style with pre-built class names directly in your JSX.

---

## 📦 Install with Vite

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```js
// tailwind.config.js
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: { extend: {} },
  plugins: [],
};
```

```css
/* index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

## 🏗️ Usage

```jsx
function Card({ title, description }) {
  return (
    <div className="bg-white rounded-xl shadow-md p-6 max-w-sm">
      <h2 className="text-xl font-bold text-gray-800 mb-2">{title}</h2>
      <p className="text-gray-600 text-sm">{description}</p>
    </div>
  );
}
```

---

## 🎯 Common Utility Classes

```
Layout:   flex, grid, block, hidden, container
Spacing:  p-4, px-6, py-2, m-4, mx-auto, gap-4
Sizing:   w-full, h-screen, max-w-md, min-h-0
Typography: text-sm, text-xl, font-bold, text-gray-600
Colors:   bg-blue-500, text-white, border-gray-200
Borders:  border, border-2, rounded, rounded-lg
Shadow:   shadow-sm, shadow-md, shadow-xl
Flex:     flex, items-center, justify-between, flex-col
```

---

## 🌙 Dark Mode

```jsx
// tailwind.config.js
export default { darkMode: 'class', ... };

// Toggle dark mode
<html className="dark">

// In components
<div className="bg-white dark:bg-gray-900 text-black dark:text-white">
```

---

## 📱 Responsive Design

```jsx
// Mobile-first responsive prefixes
<div className="
  flex flex-col      // mobile: stack vertically
  md:flex-row        // tablet+: side by side
  lg:max-w-4xl       // desktop: limit width
">
```

Breakpoints: `sm` (640px), `md` (768px), `lg` (1024px), `xl` (1280px)

---

## 🔧 Conditional Classes with clsx

```jsx
import clsx from 'clsx';

function Button({ variant, disabled }) {
  return (
    <button
      className={clsx(
        'px-4 py-2 rounded font-medium',
        variant === 'primary' && 'bg-blue-500 text-white hover:bg-blue-600',
        variant === 'danger'  && 'bg-red-500 text-white hover:bg-red-600',
        disabled && 'opacity-50 cursor-not-allowed'
      )}
      disabled={disabled}
    >
      Click
    </button>
  );
}
```

---

## ✅ Summary

- Tailwind classes map directly to CSS properties
- Mobile-first responsive with `sm:`, `md:`, `lg:` prefixes
- Dark mode with `dark:` prefix
- Use `clsx` or `tailwind-merge` for conditional classes

---

> ⬅️ Previous: [CSS Modules](./01-css-modules.md) | ➡️ Next: [Styled Components →](./03-styled-components.md)
