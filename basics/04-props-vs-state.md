# 🚀 Props vs State in React (Complete Guide + Interview Ready)

---

## 📌 Introduction

In React, **Props** and **State** are two core concepts used to manage data in components.

👉 Understanding these is **VERY IMPORTANT** for interviews and real-world development.

> 💡 In simple words:
> **Props = Data passed from parent → child**
> **State = Data managed inside a component**

---

## 🧠 What are Props?

**Props (short for Properties)** are used to **pass data from one component to another**.

👉 Props are **read-only (immutable)**

---

### 🔧 Example of Props

```js id="a1b2c3"
function User(props) {
  return <h1>Hello {props.name}</h1>;
}
```

Using it:

```js id="d4e5f6"
function App() {
  return <User name="Malik" />;
}
```

👉 Output: `Hello Malik`

---

## 🧠 What is State?

**State** is used to **store and manage data inside a component**.

👉 State can change over time.

---

### 🔧 Example of State

```js id="g7h8i9"
function Counter() {
  const [count, setCount] = React.useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

👉 When button is clicked → state updates → UI re-renders

---

## ⚡ Key Difference (Most Important)

| Feature    | Props                 | State                    |
| ---------- | --------------------- | ------------------------ |
| Ownership  | Passed from parent    | Managed inside component |
| Mutability | Immutable (read-only) | Mutable (can change)     |
| Purpose    | Communication         | Dynamic data handling    |
| Control    | Parent controls       | Component controls       |

---

## 💡 Real World Example

### 🔹 Props Example (Passing Data)

```js id="j1k2l3"
function Product({ name, price }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>${price}</p>
    </div>
  );
}
```

---

### 🔹 State Example (Dynamic Data)

```js id="m1n2o3"
function LikeButton() {
  const [likes, setLikes] = React.useState(0);

  return (
    <button onClick={() => setLikes(likes + 1)}>
      ❤️ {likes}
    </button>
  );
}
```

---

## 🔁 How They Work Together

👉 Props + State = Powerful React Apps

```js id="p4q5r6"
function Child({ count }) {
  return <h1>{count}</h1>;
}

function Parent() {
  const [count, setCount] = React.useState(0);

  return (
    <div>
      <Child count={count} />
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}
```

---

## ⚠️ Common Mistakes

* ❌ Trying to modify props directly
* ❌ Confusing props with state
* ❌ Storing everything in state unnecessarily
* ❌ Not lifting state when needed

---

## 🎯 Interview Questions

1. What are props in React?
2. What is state in React?
3. Difference between props and state?
4. Can we modify props?
5. When should we use state instead of props?

---

## 🧪 Coding Challenge

👉 Create:

* A parent component with a counter (state)
* Pass count as props to child
* Display count in child

---

## 🧠 Pro Tips

* Use **props for passing data**
* Use **state for dynamic behavior**
* Never mutate props directly
* Keep state minimal and meaningful

---

## 📌 Summary

* Props are **read-only data passed from parent**
* State is **dynamic data inside a component**
* Props + State control how UI updates
* Both are essential for React development

---