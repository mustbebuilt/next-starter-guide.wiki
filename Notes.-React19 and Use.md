### Working with `use` as an replacement for `useEffect` and `useState`

With React 19 new `use` hook can be used to replace `useEffect` and `useState` for data fetching. The use hook lets you suspend on a `Promise` directly in a component, removing the need for manual effect/state management.

```JSX
"use client";
import React, { use } from "react";

async function fetchProducts() {
  const response = await fetch("https://dummyjson.com/products");
  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }
  const data = await response.json();
  return data.products;
}

const ProductTable = () => {
  // Instead of useState + useEffect, directly suspend on the promise
  const products = use(fetchProducts());

  return (
    <div>
      <div className="staffFlex">
        <table id="staffTable">
          <thead>
            <tr>
              <th>Name</th>
              <th>Category</th>
            </tr>
          </thead>
          <tbody>
            {products.map((item) => (
              <tr key={item.id}>
                <td>{item.title}</td>
                <td>{item.category}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
};

export default ProductTable;
```

Key changes:

✅ Replaced `useEffect` and `useState` with `use(fetchProducts()`).

✅ Data fetching happens in `fetchProducts`, which use suspends on.

✅ No manual state management needed; React re-renders when the promise resolves.

Got it 👍 Here’s a **quick explanation of Suspense** in the context of **React / Next.js**:

---

### 🔹 What is Suspense?

* **Suspense** is a React feature for handling **async operations in UI** (like data fetching or code splitting).
* Instead of manually juggling `loading` state, you let React “suspend” rendering until the async resource (a Promise) is ready.
* While waiting, React shows a **fallback UI** (like a spinner or “Loading…”).

---

### 🔹 How it works in React

```jsx
import React, { Suspense, use } from "react";

const Data = () => {
  const data = use(fetch("https://dummyjson.com/products").then(res => res.json()));
  return <div>{data.products[0].title}</div>;
};

export default function Page() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Data />
    </Suspense>
  );
}
```

👉 `use()` suspends until the Promise resolves, and `<Suspense>` shows `fallback` in the meantime.

---

### 🔹 How it works in Next.js (App Router)

* **Server Components**: In Next.js 13+ App Router, most data fetching is handled **on the server** with `async` components — so you often don’t even need `useEffect`.
* **Suspense** is baked in — you can wrap sections of your UI with `<Suspense>` to stream partial results while waiting for data.

Example:

```jsx
import { Suspense } from "react";
import ProductList from "./ProductList";

export default function Page() {
  return (
    <div>
      <h1>Products</h1>
      <Suspense fallback={<p>Loading products...</p>}>
        <ProductList />
      </Suspense>
    </div>
  );
}
```

---

✅ **In short:**

* Suspense = declarative async UI handling.
* In **React 19** → `use(fetchPromise)` makes data fetching suspend natively.
* In **Next.js App Router** → Suspense + streaming let you progressively render parts of a page.

---

Would you like me to also show the **difference between Suspense in Client vs Server Components** in Next.js? That’s where many people get tripped up.
