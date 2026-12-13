# 🔷 TypeScript with React

> TypeScript adds static types to React — catching bugs before runtime and improving autocomplete.

---

## 🚀 Setup

```bash
npm create vite@latest my-app -- --template react-ts
```

This gives you `.tsx` files and a `tsconfig.json` out of the box.

---

## 🧩 Typing Component Props

```tsx
// Define the shape of props with an interface
interface ButtonProps {
  label: string;
  onClick: () => void;
  disabled?: boolean;      // optional (?)
  variant?: 'primary' | 'danger' | 'ghost';  // union type
}

function Button({ label, onClick, disabled = false, variant = 'primary' }: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={`btn btn-${variant}`}
    >
      {label}
    </button>
  );
}
```

---

## 🪝 Typing useState

```tsx
// TypeScript infers the type from initial value
const [count, setCount] = useState(0);       // number
const [name, setName] = useState('');         // string

// Explicit type when initial value is null/undefined
const [user, setUser] = useState<User | null>(null);
const [items, setItems] = useState<string[]>([]);
```

---

## 🔁 Typing useRef

```tsx
// DOM ref
const inputRef = useRef<HTMLInputElement>(null);
inputRef.current?.focus();

// Mutable ref
const timerRef = useRef<ReturnType<typeof setInterval> | null>(null);
```

---

## 🎯 Typing Events

```tsx
function Form() {
  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    console.log(e.target.value);
  }

  function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
  }

  function handleClick(e: React.MouseEvent<HTMLButtonElement>) {
    console.log(e.currentTarget);
  }
}
```

---

## 👶 Typing children

```tsx
// Most flexible — any valid React content
interface CardProps {
  children: React.ReactNode;
  title: string;
}

// Only a single React element
interface WrapperProps {
  children: React.ReactElement;
}
```

---

## 🌐 Typing Context

```tsx
interface AuthContextType {
  user: User | null;
  login: (credentials: Credentials) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | null>(null);

export function useAuth(): AuthContextType {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
}
```

---

## 📦 Common Types Reference

```tsx
// Props with children
React.PropsWithChildren<{ title: string }>

// Event handlers
React.MouseEventHandler<HTMLButtonElement>
React.ChangeEventHandler<HTMLInputElement>
React.FormEventHandler<HTMLFormElement>

// Component type
React.FC<Props>          // FunctionComponent (avoid — has quirks)
(props: Props) => JSX.Element  // ✅ prefer this

// CSS styles
React.CSSProperties      // for style prop

// HTML element refs
React.RefObject<HTMLDivElement>
React.RefObject<HTMLInputElement>
```

---

## ✅ Summary

- Use `interface` or `type` to define prop shapes
- TypeScript infers most types from initial values
- Type events with `React.ChangeEvent`, `React.MouseEvent`, etc.
- Type Context with a nullable type, guard in a custom hook

---

> ⬅️ Previous: [Server Components](./03-server-components.md)

---

🎉 **You've reached the end of the React learning curriculum!**

Go back to [README →](../README.md) for the full overview.
