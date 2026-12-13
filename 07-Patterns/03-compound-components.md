# 🔗 Compound Components

> A pattern where multiple components work together, sharing implicit state — like HTML's `<select>` and `<option>`.

---

## 🧩 The Pattern

```jsx
// Usage feels natural and flexible:
<Tabs defaultTab="profile">
  <Tabs.List>
    <Tabs.Tab id="profile">Profile</Tabs.Tab>
    <Tabs.Tab id="settings">Settings</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel id="profile">
    <ProfileContent />
  </Tabs.Panel>
  <Tabs.Panel id="settings">
    <SettingsContent />
  </Tabs.Panel>
</Tabs>
```

---

## 🏗️ Implementation

```jsx
import { createContext, useContext, useState } from 'react';

const TabsContext = createContext(null);

function Tabs({ defaultTab, children }) {
  const [activeTab, setActiveTab] = useState(defaultTab);

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

Tabs.List = function TabsList({ children }) {
  return <div className="tabs-list">{children}</div>;
};

Tabs.Tab = function Tab({ id, children }) {
  const { activeTab, setActiveTab } = useContext(TabsContext);
  return (
    <button
      className={activeTab === id ? 'active' : ''}
      onClick={() => setActiveTab(id)}
    >
      {children}
    </button>
  );
};

Tabs.Panel = function Panel({ id, children }) {
  const { activeTab } = useContext(TabsContext);
  if (activeTab !== id) return null;
  return <div className="tab-panel">{children}</div>;
};

export default Tabs;
```

---

## ✅ Why Use This Pattern?

| Benefit | Description |
|---------|-------------|
| 🎨 Flexible | Users can compose the UI however they want |
| 🔒 Implicit state | Components share state via context, not props |
| 📖 Readable | Usage reads like natural markup |
| 🧩 Extensible | Easy to add new sub-components |

---

## ✅ Summary

- Parent component provides state via Context
- Child components (sub-components) consume that context
- Attach sub-components as properties: `Tabs.Tab`, `Tabs.Panel`
- Best for UI components: Accordions, Tabs, Menus, Steppers

---

> ⬅️ Previous: [Render Props](./02-render-props.md) | ➡️ Next: [Portals →](./04-portals.md)
