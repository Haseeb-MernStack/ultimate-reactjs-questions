# 🚀 Lifting State Up in React (Complete Guide + Interview Ready)

---

## 📌 Introduction

**Lifting State Up** is a pattern in React where you **move state to a common parent component** so that multiple child components can share and stay in sync.

> 💡 In simple words:
> Lift state up = **share data between components via parent**

---

## 🎯 Why Do We Need It?

Problem:

* Two components need the **same data**
* But each has its own state ❌
* Data becomes **inconsistent**

Solution:

* Move (lift) state to **parent**
* Pass data via **props**

👉 Now both components stay in sync ✅

---

## 🧠 Basic Concept

```
Before:
Child A → own state
Child B → own state ❌ (no sync)

After:
Parent → state
↓        ↓
Child A  Child B ✅ (shared state)
```

---

## 🔧 Example (Without Lifting State ❌)

```js id="a1b2c3"
function InputA() {
  const [text, setText] = React.useState("");

  return <input onChange={(e) => setText(e.target.value)} />;
}

function InputB() {
  const [text, setText] = React.useState("");

  return <p>{text}</p>;
}
```

👉 ❌ These are NOT connected

---

## ✅ Example (With Lifting State)

```js id="d4e5f6"
function Parent() {
  const [text, setText] = React.useState("");

  return (
    <div>
      <Input value={text} onChange={setText} />
      <Display value={text} />
    </div>
  );
}
```

---

### 🔹 Child Components

```js id="g7h8i9"
function Input({ value, onChange }) {
  return (
    <input
      value={value}
      onChange={(e) => onChange(e.target.value)}
    />
  );
}
```

```js id="j1k2l3"
function Display({ value }) {
  return <p>{value}</p>;
}
```

👉 Now both components use the **same state** ✅

---

## 🔁 Real World Example

👉 Think of a **shopping cart**:

* Cart items stored in parent
* Product list + cart UI both use same data

---

## ⚡ Key Idea

* State lives in **closest common ancestor**
* Data flows **downward (props)**
* Events flow **upward (callbacks)**

---

## 🔄 Data Flow in React

```
Parent (state)
   ↓ props
Child
   ↑ callback
Parent
```

👉 This is called **one-way data flow**

---

## ⚠️ Common Mistakes

* ❌ Keeping duplicate state in multiple components
* ❌ Not lifting state when needed
* ❌ Passing too many props (prop drilling)
* ❌ Confusing state ownership

---

## 🎯 Interview Questions

1. What is lifting state up in React?
2. Why is it needed?
3. Where should state be stored?
4. What is one-way data flow?
5. Difference between props and lifted state?

---

## 🧪 Coding Challenge

👉 Build:

* Two input components
* One display component
* All share same state via parent

---

## 🧠 Pro Tips (Advanced)

* Lift state only when necessary
* Avoid unnecessary re-renders
* Use Context API for deep trees
* Keep state close to where it's needed

---

## 📌 Summary

* Lifting state up = **sharing state via parent**
* Keeps components **in sync**
* Uses **props + callbacks**
* Core concept for scalable apps

---