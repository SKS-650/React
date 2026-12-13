# ⚡ Vitest

> Vitest is a Vite-native test framework — blazing fast, with the same config as your Vite project and Jest-compatible API.

---

## 📦 Install

```bash
npm install -D vitest @testing-library/react @testing-library/user-event @testing-library/jest-dom jsdom
```

---

## ⚙️ Configure

```js
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: './src/test-setup.js',
  },
});
```

```js
// src/test-setup.js
import '@testing-library/jest-dom';
```

```json
// package.json
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "coverage": "vitest run --coverage"
  }
}
```

---

## 🏗️ Writing Tests (Jest-compatible)

```jsx
// components/Counter.test.jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import Counter from './Counter';

describe('Counter', () => {
  test('starts at zero', () => {
    render(<Counter />);
    expect(screen.getByText('Count: 0')).toBeInTheDocument();
  });

  test('increments on click', async () => {
    const user = userEvent.setup();
    render(<Counter />);

    await user.click(screen.getByRole('button', { name: '+' }));

    expect(screen.getByText('Count: 1')).toBeInTheDocument();
  });
});
```

---

## 🆚 Vitest vs Jest

| | Vitest | Jest |
|--|--------|------|
| Speed | ⚡ Faster (native ESM) | 🐢 Slower |
| Config | Shared with Vite | Separate config |
| API compatibility | ✅ Jest-compatible | — |
| Watch mode | ✅ Smart re-runs | ✅ |
| Snapshot testing | ✅ | ✅ |
| Coverage | ✅ c8/istanbul | ✅ |

---

## 🎯 Useful Features

```js
// Skip a test
test.skip('not ready yet', () => { ... });

// Only run this test
test.only('focus on this', () => { ... });

// Snapshot testing
test('matches snapshot', () => {
  const { container } = render(<Button label="Click" />);
  expect(container).toMatchSnapshot();
});
```

---

## ✅ Summary

- Vitest is the recommended testing setup for Vite projects
- API is identical to Jest — no learning curve
- Configure in `vite.config.js`, no separate config file
- Use `vitest --ui` for a beautiful browser test interface

---

> ⬅️ Previous: [React Testing Library](./02-react-testing-library.md) | ➡️ Next: [Advanced →](../10-Advanced/01-error-boundaries.md)
