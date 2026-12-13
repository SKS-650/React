# 🔨 Weather App — Step-by-Step Build Guide

> Follow every step in order. You will go from an empty project to a live weather app connected to a real API.

---

## 🚀 Step 0 — Project Setup

```bash
npm create vite@latest weather-app -- --template react
cd weather-app
npm install
npm run dev
```

Create the folder structure:
```
src/
├── components/     ← create this
└── hooks/          ← create this
```

---

## Step 1 — Get Your API Key

1. Sign up free at **https://openweathermap.org/api**
2. Go to your profile → **API Keys**
3. Copy your default key

Create a `.env` file in the **root of the project** (same level as `package.json`):

```
VITE_WEATHER_API_KEY=paste_your_key_here
```

> ⚠️ Restart the dev server after adding `.env`: `Ctrl + C` then `npm run dev`

In Vite, environment variables must start with `VITE_` to be accessible in your code:
```js
const KEY = import.meta.env.VITE_WEATHER_API_KEY;
```

---

## Step 2 — Build the Custom Hook `useWeather`

The hook handles all fetching logic so `App.jsx` stays clean.

```js
// src/hooks/useWeather.js
import { useState, useEffect } from 'react';

const API_KEY = import.meta.env.VITE_WEATHER_API_KEY;
const BASE_URL = 'https://api.openweathermap.org/data/2.5/weather';

function useWeather(city) {
  const [weather, setWeather]   = useState(null);
  const [loading, setLoading]   = useState(false);
  const [error,   setError]     = useState(null);

  useEffect(() => {
    // Don't fetch if there's no city
    if (!city) return;

    const controller = new AbortController();

    async function fetchWeather() {
      setLoading(true);
      setError(null);

      try {
        const url = `${BASE_URL}?q=${city}&units=metric&appid=${API_KEY}`;
        const response = await fetch(url, { signal: controller.signal });

        if (!response.ok) {
          // 404 means city not found
          if (response.status === 404) throw new Error('City not found 🏙️');
          throw new Error('Something went wrong. Please try again.');
        }

        const data = await response.json();
        setWeather(data);
      } catch (err) {
        // AbortError means we cancelled — not a real error
        if (err.name !== 'AbortError') {
          setError(err.message);
          setWeather(null);
        }
      } finally {
        setLoading(false);
      }
    }

    fetchWeather();

    // Cleanup: cancel the request if city changes before it finishes
    return () => controller.abort();
  }, [city]); // re-run whenever city changes

  return { weather, loading, error };
}

export default useWeather;
```

---

## Step 3 — Build `App.jsx`

`App` owns the searched city state and uses the custom hook.

```jsx
// src/App.jsx
import { useState, useEffect } from 'react';
import useWeather       from './hooks/useWeather';
import SearchBar        from './components/SearchBar';
import WeatherCard      from './components/WeatherCard';
import LoadingSpinner   from './components/LoadingSpinner';
import './App.css';

function App() {
  // Load last searched city from localStorage (empty string = nothing searched yet)
  const [city,        setCity]       = useState(() =>
    localStorage.getItem('lastCity') || ''
  );
  const [searchInput, setSearchInput] = useState('');

  const { weather, loading, error } = useWeather(city);

  // Save the city to localStorage whenever it changes
  useEffect(() => {
    if (city) localStorage.setItem('lastCity', city);
  }, [city]);

  function handleSearch() {
    const trimmed = searchInput.trim();
    if (trimmed) setCity(trimmed);
  }

  return (
    <div className="app">
      <h1>🌤️ Weather App</h1>

      <SearchBar
        value={searchInput}
        onChange={setSearchInput}
        onSearch={handleSearch}
      />

      {loading && <LoadingSpinner />}

      {error && (
        <div className="error-card">
          <p>❌ {error}</p>
        </div>
      )}

      {weather && !loading && !error && (
        <WeatherCard weather={weather} />
      )}

      {!city && !loading && (
        <p className="hint">Search for a city to see the weather 🌍</p>
      )}
    </div>
  );
}

export default App;
```

---

## Step 4 — Build `SearchBar.jsx`

```jsx
// src/components/SearchBar.jsx
function SearchBar({ value, onChange, onSearch }) {

  function handleKeyDown(e) {
    if (e.key === 'Enter') onSearch();
  }

  return (
    <div className="search-bar">
      <input
        type="text"
        placeholder="Enter city name..."
        value={value}
        onChange={e => onChange(e.target.value)}
        onKeyDown={handleKeyDown}
      />
      <button onClick={onSearch}>Search 🔍</button>
    </div>
  );
}

export default SearchBar;
```

---

## Step 5 — Build `WeatherCard.jsx`

```jsx
// src/components/WeatherCard.jsx
import WeatherDetails from './WeatherDetails';

function WeatherCard({ weather }) {
  // Extract the data we need from the API response
  const {
    name,
    sys: { country },
    main: { temp, feels_like, humidity },
    weather: [{ description, icon }],
    wind: { speed },
    visibility,
  } = weather;

  const iconUrl = `https://openweathermap.org/img/wn/${icon}@2x.png`;

  return (
    <div className="weather-card">
      <div className="weather-location">
        <h2>📍 {name}, {country}</h2>
      </div>

      <div className="weather-main">
        <img src={iconUrl} alt={description} className="weather-icon" />
        <div>
          <p className="temperature">{Math.round(temp)}°C</p>
          <p className="description">{description}</p>
        </div>
      </div>

      <WeatherDetails
        humidity={humidity}
        windSpeed={speed}
        visibility={visibility}
        feelsLike={feels_like}
      />
    </div>
  );
}

export default WeatherCard;
```

---

## Step 6 — Build `WeatherDetails.jsx`

```jsx
// src/components/WeatherDetails.jsx
function WeatherDetails({ humidity, windSpeed, visibility, feelsLike }) {
  const details = [
    { icon: '💧', label: 'Humidity',    value: `${humidity}%` },
    { icon: '🌬️', label: 'Wind',        value: `${Math.round(windSpeed * 3.6)} km/h` },
    { icon: '👁️', label: 'Visibility',  value: `${(visibility / 1000).toFixed(1)} km` },
    { icon: '🌡️', label: 'Feels like',  value: `${Math.round(feelsLike)}°C` },
  ];

  return (
    <div className="weather-details">
      {details.map(d => (
        <div key={d.label} className="detail-item">
          <span className="detail-icon">{d.icon}</span>
          <div>
            <p className="detail-label">{d.label}</p>
            <p className="detail-value">{d.value}</p>
          </div>
        </div>
      ))}
    </div>
  );
}

export default WeatherDetails;
```

---

## Step 7 — Build `LoadingSpinner.jsx`

```jsx
// src/components/LoadingSpinner.jsx
function LoadingSpinner() {
  return (
    <div className="spinner-container">
      <div className="spinner"></div>
      <p>Fetching weather...</p>
    </div>
  );
}

export default LoadingSpinner;
```

---

## Step 8 — Add Styles

```css
/* src/App.css */
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #1e3a5f, #2d6a9f);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 40px 16px;
}

.app {
  width: 100%;
  max-width: 480px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

h1 {
  color: white;
  font-size: 2rem;
  text-align: center;
  letter-spacing: 1px;
}

/* Search */
.search-bar {
  display: flex;
  gap: 8px;
}
.search-bar input {
  flex: 1;
  padding: 12px 16px;
  border: none;
  border-radius: 10px;
  font-size: 15px;
  outline: none;
  background: rgba(255,255,255,0.15);
  color: white;
  backdrop-filter: blur(4px);
}
.search-bar input::placeholder { color: rgba(255,255,255,0.6); }
.search-bar button {
  padding: 12px 20px;
  background: #f6ad55;
  border: none;
  border-radius: 10px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  color: #1a1a2e;
  transition: background 0.2s;
}
.search-bar button:hover { background: #ed8936; }

/* Weather Card */
.weather-card {
  background: rgba(255,255,255,0.15);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 28px;
  color: white;
  border: 1px solid rgba(255,255,255,0.2);
}
.weather-location h2 {
  font-size: 1.2rem;
  margin-bottom: 16px;
  opacity: 0.9;
}
.weather-main {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}
.weather-icon { width: 80px; height: 80px; }
.temperature { font-size: 3rem; font-weight: 700; line-height: 1; }
.description { font-size: 1rem; opacity: 0.8; text-transform: capitalize; margin-top: 4px; }

/* Details */
.weather-details {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  border-top: 1px solid rgba(255,255,255,0.2);
  padding-top: 16px;
}
.detail-item {
  display: flex;
  align-items: center;
  gap: 10px;
  background: rgba(255,255,255,0.1);
  border-radius: 10px;
  padding: 10px 12px;
}
.detail-icon { font-size: 1.3rem; }
.detail-label { font-size: 11px; opacity: 0.7; }
.detail-value { font-size: 14px; font-weight: 600; }

/* Error */
.error-card {
  background: rgba(229,62,62,0.3);
  border: 1px solid rgba(229,62,62,0.5);
  border-radius: 10px;
  padding: 16px;
  color: white;
  text-align: center;
}

/* Spinner */
.spinner-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  color: white;
  padding: 20px;
}
.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid rgba(255,255,255,0.3);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

.hint { color: rgba(255,255,255,0.6); text-align: center; }
```

---

## Step 9 — Test Your App

```bash
npm run dev
```

Test each scenario:

- [ ] Type `Mumbai` and press Enter → shows weather data
- [ ] Type `London` and click Search → shows London weather
- [ ] Type `xyzabc123` and search → shows "City not found" error
- [ ] Refresh the page → last searched city reloads automatically
- [ ] While loading → spinner shows briefly

✅ All five work? Weather app complete!

---

## 🏆 Bonus Challenges

| Challenge | Hint |
|-----------|------|
| 🕐 Recent searches | Store last 5 cities in an array in localStorage |
| 📅 5-day forecast | Use the `/forecast` endpoint from the same API |
| 🌡️ °C / °F toggle | Add `units` state, switch between `metric` and `imperial` |
| 🎨 Dynamic background | Change the gradient based on the weather condition code |
| 📍 Current location | Use `navigator.geolocation` to get the user's coordinates |

---

> ⬅️ Previous: [Overview](./01-overview.md) | ➡️ Next: [Concepts →](./03-concepts.md)
