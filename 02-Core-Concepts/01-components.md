# 🧩 Components

> A component is a **JavaScript function that returns JSX**. It's the fundamental unit of every React UI.

---

## 🏗️ Anatomy of a Component

```jsx
// 1. Name starts with UPPERCASE
function Greeting() {
  // 2. Can contain any JS logic
  const message = 'Hello, React!';

  // 3. Returns JSX
  return <h1>{message}</h1>;
}

// 4. Export it
export default Greeting;
```

Three rules:
1. Component names **must start with a capital letter**
2. Must return **JSX** (or `null`)
3. Should be **pure** — same input always gives same output

---

## 🧱 Types of Components

### Functional Component (modern — always use this)

```jsx
function Button({ label }) {
  return <button>{label}</button>;
}
```

### Arrow Function Component

```jsx
const Button = ({ label }) => {
  return <button>{label}</button>;
};

// Short form (implicit return)
const Button = ({ label }) => <button>{label}</button>;
```

> Class components exist but are legacy. All new code uses functional components.

---

## 🗂️ Component Composition

Components can render other components — this is the core of React:

```jsx
function Avatar({ src, name }) {
  return <img src={src} alt={name} className="avatar" />;
}

function UserCard({ user }) {
  return (
    <div className="card">
      <Avatar src={user.photo} name={user.name} />
      <h2>{user.name}</h2>
      <p>{user.bio}</p>
    </div>
  );
}

function App() {
  return (
    <main>
      <UserCard user={{ name: 'Shyam', photo: '/shyam.jpg', bio: 'Developer' }} />
      <UserCard user={{ name: 'Priya', photo: '/priya.jpg', bio: 'Designer' }} />
    </main>
  );
}
```

```
App
 └── UserCard (×2)
       └── Avatar
```

---

## 📁 One Component Per File (convention)

```
src/
├── components/
│   ├── Button.jsx
│   ├── Avatar.jsx
│   └── UserCard.jsx
└── App.jsx
```

```jsx
// Button.jsx
export default function Button({ label, onClick }) {
  return <button onClick={onClick}>{label}</button>;
}

// App.jsx
import Button from './components/Button';
```

---

## 🔄 Returning `null`

A component can return `null` to render nothing:

```jsx
function ErrorMessage({ error }) {
  if (!error) return null;  // renders nothing
  return <p className="error">{error}</p>;
}
```

---

## ⚠️ Common Mistakes

```jsx
// ❌ Lowercase name — React treats it as an HTML tag
function button() { return <button>Click</button>; }

// ✅ Uppercase
function Button() { return <button>Click</button>; }

// ❌ Calling as function — bypasses React
const el = button();

// ✅ Using as JSX
const el = <Button />;
```

---

## 🧠 Component = Pure Function

```
              ┌─────────────┐
  props ─────▶│  Component  │────▶  JSX (UI)
              └─────────────┘
```

Same props → same output. No side effects in the render itself.

---

## ✅ Summary

- A component is a function that takes props and returns JSX
- Use **PascalCase** for all component names
- Compose small components into larger UIs
- Keep components **pure** — no mutations during render

---

> ⬅️ Previous: [ReactDOM](../01-Foundations/04-react-dom.md) | ➡️ Next: [Props →](./02-props.md)
