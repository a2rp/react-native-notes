# Chapter 002: Mobile Apps, React, and Native Platforms

## Goals

After this chapter, you can describe the parts of a mobile app, explain what React Native shares between iOS and Android, and choose a sensible approach for a small product.

## 1. What makes a mobile app different?

A mobile app runs inside an operating system such as Android or iOS. The operating system manages the app's windows, touch input, keyboard, storage permissions, notifications, camera access, and life cycle. An app has to cooperate with those rules.

A phone app also runs on a wide range of devices. Screens have different sizes and cutouts; network connections can disappear; memory and battery are limited; users may switch apps while yours is open. These are normal situations to design for, not unusual errors.

## 2. A useful mental model

Picture a React Native app as three layers:

```text
Your React components and app logic
                 ↓
React Native APIs and runtime
                 ↓
Android or iOS operating system and device
```

Your JavaScript or TypeScript code describes the interface and behavior. React manages component updates. React Native connects the component tree and supported APIs to the platform. Android or iOS draws the native interface and provides device services.

For example, your code can request a camera feature through an appropriate API or library. The operating system still decides how permission is granted, and the app must handle permission being refused.

## 3. What can be shared?

Commonly shared code includes:

- Data models and validation rules.
- Business logic, such as calculating a cart total.
- Many screens and reusable components.
- API clients and much of the application state.

Some details may need platform-specific handling:

- Different operating-system capabilities or permission behavior.
- Platform conventions and small layout adjustments.
- Native libraries that support only one platform or a limited version range.
- Platform-specific files or configuration.

“Write once” is a helpful goal, not a promise that every screen will be identical without testing. Build and test on the platforms you intend to support.

## 4. React Native, native development, and web apps

| Choice | Interface runs as | Strengths | Trade-offs |
| --- | --- | --- | --- |
| React Native | Native platform UI described with React | Reuse React skills and share much app code | Requires mobile builds, device testing, and care with native dependencies |
| Native Android/iOS | Platform-specific UI and code | Direct access to platform APIs and conventions | Often requires separate platform expertise and code |
| Responsive web app | Web page in a browser | Easy to distribute through a URL; one web deployment | Browser and web platform constraints apply |
| Web view app | Web content inside a native shell | Can reuse web content | Native feel and performance depend on the web view and integration |

The best choice depends on what the product must do, how it will be distributed, what the team knows, and what it must maintain.

## 5. Choose the simplest architecture that meets the need

Suppose a community center wants an app that displays opening hours and a phone number. A responsive web page may be enough. If members also need push notifications, saved passes, and a camera-based check-in, an installed app may fit better.

Before choosing a framework, ask:

1. Must the product be installed from an app store?
2. Which device features are essential?
3. Must important tasks work without a network?
4. Which platforms and minimum OS versions are required?
5. Who will build, test, release, and maintain it?

Avoid selecting a stack because a feature sounds exciting. Write down the product requirement first, then verify that the framework and required libraries support it.

## 6. Example: a simple shopping list

Imagine a shopping-list app with a list of items and a checkbox for each item.

- **React Native component layer:** Item rows, text labels, buttons, and the list screen.
- **App logic:** Add an item, mark it complete, and calculate the number remaining.
- **Storage:** Save items locally so they remain after the app closes.
- **Platform:** Show the app, keyboard, and system status information.
- **Optional service:** Sync the list with an account on a server.

The first version can skip accounts and remote sync. Starting with local state helps you learn the user interaction before adding network and account complexity.

Here is the calculation for remaining items in plain JavaScript:

```js
const items = [
  { id: 'a', title: 'Apples', done: false },
  { id: 'b', title: 'Rice', done: true },
];

const remaining = items.filter(item => !item.done).length;
console.log(remaining); // 1
```

The calculation is platform-independent. A React Native screen can display `remaining` in a `Text` component.

## 7. The app life cycle matters

An app may move between active and background states. A user can receive a call, open another app, lock the phone, or return to your app later. Do not assume a screen stays active forever or that a network request always finishes.

For a beginner, remember these practices:

- Keep user-entered work safe when it matters.
- Show loading, success, empty, and error states.
- Request access to sensitive device features only when needed.
- Test important flows on a real device or simulator, not only in a development preview.

We will study app state, permissions, storage, and networking in later chapters.

## Exercises

1. Explain the three layers in the mental model using your own words.
2. Name two kinds of app code that can often be shared between Android and iOS, and one that may differ.
3. A restaurant only needs a menu and opening hours online. What is one reason a mobile website might be enough?
4. Why should an app handle the user refusing camera permission?

### Exercise answers

1. App code describes the interface and rules; React Native connects it to mobile APIs and platform UI; Android or iOS runs the app and provides system and device capabilities.
2. Shared examples: input validation and cart calculations. A platform-specific example: handling a native API or a layout detail that differs by operating system.
3. A website is accessible through a URL and can show the menu without requiring installation. If the required experience is only web content, that may meet the need with less app distribution work.
4. The user controls that permission. The app should remain understandable and usable where possible, explain the feature's limitation, and avoid crashing or repeatedly asking without context.

## Challenge: choose an approach

A school wants families to view announcements, receive urgent notifications, and save a student's pickup card for offline use. Write three product requirements and recommend a first technical direction. State one question you would verify before committing to the approach.

### Challenge answer

Possible requirements:

1. Read announcements.
2. Receive timely notifications.
3. Open a saved pickup card without a network connection.

An installed mobile app is a reasonable direction because notifications and offline access are central requirements. A responsive website may still complement it. Before committing, verify platform support and notification delivery requirements for the target devices, and decide how the card is securely stored and updated.

## Key takeaway

React Native lets you build mobile apps with React while using platform UI and device capabilities. Shared code is valuable, but platform rules, permissions, and real-device testing remain part of the work.

## References

- [React Native: Introduction](https://reactnative.dev/docs/getting-started)
- [React Native: Core Components and Native Components](https://reactnative.dev/docs/intro-react-native-components)
- [React Native: Environment Setup](https://reactnative.dev/docs/environment-setup)
