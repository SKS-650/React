# 🗂️ Nested Routes

> Nested routes let child routes render inside a parent layout — perfect for dashboards, settings pages, and tabs.

---

## 🏗️ Setup

```jsx
// App.jsx
import { Routes, Route } from 'react-router-dom';

function App() {
  return (
    <Routes>
      <Route path="/"         element={<Home />} />
      <Route path="/dashboard" element={<DashboardLayout />}>
        <Route index          element={<DashboardHome />} />   {/* /dashboard */}
        <Route path="profile" element={<Profile />} />         {/* /dashboard/profile */}
        <Route path="settings" element={<Settings />} />       {/* /dashboard/settings */}
      </Route>
    </Routes>
  );
}
```

---

## 🔌 `<Outlet />` — Where Children Render

```jsx
// DashboardLayout.jsx
import { Outlet, NavLink } from 'react-router-dom';

function DashboardLayout() {
  return (
    <div className="dashboard">
      <nav>
        <NavLink to="/dashboard">Home</NavLink>
        <NavLink to="/dashboard/profile">Profile</NavLink>
        <NavLink to="/dashboard/settings">Settings</NavLink>
      </nav>
      <main>
        <Outlet />  {/* Child route renders here */}
      </main>
    </div>
  );
}
```

---

## 📌 Index Routes

An `index` route renders at the parent's exact path:

```jsx
<Route path="/dashboard" element={<DashboardLayout />}>
  <Route index element={<DashboardHome />} />  {/* renders at /dashboard */}
  <Route path="stats" element={<Stats />} />   {/* renders at /dashboard/stats */}
</Route>
```

---

## 🌳 Route Tree Visualization

```
/
├── /dashboard
│   ├── (index)         → DashboardHome
│   ├── /profile        → Profile
│   └── /settings       → Settings
│         ├── /settings/account
│         └── /settings/security
└── /users/:id          → UserProfile
```

---

## ✅ Summary

- Use nested `<Route>` inside a parent `<Route>`
- The parent component must render `<Outlet />` where children appear
- Use `index` for the default child route at the parent path

---

> ⬅️ Previous: [React Router Basics](./01-react-router-basics.md) | ➡️ Next: [Protected Routes →](./03-protected-routes.md)
