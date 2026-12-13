# 🖱️ Events

> React uses a synthetic event system that wraps native browser events, normalizing behavior across browsers.

---

## 📌 Event Basics

```jsx
function Button() {
  function handleClick() {
    console.log('Button clicked!');
  }

  return <button onClick={handleClick}>Click Me</button>;
}
```

Key differences from HTML:
- Events are **camelCase**: `onClick`, not `onclick`
- You pass a **function reference**, not a string: `onClick={handleClick}`, not `onclick="handleClick()"`

---

## 🎯 Common Events

| Event | Usage |
|-------|-------|
| `onClick` | Button, div clicks |
| `onChange` | Input, select, textarea changes |
| `onSubmit` | Form submission |
| `onKeyDown` / `onKeyUp` | Keyboard events |
| `onMouseEnter` / `onMouseLeave` | Hover |
| `onFocus` / `onBlur` | Focus states |
| `onScroll` | Scroll events |

---

## 📋 The Event Object

React passes a **synthetic event** object to your handler:

```jsx
function Input() {
  function handleChange(event) {
    console.log(event.target.value);  // current input value
    console.log(event.target.name);   // input name attribute
    console.log(event.type);          // 'change'
  }

  return <input onChange={handleChange} />;
}
```

---

## 🚫 Preventing Default Behavior

```jsx
function Form() {
  function handleSubmit(event) {
    event.preventDefault(); // stops page reload
    console.log('Form submitted');
  }

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## 🔗 Passing Arguments to Handlers

```jsx
// ❌ This calls the function immediately (not on click)
<button onClick={handleClick('arg')}>

// ✅ Wrap in an arrow function
<button onClick={() => handleClick('arg')}>

// ✅ Or use .bind
<button onClick={handleClick.bind(null, 'arg')}>
```

---

## 🔄 Event + State Together

```jsx
function NameInput() {
  const [name, setName] = useState('');

  return (
    <div>
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter your name"
      />
      <p>Hello, {name || 'stranger'}!</p>
    </div>
  );
}
```

---

## 🧩 Multiple Input Fields (Shared Handler)

```jsx
function Form() {
  const [form, setForm] = useState({ name: '', email: '' });

  function handleChange(e) {
    const { name, value } = e.target;
    setForm(prev => ({ ...prev, [name]: value }));
  }

  return (
    <form>
      <input name="name"  value={form.name}  onChange={handleChange} />
      <input name="email" value={form.email} onChange={handleChange} />
    </form>
  );
}
```

---

## 🛑 Stopping Propagation

```jsx
function Card() {
  return (
    <div onClick={() => console.log('card clicked')}>
      <button onClick={(e) => {
        e.stopPropagation(); // prevents 'card clicked' from firing
        console.log('button clicked');
      }}>
        Click Me
      </button>
    </div>
  );
}
```

---

## ✅ Summary

- Use camelCase event names: `onClick`, `onChange`, `onSubmit`
- Pass a **function reference**, not a call
- Use `event.preventDefault()` to block default browser behavior
- Use `event.stopPropagation()` to stop event bubbling
- Wrap in arrow function when you need to pass arguments

---

> ⬅️ Previous: [State](./03-state.md) | ➡️ Next: [Conditional Rendering →](./05-conditional-rendering.md)
