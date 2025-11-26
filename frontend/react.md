# ⚛️ React Cheatsheet  

React is a popular **JavaScript library** for building user interfaces. It lets you build reusable, component-based UIs with a declarative syntax. React focuses only on the **view layer**, making it easy to create interactive and dynamic web apps.

---

## 🚀 Simple React Example  

A small React component that shows a counter:

```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div className="p-4 text-center">
      <h1 className="text-2xl font-bold mb-4">React Counter</h1>
      <p className="mb-4">Count: {count}</p>
      <button
        onClick={() => setCount(count + 1)}
        className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded"
      >
        Increase
      </button>
    </div>
  );
}
```

---
## 📑 Most Used React Concepts & Hooks


| Concept / Hook | Description | Example |
|----------------|-------------|---------|
| `Components` | Building blocks of UI; can be functions or classes. | `function Button(){ return <button>Click</button> }` |
| `Props` | Pass data into components. | `<Button text="Click Me" />` |
| `State` (`useState`) | Manage component state (data that changes). | `const [count,setCount]=useState(0);` |
| `useEffect` | Side effects like fetching data or subscriptions. | `useEffect(()=>{ fetchData(); },[]);` |
| `useContext` | Access shared data without prop drilling. | `const theme=useContext(ThemeContext);` |
| `useRef` | Persist values or reference DOM nodes. | `const inputRef=useRef(null);` |
| `useMemo` | Memoize expensive calculations. | `const value=useMemo(()=>compute(a),[a]);` |
| `useCallback` | Memoize functions to avoid re-renders. | `const cb=useCallback(()=>doSomething(),[]);` |
| `Conditional Rendering` | Show/hide content based on state. | `{isLoggedIn ? <Dashboard/> : <Login/>}` |
| `Lists & Keys` | Render arrays with unique keys. | `{items.map(i=><li key={i.id}>{i.name}</li>)}` |
| `Events` | Handle user events. | `<button onClick={handleClick}>Click</button>` |
| `React Router` | Add page routing to React apps. | `<Route path="/about" element={<About/>}/>` |
---
## 📚 Learning Resources  

Here are some helpful resources to learn React:

| Resource | Description |
|----------|-------------|
| [React in 100 Seconds – Fireship](https://www.youtube.com/watch?v=Tn6-PIqc4UM) | A super quick 100-second introduction to React by Fireship. |
| [React Crash Course – Traversy Media](https://www.youtube.com/watch?v=w7ejDZ8SWv8) | A beginner-friendly crash course covering React fundamentals. |
| [React Full Course – freeCodeCamp](https://www.youtube.com/watch?v=bMknfKXIFA8) | A complete React course from freeCodeCamp (8 hours). |

| [React Docs – Beta (Official)](https://beta.reactjs.org/) | The new official React docs with examples. |

| [Awesome React – GitHub](https://github.com/enaqx/awesome-react) | A curated list of awesome React resources, libraries, and tools. |
---