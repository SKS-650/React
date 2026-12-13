# 🌐 useContext

> `useContext` lets any component read from a Context — data that's available anywhere in the component tree without prop drilling.

---

## 🧩 The Problem: Prop Drilling

```
App (has theme data)
 └── Layout
       └── Sidebar
             └── NavItem (needs theme) ← many layers deep
```

Every component in between must pass `theme` as a prop even if it doesn't use it. Context solves this.

---

## 🏗️ Creating and Using Context (3 steps)

### Step 1: Create the context

```jsx
// ThemeContext.js
import { createContext } from 'react';

export const ThemeContext = createContext('light'); // default value
```

### Step 2: Provide the context

```jsx
// App.jsx
import { useState } from 'react';
import { ThemeContext } from './ThemeContext';

function App() {
  const [theme, setTheme] = useState('light');

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Layout />
    </ThemeContext.Provider>
  );
}
```

### Step 3: Consume the context

```jsx
// NavItem.jsx (deep in the tree)
import { useContext } from 'react';
import { ThemeContext } from './ThemeContext';

function NavItem({ label }) {
  const { theme } = useContext(ThemeContext);

  return (
    <li className={`nav-item ${theme}`}>{label}</li>
  );
}
```

---

## 🌙 Real Example: Dark Mode Toggle

```jsx
// context/ThemeContext.jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [isDark, setIsDark] = useState(false);

  const toggle = () => setIsDark(prev => !prev);

  return (
    <ThemeContext.Provider value={{ isDark, toggle }}>
      {children}
    </ThemeContext.Provider>
  );
}

// Custom hook for clean access
export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used within ThemeProvider');
  return context;
}
```

```jsx
// App.jsx
import { ThemeProvider } from './context/ThemeContext';

function App() {
  return (
    <ThemeProvider>
      <Header />
      <Main />
    </ThemeProvider>
  );
}
```

```jsx
// Header.jsx
import { useTheme } from './context/ThemeContext';

function Header() {
  const { isDark, toggle } = useTheme();

  return (
    <header className={isDark ? 'dark' : 'light'}>
      <button onClick={toggle}>
        {isDark ? '☀️ Light' : '🌙 Dark'}
      </button>
    </header>
  );
}
```

---

## ⚠️ Performance Note

Every component that calls `useContext(MyContext)` re-renders whenever the context value changes — even if the part they use didn't change.

```jsx
// ❌ Putting everything in one context causes wide re-renders
<AppContext.Provider value={{ user, theme, cart, settings }}>

// ✅ Split contexts by domain
<UserContext.Provider value={user}>
  <ThemeContext.Provider value={theme}>
    <CartContext.Provider value={cart}>
```

---

## 🆚 Context vs Props

| | Props | Context |
|--|-------|---------|
| Best for | Direct parent→child | Global/shared data |
| Drilling | Yes | No |
| Complexity | Low | Medium |
| Re-renders | Only consuming component | All consumers |

---

## ✅ Summary

1. `createContext(default)` — creates the context
2. `<Context.Provider value={...}>` — provides data to children
3. `useContext(Context)` — reads the data anywhere below the Provider
4. Create a custom hook (`useTheme`, `useAuth`) for clean access

---

> ⬅️ Previous: [useRef](./03-useRef.md) | ➡️ Next: [useReducer →](./05-useReducer.md)
