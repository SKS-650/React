# 🖥️ React Server Components

> Server Components run on the server — they can directly access databases, file systems, and APIs without sending the code to the browser.

---

## 🧠 Two Worlds

```
Server Components            Client Components
─────────────────            ─────────────────
Run on the server            Run in the browser
Access DB, files, APIs       Handle interactivity
No JS sent to client         Use useState, useEffect
Can't use hooks              Full React features
Render HTML                  Render + hydrate
```

---

## 📌 Default in Next.js App Router

In Next.js 13+ (App Router), all components are **Server Components by default**:

```jsx
// app/users/page.jsx — Server Component (default)
async function UsersPage() {
  // Direct DB access — no useEffect, no fetch wrapper needed
  const users = await db.query('SELECT * FROM users');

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

## 🖱️ Client Components

Add `'use client'` to opt into client-side rendering:

```jsx
'use client';  // ← marks this as a Client Component

import { useState } from 'react';

function LikeButton({ initialCount }) {
  const [count, setCount] = useState(initialCount);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      ❤️ {count}
    </button>
  );
}
```

---

## 🌳 Composing Server and Client Components

```jsx
// app/post/[id]/page.jsx — Server Component
async function PostPage({ params }) {
  const post = await fetchPost(params.id);  // server-side fetch

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
      {/* Client Component nested inside Server Component */}
      <LikeButton initialCount={post.likes} />
      <CommentSection postId={post.id} />
    </article>
  );
}
```

---

## 🔄 Data Fetching Patterns

```jsx
// Server Component — parallel fetches
async function Dashboard() {
  const [user, posts, analytics] = await Promise.all([
    fetchUser(),
    fetchPosts(),
    fetchAnalytics(),
  ]);

  return (
    <main>
      <UserCard user={user} />
      <PostList posts={posts} />
      <AnalyticsChart data={analytics} />
    </main>
  );
}
```

---

## 🆚 When to Use Which

| Use Server Component | Use Client Component |
|---------------------|---------------------|
| Fetching data | `useState`, `useEffect` |
| Accessing backend | Event handlers |
| Sensitive secrets | Browser APIs |
| Large dependencies | Realtime updates |
| Static content | Interactive UI |

---

## ✅ Summary

- Server Components run on the server, Client Components in the browser
- Add `'use client'` at the top of a file to make it a Client Component
- Server Components can directly access databases and APIs
- Compose them: Server Component wraps Client Components
- Currently best supported in **Next.js App Router**

---

> ⬅️ Previous: [Suspense](./02-suspense.md) | ➡️ Next: [TypeScript with React →](./04-typescript-with-react.md)
