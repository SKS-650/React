# 🧪 Jest Basics

> Jest is a JavaScript testing framework with a built-in assertion library, mocking system, and test runner.

---

## 📦 Setup (Vite + Jest)

```bash
npm install -D jest @babel/preset-env babel-jest jest-environment-jsdom
```

Or use **Vitest** (Vite-native, zero config) — see [Vitest →](./03-vitest.md)

---

## 🏗️ Test Structure

```js
// utils/math.test.js
describe('add function', () => {
  test('adds two numbers', () => {
    expect(add(2, 3)).toBe(5);
  });

  test('handles negatives', () => {
    expect(add(-1, 1)).toBe(0);
  });
});
```

---

## ✅ Common Matchers

```js
// Equality
expect(value).toBe(5);              // strict equality (===)
expect(obj).toEqual({ a: 1 });      // deep equality

// Truthiness
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();

// Numbers
expect(n).toBeGreaterThan(3);
expect(n).toBeLessThanOrEqual(10);
expect(0.1 + 0.2).toBeCloseTo(0.3);

// Strings
expect(str).toContain('hello');
expect(str).toMatch(/regex/);

// Arrays
expect(arr).toHaveLength(3);
expect(arr).toContain('item');

// Functions (errors)
expect(() => fn()).toThrow();
expect(() => fn()).toThrow('error message');
```

---

## 🎭 Mocking

```js
// Mock a function
const mockFn = jest.fn();
mockFn(1, 2);
expect(mockFn).toHaveBeenCalledWith(1, 2);
expect(mockFn).toHaveBeenCalledTimes(1);

// Mock return value
const mockFetch = jest.fn().mockResolvedValue({ data: 'test' });

// Mock a module
jest.mock('./api', () => ({
  fetchUser: jest.fn().mockResolvedValue({ name: 'Shyam' }),
}));
```

---

## ⏱️ Async Tests

```js
// Using async/await
test('fetches user', async () => {
  const user = await fetchUser(1);
  expect(user.name).toBe('Shyam');
});

// Using promises
test('fetches user', () => {
  return fetchUser(1).then(user => {
    expect(user.name).toBe('Shyam');
  });
});
```

---

## 🔄 Setup & Teardown

```js
beforeAll(() => { /* runs once before all tests */ });
afterAll(() => { /* runs once after all tests */ });
beforeEach(() => { /* runs before each test */ });
afterEach(() => { /* runs after each test */ });
```

---

## ✅ Summary

- Write tests in `*.test.js` or `*.spec.js` files
- `describe` groups tests, `test`/`it` defines individual tests
- `expect(value).matcher()` makes assertions
- Use `jest.fn()` to mock functions and modules

---

> ➡️ Next: [React Testing Library →](./02-react-testing-library.md)
