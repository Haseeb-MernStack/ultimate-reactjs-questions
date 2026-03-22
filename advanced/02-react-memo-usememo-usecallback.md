# 🚀 React.memo, useMemo & useCallback (Deep Dive + Interview Ready)

---

## 📌 Introduction

These three tools are used for **performance optimization in React**:

* `React.memo` → memoize components
* `useMemo` → memoize values
* `useCallback` → memoize functions

> 💡 In simple words:
> They help React **avoid unnecessary work**

---

## 🎯 Why Do We Need Them?

Problem:

* React re-renders components frequently
* Functions & calculations recreate on every render ❌

Solution:

* Use memoization to **reuse previous results** ✅

---

## 🧠 React.memo

### 🔹 What is it?

A higher-order component that **prevents re-rendering** if props don’t change.

---

### 🔧 Example

```js id="a1b2c3"
const Child = React.memo(function Child({ name }) {
  console.log("Child Rendered");
  return <h1>{name}</h1>;
});
```

```js id="d4e5f6"
function App() {
  const [count, setCount] = React.useState(0);

  return (
    <>
      <Child name="Malik" />
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </>
  );
}
```

👉 Child won’t re-render if `name` doesn’t change

---

## ⚡ useMemo

### 🔹 What is it?

Used to **memoize expensive calculations**

---

### 🔧 Example

```js id="g7h8i9"
import { useMemo } from "react";

const result = useMemo(() => {
  console.log("Calculating...");
  return expensiveFunction(data);
}, [data]);
```

👉 Runs only when `data` changes

---

## 🔁 useCallback

### 🔹 What is it?

Used to **memoize functions**

---

### 🔧 Example

```js id="j1k2l3"
import { useCallback } from "react";

const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
```

👉 Function reference stays same across renders

---

## 🔥 Why useCallback Matters

```js id="m1n2o3"
const handleClick = () => {
  console.log("Clicked");
};
```

👉 This function is recreated on every render ❌

👉 Can cause child components to re-render unnecessarily

---

## 🧩 Combining All Three

```js id="p4q5r6"
const Child = React.memo(({ onClick }) => {
  console.log("Child Rendered");
  return <button onClick={onClick}>Click</button>;
});

function App() {
  const handleClick = useCallback(() => {
    console.log("Clicked");
  }, []);

  return <Child onClick={handleClick} />;
}
```

👉 `React.memo` + `useCallback` = optimized rendering

---

## ⚠️ Key Differences

| Feature | React.memo     | useMemo          | useCallback   |
| ------- | -------------- | ---------------- | ------------- |
| Purpose | Component memo | Value memo       | Function memo |
| Usage   | Wrap component | Wrap calculation | Wrap function |
| Returns | Component      | Value            | Function      |

---

## ⚠️ When NOT to Use

* ❌ Small/simple components
* ❌ No performance issue
* ❌ Overusing everywhere

👉 Memoization also has cost ⚠️

---

## 💡 Real World Example

```js id="s7t8u9"
function App() {
  const [count, setCount] = React.useState(0);

  const expensiveValue = useMemo(() => {
    return count * 1000;
  }, [count]);

  const handleClick = useCallback(() => {
    setCount((prev) => prev + 1);
  }, []);

  return (
    <div>
      <h1>{expensiveValue}</h1>
      <button onClick={handleClick}>Increment</button>
    </div>
  );
}
```

---

## ⚠️ Common Mistakes

* ❌ Using useMemo everywhere
* ❌ Forgetting dependencies
* ❌ Using useCallback unnecessarily
* ❌ Expecting huge performance gains always

---

## 🎯 Interview Questions

1. What is React.memo?
2. Difference between useMemo and useCallback?
3. When should we use memoization?
4. What problems do they solve?
5. Can overusing them cause issues?

---

## 🧪 Coding Challenge

👉 Build:

* Parent + child component
* Prevent child re-render using React.memo
* Use useCallback for function

---

## 🧠 Pro Tips (Advanced)

* Use only when performance issues exist
* Combine wisely (`memo + callback`)
* Measure performance before optimizing
* Keep dependencies correct

---

## 📌 Summary

* `React.memo` → prevents component re-render
* `useMemo` → caches values
* `useCallback` → caches functions
* Used for performance optimization

---