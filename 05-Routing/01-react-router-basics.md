# 🧭 React Router Basics

> React Router v6 is the standard library for client-side routing in React applications.

---

## 📦 Install

```bash
npm install react-router-dom
```

---

## 🏗️ Basic Setup

```jsx
// main.jsx
import { BrowserRouter } from 'react-router-dom';

ReactDOM.createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
```

```jsx
// App.jsx
import { Routes, Route } from 'react-router-dom';
import Home from './pages/Home';
import About from './pages/About';
import NotFound from './pages/NotFound';

function App() {
  return (
    <Routes>
      <Route path="/"       element={<Home />} />
      <Route path="/about"  element={<About />} />
      <Route path="*"       element={<NotFound />} />  {/* catch-all */}
    </Routes>
  );
}
```

---

## 🔗 Navigation

```jsx
import { Link, NavLink } from 'react-router-dom';

// Basic link
<Link to="/about">About</Link>

// NavLink — adds 'active' class automatically
<NavLink
  to="/about"
  className={({ isActive }) => isActive ? 'active-link' : ''}
>
  About
</NavLink>
```

---

## 🔧 Programmatic Navigation

```jsx
import { useNavigate } from 'react-router-dom';

function LoginForm() {
  const navigate = useNavigate();

  function handleLogin() {
    // ... login logic
    navigate('/dashboard');       // go to route
    navigate(-1);                 // go back
    navigate('/home', { replace: true }); // replace history entry
  }
}
```

---

## 📌 URL Parameters

```jsx
// Define the route
<Route path="/users/:id" element={<UserProfile />} />

// Read the param
import { useParams } from 'react-router-dom';

function UserProfile() {
  const { id } = useParams();
  // fetch user with id
  return <h1>User: {id}</h1>;
}
```

---

## 🔍 Query Strings

```jsx
import { useSearchParams } from 'react-router-dom';

// URL: /products?category=shoes&sort=price
function ProductPage() {
  const [searchParams, setSearchParams] = useSearchParams();

  const category = searchParams.get('category'); // 'shoes'
  const sort     = searchParams.get('sort');     // 'price'

  function changeSort(newSort) {
    setSearchParams({ category, sort: newSort });
  }
}
```

---

## 📍 useLocation

```jsx
import { useLocation } from 'react-router-dom';

function Analytics() {
  const location = useLocation();
  // location.pathname → '/products'
  // location.search   → '?category=shoes'
  // location.state    → state passed via navigate()
}
```

---

## ✅ Summary

| Hook / Component | Purpose |
|-----------------|---------|
| `<BrowserRouter>` | Wraps app, enables routing |
| `<Routes>` / `<Route>` | Defines route mappings |
| `<Link>` / `<NavLink>` | Client-side navigation |
| `useNavigate()` | Programmatic navigation |
| `useParams()` | Read URL params (`:id`) |
| `useSearchParams()` | Read/write query strings |
| `useLocation()` | Current location object |

---

> ➡️ Next: [Nested Routes →](./02-nested-routes.md)
