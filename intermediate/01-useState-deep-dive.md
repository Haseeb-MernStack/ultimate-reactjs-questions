# 🚀 React useState Hook – Deep Dive (Interview Ready + Advanced Guide)

---

## 📌 Introduction

`useState` is the most important React Hook used to **manage state in functional components**.

👉 It allows your component to store and update data dynamically.

> 💡 In simple words:
> `useState` = way to make your UI **interactive and reactive**

---

## 🧠 Basic Syntax

```js
const [state, setState] = useState(initialValue);
```

* `state` → current value
* `setState` → function to update value
* `initialValue` → default value

---

## 🔧 Basic Example

```js id="a1b2c3"
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

👉 Click → state updates → UI re-renders

---

## ⚡ How useState Works Internally (Important)

* React stores state **outside the component**
* When state updates → component **re-renders**
* React compares Virtual DOM → updates only changed parts

👉 This is why React is fast ⚡

---

## 🔁 Updating State (2 Ways)

### 1️⃣ Direct Update

```js id="d4e5f6"
setCount(count + 1);
```

---

### 2️⃣ Functional Update (Best Practice)

```js id="g7h8i9"
setCount((prev) => prev + 1);
```

👉 Use this when:

* Updating based on previous value
* Avoiding bugs in async updates

---

## ⚠️ Important: State is Asynchronous

```js id="j1k2l3"
setCount(count + 1);
console.log(count); // ❌ old value
```

👉 React updates state **later**, not instantly.

---

## 🧩 useState with Objects

```js id="m1n2o3"
const [user, setUser] = useState({
  name: "Malik",
  age: 22,
});
```

Update correctly:

```js id="p4q5r6"
setUser({ ...user, age: 23 });
```

👉 Always use **spread operator** to avoid losing data

---

## 📦 useState with Arrays

```js id="s7t8u9"
const [items, setItems] = useState([]);
```

Add item:

```js id="v1w2x3"
setItems([...items, "New Item"]);
```

---

## 🔥 Multiple States

```js id="y4z5a6"
const [name, setName] = useState("");
const [age, setAge] = useState(0);
```

👉 Keep state **separate for better clarity**

---

## ⚠️ Common Mistakes

* ❌ Mutating state directly

```js
user.age = 23 // ❌ wrong
```

* ❌ Not using functional update when needed
* ❌ Overusing state (keep minimal)
* ❌ Forgetting spread operator

---

## 💡 Real World Example

```js id="b7c8d9"
function TodoApp() {
  const [todos, setTodos] = useState([]);

  function addTodo() {
    setTodos((prev) => [...prev, "New Task"]);
  }

  return (
    <div>
      <button onClick={addTodo}>Add</button>
      {todos.map((todo, i) => (
        <p key={i}>{todo}</p>
      ))}
    </div>
  );
}
```

---

## 🎯 Interview Questions

1. What is useState in React?
2. Why is useState used?
3. Difference between direct and functional updates?
4. Why is state asynchronous?
5. How to update objects/arrays in state?
6. Can we have multiple useState?

---

## 🧪 Coding Challenge

👉 Build:

* Counter with increment & decrement
* Input field with state
* Todo list (add items)

---

## 🧠 Pro Tips (Advanced)

* Use **functional updates** for reliability
* Keep state **minimal and clean**
* Avoid deeply nested state
* Split large state into smaller ones
* Don’t store derived values in state

---

## 📌 Summary

* `useState` manages component data
* Updates trigger re-render
* State is **asynchronous**
* Use spread operator for objects/arrays
* Functional updates = best practice

---