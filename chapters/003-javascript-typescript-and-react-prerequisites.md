# Chapter 003: JavaScript, TypeScript, and React Prerequisites

## Goals

This chapter refreshes the JavaScript and React ideas used throughout the course. You will practice values, arrays, objects, functions, modules, asynchronous work, components, props, and state. You do not need to memorize every detail before building an app; learn the basics and look up APIs as you work.

## 1. Values and variables

JavaScript values include strings, numbers, booleans, `null`, arrays, and objects. Prefer `const` when a variable name will not be reassigned. Use `let` when it will be reassigned. Avoid `var` in modern examples.

```js
const appName = 'Pocket Notes';
const maxNotes = 20;
let isOnline = false;

isOnline = true;
```

`const` prevents reassignment of the variable, but it does not freeze an object or array. Treat state values as immutable and create updated values instead of mutating them.

```js
const oldTags = ['work', 'ideas'];
const newTags = [...oldTags, 'travel'];
// oldTags is unchanged; newTags is ['work', 'ideas', 'travel']
```

## 2. Functions and arrow functions

Functions group behavior so you can name and reuse it.

```js
function formatGreeting(name) {
  return `Hello, ${name}!`;
}

const shortGreeting = name => `Hi, ${name}!`;

console.log(formatGreeting('Mina'));
console.log(shortGreeting('Leo'));
```

Use a descriptive name. Keep a function focused: one clear input-to-output calculation is easier to test than a function that fetches data, updates several values, and formats a screen all at once.

## 3. Arrays and objects

Apps often display a collection of records. Objects represent one record; arrays hold many records.

```js
const task = { id: 't1', title: 'Read chapter', done: false };
const tasks = [task, { id: 't2', title: 'Take a walk', done: true }];

const titles = tasks.map(item => item.title);
const openTasks = tasks.filter(item => !item.done);
const openCount = openTasks.length;
```

Common array tools:

- `map` transforms each element into a new array.
- `filter` keeps elements that pass a condition.
- `find` returns the first matching element, or `undefined`.
- `some` checks whether at least one element matches.
- `reduce` combines elements into one result.

For UI state, make a new array when adding or updating an item:

```js
const addedTasks = [...tasks, { id: 't3', title: 'Practice', done: false }];
const completedTasks = tasks.map(item =>
  item.id === 't1' ? { ...item, done: true } : item
);
```

## 4. Destructuring and modules

Destructuring pulls named values out of objects or arrays. Modules allow files to share code.

```js
const profile = { name: 'Sam', city: 'Pune' };
const { name, city } = profile;

export function getInitials(fullName) {
  return fullName
    .trim()
    .split(/\s+/)
    .map(part => part[0].toUpperCase())
    .join('');
}
```

Use it in another file:

```js
import { getInitials } from './name-utils';

console.log(getInitials('Sam Lee')); // SL
```

React Native projects commonly use `import` and `export`. Follow the module style already used in the project.

## 5. Promises and async/await

Network requests and file operations take time. JavaScript represents work that finishes later with Promises. `async` and `await` make Promise-based code easier to read.

```js
async function loadProfile() {
  const response = await fetch('https://example.com/profile');
  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }
  return response.json();
}
```

Call asynchronous code with error handling:

```js
try {
  const profile = await loadProfile();
  console.log(profile.name);
} catch (error) {
  console.error('Could not load profile', error);
}
```

An `await` expression belongs inside an `async` function unless the project supports top-level `await`. Mobile screens should show loading and error states while asynchronous work runs; do not assume the request succeeds instantly.

## 6. React components, props, and state

A React function component returns a description of UI. Props are inputs from a parent. State is information the component remembers and updates.

```jsx
import { useState } from 'react';
import { Pressable, Text, View } from 'react-native';

function ScoreButton({ label }) {
  const [score, setScore] = useState(0);

  return (
    <View>
      <Text>{label}: {score}</Text>
      <Pressable onPress={() => setScore(value => value + 1)}>
        <Text>Add point</Text>
      </Pressable>
    </View>
  );
}
```

The parent can reuse it with different props: `<ScoreButton label="Team A" />`. A child should not change its props. If data needs to be changed, the component that owns it should provide an event callback.

## 7. A quick JSX refresher

JSX looks like tags inside JavaScript. Put JavaScript expressions inside braces. Use a single parent wrapper for returned siblings, and use `className` only when a specific library expects it; React Native's core styling uses the `style` prop.

```jsx
const user = { name: 'Riya', unread: 3 };

function Welcome() {
  return (
    <View>
      <Text>Welcome, {user.name}</Text>
      {user.unread > 0 ? <Text>You have {user.unread} messages</Text> : null}
    </View>
  );
}
```

## 8. TypeScript: optional but useful

TypeScript adds type checking to JavaScript. It helps catch mistakes while editing, especially when data structures and component props grow. Learn basic types first; the project setup determines how TypeScript is configured.

```tsx
type Task = {
  id: string;
  title: string;
  done: boolean;
};

type TaskRowProps = {
  task: Task;
  onToggle: (id: string) => void;
};

function describeTask(task: Task): string {
  return task.done ? `${task.title} (done)` : task.title;
}
```

Types describe the shape of data. They do not validate untrusted server responses at runtime. Check external data before relying on its shape.

## Exercises

1. Given `const prices = [10, 25, 5]`, use `map` to create a new array with every price increased by 2.
2. Given an array of tasks, use `filter` to keep only unfinished tasks.
3. Why is `setCount(value => value + 1)` useful when the next state depends on the previous state?
4. What is the difference between a component prop and component state?
5. In TypeScript, define a `Book` type with `id`, `title`, and optional `author` string fields.

### Exercise answers

1. `const adjusted = prices.map(price => price + 2);` produces `[12, 27, 7]`.
2. `const unfinished = tasks.filter(task => !task.done);`
3. React can schedule state updates. The updater callback receives the latest previous value, so the calculation does not depend on a possibly outdated variable captured by the function.
4. Props are inputs supplied by a parent. State is data owned by a component (or another state owner) that can change over time and cause a render.
5. `type Book = { id: string; title: string; author?: string };`

## Challenge: derive a reading summary

Create an array of three book objects with `id`, `title`, and `read` fields. Write JavaScript expressions for the number read and the titles not yet read. Keep the original array unchanged.

### Challenge answer

```js
const books = [
  { id: 'b1', title: 'Small Habits', read: true },
  { id: 'b2', title: 'River Maps', read: false },
  { id: 'b3', title: 'Useful Plants', read: false },
];

const readCount = books.filter(book => book.read).length;
const unreadTitles = books.filter(book => !book.read).map(book => book.title);
```

`readCount` is `1`, and `unreadTitles` is `['River Maps', 'Useful Plants']`. `filter` and `map` return new arrays and do not mutate `books`.

## Key takeaway

React Native builds on JavaScript and React. Comfortable use of functions, arrays, objects, immutable updates, async code, JSX, props, and state makes mobile examples easier to understand. TypeScript can add helpful checks as projects grow.

## References

- [React: Describing the UI](https://react.dev/learn/describing-the-ui)
- [React: State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [TypeScript: Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
