# 🚀 Installation & Setup Guide

> **Complete beginner?** This is your starting point.
> Follow every step in order and you will have React running on your computer in under 10 minutes.

---

## 📋 What You Will Install

| Tool | Why You Need It |
|------|----------------|
| 🟢 **Node.js** | Runs JavaScript outside the browser. React needs it to work. |
| 📦 **npm** | Comes with Node.js. Downloads and manages packages (like React). |
| 🖊️ **VS Code** | The code editor you will write React in. |
| ⚡ **Vite** | Creates a ready-to-go React project instantly. |
| 🔌 **React DevTools** | Browser extension to inspect your React app. |

---

## 📑 Table of Contents

1. [Install Node.js](#step-1--install-nodejs)
2. [Check the Installation](#step-2--check-the-installation)
3. [Install VS Code](#step-3--install-vs-code)
4. [Install VS Code Extensions](#step-4--install-vs-code-extensions)
5. [Create Your First React App](#step-5--create-your-first-react-app)
6. [Understand the Project Files](#step-6--understand-the-project-files)
7. [Run the App](#step-7--run-the-app)
8. [Install React DevTools](#step-8--install-react-devtools)
9. [Make Your First Change](#step-9--make-your-first-change)
10. [Common Errors & Fixes](#step-10--common-errors--fixes)

---

## Step 1 — Install Node.js

Node.js is the engine React runs on. You **must** install this first.

### 👇 Download

Go to: **https://nodejs.org**

You will see two buttons:

```
┌────────────────────┐    ┌────────────────────┐
│   20.x.x LTS       │    │   22.x.x Current   │
│  (Recommended)  ✅  │    │   (Latest)         │
└────────────────────┘    └────────────────────┘
```

> ✅ Click **LTS (Long Term Support)** — it is the stable version. Do not pick "Current".

### 👇 Install

1. Open the downloaded `.msi` file (Windows)
2. Click **Next** on every screen — the defaults are fine
3. ✅ Make sure **"Add to PATH"** is checked (it is by default)
4. Click **Install**
5. Click **Finish**

---

## Step 2 — Check the Installation

After installing Node.js, verify it worked.

### Open a Terminal

- Press `Windows + R`, type `cmd`, press Enter
- Or open **PowerShell**: search "PowerShell" in the Start menu

### Run these two commands

```bash
node --version
```
You should see something like:
```
v20.11.0
```

```bash
npm --version
```
You should see something like:
```
10.2.4
```

> ✅ If you see version numbers — Node.js is installed correctly.
> ❌ If you see `'node' is not recognized` — restart your computer and try again.

---

## Step 3 — Install VS Code

VS Code is the code editor you will use to write React.

### 👇 Download

Go to: **https://code.visualstudio.com**

Click the big blue **Download for Windows** button.

### 👇 Install

1. Open the downloaded `.exe` file
2. Accept the agreement
3. ✅ Check **"Add to PATH"**
4. ✅ Check **"Open with Code"** (optional but useful)
5. Click **Install** → **Finish**

---

## Step 4 — Install VS Code Extensions

Extensions make writing React much easier. Install these 3 essential ones.

### How to install an extension

1. Open VS Code
2. Click the **Extensions icon** on the left sidebar (looks like 4 squares 🔲)
3. Search the name in the search box
4. Click **Install**

### Extensions to install

#### 1️⃣ ES7+ React/Redux/React-Native snippets
> **Search:** `ES7+ React`
> **Author:** dsznajder
> **What it does:** Lets you type `rfce` and press Tab to instantly create a component. Big time-saver.

#### 2️⃣ Prettier — Code formatter
> **Search:** `Prettier`
> **Author:** Prettier
> **What it does:** Auto-formats your code when you save. Keeps everything clean.

#### 3️⃣ ESLint
> **Search:** `ESLint`
> **Author:** Microsoft
> **What it does:** Underlines mistakes in your code before you even run it.

### Enable Prettier auto-format on save

1. Press `Ctrl + Shift + P`
2. Type `Open User Settings JSON` and press Enter
3. Add these lines inside the `{ }`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

> ✅ Now every time you save a file (`Ctrl + S`), Prettier formats it automatically.

---

## Step 5 — Create Your First React App

You will use **Vite** to create the project. Vite is a tool that sets everything up for you.

### Open a terminal inside VS Code

1. Open VS Code
2. Press `` Ctrl + ` `` (backtick key — below Escape)
3. A terminal opens at the bottom

### Navigate to where you want your project

```bash
# Example: go to your D drive
cd D:\

# Or go to Documents
cd C:\Users\YourName\Documents
```

### Run this command to create the React app

```bash
npm create vite@latest my-first-react-app -- --template react
```

You will see output like this:

```
✔ Project name: my-first-react-app
✔ Select a framework: React
✔ Select a variant: JavaScript

Scaffolding project in ./my-first-react-app...
Done.
```

> 💡 `my-first-react-app` is the name of your project folder. You can name it anything — no spaces allowed.

### Move into the project folder

```bash
cd my-first-react-app
```

### Install the dependencies

```bash
npm install
```

This downloads all the packages React needs. You will see a progress bar. It takes 30–60 seconds.

```
added 287 packages in 45s
```

> ✅ When it says "added X packages" — you are done.

---

## Step 6 — Understand the Project Files

Open the project in VS Code:

```bash
code .
```

(The dot means "open the current folder")

You will see this file structure on the left:

```
my-first-react-app/
│
├── 📁 public/
│   └── vite.svg               ← the Vite logo (you can ignore this)
│
├── 📁 src/
│   ├── 📄 App.jsx              ← 🌟 YOUR MAIN COMPONENT — start here
│   ├── 📄 App.css              ← styles for App.jsx
│   ├── 📄 main.jsx             ← entry point (don't touch yet)
│   └── 📄 index.css            ← global styles
│
├── 📄 index.html               ← the single HTML page
├── 📄 package.json             ← project info and dependencies
├── 📄 vite.config.js           ← Vite configuration
└── 📄 .gitignore               ← tells Git what to ignore
```

### The 3 files you care about most

#### `index.html` — The HTML shell
```html
<body>
  <div id="root"></div>   ← React puts everything inside this div
</body>
```
You will almost never edit this file.

#### `src/main.jsx` — The entry point
```jsx
ReactDOM.createRoot(document.getElementById('root')).render(
  <App />
);
```
This finds the `<div id="root">` in `index.html` and puts your `App` component inside it.
You will almost never edit this file either.

#### `src/App.jsx` — Your app starts here ⭐
```jsx
function App() {
  return (
    <div>
      <h1>Hello World</h1>
    </div>
  );
}

export default App;
```
**This is where you spend 99% of your time.** Everything you build goes here (or in components you create and import here).

---

## Step 7 — Run the App

In the VS Code terminal, run:

```bash
npm run dev
```

You will see:

```
  VITE v5.x.x  ready in 300 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

### Open the app in your browser

Go to: **http://localhost:5173**

You should see the default Vite + React welcome page with spinning logos. 🎉

> ✅ **Your React app is running!**

### Stopping the server

Press `Ctrl + C` in the terminal to stop it.

---

## Step 8 — Install React DevTools

React DevTools is a browser extension that lets you inspect your running React app.

### For Chrome / Edge
1. Go to: **https://chrome.google.com/webstore/detail/react-developer-tools**
2. Click **Add to Chrome**
3. Click **Add extension**

### For Firefox
1. Go to: **https://addons.mozilla.org/en-US/firefox/addon/react-devtools/**
2. Click **Add to Firefox**

### How to use it

1. Open your React app at `http://localhost:5173`
2. Press `F12` to open Developer Tools
3. You will see two new tabs: **⚛️ Components** and **⚛️ Profiler**

```
DevTools tabs:
[ Elements ] [ Console ] [ Network ] [ ⚛️ Components ] [ ⚛️ Profiler ]
```

- **Components tab** → see your component tree, click any component to see its props and state
- **Profiler tab** → measure performance

---

## Step 9 — Make Your First Change

Let's edit the app so you can see how React works live.

### Open `src/App.jsx`

Delete everything inside and replace it with this:

```jsx
import { useState } from 'react';

function App() {
  const [count, setCount] = useState(0);

  return (
    <div style={{ textAlign: 'center', padding: '50px' }}>
      <h1>⚛️ My First React App</h1>
      <p>You clicked the button {count} times</p>
      <button
        onClick={() => setCount(count + 1)}
        style={{ padding: '10px 20px', fontSize: '16px', cursor: 'pointer' }}
      >
        Click me! 🎉
      </button>
    </div>
  );
}

export default App;
```

### Save the file — `Ctrl + S`

The browser **updates automatically** — no need to refresh. This is called **Hot Module Replacement (HMR)**.

You should now see your counter app in the browser. Click the button — the number goes up! 🎉

> 🧠 This is React in a nutshell:
> - `useState(0)` creates a number that React tracks
> - `setCount(count + 1)` updates that number
> - React automatically re-renders the page with the new number

---

## Step 10 — Common Errors & Fixes

### ❌ `'node' is not recognized as an internal or external command`
**Fix:** Restart your computer after installing Node.js. The PATH needs to refresh.

---

### ❌ `npm create vite@latest` hangs or times out
**Fix:** Try with a different registry or check your internet connection:
```bash
npm create vite@latest my-app -- --template react --registry https://registry.npmjs.org
```

---

### ❌ Port 5173 already in use
```
Error: listen EADDRINUSE: address already in use :::5173
```
**Fix:** Either close the other terminal running React, or run on a different port:
```bash
npm run dev -- --port 3000
```

---

### ❌ `Module not found` error
```
Cannot find module './components/Button'
```
**Fix:** Check the file path and name. JavaScript file paths are **case-sensitive** on Mac/Linux.

---

### ❌ Blank white page in browser
**Fix:** Open the browser console (`F12` → Console tab). There will be a red error message telling you exactly what went wrong.

---

### ❌ Changes not showing in browser
**Fix:** Make sure the dev server is running (`npm run dev`). If it is, try a hard refresh: `Ctrl + Shift + R`.

---

## 📋 Setup Checklist

Before moving on to learning React, confirm you have everything:

```
✅ Node.js installed  (node --version shows a number)
✅ npm installed      (npm --version shows a number)
✅ VS Code installed
✅ 3 VS Code extensions installed (Snippets, Prettier, ESLint)
✅ Prettier auto-format on save configured
✅ React app created  (npm create vite@latest ...)
✅ App running        (npm run dev → http://localhost:5173)
✅ React DevTools installed in browser
✅ Made a change to App.jsx and saw it update live
```

If all 8 boxes are checked — you are ready to learn React! 🚀

---

## 🗺️ What's Next?

Now that your environment is set up, start learning:

```
👉 Start here → ../01-Foundations/01-what-is-react.md
```

Suggested path:
```
00-Installation-and-Setup   ← You are here ✅
      ↓
01-Foundations              ← What React is, JSX, how it works
      ↓
02-Core-Concepts            ← Components, props, state, events
      ↓
03-Hooks                    ← useState, useEffect and more
      ↓
  ... and so on
```

---

## 🔧 Quick Command Reference

```bash
# Create a new React app
npm create vite@latest app-name -- --template react

# Go into the project
cd app-name

# Install dependencies (do this once after creating)
npm install

# Start the development server
npm run dev

# Stop the server
Ctrl + C

# Build for production
npm run build

# Install a package (example: React Router)
npm install react-router-dom

# Install a dev-only package (example: Vitest)
npm install -D vitest
```

---

> ➡️ Next: [What is React? →](../01-Foundations/01-what-is-react.md)
