# 📝 Forms

> React forms use **controlled components** — the form's state lives in React, not in the DOM.

---

## 🎮 Controlled vs Uncontrolled

| | Controlled | Uncontrolled |
|--|-----------|-------------|
| Data stored in | React state | DOM (ref) |
| Access value via | state variable | `ref.current.value` |
| Validation | Easy — inline | Complex |
| Recommended? | ✅ Yes | Use sparingly |

---

## 🏗️ Basic Controlled Form

```jsx
import { useState } from 'react';

function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  function handleSubmit(e) {
    e.preventDefault();
    console.log({ email, password });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Password"
      />
      <button type="submit">Login</button>
    </form>
  );
}
```

> The input's `value` is always driven by React state. This is what makes it "controlled."

---

## 🔧 Single Handler for Multiple Fields

```jsx
function RegistrationForm() {
  const [form, setForm] = useState({
    name: '',
    email: '',
    password: '',
  });

  function handleChange(e) {
    const { name, value } = e.target;
    setForm(prev => ({ ...prev, [name]: value }));
  }

  function handleSubmit(e) {
    e.preventDefault();
    console.log(form);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name"     value={form.name}     onChange={handleChange} />
      <input name="email"    value={form.email}    onChange={handleChange} />
      <input name="password" value={form.password} onChange={handleChange} />
      <button type="submit">Register</button>
    </form>
  );
}
```

---

## ☑️ Checkboxes

```jsx
const [agreed, setAgreed] = useState(false);

<input
  type="checkbox"
  checked={agreed}
  onChange={(e) => setAgreed(e.target.checked)} // .checked, not .value
/>
```

---

## 🔘 Radio Buttons

```jsx
const [plan, setPlan] = useState('free');

<>
  <input type="radio" value="free"  checked={plan === 'free'}  onChange={(e) => setPlan(e.target.value)} /> Free
  <input type="radio" value="pro"   checked={plan === 'pro'}   onChange={(e) => setPlan(e.target.value)} /> Pro
  <input type="radio" value="team"  checked={plan === 'team'}  onChange={(e) => setPlan(e.target.value)} /> Team
</>
```

---

## 📂 Select Dropdown

```jsx
const [country, setCountry] = useState('IN');

<select value={country} onChange={(e) => setCountry(e.target.value)}>
  <option value="IN">India 🇮🇳</option>
  <option value="US">United States 🇺🇸</option>
  <option value="UK">United Kingdom 🇬🇧</option>
</select>
```

---

## ✍️ Textarea

```jsx
const [bio, setBio] = useState('');

// In React, textarea uses value prop (unlike HTML)
<textarea
  value={bio}
  onChange={(e) => setBio(e.target.value)}
  rows={4}
/>
```

---

## ✅ Form Validation

```jsx
function ContactForm() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  function handleSubmit(e) {
    e.preventDefault();
    if (!email.includes('@')) {
      setError('Please enter a valid email');
      return;
    }
    setError('');
    // proceed with submission
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        className={error ? 'invalid' : ''}
      />
      {error && <p className="error">{error}</p>}
      <button type="submit">Send</button>
    </form>
  );
}
```

---

## 🔌 Uncontrolled Input with `useRef`

```jsx
import { useRef } from 'react';

function SearchForm() {
  const inputRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(inputRef.current.value); // read on demand
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} type="text" />
      <button type="submit">Search</button>
    </form>
  );
}
```

---

## ✅ Summary

- Controlled inputs: bind `value` to state, `onChange` updates state
- Use `e.target.checked` for checkboxes, `e.target.value` for the rest
- Use `name` attribute + a shared handler to manage multiple fields
- Always call `e.preventDefault()` in `onSubmit`

---

> ⬅️ Previous: [Lists & Keys](./06-lists-and-keys.md) | ➡️ Next: [useState Hook →](../03-Hooks/01-useState.md)
