# ⬆️ Lifting State Up

> When two sibling components need to share state, move that state to their **closest common parent** and pass it down via props.

---

## 🧩 The Problem

```jsx
// ❌ Each component has its own isolated state — they can't share it
function TemperatureInput() {
  const [temp, setTemp] = useState(0); // isolated
}

function Preview() {
  // Can't see temp here — it lives in TemperatureInput
}
```

---

## ✅ The Solution: Lift State Up

```jsx
function App() {
  const [temp, setTemp] = useState(0); // shared state lives here

  return (
    <div>
      <TemperatureInput temp={temp} onTempChange={setTemp} />
      <Preview temp={temp} />
    </div>
  );
}

function TemperatureInput({ temp, onTempChange }) {
  return (
    <input
      type="number"
      value={temp}
      onChange={(e) => onTempChange(Number(e.target.value))}
    />
  );
}

function Preview({ temp }) {
  return <p>{temp}°C = {(temp * 9/5 + 32).toFixed(1)}°F</p>;
}
```

---

## 🔄 Data Flow

```
        App (owns state)
       /        \
TemperatureInput  Preview
  (writes via     (reads via
   callback)       props)
```

---

## 📦 Real Example: Cart + Total

```jsx
function ShoppingApp() {
  const [cart, setCart] = useState([]);

  function addItem(item) {
    setCart(prev => [...prev, item]);
  }

  function removeItem(id) {
    setCart(prev => prev.filter(i => i.id !== id));
  }

  const total = cart.reduce((sum, item) => sum + item.price, 0);

  return (
    <div>
      <ProductList onAdd={addItem} />
      <CartList items={cart} onRemove={removeItem} />
      <OrderSummary total={total} />
    </div>
  );
}
```

---

## 📏 When to Lift State

| Situation | Action |
|-----------|--------|
| Component needs its own state | Keep state local |
| Parent needs to know the value | Lift to parent |
| Sibling needs the value | Lift to common parent |
| Many unrelated components need it | Use Context |

---

## ✅ Summary

- Move state **up** to the nearest common ancestor of components that need it
- Pass state **down** as props, callbacks **up** as event handlers
- This is the React way — before reaching for Context or Redux

---

> ➡️ Next: [Context API →](./02-context-api.md)
