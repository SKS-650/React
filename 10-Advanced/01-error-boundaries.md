# 🛡️ Error Boundaries

> Error boundaries catch JavaScript errors in their child component tree, preventing the whole app from crashing — and showing a fallback UI instead.

---

## ⚠️ The Problem

Without error boundaries, a single component error crashes the entire React tree and shows a blank white page.

---

## 🏗️ Class-Based Error Boundary (required by React)

```jsx
import { Component } from 'react';

class ErrorBoundary extends Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, info) {
    // Log to error monitoring (Sentry, etc.)
    console.error('Error caught:', error, info.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="error-page">
          <h2>⚠️ Something went wrong</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false })}>
            Try Again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

---

## 🔌 Usage

```jsx
// Wrap sections of your app
function App() {
  return (
    <ErrorBoundary fallback={<p>Dashboard failed to load.</p>}>
      <Dashboard />
    </ErrorBoundary>
  );
}

// Multiple boundaries for granular recovery
<ErrorBoundary>
  <Sidebar />
</ErrorBoundary>

<ErrorBoundary>
  <MainContent />
</ErrorBoundary>
```

---

## 📦 react-error-boundary (library)

For a functional approach:

```bash
npm install react-error-boundary
```

```jsx
import { ErrorBoundary } from 'react-error-boundary';

function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div>
      <p>Error: {error.message}</p>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

<ErrorBoundary
  FallbackComponent={ErrorFallback}
  onReset={() => { /* reset app state */ }}
>
  <ComponentThatMightCrash />
</ErrorBoundary>
```

---

## ⚠️ What Error Boundaries DON'T Catch

| Scenario | Caught? |
|----------|---------|
| Render errors | ✅ Yes |
| Event handler errors | ❌ Use try/catch |
| Async errors | ❌ Use try/catch |
| Server-side errors | ❌ |

---

## ✅ Summary

- Error boundaries are class components with `getDerivedStateFromError`
- Wrap critical sections of the UI in error boundaries
- Use `react-error-boundary` package for a cleaner API
- Always have at least one root-level error boundary

---

> ➡️ Next: [Suspense →](./02-suspense.md)
