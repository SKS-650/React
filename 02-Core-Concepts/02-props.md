# 📦 Props

> Props (short for "properties") are **read-only inputs** passed from a parent component to a child component.

---

## 🔄 Passing Props

```jsx
// Parent passes props
function App() {
  return <Greeting name="Shyam" age={25} isAdmin={true} />;
}

// Child receives props as a single object
function Greeting(props) {
  return (
    <div>
      <h1>Hello, {props.name}!</h1>
      <p>Age: {props.age}</p>
      {props.isAdmin && <span>👑 Admin</span>}
    </div>
  );
}
```

---

## ✂️ Destructuring Props (preferred)

```jsx
// Instead of props.name, props.age...
function Greeting({ name, age, isAdmin }) {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Age: {age}</p>
      {isAdmin && <span>👑 Admin</span>}
    </div>
  );
}
```

---

## 🎯 Prop Types

You can pass any JavaScript value as a prop:

```jsx
<Component
  string="hello"           // string
  number={42}              // number (use braces)
  boolean={true}           // boolean
  booleanShorthand         // same as boolean={true}
  array={[1, 2, 3]}        // array
  object={{ key: 'val' }}  // object
  fn={() => console.log()} // function
  jsx={<span>Hi</span>}    // JSX
/>
```

---

## 🔧 Default Props

```jsx
function Button({ label = 'Click Me', color = 'blue' }) {
  return <button style={{ background: color }}>{label}</button>;
}

// Usage — label uses default
<Button color="red" />     // renders: "Click Me" in red
<Button label="Submit" />  // renders: "Submit" in blue
```

---

## 👶 The `children` Prop

`children` is a special prop — it's whatever you put **between** the component's opening and closing tags:

```jsx
function Card({ children, title }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div className="content">{children}</div>
    </div>
  );
}

// Usage
<Card title="Welcome">
  <p>This is the card content.</p>
  <button>Click me</button>
</Card>
```

---

## 📡 Spreading Props

```jsx
const buttonProps = { type: 'button', disabled: false, onClick: handleClick };

// Spread all props at once
<button {...buttonProps}>Submit</button>

// Same as:
<button type="button" disabled={false} onClick={handleClick}>Submit</button>
```

---

## ⚠️ Props Are Read-Only

```jsx
function Child({ name }) {
  // ❌ Never mutate props
  name = 'Modified';  // This is a bug

  // ✅ Use local state if you need to modify the value
  const [localName, setLocalName] = useState(name);
}
```

---

## 🔁 Prop Drilling Problem

When props need to pass through many layers, it becomes messy:

```
App (has user data)
 └── Layout
       └── Sidebar
             └── UserMenu (needs user data)
```

Each middle layer must pass the prop even if it doesn't use it. The solution is **Context API** — see [Context →](../04-State-Management/02-context-api.md).

---

## 🧠 Data Flow Diagram

```
        Parent
          │
          │  props ↓ (read-only)
          ▼
        Child
          │
          │  callback fn ↑ (notify parent)
          ▼
        Parent (updates state)
```

---

## ✅ Summary

| Concept | Key Point |
|---------|-----------|
| Passing | `<Child name="value" />` |
| Receiving | `function Child({ name })` |
| Default | `function Child({ name = 'default' })` |
| Children | Content between tags → `children` prop |
| Read-only | Never mutate props |
| Spread | `<Child {...obj} />` |

---

> ⬅️ Previous: [Components](./01-components.md) | ➡️ Next: [State →](./03-state.md)
