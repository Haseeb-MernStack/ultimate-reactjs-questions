# 🚀 Forms in React (Complete Guide + Interview Ready)

---

## 📌 Introduction

Forms are used to **collect user input** in applications.

👉 In React, forms are handled using **state + event handling**.

> 💡 In simple words:
> React forms = **input fields controlled by state**

---

## 🧠 Controlled vs Uncontrolled Components

### 1️⃣ Controlled Components (Recommended ✅)

👉 Input value is controlled by React state

```js id="a1b2c3"
import { useState } from "react";

function Form() {
  const [name, setName] = useState("");

  return (
    <input
      type="text"
      value={name}
      onChange={(e) => setName(e.target.value)}
    />
  );
}
```

👉 React controls the input

---

### 2️⃣ Uncontrolled Components

👉 DOM controls the input (using refs)

```js id="d4e5f6"
import { useRef } from "react";

function Form() {
  const inputRef = useRef();

  function handleSubmit() {
    console.log(inputRef.current.value);
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleSubmit}>Submit</button>
    </>
  );
}
```

👉 Less used in modern React

---

## 🔧 Basic Form Example

```js id="g7h8i9"
import { useState } from "react";

function Form() {
  const [name, setName] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    alert(name);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        placeholder="Enter name"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## 📦 Handling Multiple Inputs

```js id="j1k2l3"
const [form, setForm] = useState({
  name: "",
  email: "",
});
```

```js id="m1n2o3"
function handleChange(e) {
  setForm({
    ...form,
    [e.target.name]: e.target.value,
  });
}
```

```js id="p4q5r6"
<input name="name" onChange={handleChange} />
<input name="email" onChange={handleChange} />
```

---

## 🔁 Real World Example (Login Form)

```js id="s7t8u9"
function Login() {
  const [form, setForm] = useState({
    email: "",
    password: "",
  });

  function handleChange(e) {
    setForm({
      ...form,
      [e.target.name]: e.target.value,
    });
  }

  function handleSubmit(e) {
    e.preventDefault();
    console.log(form);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" onChange={handleChange} />
      <input name="password" type="password" onChange={handleChange} />
      <button>Login</button>
    </form>
  );
}
```

---

## ⚠️ Form Validation (Basic)

```js id="v1w2x3"
if (!form.email.includes("@")) {
  alert("Invalid email");
}
```

👉 Always validate user input

---

## 🔥 Common Input Types

| Type     | Example          |
| -------- | ---------------- |
| text     | name             |
| email    | email input      |
| password | password field   |
| checkbox | agree terms      |
| radio    | gender selection |
| select   | dropdown         |

---

## ⚠️ Common Mistakes

* ❌ Not using `value` in controlled inputs
* ❌ Forgetting `onChange`
* ❌ Not using `preventDefault()`
* ❌ Mutating state directly
* ❌ Handling all inputs separately (instead of dynamic)

---

## 🎯 Interview Questions

1. What are controlled components?
2. Difference between controlled and uncontrolled components?
3. How to handle multiple inputs?
4. Why use `preventDefault()` in forms?
5. How does React manage form data?

---

## 🧪 Coding Challenge

👉 Build:

* Login form (email + password)
* Signup form (multiple fields)
* Form with validation

---

## 🧠 Pro Tips (Advanced)

* Use one state object for large forms
* Use dynamic input handling
* Keep validation separate
* Use libraries (Formik, React Hook Form) for large apps
* Avoid unnecessary re-renders

---

## 📌 Summary

* Forms are controlled using **state**
* Controlled components = best practice
* Use `onChange` + `value`
* Handle submit using `preventDefault()`
* Manage multiple inputs dynamically

---