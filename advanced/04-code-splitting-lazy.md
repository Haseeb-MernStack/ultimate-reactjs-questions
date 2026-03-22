# 🚀 Code Splitting & Lazy Loading in React (Complete Guide + Interview Ready)

---

## 📌 Introduction

**Code Splitting** and **Lazy Loading** are techniques used to improve **performance and load time** of React applications.

👉 Instead of loading the entire app at once, React loads only what is needed.

> 💡 In simple words:
> Code Splitting = divide code into chunks
> Lazy Loading = load components only when required

---

## 🎯 Why Do We Need It?

Without Code Splitting:

* ❌ Large bundle size
* ❌ Slow initial load
* ❌ Poor performance

With Code Splitting:

* ✅ Faster loading
* ✅ Better performance
* ✅ Improved user experience

---

## 🧠 What is Code Splitting?

👉 Breaking your app into **smaller chunks (bundles)**

Instead of:

```id="s1"
Main bundle (huge file)
```

👉 You get:

```id="s2"
Home bundle
Dashboard bundle
Profile bundle
```

---

## ⚡ What is Lazy Loading?

👉 Loading components **only when they are needed**

Example:

* Load Dashboard only when user visits dashboard

---

## 🔧 React Lazy + Suspense

React provides built-in support:

```js id="a1b2c3"
import React, { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

---

### 🔍 Explanation

* `lazy()` → loads component dynamically
* `Suspense` → shows fallback while loading

---

## 🔁 Real World Example (Routing)

```js id="d4e5f6"
const Home = lazy(() => import("./Home"));
const Profile = lazy(() => import("./Profile"));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/profile" element={<Profile />} />
      </Routes>
    </Suspense>
  );
}
```

👉 Each page loads only when visited

---

## ⚡ Benefits

* 🚀 Faster initial load
* 📦 Smaller bundle size
* ⚡ Better performance
* 📉 Reduced memory usage

---

## ⚠️ Common Mistakes

* ❌ Not using `Suspense`
* ❌ Lazy loading everything unnecessarily
* ❌ Poor fallback UI
* ❌ Breaking UX with delays

---

## 🧠 When to Use

* Large applications
* Multiple pages/routes
* Heavy components (charts, dashboards)

---

## 🚫 When NOT to Use

* Small apps
* Simple components
* Critical UI that must load instantly

---

## 🎯 Interview Questions

1. What is code splitting?
2. What is lazy loading?
3. Difference between them?
4. What is React.lazy?
5. What is Suspense?

---

## 🧪 Coding Challenge

👉 Build:

* Two pages (Home, Dashboard)
* Lazy load both pages
* Add loading fallback

---

## 🧠 Pro Tips (Advanced)

* Combine with React Router
* Use meaningful loading UI (spinners, skeletons)
* Lazy load heavy libraries
* Optimize bundle using tools (Webpack, Vite)

---

## 📌 Summary

* Code splitting reduces bundle size
* Lazy loading loads components on demand
* Improves performance and UX
* Essential for large apps

---
