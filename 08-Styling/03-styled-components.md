# 💅 Styled Components

> Write actual CSS inside JavaScript using tagged template literals — styles are colocated with components.

---

## 📦 Install

```bash
npm install styled-components
```

---

## 🏗️ Basic Usage

```jsx
import styled from 'styled-components';

const Button = styled.button`
  padding: 8px 16px;
  background-color: #0070f3;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;

  &:hover {
    background-color: #0051a2;
  }
`;

// Use it like any component
function App() {
  return <Button>Click Me</Button>;
}
```

---

## 🎨 Dynamic Styles via Props

```jsx
const Button = styled.button`
  padding: 8px 16px;
  background-color: ${props => props.$variant === 'danger' ? '#e53e3e' : '#0070f3'};
  color: white;
  opacity: ${props => props.disabled ? 0.5 : 1};
`;

<Button $variant="danger">Delete</Button>
<Button disabled>Disabled</Button>
```

> Use the `$` prefix for transient props (props consumed by styled-components, not passed to DOM).

---

## 🔗 Extending Styles

```jsx
const BaseButton = styled.button`
  padding: 8px 16px;
  border-radius: 4px;
`;

const PrimaryButton = styled(BaseButton)`
  background: #0070f3;
  color: white;
`;

const OutlineButton = styled(BaseButton)`
  background: transparent;
  border: 2px solid #0070f3;
  color: #0070f3;
`;
```

---

## 🌙 Theming

```jsx
import { ThemeProvider } from 'styled-components';

const theme = {
  colors: { primary: '#0070f3', text: '#1a1a1a' },
  spacing: { sm: '8px', md: '16px' },
};

// In main.jsx
<ThemeProvider theme={theme}>
  <App />
</ThemeProvider>

// In any styled component
const Title = styled.h1`
  color: ${({ theme }) => theme.colors.primary};
  margin: ${({ theme }) => theme.spacing.md};
`;
```

---

## 🆚 Styling Approaches Comparison

| | CSS Modules | Tailwind | Styled Components |
|--|------------|---------|-----------------|
| Colocation | ✅ file-level | ✅ inline | ✅ component-level |
| Dynamic styles | Manual classes | clsx + variants | Props (easy) |
| Bundle size | Zero | Purged | Runtime overhead |
| Learning curve | Low | Medium | Medium |
| Best for | Traditional CSS lovers | Rapid development | Component libraries |

---

## ✅ Summary

- Create styled components with `styled.element\`css\``
- Use props for dynamic styles
- Extend with `styled(BaseComponent)\`...\``
- Use `ThemeProvider` for design tokens

---

> ⬅️ Previous: [Tailwind](./02-tailwind.md) | ➡️ Next: [Testing →](../09-Testing/01-jest-basics.md)
