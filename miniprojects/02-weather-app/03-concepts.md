# 🧠 Weather App — Concepts Deep Dive

> The most important async React patterns, explained through what you just built.

---

## 1️⃣ The Three States of Every Async Operation

Whenever you fetch data, the UI can be in exactly one of three states at any moment:

```
loading → true  : Spinner showing, waiting for response
error   → "..."  : Something went wrong, show error message
data    → {...}  : Success, show the weather card
```

```jsx
// Always model all three explicitly
const [weather, setWeather] = useState(null);   // the data
const [loading, setLoading] = useState(false);  // are we waiting?
const [error,   setError]   = useState(null);   // did it fail?
```

Then in the JSX, each state gets its own UI:

```jsx
{loading && <Spinner />}
{error   && <ErrorCard message={error} />}
{weather && !loading && <WeatherCard data={weather} />}
```

> This pattern — loading / error / data — appears in **every** real React app that talks to an API.

---

## 2️⃣ `useEffect` with a Dependency — the Fetch Trigger

```jsx
useEffect(() => {
  fetchWeather(city);
}, [city]); // ← the dependency
```

**What this means:** "Run this effect after render. Run it again any time `city` changes."

```
city = ''            → effect runs, city is empty → early return, no fetch
city = 'Mumbai'      → effect runs → fetch Mumbai
city = 'London'      → city changed → effect runs again → fetch London
```

This is how you connect UI events (the user clicking Search) to async side effects (fetching data) in React.

---

## 3️⃣ Why You Need an AbortController

When a user types quickly and triggers multiple searches, you can get **stale responses** arriving out of order:

```
User types: "Mum" → fetch starts
User types: "Mumbai" → another fetch starts
                              ↓
"Mum" response arrives AFTER "Mumbai" ← stale! Wrong data shown.
```

`AbortController` cancels the previous request when the effect re-runs:

```js
useEffect(() => {
  const controller = new AbortController();

  fetch(url, { signal: controller.signal })
    .then(...)

  return () => controller.abort(); // ← cancel if city changes before response arrives
}, [city]);
```

The cleanup function (`return () => controller.abort()`) runs:
- Before the **next** effect run (when `city` changes)
- When the component **unmounts**

This prevents showing stale or out-of-order data.

---

## 4️⃣ Custom Hook — Separating Logic from UI

Without the custom hook:

```jsx
// App.jsx would be bloated with fetch logic
function App() {
  const [city, setCity]       = useState('');
  const [weather, setWeather] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError]     = useState(null);

  useEffect(() => {
    // 25 lines of fetch logic here...
  }, [city]);

  // then the JSX...
}
```

With the custom hook:

```jsx
// App.jsx is clean
function App() {
  const [city, setCity] = useState('');
  const { weather, loading, error } = useWeather(city); // all logic hidden here

  // just JSX now
}
```

The hook `useWeather` takes a city string and returns `{ weather, loading, error }`. The component doesn't know or care *how* the fetch works — it just uses the result.

> **Rule:** When a `useEffect` block gets longer than ~10 lines, extract it to a custom hook.

---

## 5️⃣ Environment Variables — Keeping API Keys Safe

Never put secret keys directly in your code:

```js
// ❌ Exposed in your source code and git history
const KEY = 'a7b3c9d2e1f8...';

// ✅ In .env file (never committed to git)
const KEY = import.meta.env.VITE_WEATHER_API_KEY;
```

The `.env` file:
```
VITE_WEATHER_API_KEY=a7b3c9d2e1f8...
```

`.gitignore` already excludes `.env` in every Vite project. This means:
- The key is on your machine
- It never ends up on GitHub
- Collaborators use their own key

---

## 6️⃣ `localStorage` for Persistence

The user shouldn't have to re-type their city every time they refresh:

```jsx
// Load from localStorage as the initial value (lazy initializer)
const [city, setCity] = useState(() =>
  localStorage.getItem('lastCity') || ''
);

// Save whenever city changes
useEffect(() => {
  if (city) localStorage.setItem('lastCity', city);
}, [city]);
```

`localStorage.getItem` runs inside `useState`'s initializer — it only reads once, on the first render. `localStorage.setItem` runs in `useEffect` — it writes every time `city` changes.

---

## 7️⃣ Destructuring API Responses

The OpenWeatherMap API returns a deeply nested object. Destructure it once at the top of the component to keep the JSX clean:

```jsx
// ❌ Messy inline access
<p>{weather.main.temp}°C</p>
<p>{weather.weather[0].description}</p>
<p>{weather.sys.country}</p>

// ✅ Destructure once at the top
const {
  name,
  sys: { country },
  main: { temp, feels_like, humidity },
  weather: [{ description, icon }],
  wind: { speed },
} = weather;

// JSX is clean
<p>{temp}°C</p>
<p>{description}</p>
<p>{country}</p>
```

---

## ✅ Key Takeaways

| Pattern | What You Learned |
|---------|-----------------|
| 3 async states | Always model loading + error + data |
| `useEffect` deps | Dependency array controls when the effect fires |
| AbortController | Cancel stale requests in cleanup |
| Custom hook | Extract fetch logic to keep components clean |
| `.env` variables | Keep API keys out of source code |
| `localStorage` | Simple persistence without a database |

---

> ⬅️ Previous: [Step-by-Step](./02-step-by-step.md) | ➡️ Next Project: [Expense Tracker →](../03-expense-tracker/01-overview.md)
