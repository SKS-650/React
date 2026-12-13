# 🧬 Higher-Order Components (HOC)

> A HOC is a function that takes a component and returns a new component with added functionality.

---

## 📌 Pattern

```
withFeature(WrappedComponent) → EnhancedComponent
```

---

## 🏗️ Example: withAuth HOC

```jsx
// hocs/withAuth.jsx
import { Navigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

function withAuth(WrappedComponent) {
  return function AuthenticatedComponent(props) {
    const { user } = useAuth();

    if (!user) return <Navigate to="/login" replace />;

    return <WrappedComponent {...props} />;
  };
}

export default withAuth;
```

```jsx
// pages/Dashboard.jsx
function Dashboard() {
  return <h1>Secret Dashboard 🔒</h1>;
}

export default withAuth(Dashboard);
```

---

## 🕐 Example: withLoading HOC

```jsx
function withLoading(WrappedComponent) {
  return function WithLoadingComponent({ isLoading, ...props }) {
    if (isLoading) return <div className="spinner">Loading...</div>;
    return <WrappedComponent {...props} />;
  };
}

// Usage
const UserListWithLoading = withLoading(UserList);
<UserListWithLoading isLoading={loading} users={users} />
```

---

## 🆚 HOC vs Custom Hook

Today, most HOC use cases are better served by Custom Hooks:

| | HOC | Custom Hook |
|--|-----|------------|
| Wraps | Component | Logic only |
| JSX in tree | Adds wrapper | No extra nodes |
| Modern React | ⚠️ Legacy-ish | ✅ Preferred |

> Use HOCs when you need to **wrap JSX** (inject UI). For logic only, use custom hooks.

---

## ✅ Summary

- HOC = function that takes a component, returns a new component
- Use for cross-cutting concerns: auth, logging, loading states
- Prefer custom hooks for pure logic reuse

---

> ➡️ Next: [Render Props →](./02-render-props.md)
