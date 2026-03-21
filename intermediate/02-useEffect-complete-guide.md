# 🚀 React useEffect Hook – Complete Guide (Interview Ready + Advanced)

---

## 📌 Introduction

`useEffect` is a React Hook used to handle **side effects** in functional components.

👉 Side effects are things like:

* Fetching data from API 🌐
* Updating the DOM
* Subscribing to events
* Timers (setInterval, setTimeout)

> 💡 In simple words:
> `useEffect` = run code **after rendering**

---

## 🧠 Basic Syntax

```js id="a1b2c3"
useEffect(() => {
  // side effect logic
}, [dependencies]);
```

* First argument → function (effect)
* Second argument → dependency array

---

## 🔧 Basic Example

```js id="d4e5f6"
import { useEffect } from "react";

function App() {
  useEffect(() => {
    console.log("Component Rendered");
  });

  return <h1>Hello</h1>;
}
```

👉 Runs after **every render**

---

## ⚡ Dependency Array (VERY IMPORTANT)

### 1️⃣ No Dependency Array

```js id="g7h8i9"
useEffect(() => {
  console.log("Runs every render");
});
```

👉 Runs on:

* Initial render
* Every update

---

### 2️⃣ Empty Dependency Array

```js id="j1k2l3"
useEffect(() => {
  console.log("Runs only once");
}, []);
```

👉 Runs only:

* On component mount

---

### 3️⃣ With Dependencies

```js id="m1n2o3"
useEffect(() => {
  console.log("Runs when count changes");
}, [count]);
```

👉 Runs when:

* `count` changes

---

## 🔁 Real World Example (API Call)

```js id="p4q5r6"
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://api.example.com/users")
      .then((res) => res.json())
      .then((data) => setUsers(data));
  }, []);

  return (
    <div>
      {users.map((user, i) => (
        <p key={i}>{user.name}</p>
      ))}
    </div>
  );
}
```

---

## 🧹 Cleanup Function (Advanced + Important)

Used to clean resources (avoid memory leaks)

```js id="s7t8u9"
useEffect(() => {
  const interval = setInterval(() => {
    console.log("Running...");
  }, 1000);

  return () => {
    clearInterval(interval);
  };
}, []);
```

👉 Runs when:

* Component unmounts
* Before next effect runs

---

## ⚠️ Infinite Loop Problem

```js id="v1w2x3"
useEffect(() => {
  setCount(count + 1);
}, [count]);
```

❌ This creates infinite loop

👉 Fix using condition or rethink logic

---

## 🔥 Multiple useEffect

```js id="y4z5a6"
useEffect(() => {
  console.log("Effect 1");
}, []);

useEffect(() => {
  console.log("Effect 2");
}, []);
```

👉 Best practice: **separate concerns**

---

## ⚠️ Common Mistakes

* ❌ Missing dependency array
* ❌ Wrong dependencies
* ❌ Infinite loops
* ❌ Forgetting cleanup
* ❌ Using useEffect for everything

---

## 🎯 Interview Questions

1. What is useEffect?
2. What are side effects?
3. Difference between [], no array, and [dep]?
4. What is cleanup function?
5. Why does infinite loop happen?
6. When does useEffect run?

---

## 🧪 Coding Challenge

👉 Build:

* Fetch API data using useEffect
* Timer with start/stop
* Show message on mount

---

## 🧠 Pro Tips (Advanced)

* Use multiple `useEffect` instead of one big effect
* Keep dependencies accurate
* Avoid unnecessary effects
* Always cleanup subscriptions/timers
* Prefer custom hooks for reusable logic

---

## 📌 Summary

* `useEffect` handles side effects
* Runs after render
* Dependency array controls execution
* Cleanup prevents memory leaks
* Essential for real-world apps

---