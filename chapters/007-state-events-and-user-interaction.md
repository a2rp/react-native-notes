# Chapter 007: State, Events, and User Interaction

## Goals

Learn how React state represents changing information, how React Native controls report taps and text entry, and how to update arrays and objects without mutation.

## 1. State is the current memory of the UI

Props describe information supplied to a component. State describes information that can change while the component is in use. When state changes, React calls the component again and updates the UI to match the new value.

```tsx
import { useState } from 'react';
import { Pressable, Text, View } from 'react-native';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Count: {count}</Text>
      <Pressable onPress={() => setCount(previous => previous + 1)}>
        <Text>Add one</Text>
      </Pressable>
    </View>
  );
}
```

`useState(0)` creates state with an initial value of zero. It returns the current value and a setter. Call the setter in response to an event; do not assign to the state variable directly.

## 2. State is a snapshot

Each render receives a snapshot of state. Calling a setter requests another render; it does not change the constant from the current render immediately.

```js
function handlePress() {
  setCount(count + 1);
  // `count` here is still the value from this render.
}
```

When a new state depends on the previous state, use an updater function:

```js
setCount(previous => previous + 1);
```

This avoids calculating from a stale snapshot when updates are queued close together.

## 3. Handle presses

`Pressable` supports press interactions and works with many child components. Provide a function to `onPress`; do not call the function while rendering.

```tsx
<Pressable onPress={saveNote} accessibilityRole="button">
  <Text>Save note</Text>
</Pressable>
```

Correct: `onPress={saveNote}` passes the function. Usually incorrect: `onPress={saveNote()}` calls it immediately during render. If you need arguments, wrap the call in a function: `onPress={() => removeNote(note.id)}`.

Use a descriptive action label and make the target large enough to tap comfortably. Accessibility and touch feedback are covered in later chapters.

## 4. Controlled text input

A controlled `TextInput` gets its current text from React state. Its `onChangeText` handler stores new text.

```tsx
function NameForm() {
  const [name, setName] = useState('');

  return (
    <View>
      <TextInput
        value={name}
        onChangeText={setName}
        placeholder="Enter your name"
        autoCapitalize="words"
      />
      <Text>Hello, {name || 'friend'}!</Text>
    </View>
  );
}
```

The displayed greeting follows the input because both use the same state. For forms, keep one state value per field or use an object when the fields belong together. Validation should explain what needs to change; do not silently discard the user's input.

## 5. Update objects immutably

React uses identity to detect changes. Do not mutate an object already stored in state. Make a new object with the changed property.

```js
const [settings, setSettings] = useState({ sound: true, theme: 'light' });

function turnSoundOff() {
  setSettings(previous => ({ ...previous, sound: false }));
}
```

The spread copies the existing properties; the next value replaces `sound`. The previous object remains unchanged.

## 6. Update arrays immutably

For common operations, use array methods that create new arrays:

```js
// Add one item
setNotes(previous => [...previous, newNote]);

// Remove an item by id
setNotes(previous => previous.filter(note => note.id !== idToRemove));

// Replace a changed item
setNotes(previous => previous.map(note =>
  note.id === changedNote.id ? changedNote : note
));
```

Avoid calling `push`, `splice`, or assigning `notes[index] = ...` on the state array. Those operations mutate the existing array. If an array update is confusing, write a small pure helper function and test it separately.

## 7. Derived values do not need duplicate state

If a value can be calculated from existing state, usually calculate it during render instead of storing a second copy that can get out of sync.

```tsx
const [tasks, setTasks] = useState<Task[]>([]);
const unfinishedCount = tasks.filter(task => !task.done).length;
```

Do not separately update `unfinishedCount` every time `tasks` changes unless measurement proves the calculation is expensive enough to optimize. Start with the clearest correct code.

## 8. Reset and preserve state intentionally

State belongs to a component's place in the rendered tree. Removing a component or changing its key can reset its state. This is useful for clearing a form after submission, but surprising if the component is accidentally unmounted while switching screens. Store data at the level where it needs to persist.

## Exercises

1. Write a state update that subtracts one from a counter using the previous value.
2. Why should `onPress={submitForm()}` usually be changed to `onPress={submitForm}`?
3. Add a `done` property update for the task with a matching `id`, without mutating the old array.
4. A controlled `TextInput` shows no characters while typing. Which two props are commonly missing or incorrectly connected?
5. You store both `tasks` and `openTaskCount` in state. What simpler approach can avoid inconsistent values?

### Exercise answers

1. `setCount(previous => previous - 1);`
2. `submitForm()` calls the function during render. `onPress={submitForm}` passes the function so it runs when pressed.
3. `setTasks(previous => previous.map(task => task.id === id ? { ...task, done: true } : task));`
4. The `value` prop should receive the state value, and `onChangeText` should update that same state.
5. Derive it: `const openTaskCount = tasks.filter(task => !task.done).length;`

## Challenge: add and finish tasks

Build the state logic for a small task list. Store objects with `id`, `title`, and `done`. Write three functions: add a trimmed non-empty title, toggle one item by id, and remove one item by id. Do not mutate the existing array.

### Challenge answer

```tsx
type Task = { id: string; title: string; done: boolean };

const [tasks, setTasks] = useState<Task[]>([]);

function addTask(rawTitle: string) {
  const title = rawTitle.trim();
  if (!title) return;

  setTasks(previous => [
    ...previous,
    { id: `${Date.now()}-${Math.random()}`, title, done: false },
  ]);
}

function toggleTask(id: string) {
  setTasks(previous => previous.map(task =>
    task.id === id ? { ...task, done: !task.done } : task
  ));
}

function removeTask(id: string) {
  setTasks(previous => previous.filter(task => task.id !== id));
}
```

For a real application, use an ID strategy appropriate to the app and data source. `Date.now()` plus randomness is enough to demonstrate stable identifiers in this small example, not a universal database ID system.

## Key takeaway

State is a snapshot that drives the interface. Use event handlers to request updates, functional setters when the next value depends on the previous one, and immutable object or array operations so React can detect changes predictably.

## References

- [React: State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [React: Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)
- [React: Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)
- [React Native: Pressable](https://reactnative.dev/docs/pressable)
- [React Native: TextInput](https://reactnative.dev/docs/textinput)
