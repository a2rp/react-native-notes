# Chapter 034: Testing — Unit, Component, and End-to-End

## Goals

By the end of this chapter, you will be able to:

- Explain unit, component, and end-to-end (E2E) tests.
- Write a small Jest test for a pure function.
- Test a React Native component from the user's perspective.
- Understand when native-device testing is still necessary.
- Create a balanced test plan instead of testing every implementation detail.

## 1. Why write tests?

A test is an executable check of expected behavior. Tests help you catch regressions when you change a screen, fix a bug, or upgrade dependencies. A good test describes what someone can observe, not the private details of how you implemented it.

For example, “pressing Add shows the new task” is useful behavior. “the component calls `setState` once” describes an implementation detail that may change without changing the user experience.

## 2. Three useful levels

### Unit test

Tests one small piece of logic, usually a function, with the rest of the app left out. Unit tests are fast and useful for calculations, formatting, validation, and decision rules.

### Component test

Renders a component in a JavaScript test environment and checks visible output and interactions. React Native Testing Library (RNTL) helps you query elements and trigger events. These tests do not run the real Android or iOS UI implementation.

### End-to-end test

Runs the actual app on a device, simulator, or emulator. It can tap through login, enter text, and verify a critical flow. E2E tests provide strong confidence in a user journey, but they are slower and can be more fragile.

Use the levels together. A practical project has many focused logic and component tests, plus a smaller set of E2E tests for important user journeys.

## 3. Set up Jest in Expo

For an Expo project, the current Expo guide uses `jest-expo` as a preset:

```bash
npx expo install jest-expo jest @types/jest --dev
npx expo install @testing-library/react-native --dev
```

In `package.json`, configure a test script and the Expo preset:

```json
{
  "scripts": {
    "test": "jest"
  },
  "jest": {
    "preset": "jest-expo"
  }
}
```

Run the suite with:

```bash
npm test
```

For a non-Expo React Native CLI project, follow the Jest setup for your React Native version. Keep Jest, React Native, and the testing library versions compatible. The [Expo unit testing guide](https://docs.expo.dev/develop/unit-testing/) includes current configuration details.

## 4. Unit test a pure function

Move logic that does not need React or device APIs into a normal function:

```ts
// format-currency.ts
export function formatCurrency(amount: number) {
  return `$${amount.toFixed(2)}`;
}
```

Test expected values and an edge case:

```ts
// format-currency.test.ts
import { formatCurrency } from './format-currency';

describe('formatCurrency', () => {
  it('formats a whole amount with two decimal places', () => {
    expect(formatCurrency(5)).toBe('$5.00');
  });

  it('formats cents', () => {
    expect(formatCurrency(2.5)).toBe('$2.50');
  });
});
```

This test runs quickly and makes the expected behavior obvious. If amounts involve real money, use an appropriate decimal or integer-minor-unit strategy rather than assuming floating-point arithmetic is exact.

## 5. Component test an interaction

Here is a small counter component:

```tsx
// Counter.tsx
import { useState } from 'react';
import { Button, Text, View } from 'react-native';

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Count: {count}</Text>
      <Button title="Add" onPress={() => setCount(value => value + 1)} />
    </View>
  );
}
```

Test the behavior in a way that resembles a user's action:

```tsx
// Counter.test.tsx
import { fireEvent, render, screen } from '@testing-library/react-native';
import { Counter } from './Counter';

test('pressing Add increases the displayed count', async () => {
  await render(<Counter />);

  await fireEvent.press(screen.getByRole('button', { name: 'Add' }));

  expect(screen.getByText('Count: 1')).toBeTruthy();
});
```

In current React Native Testing Library versions, `render` and event helpers may be asynchronous. Follow the docs for the version installed in your project. For common user interactions, RNTL's User Event helpers can model typing and pressing more realistically than low-level events. See the [RNTL API documentation](https://oss.callstack.com/react-native-testing-library/docs/api/render).

Prefer queries based on accessible roles and labels where possible. If a button has no useful accessible name, that is a signal to improve both the app and the test.

## 6. Test forms and async states

For a form, test the user-visible journey:

1. The input is shown with a helpful label.
2. Submitting an empty value shows validation feedback.
3. Entering a valid value allows submission.
4. A pending state prevents accidental duplicate submissions.
5. Success or failure is displayed clearly.

Mock the external service boundary so tests do not depend on a real network. Then include a smaller integration or E2E test against a controlled test environment if the API journey is critical.

## 7. Mock native modules carefully

Jest runs JavaScript in Node, not on the full Android or iOS runtime. Device APIs such as camera, notifications, or storage may need a mock. A mock should make a specific test deterministic, but it does not prove that the real device API works.

For example, a test may mock a function that requests permission and return “granted” or “denied.” Test both outcomes. Keep the mock focused and do not replace the entire app with a fake that cannot catch meaningful mistakes. Expo describes its native module testing approach in [Mocking native calls](https://docs.expo.dev/modules/mocking/).

## 8. E2E test a critical flow

E2E tests interact with the app as a person would. Common choices include Maestro, Detox, and Appium; choose one based on the app's toolchain and team needs.

A login E2E test might:

1. Launch the app in a known test environment.
2. Enter a test email and password.
3. Tap Sign in.
4. Wait for the home screen.
5. Assert that the expected welcome text appears.

Keep E2E tests focused on valuable paths: authentication, core purchase or booking flow, saving important data, or other essential features. A test that depends on a production service or real user account is often brittle and unsafe; use controlled test data.

## 9. Native behavior still needs native/device tests

Component tests do not run the actual platform code behind React Native components. They cannot prove that a permission dialog appears correctly, a camera works, a push notification arrives, or a native module behaves properly on a particular OS.

Test platform-specific features on simulators and physical devices when appropriate. Include permission denial, interruption, app backgrounding, accessibility, and different screen sizes. E2E and manual device testing complement JavaScript tests; neither replaces all the others.

## 10. Useful testing habits

- Give tests clear names that explain a behavior.
- Test success, failure, empty, loading, and boundary cases.
- Avoid giant snapshots that are difficult to review.
- Prefer a few meaningful assertions over many implementation-detail checks.
- Keep tests isolated; reset mocks and test data between cases.
- Run tests locally and in continuous integration.
- When fixing a bug, add a regression test that fails before the fix and passes after it.

## Exercises

1. Which test level is best for checking a currency formatting function?
2. Why can a component test pass while a camera feature still fails on a real phone?
3. What behavior should an E2E test cover?
4. Why should a test avoid relying on a production account?

### Exercise answers

1. A unit test. The function can be checked without rendering a component or launching a device.
2. Component tests run JavaScript in a test environment and do not execute the real native camera implementation or platform permission flow.
3. An important user journey, such as sign-in, a core purchase, or saving essential data from screen to screen.
4. Production data can change, expose private information, incur costs, or make tests nondeterministic. Use controlled test accounts and data.

## Challenge: test a task form

Create tests for a task form that has a text input and an Add button. It should reject blank titles, display a valid task after submit, and show a useful message when saving fails.

### Challenge answer: suggested test plan

1. Render the form and locate the input by its placeholder or accessible label.
2. Submit an empty value and assert that validation feedback is visible and no save request was made.
3. Enter “Buy milk,” submit, and assert that the task is visible and the save function received the title.
4. Make the save function reject and assert that the form displays a recoverable error message.
5. Assert that a pending state disables or guards the submit action while the request is in progress.
6. Add a separate E2E test for the full task creation journey on a simulator or device.

## Key takeaways

- Unit tests check focused logic; component tests check UI behavior; E2E tests check real user flows.
- Use Jest and React Native Testing Library for fast JavaScript tests.
- Mock external boundaries, but still test native capabilities on real platforms.
- Test accessible, user-visible behavior rather than internal implementation details.
- A small set of stable critical E2E tests complements a broader set of quick tests.

## References

- [Expo: Unit testing with Jest](https://docs.expo.dev/develop/unit-testing/)
- [React Native: Testing overview](https://reactnative.dev/docs/testing-overview)
- [React Native Testing Library](https://oss.callstack.com/react-native-testing-library/docs/intro)
- [Jest: Getting started](https://jestjs.io/docs/getting-started)
- [Expo: Mocking native calls](https://docs.expo.dev/modules/mocking/)
