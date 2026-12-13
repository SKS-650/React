# 🔀 Conditional Rendering

> Show or hide UI based on conditions — using plain JavaScript inside JSX.

---

## 1️⃣ if/else (outside return)

```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back! 👋</h1>;
  }
  return <h1>Please sign in. 🔒</h1>;
}
```

Best for: returning **entirely different JSX** based on a condition.

---

## 2️⃣ Ternary Operator (inside JSX)

```jsx
function Status({ isOnline }) {
  return (
    <span>
      {isOnline ? '🟢 Online' : '🔴 Offline'}
    </span>
  );
}
```

Best for: switching between **two options** inline.

---

## 3️⃣ Logical AND `&&` (render or nothing)

```jsx
function Notification({ hasMessages, count }) {
  return (
    <div>
      <h1>Inbox</h1>
      {hasMessages && <p>You have {count} new messages! 📬</p>}
    </div>
  );
}
```

Best for: showing something **only when a condition is true**.

> ⚠️ **Gotcha with `&&`**: If the left side is `0`, React renders `0` instead of nothing!
> ```jsx
> // ❌ Renders "0" when count is 0
> {count && <Badge count={count} />}
>
> // ✅ Use boolean conversion
> {count > 0 && <Badge count={count} />}
> {!!count && <Badge count={count} />}
> ```

---

## 4️⃣ Nullish / Optional rendering

```jsx
// Return null to render nothing
function ErrorMessage({ error }) {
  if (!error) return null;
  return <p className="error">{error}</p>;
}
```

---

## 5️⃣ Switch-like rendering

```jsx
function StatusBadge({ status }) {
  const badges = {
    active:  <span className="green">✅ Active</span>,
    pending: <span className="yellow">⏳ Pending</span>,
    blocked: <span className="red">🚫 Blocked</span>,
  };

  return badges[status] || <span>❓ Unknown</span>;
}
```

---

## 🔀 Comparison

| Pattern | Use when |
|---------|---------|
| `if/else` | Returning completely different components |
| Ternary `? :` | Two different outputs in JSX |
| `&&` | Render something or nothing |
| `null` return | Skip rendering entirely |
| Object map | Multiple conditions (like switch) |

---

## 🧩 Real Example: Auth Gate

```jsx
function Dashboard({ user, isLoading }) {
  if (isLoading) return <Spinner />;
  if (!user) return <LoginPage />;

  return (
    <main>
      <h1>Welcome, {user.name}!</h1>
      {user.isAdmin && <AdminPanel />}
      {user.notifications > 0 && (
        <NotificationBadge count={user.notifications} />
      )}
    </main>
  );
}
```

---

## ✅ Summary

- Use `if/else` before the return for major branches
- Use ternary `? :` and `&&` inside JSX for inline conditions
- Return `null` to render nothing
- Avoid `0 && ...` — convert to boolean first

---

> ⬅️ Previous: [Events](./04-events.md) | ➡️ Next: [Lists & Keys →](./06-lists-and-keys.md)
