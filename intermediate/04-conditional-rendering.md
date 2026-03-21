# 🚀 Conditional Rendering in React (Complete Guide + Interview Ready)

---

## 📌 Introduction

**Conditional Rendering** means displaying UI **based on certain conditions**.

👉 It allows you to show or hide elements depending on:

* User login status 🔐
* Data availability 📦
* State values ⚡

> 💡 In simple words:
> Conditional rendering = **render UI based on logic**

---

## 🎯 Why Conditional Rendering?

Without it:

* ❌ UI is static
* ❌ No dynamic behavior

With it:

* ✅ Show/hide components dynamically
* ✅ Build real-world features (auth, dashboards)
* ✅ Improve user experience

---

## 🧠 Basic Example

```js id="a1b2c3"
function App() {
  const isLoggedIn = true;

  return (
    <h1>{isLoggedIn ? "Welcome Back!" : "Please Login"}</h1>
  );
}
```

---

## 🔧 Methods of Conditional Rendering

---

### 1️⃣ if / else (Outside JSX)

```js id="d4e5f6"
function App() {
  const isLoggedIn = true;

  if (isLoggedIn) {
    return <h1>Welcome</h1>;
  } else {
    return <h1>Please Login</h1>;
  }
}
```

👉 Best for large conditions

---

### 2️⃣ Ternary Operator (Most Used ✅)

```js id="g7h8i9"
{isLoggedIn ? <h1>Welcome</h1> : <h1>Login</h1>}
```

👉 Best for inline conditions

---

### 3️⃣ Logical AND (&&)

```js id="j1k2l3"
{isLoggedIn && <h1>Dashboard</h1>}
```

👉 Renders only if condition is true

---

### 4️⃣ Multiple Conditions

```js id="m1n2o3"
{role === "admin" ? (
  <AdminPanel />
) : role === "user" ? (
  <UserPanel />
) : (
  <Guest />
)}
```

---

## 💡 Real World Example

```js id="p4q5r6"
function Profile({ user }) {
  return (
    <div>
      {user ? (
        <h1>Welcome {user.name}</h1>
      ) : (
        <h1>Please Login</h1>
      )}
    </div>
  );
}
```

---

## 🔁 Conditional Rendering with State

```js id="s7t8u9"
function Toggle() {
  const [show, setShow] = React.useState(true);

  return (
    <div>
      <button onClick={() => setShow(!show)}>Toggle</button>
      {show && <p>This is visible</p>}
    </div>
  );
}
```

---

## ⚠️ Rendering Lists Conditionally

```js id="v1w2x3"
{items.length > 0 ? (
  items.map((item) => <p key={item}>{item}</p>)
) : (
  <p>No items found</p>
)}
```

---

## ⚠️ Common Mistakes

* ❌ Using `if` directly inside JSX
* ❌ Complex nested ternary (hard to read)
* ❌ Forgetting fallback UI
* ❌ Not handling empty data

---

## 🎯 Interview Questions

1. What is conditional rendering in React?
2. How many ways to implement it?
3. Difference between `&&` and ternary?
4. Can we use `if` inside JSX?
5. When to use ternary vs if/else?

---

## 🧪 Coding Challenge

👉 Build:

* Login/logout UI
* Toggle show/hide component
* Display list or "No Data" message

---

## 🧠 Pro Tips (Advanced)

* Avoid deeply nested ternary operators
* Extract logic into functions if complex
* Use separate components for large conditions
* Always handle loading + empty states

---

## 📌 Summary

* Conditional rendering = dynamic UI
* Use `if`, ternary, or `&&`
* Essential for real-world apps
* Keep conditions clean and readable

---
