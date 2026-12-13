# 🌐 Context API

> Context provides a way to pass data through the component tree without passing props at every level.

---

## 🏗️ Full Auth Context Example

```jsx
// context/AuthContext.jsx
import { createContext, useContext, useState } from 'react';

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  function login(userData) {
    setUser(userData);
  }

  function logout() {
    setUser(null);
  }

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
}
```

```jsx
// main.jsx
import { AuthProvider } from './context/AuthContext';

ReactDOM.createRoot(document.getElementById('root')).render(
  <AuthProvider>
    <App />
  </AuthProvider>
);
```

```jsx
// Any component in the tree
import { useAuth } from './context/AuthContext';

function Header() {
  const { user, logout } = useAuth();

  return (
    <header>
      {user ? (
        <>
          <span>Welcome, {user.name}! 👋</span>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <a href="/login">Login</a>
      )}
    </header>
  );
}
```

---

## 🗂️ Multiple Contexts

```jsx
// main.jsx — wrap in multiple providers
<AuthProvider>
  <ThemeProvider>
    <CartProvider>
      <App />
    </CartProvider>
  </ThemeProvider>
</AuthProvider>
```

---

## ⚡ Optimizing Context Performance

Every context consumer re-renders when the context value changes. Split context by update frequency:

```jsx
// ❌ One big context — all consumers re-render together
<AppContext.Provider value={{ user, theme, cart }}>

// ✅ Separate contexts — only relevant consumers re-render
<UserContext.Provider value={user}>
  <ThemeContext.Provider value={theme}>
```

Also memoize the context value:

```jsx
const value = useMemo(() => ({ user, login, logout }), [user]);

return (
  <AuthContext.Provider value={value}>
    {children}
  </AuthContext.Provider>
);
```

---

## 🆚 When to Use Context vs Props

| Scenario | Use |
|----------|-----|
| Parent → child (1-2 levels) | Props |
| Cross-cutting: auth, theme, language | Context |
| Frequent updates + performance critical | Zustand / Redux |

---

## ✅ Summary

- `createContext` → creates the context
- `Provider` → wraps the tree and provides the value
- `useContext` → reads the value anywhere in the tree
- Create a custom hook (`useAuth`, `useTheme`) to encapsulate the pattern
- Split context by domain for better performance

---

> ⬅️ Previous: [Lifting State Up](./01-lifting-state-up.md) | ➡️ Next: [useReducer Patterns →](./03-useReducer-patterns.md)
