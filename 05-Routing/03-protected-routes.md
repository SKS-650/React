# 🔒 Protected Routes

> Redirect unauthenticated users away from private pages.

---

## 🏗️ Protected Route Component

```jsx
// components/ProtectedRoute.jsx
import { Navigate, Outlet } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

function ProtectedRoute() {
  const { user } = useAuth();

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
}

export default ProtectedRoute;
```

---

## 🗺️ Using Protected Routes

```jsx
// App.jsx
import { Routes, Route } from 'react-router-dom';
import ProtectedRoute from './components/ProtectedRoute';

function App() {
  return (
    <Routes>
      {/* Public routes */}
      <Route path="/"       element={<Home />} />
      <Route path="/login"  element={<Login />} />

      {/* Protected routes — only accessible when logged in */}
      <Route element={<ProtectedRoute />}>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/profile"   element={<Profile />} />
        <Route path="/settings"  element={<Settings />} />
      </Route>
    </Routes>
  );
}
```

---

## 🔄 Redirect After Login

```jsx
// Login.jsx
import { useNavigate, useLocation } from 'react-router-dom';

function Login() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();

  // Remember where the user was trying to go
  const from = location.state?.from?.pathname || '/dashboard';

  async function handleLogin(credentials) {
    await login(credentials);
    navigate(from, { replace: true }); // go back to original destination
  }
}
```

```jsx
// Update ProtectedRoute to pass original location
function ProtectedRoute() {
  const { user } = useAuth();
  const location = useLocation();

  if (!user) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return <Outlet />;
}
```

---

## 🎭 Role-Based Protection

```jsx
function RequireRole({ allowedRoles }) {
  const { user } = useAuth();

  if (!user) return <Navigate to="/login" replace />;
  if (!allowedRoles.includes(user.role)) return <Navigate to="/unauthorized" replace />;

  return <Outlet />;
}

// Usage
<Route element={<RequireRole allowedRoles={['admin', 'moderator']} />}>
  <Route path="/admin" element={<AdminPanel />} />
</Route>
```

---

## ✅ Summary

- Create a wrapper component that checks auth and renders `<Outlet />` or `<Navigate />`
- Wrap private routes in this component in your route tree
- Pass the original location so users return to their destination after login

---

> ⬅️ Previous: [Nested Routes](./02-nested-routes.md) | ➡️ Next: [Performance →](../06-Performance/01-react-memo.md)
