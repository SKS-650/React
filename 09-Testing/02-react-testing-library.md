# 🧪 React Testing Library

> RTL tests your components the way users interact with them — through the DOM, not implementation details.

---

## 📦 Install

```bash
npm install -D @testing-library/react @testing-library/user-event @testing-library/jest-dom
```

---

## 🏗️ Basic Component Test

```jsx
// components/Greeting.test.jsx
import { render, screen } from '@testing-library/react';
import Greeting from './Greeting';

test('renders greeting with name', () => {
  render(<Greeting name="Shyam" />);

  const heading = screen.getByText('Hello, Shyam!');
  expect(heading).toBeInTheDocument();
});
```

---

## 🔍 Queries — Finding Elements

```js
// By text content
screen.getByText('Submit')
screen.getByText(/hello/i)         // regex (case-insensitive)

// By role (most accessible, recommended)
screen.getByRole('button', { name: 'Submit' })
screen.getByRole('heading', { name: 'Dashboard' })
screen.getByRole('textbox', { name: 'Email' })

// By label (for inputs)
screen.getByLabelText('Email')

// By placeholder
screen.getByPlaceholderText('Enter email')

// By test ID (last resort)
screen.getByTestId('submit-btn')

// When element might not exist — use queryBy
screen.queryByText('Error')   // returns null if not found
screen.queryByRole('alert')

// For async content — use findBy (returns promise)
await screen.findByText('Loaded!')
```

---

## 🖱️ User Interactions

```jsx
import userEvent from '@testing-library/user-event';

test('submits form', async () => {
  const user = userEvent.setup();
  const handleSubmit = jest.fn();

  render(<LoginForm onSubmit={handleSubmit} />);

  await user.type(screen.getByLabelText('Email'), 'test@example.com');
  await user.type(screen.getByLabelText('Password'), 'password123');
  await user.click(screen.getByRole('button', { name: 'Login' }));

  expect(handleSubmit).toHaveBeenCalledWith({
    email: 'test@example.com',
    password: 'password123',
  });
});
```

---

## ⏳ Async Testing

```jsx
test('shows data after fetch', async () => {
  // Mock the fetch
  global.fetch = jest.fn().mockResolvedValue({
    ok: true,
    json: () => Promise.resolve([{ id: 1, name: 'Item 1' }]),
  });

  render(<ItemList />);

  // Wait for async content
  expect(screen.getByText('Loading...')).toBeInTheDocument();

  const item = await screen.findByText('Item 1');
  expect(item).toBeInTheDocument();
});
```

---

## 🎨 Custom Render (with Providers)

```jsx
// test-utils.jsx
import { render } from '@testing-library/react';
import { BrowserRouter } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';

function AllProviders({ children }) {
  return (
    <BrowserRouter>
      <AuthProvider>
        {children}
      </AuthProvider>
    </BrowserRouter>
  );
}

function customRender(ui, options) {
  return render(ui, { wrapper: AllProviders, ...options });
}

export * from '@testing-library/react';
export { customRender as render };
```

```jsx
// Use in tests
import { render, screen } from '../test-utils';

test('shows user info', () => {
  render(<Dashboard />);  // automatically wrapped in providers
});
```

---

## 📏 What to Test (and Not)

✅ **Test:**
- What the user sees and can interact with
- Behavior: form submission, navigation, error states
- Accessibility (roles, labels)

❌ **Don't test:**
- Internal state variables
- Component implementation details
- Private functions

---

## ✅ Summary

- RTL renders components and queries them like a user
- Prefer `getByRole` queries (most accessible and reliable)
- Use `userEvent` for realistic interactions
- Create a custom render wrapper for apps with providers

---

> ⬅️ Previous: [Jest Basics](./01-jest-basics.md) | ➡️ Next: [Vitest →](./03-vitest.md)
