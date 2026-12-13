# ⏳ Suspense

> `<Suspense>` lets components "wait" for something before rendering — showing a fallback UI in the meantime.

---

## 🏗️ Code Splitting with Suspense

The most common use — lazy loading components:

```jsx
import { lazy, Suspense } from 'react';

const HeavyChart = lazy(() => import('./HeavyChart'));

function Dashboard() {
  return (
    <Suspense fallback={<div>Loading chart... 📊</div>}>
      <HeavyChart />
    </Suspense>
  );
}
```

---

## 🔄 Data Fetching with Suspense (React 18+)

Frameworks like Next.js and Remix support Suspense-based data fetching:

```jsx
// With a Suspense-compatible library (like SWR or React Query)
import { use } from 'react'; // React 19 (experimental)

function UserProfile({ userId }) {
  const user = use(fetchUser(userId)); // throws a Promise while loading

  return <h1>{user.name}</h1>;
}

// Parent wraps it
<Suspense fallback={<Skeleton />}>
  <UserProfile userId={1} />
</Suspense>
```

---

## 🌊 Concurrent Features (React 18)

### `useTransition`

Mark updates as non-urgent — keep the UI responsive:

```jsx
import { useTransition, useState } from 'react';

function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  function handleSearch(e) {
    setQuery(e.target.value);  // urgent — update input immediately

    startTransition(() => {
      // non-urgent — results can wait
      setResults(filterResults(e.target.value));
    });
  }

  return (
    <>
      <input value={query} onChange={handleSearch} />
      {isPending ? <Spinner /> : <ResultList items={results} />}
    </>
  );
}
```

### `useDeferredValue`

Defer a value to keep the current rendering responsive:

```jsx
import { useDeferredValue } from 'react';

function SearchResults({ query }) {
  const deferredQuery = useDeferredValue(query);
  // deferredQuery lags behind query — heavy list uses deferred version
  return <HeavyFilteredList query={deferredQuery} />;
}
```

---

## 🌳 Suspense Boundaries

Nest Suspense boundaries for granular loading states:

```jsx
<Suspense fallback={<PageSkeleton />}>
  <Header />
  <Suspense fallback={<FeedSkeleton />}>
    <NewsFeed />
  </Suspense>
  <Suspense fallback={<SidebarSkeleton />}>
    <Sidebar />
  </Suspense>
</Suspense>
```

---

## ✅ Summary

- `<Suspense fallback={...}>` shows a fallback while children load
- Works with `React.lazy` today
- Works with data fetching in frameworks (Next.js, Remix) and React 19
- `useTransition` and `useDeferredValue` keep the UI responsive during heavy updates

---

> ⬅️ Previous: [Error Boundaries](./01-error-boundaries.md) | ➡️ Next: [Server Components →](./03-server-components.md)
