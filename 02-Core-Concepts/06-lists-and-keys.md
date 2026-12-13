# 📋 Lists & Keys

> Render arrays of data into UI using `.map()`, and use `key` props to help React track each item.

---

## 🔄 Rendering a List

```jsx
const fruits = ['Apple', 'Banana', 'Cherry'];

function FruitList() {
  return (
    <ul>
      {fruits.map((fruit, index) => (
        <li key={index}>{fruit}</li>
      ))}
    </ul>
  );
}
```

---

## 🔑 The `key` Prop

`key` tells React which item is which when the list updates.

```jsx
// ✅ Best: use a unique ID from your data
const users = [
  { id: 1, name: 'Shyam' },
  { id: 2, name: 'Priya' },
];

function UserList() {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

---

## ⚠️ Why Keys Matter

Without keys, React re-renders items inefficiently. With keys, React can:
- **Add** items without re-rendering others
- **Remove** items without touching siblings
- **Reorder** items correctly

```
Before:  [A(key=1), B(key=2), C(key=3)]
After:   [A(key=1), C(key=3)]

React sees: key=2 is gone → remove only B ✅
Without key: React re-renders all items ❌
```

---

## ❌ Avoid Index as Key

```jsx
// ❌ Index as key — causes bugs when list reorders or filters
{items.map((item, index) => (
  <Item key={index} data={item} />
))}

// ✅ Unique ID as key
{items.map(item => (
  <Item key={item.id} data={item} />
))}
```

Index keys cause problems when:
- Items can be **deleted** (indices shift)
- Items can be **reordered**
- Items have **internal state** (inputs, checkboxes)

> Use index as key **only** when the list is static and never reorders.

---

## 🧩 Rendering Objects

```jsx
const products = [
  { id: 'p1', name: 'Keyboard', price: 99 },
  { id: 'p2', name: 'Mouse', price: 49 },
];

function ProductList() {
  return (
    <div className="product-grid">
      {products.map(product => (
        <div key={product.id} className="product-card">
          <h3>{product.name}</h3>
          <p>${product.price}</p>
        </div>
      ))}
    </div>
  );
}
```

---

## 🔧 Extracting List Items to Components

```jsx
// ✅ Clean: extract to a component
function ProductCard({ product }) {
  return (
    <div className="card">
      <h3>{product.name}</h3>
      <p>${product.price}</p>
    </div>
  );
}

function ProductList({ products }) {
  return (
    <div>
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

> The `key` prop goes on the **outermost element returned by `.map()`**, not inside the component.

---

## 🔀 Filtering + Mapping

```jsx
function ActiveUsers({ users }) {
  return (
    <ul>
      {users
        .filter(user => user.isActive)
        .map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
    </ul>
  );
}
```

---

## ✅ Summary

- Use `.map()` to render arrays
- Always provide a `key` prop — use unique IDs, not indices
- Extract list items to components for cleaner code
- Keys are only required in the context of a list (`.map()`)

---

> ⬅️ Previous: [Conditional Rendering](./05-conditional-rendering.md) | ➡️ Next: [Forms →](./07-forms.md)
