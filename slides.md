---
theme: default
background: https://images.unsplash.com/photo-1633356122544-f134324a6cee?w=1920
title: Web Development & React Workshop
info: |
  ## Web Development & React Workshop
  Learn HTML, CSS, JavaScript, and React from the ground up.

  Build real applications with modern web technologies.
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
duration: 90min
---

# Web Development & React Workshop

From Zero to Hero: Building Modern Web Applications

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press Space for next page <carbon:arrow-right class="inline"/>
  </span>
</div>

---
transition: fade-out
---

# Understanding the Web

## When You Enter a URL

### What is a Site?

Informally, a site is a website, which is a collection of web pages served from the same domain and maintained by a single organization.

### What is a Web Page?

A web page is a document that can be displayed in a web browser.

These documents are typically written in HTML and can include:
- **Style information:** Defined using CSS to control the visual presentation of the page
- **Scripts:** Often written in JavaScript, these add interactivity and dynamic behavior to the page
- **Media:** Such as images, sounds, and videos, which enhance the content

---

# HTML Basics: Structure Tags

| Tag      | Purpose                     | Example                               |
| -------- | --------------------------- | ------------------------------------- |
| `<html>` | Root of the page            | `<html lang="en"> ... </html>`        |
| `<head>` | Metadata (title, CSS, etc.) | `<head><title>My Page</title></head>` |
| `<body>` | Main content                | `<body> ... </body>`                  |
| `<div>`  | Generic container           | `<div class="box"></div>`             |
| `<span>` | Inline container            | `<span>word</span>`                   |

---

# HTML: Content Tags

| Tag                | Purpose            | Example                       |
| ------------------ | ------------------ | ----------------------------- |
| `<h1>` to `<h6>`   | Headings           | `<h1>Main Title</h1>`         |
| `<p>`              | Paragraph          | `<p>This is a paragraph.</p>` |
| `<b>` / `<strong>` | Bold / Important   | `<strong>Important!</strong>` |

---

# HTML: Form Tags

| Tag          | Purpose         | Example                                  |
| ------------ | --------------- | ---------------------------------------- |
| `<form>`     | Form wrapper    | `<form action="/submit">...</form>`      |
| `<input>`    | Input field     | `<input type="text" placeholder="Name">` |
| `<textarea>` | Multi-line text | `<textarea></textarea>`                  |
| `<select>`   | Dropdown        | `<select><option>Yes</option></select>`  |
| `<button>`   | Button          | `<button>Click</button>`                 |
| `<label>`    | Label for input | `<label for="name">Name</label>`         |

---

# HTML: Semantic Tags

| Tag         | Purpose             | Example                        |
| ----------- | ------------------- | ------------------------------ |
| `<header>`  | Top section         | `<header>Logo</header>`        |
| `<nav>`     | Navigation bar      | `<nav>Links</nav>`             |
| `<main>`    | Main content        | `<main>...</main>`             |
| `<section>` | Page section        | `<section>About</section>`     |
| `<article>` | Independent content | `<article>Blog post</article>` |
| `<footer>`  | Bottom section      | `<footer>© 2025</footer>`      |

---

# HTML: Meta & Resource Tags

| Tag        | Purpose           | Example                                    |
| ---------- | ----------------- | ------------------------------------------ |
| `<script>` | Add JS            | `<script src="app.js"></script>`           |
| `<link>`   | Link CSS          | `<link rel="stylesheet" href="style.css">` |
| `<meta>`   | Page info         | `<meta charset="UTF-8">`                   |
| `<title>`  | Browser tab title | `<title>My Page</title>`                   |

---
layout: center
class: text-center
---

# CSS Basics

Styling Your Web Pages

---

# Where to Write CSS

### External CSS
```html
<link rel="stylesheet" href="style.css">
```

### Internal CSS
```html
<style>
  body { background: black; color: white; }
</style>
```

### Inline CSS
```html
<p style="color:red;">Text</p>
```

---

# CSS Selectors

| Selector  | Targets                  | Example                             |
| --------- | ------------------------ | ----------------------------------- |
| `p`       | All `<p>` elements       | `p { color: red; }`                 |
| `.class`  | Elements with that class | `.card { border: 1px solid #ccc; }` |
| `#idName` | Element with that ID     | `#main { background: blue; }`       |
| `div p`   | `<p>` inside `<div>`     | `div p { color: gray; }`            |
| `*`       | Everything               | `* { margin: 0; }`                  |

---

# JavaScript Crash Course

## 1. Variables
```js {all|1|2-3|4}
const name = "John";      // Can't reassign (use this most)
let age = 25;             // Can reassign
age = 26;                 // Works with let
// name = "Mike";         // Error with const
```

## 2. Functions
```js {all|1-3|5-8|10-13}
// Regular function
function greet(name) {
  return "Hello " + name;
}

// Arrow function (shorter)
const greet = (name) => {
  return "Hello " + name;
}

// Even shorter (implicit return)
const greet = (name) => "Hello " + name;
```

---

# JavaScript Crash Course (continued)

## 3. Template Literals
```js {all|1-2|4-5|7-8}
const name = "John";
const age = 25;

// Old way
"Hello " + name + ", you are " + age;

// New way (easier!)
`Hello ${name}, you are ${age}`;
```

## 4. Objects
```js {all|1-5|7-9}
const user = {
  name: "John",
  age: 25,
  email: "john@example.com"
};

// Access
user.name        // "John"
user["age"]      // 25
```

---

# JavaScript Crash Course (continued)

## 5. Arrays
```js {all|1|3-4}
const numbers = [1, 2, 3, 4, 5];

numbers[0]       // 1 (first item)
numbers.length   // 5
```

## 6. Array Methods (Important!)
```js {all|1|3-4|6-7|9-10}
const numbers = [1, 2, 3];

// map - Transform each item
numbers.map(n => n * 2);           // [2, 4, 6]

// filter - Keep items that match condition
numbers.filter(n => n > 1);        // [2, 3]

// find - Get first match
numbers.find(n => n === 2);        // 2
```

---

# JavaScript Crash Course (continued)

## 7. Destructuring
```js {all|1-2|4-6}
// Array destructuring
const [first, second] = [1, 2, 3];
// first = 1, second = 2

// Object destructuring
const user = { name: "John", age: 25 };
const { name, age } = user;
// name = "John", age = 25
```

## 8. Spread Operator (...)
```js {all|1-2|4-5}
const arr1 = [1, 2];
const arr2 = [...arr1, 3, 4];      // [1, 2, 3, 4]

const obj1 = { name: "John" };
const obj2 = { ...obj1, age: 25 }; // { name: "John", age: 25 }
```

---

# JavaScript Crash Course (continued)

## 9. Conditional (Ternary)
```js {all|1-2|4}
// Instead of if/else
const status = age >= 18 ? "adult" : "minor";

// Breakdown: condition ? ifTrue : ifFalse
```

## 10. Promises & Async/Await
```js {all|1-3|5-9}
// Promise
fetch('/api/data')
  .then(response => response.json())
  .then(data => console.log(data));

// Async/Await (cleaner)
const getData = async () => {
  const response = await fetch('/api/data');
  const data = await response.json();
  console.log(data);
};
```

---

# JavaScript Crash Course (continued)

## 11. Optional Chaining (?.)
```js {all|1|3|4}
const user = { name: "John" };

user.address.city        // Error if address doesn't exist
user.address?.city       // undefined (safe)
```

## 12. Nullish Coalescing (??)
```js {all|1|3|4}
const name = null;

name || "Guest"          // "Guest" (but also triggers on 0, false, "")
name ?? "Guest"          // "Guest" (only null/undefined)
```

**That's it! These are 90% of what you'll use in React.**

---

# Understanding Web Documents

So you now know (JS, HTML, CSS).

Each page you enter is a document!

A document will be defined like this:

```html {all|1|2|3-6|7-11|12}
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>My React App</title>
  </head>
  <body>
    <div id="root"></div>
    <script src="/src/main.jsx"></script>
  </body>
</html>
```

---

# Website Structure

If you have a website:

```
landingpage.html
index.html
products.html
hello.html
```

Each one will be defined like that: DOCTYPE then html inside it. So the web page top element will be `<html> things go here </html>` for each file (landingpage.html, index.html, ...).

| Term              | What it is                 | Wrapped by `<html>`         |
| ----------------- | -------------------------- | --------------------------- |
| Web Page          | Single HTML document       | Yes                         |
| Website           | Collection of web pages    | No (each page separately)   |
| SPA (React, etc.) | One HTML + JS updates view | One main `<html>`           |

---

# The DOM (Document Object Model)

But the browser doesn't just read HTML as plain text - it interprets it.

When the browser loads an HTML document, it converts it into a structured representation called the **DOM (Document Object Model)**.

The DOM is like a tree structure that represents every element (like `<div>`, `<p>`, `<img>`) as a node in memory.

This allows JavaScript to easily find, modify, or remove elements on the page.

---

# DOM Structure

The DOM is a programming interface (an API) for web documents.

It represents the HTML structure of a page as a tree of nodes and objects.

```html {all|1-6}
<html>
  <body>
    <h1>Hello</h1>
    <p>World</p>
  </body>
</html>
```

```
Document
 └── html
      └── body
           ├── h1
           │    └── "Hello"
           └── p
                └── "World"
```

JavaScript can access and modify this tree using the DOM API:
```js
document.querySelector("h1").textContent = "Hi!";
```

---
layout: center
class: text-center
---

# HTML vs CSS vs JavaScript

The Three Pillars

---

# The Difference

**HTML:** Structure (the skeleton)

**CSS:** Style (the skin and clothes)

**JavaScript:** Behavior (the muscles and brain)
---
layout: image
image: ./html_css_js.avif
class: flex items-center
-
---
---
layout: center
class: text-center
---

# Building with Vanilla JavaScript

---

# The Problem: Repetitive Code

Suppose you want to build something with 12 cards.

As a human, you're smart - you see that things are similar. You can think of those cards as functions, and just the parameters would change, right?

So for 4 + 4 + 4 = 12 cards, you would write the HTML, CSS, and JS for each, right?

**Catch:** We can do that in JS!
---

# Creating Cards with JavaScript

```js {all|1-10|12-16|18-20}
// Function = template for a card
function createCard({ title, image, description }) {
  const div = document.createElement('div');
  div.className = 'card';
  div.innerHTML = `
    <img src="${image}" alt="${title}" width="100%">
    <h3>${title}</h3>
    <p>${description}</p>
  `;
  return div;
}

// Data (parameters)
const cardsData = [
  { title: 'Card 1', image: 'img1.png', description: 'This is card one.' },
  { title: 'Card 2', image: 'img2.png', description: 'This is card two.' },
  // ...you can add 10 more easily
];

// Generate all cards
const container = document.getElementById('cards');
cardsData.forEach(card => container.appendChild(createCard(card)));
```

---

# The Concept

We're abstracting HTML into reusable JS functions, just like how React components work - except manually.

So your logic like:

> "I can just make a `createCard()` function and render cards with data"

is perfectly valid - that's how React itself works under the hood.

---

# Why This Becomes Painful

```js {all|1}
container.appendChild(createCard(...))
```

But that will be painful as the app grows.

Now imagine:
- You need to **update a card** when the user clicks "Like"
- You need to **remove one card** when the backend says it's deleted
- You have **nested components** (Card → Button → Counter → Modal)
- You have **global data** (user login state, language, theme, etc.)

---

# The Vanilla JS Problem

In pure JS, you'd have to:

1. Manually find and modify DOM nodes
2. Write a lot of `querySelector`, `appendChild`, `innerHTML = ""` code
3. Keep track of what changed and what didn't

That gets hard to maintain very quickly.

---
layout: center
class: text-center
---

# Why React?

---

# Why React?

Remember, you can do that with vanilla JS - React or any library will just save your time (make you lazy).

That's why we recommend **mastering JS** and **mastering the DOM** first.

### What React Does Differently

With React, you **don't manually manipulate the DOM**.

You describe what the UI should look like, and React updates it automatically when the data (state) changes.

---

# React Makes You Think in Components

Instead of writing:
```js {all|1-3}
createCard()
createHeader()
createFooter()
```

You write:
```jsx {all|1-3}
<Card />
<Header />
<Footer />
```

Each component is **self-contained**:
- Has its own HTML (JSX)
- Its own styles
- Its own logic (state, effects)
- Can be reused easily

---

# React Components

Here React (or any library you would use) comes to your rescue: "Hey! I'm here to do that for you!"

You can define a **Component** - a function with custom rules as you said - and you can pass parameters to it (we call them **props** here), but with some rules:

1. Start naming your Component with an **uppercase letter**

---

# React Components: Key Features

### 1. Encapsulation & Reusability
Create self-contained UI units that can be reused anywhere.

```jsx {all|1-3|4-6}
function Button({ label }) {
  return <button>{label}</button>;
}
// Use it multiple times
<Button label="Submit" />
<Button label="Cancel" />
```

---

# 2. UI Rendering

Display interface elements using JSX.

```jsx {all|1-7}
function UserCard({ name, role }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{role}</p>
    </div>
  );
}
```

---

# 3. State Management

Track and update dynamic data.

```jsx {all|1-4}
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

---

# 4. Props (Data Flow)

Pass data from parent to child components.

```jsx {all|1-3|5-7}
function Parent() {
  return <Child message="Hello!" />;
}

function Child({ message }) {
  return <p>{message}</p>;
}
```

---

# 5. Event Handling

Respond to user interactions.

```jsx {all|1-4}
function Form() {
  const handleSubmit = () => alert('Submitted!');
  return <button onClick={handleSubmit}>Submit</button>;
}
```

---

# 6. Lifecycle Management

Run code at specific times (mount, update, unmount).

```jsx {all|1-6}
function DataFetcher() {
  useEffect(() => {
    fetchData(); // Runs on mount
    return () => cleanup(); // Runs on unmount
  }, []);
}
```

---

# 7. Composition

Build complex UIs from simple components.

```jsx {all|1-8}
function App() {
  return (
    <Page>
      <Header />
      <Content />
      <Footer />
    </Page>
  );
}
```

---
layout: center
class: text-center
---

# Planning Your React App

---

# Identifying Components

After you understand that, let's look at our app to choose our components.

Suppose you want to build this - your designer gives you this design.

**First question:** What are the possible components?

---
layout: image-right
image: ./componentsbefore.png
class: flex items-center
---

# Component Design

Looking at the design, we can identify several distinct UI elements that could become components.

---
layout: image-right
image: ./components-splitting.png
class: flex items-center
---

# Component Breakdown

Breaking down the interface into reusable components.

---

# Our Components

So: **CardList**, **Card**, **SearchCard** (which is two components: **Button** and **Search** component)

**Second question:** Do those components communicate with each other? **Yes.**

How do they communicate? Do they need each other (in data terms)? **Yes!**

---
layout: center
class: text-center
---

# Understanding State

---

# Introducing the State Problem

Whenever data changes for any reason (the user will be the reason most of the time), of course you don't want to refresh your webpage each time the user does some action, right?

This is what we call **state** - the state of a thing (if it changes, change the UI; else, keep it).

We call something **stateful** if it does that; else we call it **stateless**.

So of course you want your components in this case to be **stateful** - so how?

---

# Introducing Hooks

**Hooks** are special functions in React that let you use state and other React features in functional components.

They "hook into" React's capabilities without needing class components.

Examples include:
- `useState` (for state)
- `useEffect` (for side effects)
- `useContext` (for context)

---

# Solution 1: useState Hook

```jsx {all|1}
const [state, setState] = useState(initialValue);
```

Default param value is `undefined` (not `null`)

**Example:**
```jsx {all|1}
const [count, setCount] = useState(0);
```

---

# Solution 2: useEffect for Side Effects

Run code when certain values change.

**Examples:**
- Fetching data when a user ID changes
- Setting up a timer
- Updating the document title
- Subscribing to external data sources

```jsx {all|1-4}
// useEffect example - refetch when ID changes
useEffect(() => {
  fetchData(userId);
}, [userId]); // Runs when userId changes
```

---

# Solution 3: useContext for Global State

Share data across components without passing props down manually.

```jsx {all|1-2|4-7|9-10}
// Create context
const ThemeContext = createContext();

// Provider (wraps your app)
<ThemeContext.Provider value="dark">
  <App />
</ThemeContext.Provider>

// Consumer (any child component)
const theme = useContext(ThemeContext); // Gets "dark"
```

**Or use external libraries:** Redux, Zustand, etc.

---

# Component Communication Structure

Now we know our components and we know communication between them:

```
App (Parent)
├── State:
│   ├── searchQuery (string) - what user types
│   ├── cards (array) - all card data
│   └── filteredCards (array) - cards matching search
│
├── SearchCard
│   ├── SearchInput
│   │   └── Props: value, onChange
│   └── Button
│       └── Props: onClick, label
│
└── CardList
    ├── Props: cards (filteredCards from parent)
    └── Card (multiple instances)
        └── Props: title, description, image, etc.
```

---

# Data Flow Summary

1. User types → SearchInput updates App's `searchQuery`
2. App filters `cards` → creates `filteredCards`
3. `filteredCards` passed to CardList
4. CardList renders multiple Cards

---
layout: center
class: text-center
---

# Getting Started: Setting Up React

---

# Installation Steps

First, we need to install npm. Then, after installing npm, we need to initialize our React project:

```shell
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

---

# Understanding the Directory Structure

- **`/public`** will be the root of your assets (images, etc.)
- **`/src`** will be your code base, so you will use it (or its subdirectories) most of the time (95%)
- **`package.json`** will contain your project dependencies
- **`node_modules`** is the installed dependencies directory

---
layout: image-right
image: ./directory-new.png
class: flex items-center
---

# Project Structure

Understanding the folder organization of your React project.

---

# Understanding package.json

When you give this project to your friend, you won't give them `node_modules` because it's so big.

You will give them `package.json` and they will just do `npm install`.

---

# Understanding ESLint

You may see **ESLint**, which is a linter. A linter is a tool that will define rules for your project.

For example, you don't want your team to:
1. Push `console.log()` to your codebase
2. Push comments to your codebase
3. Break rules like type checking or anything that can be determined

So you will use that instead of checking the code of your team one by one.

With that, we understand the initialized project by React.

---
layout: center
class: text-center
---

# Coding Your First Components

Example: Task Manager App

---


```jsx {all|1-3|5-6|8-10|12-17|19-24|26-31}
import { CheckCircle, Circle, Trash2 } from 'react-feather';
import { useTaskContext } from '../context/TaskContext';
import "./TaskCard.css";

export const TaskCard = ({ task }) => {
  const { toggleTask, deleteTask } = useTaskContext();

  return (
    <div className="task-card">
      <button onClick={() => toggleTask(task.id)} className="task-checkbox">
        {task.completed ? (
          <CheckCircle className="icon icon-check" />
        ) : (
          <Circle className="icon icon-circle" />
        )}
      </button>

      <span className={task.completed ? 'task-title completed' : 'task-title'}>
        {task.title}
      </span>

      <button onClick={() => deleteTask(task.id)} className="task-delete">
        <Trash2 className="icon icon-delete" />
      </button>
    </div>
  );
};
```

---

# TaskList.jsx
```jsx {all|1-4|6-8|10-16|18-24}
import { Loader } from 'react-feather';
import { useTaskContext } from '../context/TaskContext';
import { TaskCard } from './TaskCard';
import "./TaskList.css";

export const TaskList = () => {
  const { tasks, loading, error } = useTaskContext();

  if (loading) {
    return (
      <div className="loading-container">
        <Loader className="icon icon-loading" />
      </div>
    );
  }

  if (error) {
    return (
      <div className="error-message">
        {error}
      </div>
    );
  }
```

---



```jsx
  if (tasks.length === 0) {
    return (
      <div className="empty-state">
        No tasks yet. Add one to get started!
      </div>
    );
  }

  return (
    <div className="task-list">
      {tasks.map(task => (
        <TaskCard key={task.id} task={task} />
      ))}
    </div>
  );
};
```

---


```jsx {all|1-4|6-8|10-30}
import { useTaskContext } from '../context/TaskContext';
import { AddTaskForm } from './AddTaskForm';
import { TaskList } from './TaskList';
import "./TaskBoard.css";

export const TaskBoard = () => {
  const { tasks } = useTaskContext();
  const completedCount = tasks.filter(task => task.completed).length;

  return (
    <div className="task-board">
      <div className="board-header">
        <h2 className="board-title">My Tasks</h2>
        <p className="board-stats">
          {completedCount} of {tasks.length} completed
        </p>
      </div>

      <div className="form-container">
        <AddTaskForm />
      </div>

      <TaskList />
    </div>
  );
};
```

---

# AddTaskForm.jsx (Wrong vs Correct)

```jsx {all|6-9|11-13}
import React, { useState } from 'react';
import { Plus } from 'react-feather';
import { useTaskContext } from '../context/TaskContext';
import "./AddTaskForm.css";

export const AddTaskForm = () => {
  // Wrong: let title = ''
  // then when you want to modify it you do title = 'Myname'
  // This won't trigger re-render!

  // Correct! Always use useState for dynamic data
  const [title, setTitle] = useState('');
  const { addTask } = useTaskContext();
```

---


```jsx {all|1-8|10-26}
  const handleSubmit = (e) => {
    e.preventDefault();
    if (title.trim()) {
      addTask(title.trim());
      setTitle('');
    }
  };

  return (
    <div className="add-task-form">
      <input
        type="text"
        value={title}
        onChange={(e) => setTitle(e.target.value)}
        placeholder="Add a new task..."
        className="task-input"
        onKeyDown={(e) => e.key === 'Enter' && handleSubmit(e)}
      />
      <button onClick={handleSubmit} className="add-button">
        <Plus className="icon" />
        Add
      </button>
    </div>
  );
};
```

---


```jsx {all|1-2|4-12|14-17|19-27}
import { useState, useEffect } from 'react';
import { TaskContext } from './TaskContext';

const mockTasks = [
  { id: 1, title: 'Complete workshop preparation', completed: false },
  { id: 2, title: 'Review React documentation', completed: true },
  { id: 3, title: 'Build sample project', completed: false },
  { id: 4, title: 'Prepare presentation slides', completed: false },
  { id: 5, title: 'Test demo application', completed: true }
];

const TaskS = ({ children }) => {
  // This is wrong! Why? Because tasks won't be reactive
  // const tasks = mockTasks;

  // Correct! Use useState for reactive data
  const [tasks, setTasks] = useState(mockTasks);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  // This is wrong! Why? It runs on every render = infinite loop
  // loadTasks();

  // Solution: Use useEffect to run once on mount
  useEffect(() => {
    loadTasks();
  }, []);
```

---

# TaskProvider.jsx - Load Function

```jsx {all|1-7|9-23}
  const loadTasks = () => {
    setLoading(true);
    setTimeout(() => {
      setTasks(mockTasks);
      setLoading(false);
    }, 500);
  };

  // Real API fetching example (commented out):
  // const fetchTasks = async () => {
  //   setLoading(true);
  //   setError(null);
  //   try {
  //     const response = await fetch('https://your-api.com/tasks');
  //     const data = await response.json();
  //     setTasks(data);
  //   } catch (err) {
  //     setError('Failed to load tasks. Please try again.');
  //   } finally {
  //     setLoading(false);
  //   }
  // };
```

---

# TaskProvider.jsx - CRUD Operations

```jsx {all|1-8|10-15|17-19}
  const addTask = (title) => {
    const newTask = {
      id: Date.now(),
      title,
      completed: false
    };
    setTasks([...tasks, newTask]);
  };

  const toggleTask = (id) => {
    setTasks(tasks.map(task =>
      task.id === id ? { ...task, completed: !task.completed } : task
    ));
  };

  const deleteTask = (id) => {
    setTasks(tasks.filter(task => task.id !== id));
  };
```

---

# TaskProvider.jsx - Return Provider

```jsx {all|1-5|7}
  return (
    <TaskContext.Provider value={{ tasks, loading, error, addTask, toggleTask, deleteTask }}>
      {children}
    </TaskContext.Provider>
  );
};

export const TaskProvider = TaskS;
```

---

# TaskContext.jsx

```jsx {all|1|3-4|6-11}
import React, { createContext, useContext } from 'react';

export const TaskContext = createContext();

export const useTaskContext = () => {
  const context = useContext(TaskContext);
  if (!context) {
    throw new Error('useTaskContext must be used within TaskProvider');
  }
  return context;
};
```

---
layout: center
class: text-center
---

# And now we have something that works!

That is good.

---
layout: center
class: text-center
---

# Common Problems You Will Face

---

# Problem 1: Fetching Without Side Effects

**This causes an infinite loop:**

```jsx {all|1-2|4-7}
function App() {
  const [data, setData] = useState([]);

  fetch('/api/data')
    .then(res => res.json())
    .then(setData); // Sets state → Component re-renders →
                    // Fetch again → Sets state → Re-render...
                    // INFINITE LOOP!

  return <div>{data}</div>;
}
```

---

# The Fix: useEffect

```jsx {all|1-2|4-8|10}
// Runs only when you want it to
function App() {
  const [data, setData] = useState([]);

  useEffect(() => {
    fetch('/api/data')
      .then(res => res.json())
      .then(setData);
  }, []); // Empty array = run ONCE on mount only

  return <div>{data}</div>;
}
```

---

# Problem 2: State Management

You will struggle with state management - it is an art to find the solution.

Some tips:
- Keep state as close as possible to where it's used
- Lift state up only when multiple components need it
- Use context for truly global state
- Consider state management libraries for complex apps

---

# Problem 3: Not Using Keys in Lists

**Wrong:**
```jsx {all|3}
{tasks.map(task => (
  <TaskCard task={task} />
))}
```

**Correct:**
```jsx {all|2}
{tasks.map(task => (
  <TaskCard key={task.id} task={task} />
))}
```

Keys help React identify which items have changed, been added, or removed.

---

# Problem 4: Mutating State Directly

**Wrong:**
```jsx {all|2-3}
const [items, setItems] = useState([1, 2, 3]);
items.push(4); // Directly mutating state
setItems(items); // React won't detect the change
```

**Correct:**
```jsx {all|2}
const [items, setItems] = useState([1, 2, 3]);
setItems([...items, 4]); // Create new array
```

---

# Problem 5: Using Index as Key

**Wrong:**
```jsx {all|2}
{tasks.map((task, index) => (
  <TaskCard key={index} task={task} />
))}
```

**Correct:**
```jsx {all|2}
{tasks.map(task => (
  <TaskCard key={task.id} task={task} />
))}
```

Using index as key can cause rendering issues when items are reordered or deleted.

---

# Problem 6: Forgetting Dependencies in useEffect

**Wrong:**
```jsx {all|4}
useEffect(() => {
  fetchUserData(userId);
}, []); // Missing userId dependency
```

**Correct:**
```jsx {all|4}
useEffect(() => {
  fetchUserData(userId);
}, [userId]); // Will re-run when userId changes
```

---

# Problem 7: Not Cleaning Up Effects

**Wrong:**
```jsx {all|2-4}
useEffect(() => {
  const interval = setInterval(() => {
    console.log('Running...');
  }, 1000);
  // No cleanup - interval keeps running even after unmount
}, []);
```

**Correct:**
```jsx {all|5-7}
useEffect(() => {
  const interval = setInterval(() => {
    console.log('Running...');
  }, 1000);

  return () => {
    clearInterval(interval); // Cleanup on unmount
  };
}, []);
```

---

# Problem 8: Incorrect Event Handler Syntax

**Wrong:**
```jsx {all|2}
// This calls the function immediately
<button onClick={handleClick()}>Click</button>
```

**Correct:**
```jsx {all|2|5}
// Pass the function reference
<button onClick={handleClick}>Click</button>

// Or use an arrow function if you need parameters
<button onClick={() => handleClick(id)}>Click</button>
```

---

# Problem 9: Not Handling Async Properly

**Wrong:**
```jsx {all|2-4}
const handleSubmit = async () => {
  const data = await fetchData();
  setData(data);
}; // No error handling
```

**Correct:**
```jsx {all|2-7}
const handleSubmit = async () => {
  try {
    const data = await fetchData();
    setData(data);
  } catch (error) {
    console.error('Error:', error);
    setError(error.message);
  }
};
```

---

# Problem 10: Conditional Hooks

**Wrong:**
```jsx {all|2-4}
function Component({ shouldFetch }) {
  if (shouldFetch) {
    useEffect(() => { /* ... */ }, []); // Hooks must be at top level
  }
}
```

**Correct:**
```jsx {all|2-6}
function Component({ shouldFetch }) {
  useEffect(() => {
    if (shouldFetch) {
      // Conditional logic inside the hook
    }
  }, [shouldFetch]);
}
```

---
layout: center
class: text-center
---

# Any Questions?

---

# What's Next?

Learn more concepts:
1. Local storage management
2. Session management
3. Authentication
4. Authorization
5. Routing (React Router)
6. Form handling and validation
7. API integration patterns
8. Performance optimization
9. Testing your components
10. Deployment strategies

---

# Additional Topics to Explore

**State Management Libraries:**
- Redux Toolkit
- Zustand
- Jotai
- Recoil

**Styling Solutions:**
- Tailwind CSS
- Styled Components
- CSS Modules
- Emotion

---

# Resources for Continued Learning

**Official Documentation:**
- React Docs: https://react.dev
- MDN Web Docs: https://developer.mozilla.org

**Practice Platforms:**
- Frontend Mentor
- CodePen
- CodeSandbox

**Community:**
- React Discord
- Stack Overflow
- Dev.to

---

# Best Practices Summary

1. **Component Design:** Keep components small and focused
2. **State Management:** Use local state when possible
3. **Performance:** Use React DevTools to identify bottlenecks
4. **Code Quality:** Use ESLint and Prettier
5. **Testing:** Write tests for critical components
6. **Accessibility:** Use semantic HTML and ARIA attributes
7. **Documentation:** Comment complex logic
8. **Version Control:** Commit frequently with clear messages

---

# Project Ideas to Practice

**Beginner:**
- Todo List
- Weather App
- Calculator
- Recipe Finder

**Intermediate:**
- Blog Platform
- E-commerce Store
- Social Media Feed
- Dashboard with Charts

**Advanced:**
- Real-time Chat App,Video Streaming Platform
---

# Tips for Success

1. **Start Small:** Don't try to build everything at once
2. **Read Errors Carefully:** Error messages often tell you exactly what's wrong
3. **Use Console.log:** Debug by logging state and props
4. **Break Things:** Learn by experimenting
5. **Ask Questions:** No question is too simple
6. **Build Projects:** Apply what you learn immediately
7. **Read Code:** Study other people's React projects
8. **Stay Updated:** React evolves - follow official channels

---

# Common Gotchas Recap

- Forgetting to use `key` prop in lists
- Mutating state directly instead of creating new objects
- Not providing dependency arrays in `useEffect`
- Calling functions immediately in event handlers
- Using index as key in dynamic lists
- Forgetting to clean up effects
- Not handling loading and error states
- Mixing up controlled and uncontrolled components

---

# React Developer Tools

Install React DevTools browser extension to:
- Inspect component hierarchy
- View and edit props and state
- Track component re-renders
- Profile performance
- Debug context values
- Inspect hooks

**Available for:**
- Chrome
- Firefox
- Edge

---

# Debugging Techniques

1. **Console Logging:**
```jsx
console.log('Current state:', tasks);
```

2. **React DevTools:**
- Inspect component tree
- View state and props

3. **Breakpoints:**
- Use browser debugger
- Set breakpoints in code

4. **Error Boundaries:**
- Catch and handle errors gracefully

---

# Performance Optimization

**Techniques:**
- Use `React.memo()` for expensive components
- Implement `useMemo()` for expensive calculations
- Use `useCallback()` for function references
- Lazy load components with `React.lazy()`
- Virtualize long lists
- Code splitting

**When to optimize:**
- After you have working code
- When you measure actual performance issues
- Not prematurely

---

# React vs Other Frameworks

**React:**
- Library, not framework
- Flexible, requires decisions
- Large ecosystem , JSX syntax

**Vue:**
- Progressive framework
- Template syntax , Easier learning curve

**Angular:**
- Full framework
- TypeScript by default , Enterprise-focused

**Choose based on:** Project needs, team experience, ecosystem

---

# TypeScript with React

Consider learning TypeScript for:
- Type safety
- Better IDE support
- Fewer runtime errors
- Better documentation
- Improved refactoring

**Example:**
```tsx
interface Task {
  id: number;
  title: string;
  completed: boolean;
}

const TaskCard: React.FC<{ task: Task }> = ({ task }) => {
  return <div>{task.title}</div>;
};
```

---

# Testing Your Components

**Testing Libraries:**
- Jest (test runner)
- React Testing Library
- Vitest

---

**What to Test:**
- Component renders correctly
- User interactions work
- Props are handled properly
- State updates correctly
- Edge cases

**Example:**
```jsx
test('renders task title', () => {
  render(<TaskCard task={{ id: 1, title: 'Test', completed: false }} />);
  expect(screen.getByText('Test')).toBeInTheDocument();
});
```

---

# Final Advice

**Remember:**
- Everyone starts as a beginner
- Making mistakes is part of learning
- The best way to learn is by building
- Don't compare your progress to others
- Ask for help when stuck
- Celebrate small wins
- Keep practicing consistently
- Stay curious and keep experimenting

---
layout: center
class: text-center
---

# Happy Coding!

Thank you for attending this workshop

**Questions? Let's discuss!**
