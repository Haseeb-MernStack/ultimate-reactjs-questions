# 🚀 Event Handling in React (Complete Guide + Interview Ready)

---

## 📌 Introduction

**Event Handling** in React is used to **handle user interactions** like:

* Clicking a button 🖱️
* Typing in an input ⌨️
* Submitting a form 📩

👉 It allows your app to be **interactive and dynamic**.

> 💡 In simple words:
> Event handling = **responding to user actions**

---

## 🎯 Why Event Handling?

Without event handling:

* ❌ UI is static
* ❌ No interaction

With event handling:

* ✅ User can interact with your app
* ✅ Data can update dynamically
* ✅ Real-world functionality becomes possible

---

## 🧠 Basic Syntax

React uses **camelCase** for events and passes a **function** as the handler.

```js id="a1b2c3"
function App() {
  function handleClick() {
    alert("Button clicked!");
  }

  return <button onClick={handleClick}>Click Me</button>;
}
```

---

## ⚡ Key Differences from HTML

| HTML            | React         |
| --------------- | ------------- |
| onclick         | onClick       |
| uses string     | uses function |
| "handleClick()" | {handleClick} |

---

## 🔧 Passing Arguments to Events

```js id="d4e5f6"
function App() {
  function handleClick(name) {
    alert(`Hello ${name}`);
  }

  return (
    <button onClick={() => handleClick("Malik")}>
      Click Me
    </button>
  );
}
```

---

## 💡 Event Object (Important)

React provides an **event object** similar to JavaScript.

```js id="g7h8i9"
function App() {
  function handleChange(e) {
    console.log(e.target.value);
  }

  return <input type="text" onChange={handleChange} />;
}
```

👉 `e.target.value` → gets input value

---

## 🚫 Prevent Default Behavior

Used in forms to stop page reload:

```js id="j1k2l3"
function App() {
  function handleSubmit(e) {
    e.preventDefault();
    alert("Form submitted!");
  }

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## 🔁 Real World Example

```js id="m1n2o3"
function Counter() {
  const [count, setCount] = React.useState(0);

  return (
    <div>
      <h1>{count}</h1>
      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}
```

👉 Event → updates state → UI updates

---

## 🔥 Common Events in React

| Event       | Usage        |
| ----------- | ------------ |
| onClick     | Button click |
| onChange    | Input change |
| onSubmit    | Form submit  |
| onMouseOver | Hover        |
| onKeyDown   | Key press    |

---

## ⚠️ Common Mistakes

* ❌ Writing `onClick="handleClick()"`
* ❌ Forgetting arrow function when passing arguments
* ❌ Not using `preventDefault()` in forms
* ❌ Calling function immediately instead of passing reference

---

## 🎯 Interview Questions

1. What is event handling in React?
2. Difference between HTML and React events?
3. What is Synthetic Event?
4. How to pass arguments in event handlers?
5. Why use `preventDefault()`?

---

## 🧪 Coding Challenge

👉 Create:

* An input field
* A button
* On click → show input value in alert

---

## 🧠 Pro Tips

* Always pass function, not call it directly
* Use arrow functions when needed
* Keep handlers small and clean
* Use separate functions for complex logic

---

## 📌 Summary

* Event handling makes apps **interactive**
* Uses **camelCase syntax**
* Pass functions, not strings
* Works with **state to update UI**

---