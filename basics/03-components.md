# 🚀 Components in React (Complete Guide + Interview Ready)

---

## 📌 Introduction

**Components** are the **building blocks of React applications**.

👉 Everything you see in a React app is made up of components.

> 💡 In simple words:
> A component is a **reusable piece of UI**

---

## 🎯 Why Components?

Without components:

* ❌ Code becomes messy
* ❌ Hard to reuse UI
* ❌ Difficult to manage large apps

With components:

* ✅ Clean structure
* ✅ Reusable code
* ✅ Easy to maintain

---

## 🧠 Types of Components

### 1️⃣ Functional Components (Modern & Recommended)

These are simple JavaScript functions.

```js id="a1b2c3"
function App() {
  return <h1>Hello React 🚀</h1>;
}
```

---

### 2️⃣ Class Components (Old Way)

Used before hooks were introduced.

```js id="d4e5f6"
class App extends React.Component {
  render() {
    return <h1>Hello React 🚀</h1>;
  }
}
```

👉 ⚠️ Now mostly replaced by functional components.

---

## 🔧 Creating a Component

```js id="g7h8i9"
function Navbar() {
  return <h1>This is Navbar</h1>;
}
```

---

## 📦 Using a Component

```js id="j1k2l3"
function App() {
  return (
    <div>
      <Navbar />
    </div>
  );
}
```

👉 Components are used like **HTML tags**

---

## 🔁 Reusability (Superpower of Components)

```js id="m1n2o3"
function Button() {
  return <button>Click Me</button>;
}
```

Use it multiple times:

```js id="p4q5r6"
<Button />
<Button />
<Button />
```

---

## 💡 Real World Example

```js id="s7t8u9"
function Card() {
  return (
    <div>
      <h2>Product Name</h2>
      <p>Price: $100</p>
    </div>
  );
}
```

👉 Used in e-commerce apps

---

## 🧩 Component Composition

You can combine components:

```js id="v1w2x3"
function Header() {
  return <h1>Header</h1>;
}

function Footer() {
  return <h1>Footer</h1>;
}

function App() {
  return (
    <div>
      <Header />
      <Footer />
    </div>
  );
}
```

---

## ⚠️ Rules of Components

* Always start with **capital letter**
* Must return **JSX**
* Should be **small and reusable**

---

## ⚠️ Common Mistakes

* ❌ Using lowercase component names
* ❌ Writing too much logic in one component
* ❌ Not breaking UI into smaller parts

---

## 🎯 Interview Questions

1. What are components in React?
2. Difference between functional and class components?
3. Why are components important?
4. What is component reusability?
5. What is component composition?

---

## 🧪 Coding Challenge

👉 Create:

* A `Navbar` component
* A `Footer` component
* Use both inside `App`

---

## 🧠 Pro Tips

* Keep components **small**
* Use **one responsibility per component**
* Reuse components instead of duplicating code
* Think in **UI blocks**

---

## 📌 Summary

* Components are **building blocks of React**
* Make UI **reusable and clean**
* Functional components are **modern standard**
* Help build **scalable applications**

---