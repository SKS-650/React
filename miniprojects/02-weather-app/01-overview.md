# 🌤️ Project 2 — Weather App

> Build a live weather dashboard that fetches real data from an API and displays current conditions for any city in the world.

---

## 🎯 What You Will Build

```
┌─────────────────────────────────────────────┐
│              🌤️  Weather App                │
├─────────────────────────────────────────────┤
│                                             │
│   ┌───────────────────────────┐  [Search]  │
│   │  Enter city name...       │            │
│   └───────────────────────────┘            │
│                                             │
│   ┌─────────────────────────────────────┐  │
│   │  📍 Mumbai, IN                      │  │
│   │                                     │  │
│   │         🌤️                          │  │
│   │       32°C                          │  │
│   │   Partly Cloudy                     │  │
│   │                                     │  │
│   │  💧 Humidity: 78%                   │  │
│   │  🌬️  Wind: 14 km/h                  │  │
│   │  👁️  Visibility: 6 km               │  │
│   │  🌡️  Feels like: 36°C               │  │
│   └─────────────────────────────────────┘  │
│                                             │
└─────────────────────────────────────────────┘
```

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔍 City search | Type any city name and fetch live weather |
| ⌨️ Enter key support | Press Enter to search |
| 🌡️ Temperature | Shows °C with feels-like temperature |
| 🌤️ Condition icon | Weather icon from the API |
| 💧 Details panel | Humidity, wind speed, visibility |
| ⏳ Loading state | Spinner while fetching data |
| ❌ Error state | Clear message when city not found |
| 🕐 Last searched | Remembers your last city on page reload |

---

## 🧠 React Concepts This Project Teaches

| Concept | Where You Use It |
|---------|-----------------|
| `useEffect` | Trigger the API call when the city changes |
| `useState` | Store city, weather data, loading, error |
| `fetch` + `async/await` | Call the OpenWeatherMap API |
| Conditional rendering | Show spinner / error / data depending on state |
| `useEffect` cleanup | Cancel stale requests with AbortController |
| Environment variables | Store the API key safely in `.env` |
| `localStorage` | Remember the last searched city |

---

## 🗂️ Final File Structure

```
weather-app/
└── src/
    ├── App.jsx                      ← Root: state + fetch logic
    ├── components/
    │   ├── SearchBar.jsx            ← City input + Search button
    │   ├── WeatherCard.jsx          ← Main weather display
    │   ├── WeatherDetails.jsx       ← Humidity, wind, visibility
    │   └── LoadingSpinner.jsx       ← Animated loading indicator
    ├── hooks/
    │   └── useWeather.js            ← Custom hook: all fetch logic
    ├── App.css
    └── main.jsx
```

---

## 🔑 API Setup (Free)

This project uses the **OpenWeatherMap** API. The free tier is more than enough.

1. Go to **https://openweathermap.org/api**
2. Click **Sign Up** (free)
3. After confirming your email, go to **API Keys**
4. Copy your key

Then create a `.env` file in the project root:
```
VITE_WEATHER_API_KEY=your_key_here
```

> ⚠️ Never commit your `.env` file to Git. The `.gitignore` Vite creates already excludes it.

---

## 📦 Dependencies

**None external.** Uses only React + the browser's built-in `fetch`.

```bash
npm create vite@latest weather-app -- --template react
cd weather-app
npm install
npm run dev
```

---

## 🏁 End Result

By the end you will understand:
- How to fetch data from a real API in React
- How `useEffect` with dependencies controls when fetching happens
- How to handle the three states every async operation has: loading / success / error
- How to build a custom hook to keep components clean

---

## 📚 Files in This Project

| File | What it covers |
|------|---------------|
| 📄 [01-overview.md](./01-overview.md) | This file |
| 📄 [02-step-by-step.md](./02-step-by-step.md) | Full code, built piece by piece |
| 📄 [03-concepts.md](./03-concepts.md) | Async React patterns explained deeply |

---

> ➡️ Ready to build? [Start the step-by-step guide →](./02-step-by-step.md)
