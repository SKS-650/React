# 🏷️ JSX — JavaScript XML

> JSX lets you write HTML-like syntax inside JavaScript. It's not HTML — it's syntactic sugar that Babel compiles into `React.createElement()` calls.

---

## 🔄 JSX → JavaScript

```jsx
// What you write (JSX)
const element = <h1 className="title">Hello, World!</h1>;

// What Babel compiles it to
const element = React.createElement(
  'h1',
  { className: 'title' },
  'Hello, World!'
);
```

You write JSX because it's readable. The browser never sees it — Babel transforms it at build time.

---

## 📌 JSX Rules

### 1️⃣ Return one root element

```jsx
// ❌ Error — two root elements
return (
  <h1>Title</h1>
  <p>Paragraph</p>
);

// ✅ Wrap in a div
return (
  <div>
    <h1>Title</h1>
    <p>Paragraph</p>
  </div>
);

// ✅ Or use a Fragment (no extra DOM node)
return (
  <>
    <h1>Title</h1>
    <p>Paragraph</p>
  </>
);
```

### 2️⃣ Close all tags

```jsx
// ❌ HTML allows this, JSX does not
<input type="text">
<img src="photo.jpg">

// ✅ Self-close in JSX
<input type="text" />
<img src="photo.jpg" />
```

### 3️⃣ Use `className`, not `class`

```jsx
// ❌ HTML attribute
<div class="box">

// ✅ JSX attribute
<div className="box">
```

### 4️⃣ Use `htmlFor`, not `for`

```jsx
// ❌
<label for="email">

// ✅
<label htmlFor="email">
```

### 5️⃣ camelCase all attributes

```jsx
<button onClick={handleClick}>   // not onclick
<input onChange={handleChange} /> // not onchange
<div tabIndex={0}>               // not tabindex
```

---

## 🧩 Embedding JavaScript in JSX

Use `{ }` curly braces to embed any JavaScript **expression**:

```jsx
const name = 'Shyam';
const age = 25;

return (
  <div>
    <h1>Hello, {name}!</h1>          {/* variable */}
    <p>Age: {age * 2}</p>             {/* expression */}
    <p>{isLoggedIn ? 'Hi!' : 'Login'}</p>  {/* ternary */}
    <p>{name.toUpperCase()}</p>       {/* method call */}
  </div>
);
```

> ⚠️ Curly braces take **expressions** (things that return a value), not **statements** (if/for/while).

---

## 🎨 Inline Styles in JSX

```jsx
// ❌ HTML string style
<div style="color: red; font-size: 16px">

// ✅ JSX uses an object (camelCase properties)
<div style={{ color: 'red', fontSize: '16px' }}>

// Or define the object separately
const styles = { color: 'blue', fontWeight: 'bold' };
<div style={styles}>
```

---

## 🔁 Rendering Lists in JSX

```jsx
const fruits = ['Apple', 'Banana', 'Cherry'];

return (
  <ul>
    {fruits.map((fruit, index) => (
      <li key={index}>{fruit}</li>
    ))}
  </ul>
);
```

> 🔑 Always add a `key` prop when rendering lists. See [Lists & Keys →](../02-Core-Concepts/06-lists-and-keys.md)

---

## 💡 JSX is an Expression

JSX can be stored in variables, passed as arguments, and returned from functions:

```jsx
const greeting = <h1>Hello!</h1>;

function getElement(isAdmin) {
  return isAdmin ? <AdminPanel /> : <UserPanel />;
}
```

---

## 🧠 JSX Mental Model

```
JSX (you write)
     │
     │  Babel compiles
     ▼
React.createElement(type, props, ...children)
     │
     │  React processes
     ▼
Virtual DOM node (plain JS object)
     │
     │  ReactDOM renders
     ▼
Real DOM element
```

---

## ✅ Quick Reference

| HTML | JSX |
|------|-----|
| `class` | `className` |
| `for` | `htmlFor` |
| `onclick` | `onClick` |
| `onchange` | `onChange` |
| `style="color:red"` | `style={{ color: 'red' }}` |
| `<input>` | `<input />` |
| `<br>` | `<br />` |
| `<!-- comment -->` | `{/* comment */}` |

---

> ⬅️ Previous: [What is React](./01-what-is-react.md) | ➡️ Next: [Setup & Tooling →](./03-setup-and-tooling.md)
