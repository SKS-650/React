# ⚛️ React Quick Cheat Sheet

---

## 🧩 Component

```jsx
function MyComponent({ name, count = 0 }) {
  return <div>{name}: {count}</div>;
}
```

## 🔄 State

```jsx
const [value, setValue] = useState(initial);
setValue(newValue);
setValue(prev => prev + 1);  // functional update
```

## 🪝 Hooks Summary

```jsx
useState(init)                          // local state
useEffect(() => { ... }, [deps])        // side effects
useRef(null)                            // DOM ref / persistent value
useContext(MyContext)                    // read context
useReducer(reducer, initialState)       // complex state
useMemo(() => compute(), [deps])        // cache value
useCallback(() => fn(), [deps])         // cache function
```

## 📡 Context

```jsx
const Ctx = createContext(null);
<Ctx.Provider value={data}>{children}</Ctx.Provider>
const data = useContext(Ctx);
```

## 🧭 Routing (React Router v6)

```jsx
<BrowserRouter><Routes>
  <Route path="/" element={<Home />} />
  <Route path="/user/:id" element={<User />} />
</Routes></BrowserRouter>

const { id } = useParams();
const navigate = useNavigate();
navigate('/path');
```

## 📋 Lists

```jsx
{items.map(item => <Item key={item.id} data={item} />)}
```

## 🔀 Conditional

```jsx
{condition && <Component />}
{condition ? <A /> : <B />}
{!data ? null : <Display data={data} />}
```

## 📝 Forms

```jsx
const [val, setVal] = useState('');
<input value={val} onChange={e => setVal(e.target.value)} />
<form onSubmit={e => { e.preventDefault(); ... }}>
```

## ⚡ Performance

```jsx
const MemoComp = React.memo(Component);
const val = useMemo(() => compute(a), [a]);
const fn  = useCallback(() => doThing(a), [a]);
const Lazy = lazy(() => import('./Page'));
<Suspense fallback={<Spinner />}><Lazy /></Suspense>
```

## 🎭 Patterns

```jsx
// HOC
const Enhanced = withFeature(Component);

// Portal
createPortal(<Modal />, document.getElementById('modal-root'));

// Compound
<Tabs><Tabs.Tab /><Tabs.Panel /></Tabs>
```
