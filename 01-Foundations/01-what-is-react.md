# ⚛️ What is React?

> React is a **JavaScript library** for building user interfaces — specifically, component-based UIs that update efficiently when data changes.

---

## 🧠 The Core Idea

Before React, updating the DOM was manual and error-prone:

```js
// Vanilla JS — find element, mutate it manually
document.getElementById('count').innerText = newCount;
```

React flips this model: you **describe what the UI should look like** given the current data, and React figures out what to update.

```jsx
// React — declare the UI, React handles DOM updates
function Counter({ count }) {
  return <h1>{count}</h1>;
}
```

---

## 📌 Key Characteristics

| Feature | Description |
|---------|-------------|
| 🧩 Component-based | UI is split into reusable, independent pieces |
| 🔄 Declarative | You describe *what* to render, not *how* to update it |
| 🌳 Virtual DOM | React diffs an in-memory copy before touching the real DOM |
| ↕️ Unidirectional data flow | Data flows down via props, events flow up via callbacks |
| 📦 Just a library | React handles the View layer — you choose the rest |

---

## 🌳 Virtual DOM Explained

```
Your Code (setState)
        │
        ▼
  Virtual DOM (new)  ──diff──▶  Virtual DOM (old)
        │
        ▼
   Only changed nodes update in the Real DOM
```

React never re-paints the whole page. It computes the **minimum set of changes** and applies only those. This is called **reconciliation**.

---

## ⚛️ React vs The Alternatives

| | React | Vue | Angular |
|--|-------|-----|---------|
| Type | Library | Framework | Framework |
| Learning curve | Medium | Low | High |
| Data binding | One-way | Two-way | Two-way |
| Language | JSX | Templates | TypeScript |
| Flexibility | High | Medium | Low |
| Ecosystem size | Largest | Medium | Medium |

> React gives you **maximum flexibility** — it only does the view layer. Everything else (routing, state, fetching) you pick yourself.

---

## 📅 Brief History

```
2011 — Facebook creates React internally
2013 — Open-sourced at JSConf
2015 — React Native released (mobile)
2016 — React 15 (stable, production-ready)
2018 — React 16 (Fiber rewrite, error boundaries)
2019 — React 16.8 (Hooks 🪝 — game changer)
2022 — React 18 (Concurrent features, Suspense)
2023 — React Server Components (RSC)
```

---

## 🔑 Why React Dominates

1. **Composability** — small components combine into large UIs
2. **Huge ecosystem** — Next.js, Remix, React Native, thousands of libraries
3. **Community** — largest frontend community, most Stack Overflow answers
4. **Job market** — React is the most requested frontend skill

---

## ✅ Summary

- React is a **UI library**, not a full framework
- You **describe** UI with JSX, React **renders** it to the DOM
- State changes trigger a **Virtual DOM diff** → minimal real DOM updates
- The core concept: **component = function → returns UI**

---

> ➡️ Next: [JSX →](./02-jsx.md)
