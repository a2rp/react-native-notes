# Chapter 033: Debugging, DevTools, and Error Handling

## Goals

After this chapter, you will be able to:

- Open React Native DevTools and find useful information.
- Reproduce a bug and narrow it down with logs and breakpoints.
- Handle predictable failures such as network errors.
- Understand what an error boundary does and does not catch.
- Know when to use Android Studio, Xcode, or device logs.

## 1. Debugging is a repeatable process

Debugging is not guessing until the error disappears. Use a simple loop:

1. **Reproduce** the problem with clear steps.
2. **Observe** the error message, logs, state, and environment.
3. **Isolate** the smallest code path that can cause it.
4. **Change one thing** to test a specific explanation.
5. **Verify** the original case and nearby cases after the fix.

Write down the exact screen, device, app version, and action that trigger the problem. “It sometimes crashes” is difficult to investigate; “On Android, tapping Save twice while offline closes the editor” is much more useful.

## 2. Open React Native DevTools

React Native DevTools is the built-in debugger for JavaScript and React concerns. In a development app, open the Dev Menu and choose **Open DevTools**. In the React Native CLI, pressing `j` in the running CLI is another documented route. Expo's development tools provide a corresponding way to open the debugger.

The DevTools console shows logs and errors. The Sources panel supports breakpoints and stepping through code. The React Components panel shows the component tree and props/state. The Profiler helps investigate expensive React renders. See the [React Native DevTools guide](https://reactnative.dev/docs/react-native-devtools).

DevTools is for JavaScript and React behavior. For native code, use Android Studio, Xcode, and platform logs. React Native's [Debugging Basics](https://reactnative.dev/docs/debugging) describes the development menu and LogBox.

## 3. Use meaningful logs

Log useful context, not secrets. For example:

```ts
async function saveProfile(profileId: string) {
  try {
    await updateProfile(profileId);
    console.info('Profile saved', { profileId });
  } catch (error) {
    console.error('Profile save failed', {
      profileId,
      message: error instanceof Error ? error.message : String(error),
    });
    throw error;
  }
}
```

Do not log passwords, access tokens, payment data, personal content, or other sensitive values. Remove noisy temporary logs before shipping, or route production errors through a privacy-aware monitoring tool (Chapter 047).

Use the console filter when there are many messages. Look for the first useful stack frame in your code; later errors may be side effects of the first failure.

## 4. Set a breakpoint and inspect values

In Sources, open the file, click beside a line number to add a breakpoint, then perform the action on the device. When execution pauses, inspect local variables and the call stack. Step over a line to continue, step into a function to inspect it, and resume when done.

For a quick temporary breakpoint, JavaScript supports:

```ts
function calculateTotal(prices: number[]) {
  debugger;
  return prices.reduce((sum, price) => sum + price, 0);
}
```

Remove the `debugger` statement after investigating. A breakpoint pauses execution and can make timers or network behavior appear different, so also retest without it.

## 5. Handle expected errors in the feature

Network failures, permission denial, invalid input, and missing media are normal outcomes. Handle them where the user can recover:

```tsx
import { useState } from 'react';
import { Button, Text, View } from 'react-native';

export function LoadGreeting() {
  const [message, setMessage] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);

  async function load() {
    setLoading(true);
    setError('');
    try {
      const response = await fetch('https://example.com/api/greeting');
      if (!response.ok) throw new Error(`Request failed (${response.status})`);
      const data: { greeting: string } = await response.json();
      setMessage(data.greeting);
    } catch {
      setError('Could not load the greeting. Check your connection and retry.');
    } finally {
      setLoading(false);
    }
  }

  return (
    <View>
      <Button title={loading ? 'Loading…' : 'Load greeting'} onPress={load} disabled={loading} />
      {message ? <Text>{message}</Text> : null}
      {error ? <Text accessibilityRole="alert">{error}</Text> : null}
    </View>
  );
}
```

The user sees a useful message, while the app maintains a distinct loading, success, and error state. Production code may also report the technical error to a monitoring service after removing private values.

## 6. Error boundaries: catch render failures

React error boundaries can display fallback UI when a descendant component throws during rendering or lifecycle work. They are useful for preventing one broken screen section from taking down the entire app.

An error boundary does **not** automatically catch every failure. It does not catch errors from ordinary event handlers, asynchronous tasks such as a rejected fetch promise, or errors thrown outside its child tree. Those need explicit `try/catch`, promise handling, or a suitable global handler.

Use a maintained error-boundary implementation or implement the class-based React boundary pattern according to the React version in your project. Give the user a recovery path such as retrying or returning to a safe screen; do not show internal stack traces in a release app.

## 7. LogBox and warnings

LogBox displays JavaScript warnings and errors during development. Fix warnings you own because they often point to deprecated APIs or future compatibility problems. Do not blanket-ignore warnings just to make the screen look clean.

For a known third-party warning that cannot yet be fixed, document why it is ignored and remove the ignore when the dependency is updated. Never treat a quiet LogBox as proof that the app is correct.

## 8. Know when the issue is native

If the problem involves a native module, app startup, a native crash, permissions, build failure, or behavior only on one operating system, JavaScript DevTools may not be enough.

- On Android, inspect logs with Android Studio or `adb logcat`.
- On iOS, inspect the Xcode console and device logs.
- For a native crash, capture the complete native stack trace and the exact device/OS/build information.
- For a build error, keep the first meaningful compiler error; later errors may be cascading failures.

See [Debugging Native Code](https://reactnative.dev/docs/debugging-native-code). React Native DevTools is not a replacement for platform-native debuggers.

## 9. Development and production can differ

Development builds include DevTools, LogBox, and other debugging features that are disabled in release builds. Test release or preview builds before shipping, especially for startup, permissions, networking, deep links, and native modules.

When a bug occurs only in release, check minification, environment variables, native configuration, and error reporting. Record a reproducible build and device details. Avoid assuming that a bug is impossible because it does not happen under Fast Refresh.

## Exercises

1. What are the five steps in the debugging loop described here?
2. Why should a network request use local error handling even if an error boundary exists?
3. Can an error boundary catch a rejected promise from a button handler?
4. Which tool should you use for a native Android crash?

### Exercise answers

1. Reproduce, observe, isolate, change one thing, and verify.
2. A rejected promise occurs asynchronously and needs `try/catch` or promise handling where the UI can present a recovery action. Error boundaries do not catch ordinary async failures.
3. No. Handle it in the event handler or asynchronous function.
4. Android Studio or Android device logs such as `adb logcat`, along with the native stack trace.

## Challenge: investigate a save button that sometimes fails

Users report that a save button occasionally appears to work but loses the change. Create a debugging plan that checks the UI, request, device logs, and recovery behavior.

### Challenge answer: suggested plan

1. Capture exact steps, app version, platform, network state, account state, and whether the app was backgrounded.
2. Add a request/operation ID to safe diagnostic logs and confirm that the button cannot accidentally submit twice.
3. Set a breakpoint at the press handler and inspect the submitted data and loading state.
4. Inspect the network request and response status in DevTools; confirm the server persisted the update.
5. Handle timeouts, offline errors, and validation responses visibly. Keep an unsaved draft until success.
6. Check native logs if the app backgrounded, crashed, or a native storage module failed.
7. Test the same steps on a release-like build and verify that the UI reports success only after confirmation.
8. Add a regression test for the discovered failure and remove temporary sensitive or noisy logs.

## Key takeaways

- Reproduce the issue, gather evidence, and change one variable at a time.
- Use React Native DevTools for JavaScript/React; use Android Studio or Xcode for native issues.
- Handle expected asynchronous failures where users can recover.
- Error boundaries cover rendering failures, not all event, network, or native errors.
- Development tools are not present in release builds; test realistic release-like builds.

## References

- [React Native Debugging Basics](https://reactnative.dev/docs/debugging)
- [React Native DevTools](https://reactnative.dev/docs/react-native-devtools)
- [Debugging Native Code](https://reactnative.dev/docs/debugging-native-code)
- [React Native LogBox](https://reactnative.dev/docs/debugging#logbox)
