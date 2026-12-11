# Chapter 001: Introduction to React Native

## Goals

By the end of this chapter, you can explain what React Native does, distinguish it from a website, identify the pieces of a small app, and describe when it is a useful choice.

## 1. What is React Native?

React Native is an open-source framework for building mobile applications with React. You write components and behavior in JavaScript or TypeScript; React Native connects those components to the platform's native user-interface building blocks. The same project can share much of its code across Android and iOS, while still allowing platform-specific behavior where needed.

The name can be confusing: React Native is related to React, but a React Native screen is not simply a web page displayed inside a browser. A web app commonly renders HTML elements such as `<div>` and `<p>`. A native app uses components such as `View` and `Text`, which map to native views on each platform.

```jsx
import { Text, View } from 'react-native';

export default function App() {
  return (
    <View>
      <Text>Hello from a mobile app!</Text>
    </View>
  );
}
```

Here, `View` is a container and `Text` displays text. They are React components, so you compose them, pass them props, and update them with state just as you do in React.

## 2. How the pieces fit together

Think of a simple app as four cooperating parts:

1. **Your app code** describes screens, reusable components, data, and interactions.
2. **React** builds a component tree and updates it when props or state change.
3. **React Native** translates that tree into platform UI and provides APIs for device features.
4. **Android or iOS** displays the interface and supplies capabilities such as the keyboard, camera, and notifications.

For example, a user types in a `TextInput`. Your component receives the change, stores the new value in state, and React renders the updated component tree. A native text-entry control displays the field and the operating system provides the keyboard.

This lets you share app logic and much of the interface. It does not mean every pixel or platform feature is automatically identical: screen sizes, system controls, permissions, and platform conventions can differ.

## 3. React Native compared with common options

| Approach | What you build | A useful fit |
| --- | --- | --- |
| Native Android and native iOS | Separate apps with each platform's native tools and languages | Deep platform-specific work or separate specialist teams |
| React Native | Mobile apps with React components and native platform UI | A shared React-oriented codebase for Android and iOS |
| Mobile website | A website opened in a mobile browser | Content and features that work well in a browser |
| Web view wrapper | A native shell that displays web content | Existing web content that must be packaged as an app |

These are choices, not a ranking. Select a solution based on the product, team skills, platform needs, and maintenance plan.

## 4. What you can build

React Native is used for many kinds of apps: a notes app, a store, an appointment scheduler, a chat interface, or an inventory tool. An app can use device features through React Native APIs or libraries, subject to platform permissions and library support.

Example: a small reading-list app could have:

- A list screen showing saved books.
- A form screen for adding a title.
- Local storage for keeping the list between launches.
- Optional account sync through a web API.

Start with the smallest useful feature. You do not need a server, navigation library, or complex state manager for a screen that only shows a greeting.

## 5. A first interactive example

This example shows a counter. It introduces a component, state, an event handler, and native components. It assumes a React Native project is already available; project setup comes in Chapter 004.

```jsx
import { useState } from 'react';
import { Pressable, StyleSheet, Text, View } from 'react-native';

export default function App() {
  const [count, setCount] = useState(0);

  function addOne() {
    setCount(currentCount => currentCount + 1);
  }

  return (
    <View style={styles.screen}>
      <Text style={styles.heading}>Books added: {count}</Text>
      <Pressable onPress={addOne} style={styles.button}>
        <Text style={styles.buttonText}>Add a book</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, alignItems: 'center', justifyContent: 'center', padding: 24 },
  heading: { fontSize: 22, marginBottom: 16 },
  button: { backgroundColor: '#2457c5', padding: 14, borderRadius: 8 },
  buttonText: { color: 'white', fontWeight: '600' },
});
```

What happens when the user presses the button?

1. `Pressable` calls `addOne`.
2. `setCount` stores the next count.
3. React renders the component again with the new value.
4. The text shows the updated count.

The state updater receives the previous value. This form is reliable when the next value depends on the current value.

## 6. Important vocabulary

- **Component:** A reusable piece of interface, usually a function that returns JSX.
- **JSX:** JavaScript syntax for describing a component tree.
- **Props:** Inputs passed from a parent component to a child.
- **State:** Data a component remembers and can update over time.
- **Render:** The process of describing the current UI from props and state.
- **Native module:** Code that exposes a platform capability to JavaScript.
- **Framework:** A set of tools and conventions that helps structure an application. Expo is a popular React Native framework; React Native can also be used without one.

## Exercises

Try answering before reading the solutions.

1. In your own words, what problem does React Native help solve?
2. Name two differences between a React Native interface and a typical HTML page.
3. In the counter example, which value changes after a press, and what causes the text to update?
4. A team has an existing website and only needs its pages to work on phones. Is React Native automatically the best choice? Explain.

### Exercise answers

1. It lets a team create mobile apps using React components and shared JavaScript or TypeScript code, while connecting to native platform UI and capabilities.
2. React Native uses components such as `View` and `Text`, and it renders through native platform UI rather than ordinary browser HTML elements.
3. The `count` state changes through `setCount`. React renders again using the new state, so the text changes.
4. Not necessarily. A responsive website may already meet the need. Choose React Native when the product needs an installed mobile app or app-like platform capabilities and the trade-offs fit the team.

## Challenge: plan a tiny app

Plan a two-screen “Daily Water” app. Write down the purpose of each screen, one piece of state, and one user action. Do not write a backend or add third-party libraries yet.

### Challenge answer

- **Today screen:** Displays “Glasses today: 0” and a button to add one glass.
- **History screen:** Shows a short list of previous daily totals.
- **State:** Today's glass count, initially `0`.
- **Action:** Pressing “Add a glass” increases the count by one.
- **First version boundary:** Keep the count in component state. Add persistent storage only after the simple interaction works.

## Key takeaway

React Native lets you build mobile interfaces with React concepts and platform-native UI components. Begin with a small component, understand its state and interactions, and add libraries or native features only when the app needs them.

## References

- [React Native: Introduction](https://reactnative.dev/docs/getting-started)
- [React Native: Core Components and APIs](https://reactnative.dev/docs/components-and-apis)
- [React Native: Environment Setup](https://reactnative.dev/docs/environment-setup)
