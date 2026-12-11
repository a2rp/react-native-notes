# Chapter 021: Effects, App State, and App Lifecycle

## Goals

Distinguish React component lifecycle from the mobile app's foreground/background state, subscribe to app-state changes safely, and decide what work should happen when a user returns to the app.

## 1. Two different lifecycles

React components render, may update, and may be removed from the component tree. `useEffect` can start and clean up synchronization tied to a component.

The mobile app itself can move between foreground and background while some components remain mounted. A user can switch apps, lock the phone, open a system screen, or return later. This is the app lifecycle.

These are related but not the same:

- A component can stay mounted while its screen is not currently visible.
- A screen can be removed while the overall app remains active.
- The operating system may suspend background work even when JavaScript code still has timers scheduled.

## 2. Read AppState

React Native's `AppState` reports whether the app is active or in the background. iOS can report an `inactive` transition state. At startup, some setups may initially report an unknown or unavailable state.

```tsx
import { AppState, Text } from 'react-native';
import { useEffect, useState } from 'react';

function AppStateLabel() {
  const [appState, setAppState] = useState(AppState.currentState);

  useEffect(() => {
    const subscription = AppState.addEventListener('change', nextState => {
      setAppState(nextState);
    });

    return () => subscription.remove();
  }, []);

  return <Text>App status: {appState ?? 'unknown'}</Text>;
}
```

Always remove the subscription in cleanup. If the installed React Native version provides a `useAppState` hook and you only need to render based on state, that may be more convenient; check the versioned API available to your project.

## 3. Respond to transitions

Use the change event when a task should happen as the app enters or leaves the foreground. For example, refresh a stale dashboard when the user returns.

```tsx
useEffect(() => {
  const subscription = AppState.addEventListener('change', nextState => {
    if (nextState === 'active') {
      refreshIfStale();
    }
  });

  return () => subscription.remove();
}, [refreshIfStale]);
```

Keep `refreshIfStale` stable or restructure it so the effect does not unnecessarily resubscribe. The function should check whether data actually needs refreshing and should handle network errors.

On Android, the user can temporarily lose focus—for example, by opening the notification drawer—without the full app state changing. The AppState API also documents focus-related events for this case. Use them only when the feature needs that distinction.

## 4. Pause and resume appropriate work

Examples of behavior to consider:

- Pause a game, recording preview, or animation when the app is no longer active.
- Refresh a stale view when the user returns.
- Stop a temporary subscription when its screen is removed.
- Save important user work as it changes rather than waiting until the app backgrounds.
- Avoid showing sensitive information in a preview if the product's privacy model requires it.

Do not assume JavaScript can perform guaranteed work after the app goes to the background. Background execution has platform-specific limits and may require dedicated APIs and configuration.

## 5. Navigation focus is not AppState

When a user opens another screen inside your app, the app remains active. A screen can lose navigation focus while `AppState` still says `active`. If a subscription should run only while a particular screen is visible, use the navigation library's focus lifecycle as well as (or instead of) the app lifecycle.

For example, a chat room might subscribe only while its screen is focused. An account-wide sync might continue across screens but refresh when the app returns to the foreground.

## 6. Effects need cleanup

Any effect that starts an ongoing resource should clean it up:

```tsx
useEffect(() => {
  const listener = AppState.addEventListener('change', handleAppStateChange);
  const timer = setInterval(checkConnection, 30_000);

  return () => {
    listener.remove();
    clearInterval(timer);
  };
}, [handleAppStateChange, checkConnection]);
```

If the functions in the dependency list change on every render, consider moving the definitions into the effect or using stable callbacks. Keep the dependencies accurate; cleanup bugs can cause duplicate listeners or timers.

## 7. AppState is not a persistence strategy

An app may be terminated without a convenient “save now” callback. Persist important user changes as they happen or use a reliable data layer. Use AppState as a signal to pause or refresh, not as the only moment when data is saved.

## Exercises

1. What is the difference between a screen losing focus and the app entering the background?
2. What should an AppState subscription effect return?
3. Why is it risky to wait until the app backgrounds to save every edit?
4. Give one example of work to pause when the app is inactive.
5. Does an AppState listener guarantee that background JavaScript will keep running?

### Exercise answers

1. A screen can lose navigation focus while the app remains active. AppState describes the whole application moving between foreground/background or transition states.
2. A cleanup function that removes the event subscription.
3. The operating system can suspend or terminate the app before the callback runs; save important changes promptly.
4. Pause a game, stop a camera preview, or pause a nonessential animation.
5. No. The OS controls background execution and can suspend or terminate the app.

## Challenge: refresh-on-return hook

Write a hook that calls a supplied `refresh` function when the app becomes active. Register one listener, remove it on cleanup, and include the function dependency correctly. Explain what `refresh` should do if the network is unavailable.

### Challenge answer

```tsx
function useRefreshOnActive(refresh: () => void) {
  useEffect(() => {
    const subscription = AppState.addEventListener('change', state => {
      if (state === 'active') refresh();
    });

    return () => subscription.remove();
  }, [refresh]);
}
```

The caller should provide a stable `refresh` function when possible. The function should show a non-blocking error or keep existing data when offline, and it should avoid replacing useful cached content with an empty screen.

## Key takeaway

Component mounting and mobile foreground/background are separate lifecycles. Subscribe and clean up correctly, pause work that should not continue, refresh only when useful, and persist important data independently of background callbacks.

## References

- [React Native: AppState](https://reactnative.dev/docs/appstate)
- [React: useEffect](https://react.dev/reference/react/useEffect)
- [Expo Router: Navigation Lifecycle](https://docs.expo.dev/router/reference/lifecycle/)
