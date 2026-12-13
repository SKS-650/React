# 🎭 Render Props

> A component with a "render prop" accepts a **function as a prop** and calls it to determine what to render — sharing logic without HOCs.

---

## 🏗️ Basic Example

```jsx
// A component that tracks mouse position
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  function handleMouseMove(e) {
    setPosition({ x: e.clientX, y: e.clientY });
  }

  return (
    <div onMouseMove={handleMouseMove} style={{ height: '100vh' }}>
      {render(position)}  {/* call the render prop with current data */}
    </div>
  );
}

// Usage
<MouseTracker render={({ x, y }) => (
  <p>Mouse is at: {x}, {y}</p>
)} />
```

---

## 👶 children as a Function

A common variation uses `children` instead of a named prop:

```jsx
function DataFetcher({ url, children }) {
  const { data, loading } = useFetch(url);
  return children({ data, loading });
}

// Usage
<DataFetcher url="/api/users">
  {({ data, loading }) => (
    loading ? <Spinner /> : <UserList users={data} />
  )}
</DataFetcher>
```

---

## 🆚 Render Props vs Custom Hooks

```jsx
// Render Props
<MouseTracker render={({ x, y }) => <Dot x={x} y={y} />} />

// Custom Hook (simpler!)
function Dot() {
  const { x, y } = useMousePosition();
  return <div style={{ left: x, top: y }} />;
}
```

> Custom hooks have largely replaced render props. Use render props when you need **JSX injection** at a specific location inside a component.

---

## ✅ Summary

- Render props share logic by passing a function that returns JSX
- The pattern is `component.render(data)` or `children(data)`
- Modern alternative: custom hooks

---

> ⬅️ Previous: [HOC](./01-hoc.md) | ➡️ Next: [Compound Components →](./03-compound-components.md)
