# Chapter 008: Hooks and Component Lifecycle

## Goals

Understand why React uses hooks, use state and effects safely, clean up subscriptions and timers, obey the Rules of Hooks, and extract reusable behavior into a custom hook.

## 1. What is a hook?

A hook is a React function that lets a function component use React features. Hook names begin with `use`, such as `useState`, `useEffect`, and `useRef`.

```tsx
import { useState } from 'react';

function ExpandableTip() {
  const [expanded, setExpanded] = useState(false);
  // The returned UI can use expanded and update it from an event.
  return null;
}
```

React associates hook state with the component's render order. That is why the Rules of Hooks matter.

## 2. The Rules of Hooks

Call hooks:

- At the top level of a React function component or another custom hook.
- In the same order on every render.

Do not call a hook inside an `if`, loop, nested callback, or ordinary helper function. A conditional can change which hook is called first and confuse React's state tracking.

Incorrect:

```js
if (isSignedIn) {
  const [profile, setProfile] = useState(null); // Do not do this
}
```

Correct: call it unconditionally and conditionally render based on its value:

```js
const [profile, setProfile] = useState(null);
if (!isSignedIn) return <SignInScreen />;
```

## 3. What an effect is for

`useEffect` synchronizes a component with something outside React, such as a timer, subscription, event source, or network connection. It is not a general-purpose place for every calculation.

```tsx
import { useEffect, useState } from 'react';

function ClockLabel() {
  const [now, setNow] = useState(() => new Date());

  useEffect(() => {
    const timerId = setInterval(() => setNow(new Date()), 1000);
    return () => clearInterval(timerId);
  }, []);

  return <Text>{now.toLocaleTimeString()}</Text>;
}
```

The effect starts a timer after rendering. Its cleanup clears that timer when the component is removed. Without cleanup, repeated mounts can leave multiple timers running.

## 4. Dependencies describe what an effect reads

An effect dependency array tells React when to re-run the effect. Include every reactive value used by the effect. A linter can help identify missing dependencies.

```tsx
useEffect(() => {
  const unsubscribe = subscribeToRoom(roomId, handleMessage);
  return unsubscribe;
}, [roomId, handleMessage]);
```

When `roomId` or `handleMessage` changes, React cleans up the old subscription and creates the new one. If a function is recreated on every render and causes unnecessary work, first consider moving it inside the effect or restructuring the code. Do not silence dependency warnings without understanding the behavior.

Common patterns:

- No dependency array: run after every committed render. This is uncommon and can create loops if it updates state.
- Empty array `[]`: synchronize once for the component's mount period, with cleanup on removal. Development checks may intentionally run setup and cleanup more than once to find bugs.
- `[value]`: re-run after `value` changes.

## 5. Avoid effects for values you can calculate

If a value is a direct transformation of props or state, calculate it during rendering.

Avoid storing a second copy:

```tsx
// Usually unnecessary: an effect can briefly leave the count behind the tasks.
useEffect(() => {
  setOpenCount(tasks.filter(task => !task.done).length);
}, [tasks]);
```

Prefer:

```tsx
const openCount = tasks.filter(task => !task.done).length;
```

Effects are for synchronization, not for making React state imitate a value that is already available.

## 6. Handle asynchronous work thoughtfully

Effects can start asynchronous work, but the effect callback itself should not be declared `async` because it must return either nothing or a cleanup function. Define an async function inside it. Also prevent old results from replacing newer data after inputs change or a screen unmounts.

```tsx
useEffect(() => {
  let ignore = false;

  async function load() {
    try {
      const result = await fetchProfile(userId);
      if (!ignore) setProfile(result);
    } catch (error) {
      if (!ignore) setError('Could not load profile');
    }
  }

  load();
  return () => { ignore = true; };
}, [userId]);
```

For real data loading, consider the data-fetching tools supported by the app's framework. The example shows cleanup logic, not a complete caching or cancellation solution.

## 7. Extract a custom hook

A custom hook shares stateful logic between components. It can call other hooks and must follow the same hook rules.

```tsx
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);
  const increment = () => setCount(value => value + 1);
  const decrement = () => setCount(value => value - 1);
  return { count, increment, decrement };
}

function ScoreScreen() {
  const { count, increment } = useCounter();
  return (
    <Pressable onPress={increment}>
      <Text>Score: {count}</Text>
    </Pressable>
  );
}
```

Custom hooks share logic, not one shared state instance. Calling `useCounter()` in two components gives each component its own counter unless the hook deliberately connects to shared state.

## Exercises

1. Why should a hook not be called inside a conditional branch?
2. An effect opens a subscription. What should it return, and why?
3. If `fullName` is `firstName + ' ' + lastName`, should you usually store `fullName` in state and synchronize it with an effect?
4. What does `[roomId]` tell React for an effect that subscribes to a room?
5. Does calling the same custom hook from two components automatically give them shared state?

### Exercise answers

1. Hooks must be called in the same order on every render so React can associate each hook with the correct state.
2. It should return a cleanup function that unsubscribes, preventing stale listeners and resource leaks when dependencies change or the component is removed.
3. Usually no. Calculate `const fullName = firstName + ' ' + lastName;` during render so it cannot become stale.
4. Recreate the synchronization when `roomId` changes, cleaning up the previous subscription first.
5. No. Each component call owns its own hook state unless the hook uses an explicit shared store or context.

## Challenge: safe timer hook

Write a `useElapsedSeconds` hook. It should start from zero, increase once per second while its component is mounted, clear its timer on cleanup, and return the elapsed count. Use it in a component that displays “Time: N seconds”.

### Challenge answer

```tsx
function useElapsedSeconds() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setSeconds(value => value + 1);
    }, 1000);

    return () => clearInterval(id);
  }, []);

  return seconds;
}

function ElapsedLabel() {
  const seconds = useElapsedSeconds();
  return <Text>Time: {seconds} seconds</Text>;
}
```

The functional state update uses the latest value. The cleanup prevents the interval from continuing after the component is removed.

## Key takeaway

Hooks let function components use React state and synchronization. Call hooks consistently at the top level. Use effects to connect to external systems, clean up what they start, and calculate derived values directly instead of creating redundant state.

## References

- [React: Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [React: useEffect](https://react.dev/reference/react/useEffect)
- [React: Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
