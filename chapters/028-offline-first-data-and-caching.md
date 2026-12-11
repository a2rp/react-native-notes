# Chapter 028: Offline-First Data and Caching

## Goals

By the end of this chapter, you will be able to:

- Explain the difference between being connected to a network and reaching your API.
- Show cached information immediately and refresh it when possible.
- Keep user changes in a durable queue while offline.
- Retry safe operations and recognize synchronization conflicts.
- Choose storage that fits the data and protect private information.

## 1. What “offline-first” means

A mobile connection can disappear in an elevator, train, basement, or crowded room. An offline-first app treats the local copy as a useful part of the product instead of showing an empty screen whenever a request fails.

For example, a notes app can show previously saved notes while offline. A user can create a new note, and the app can mark it “Waiting to sync.” Once connectivity returns, the app sends the change to the server.

Offline-first does not mean that every feature works without a server. It means the app explains what is available, preserves work where it can, and synchronizes carefully.

## 2. A network indicator is only a hint

Wi-Fi can be connected to a router that has no internet. A phone may report an active network while your API is down, blocked, or timing out. Always handle the request result itself.

In an Expo app, install the network package with:

```bash
npx expo install expo-network
```

Then a component can observe the device's network state:

```tsx
import { Text } from 'react-native';
import { useNetworkState } from 'expo-network';

export function ConnectionHint() {
  const network = useNetworkState();
  const offline = network.isConnected === false ||
    network.isInternetReachable === false;

  return offline ? <Text>Offline — saved information is still available.</Text> : null;
}
```

Treat `isConnected` and `isInternetReachable` as helpful signals, not guarantees. They can be unknown, and the state can change between checking it and sending a request. The API request remains the final test. See the [Expo Network documentation](https://docs.expo.dev/versions/latest/sdk/network/).

## 3. Cache data with a clear policy

A cache is a copy that helps the app respond quickly. Decide what the copy means:

1. **Cache-first:** display local data first; refresh in the background.
2. **Network-first:** try the server first; show a saved copy if the request fails.
3. **Stale-while-revalidate:** show the saved copy immediately and request a newer copy at the same time.

For a news list, stale-while-revalidate often feels responsive. For an account balance, show when it was last updated and avoid implying that a stale amount is current.

Persist a timestamp alongside a cached response:

```ts
type CachedValue<T> = {
  data: T;
  savedAt: number;
};

const cached: CachedValue<string[]> = {
  data: ['Learn React Native', 'Build a small app'],
  savedAt: Date.now(),
};

const ageInMinutes = (Date.now() - cached.savedAt) / 60_000;
console.log(`Saved ${Math.floor(ageInMinutes)} minutes ago`);
```

The timestamp lets the interface say “Updated 5 minutes ago,” and lets the app decide when data is too old to trust. For HTTP responses, a backend can also support caching headers such as `Cache-Control` and validators such as `ETag`; agree on that behavior with the API team.

## 4. Load saved data, then refresh it

The following example illustrates the flow. It uses AsyncStorage, which is covered in Chapter 023. For a larger app, consider a query/cache library and follow its current React Native setup guide.

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';

const CACHE_KEY = 'tasks-cache-v1';

async function loadCachedTasks() {
  const json = await AsyncStorage.getItem(CACHE_KEY);
  return json ? JSON.parse(json) : null;
}

async function saveTasks(tasks: unknown[]) {
  await AsyncStorage.setItem(CACHE_KEY, JSON.stringify({
    data: tasks,
    savedAt: Date.now(),
  }));
}

async function refreshTasks() {
  const response = await fetch('https://example.com/api/tasks');
  if (!response.ok) throw new Error(`Request failed: ${response.status}`);

  const tasks = await response.json();
  await saveTasks(tasks);
  return tasks;
}
```

In a screen, first render the cached value if present, then refresh it. Keep loading, stale, and error states distinct. If refreshing fails but cached data exists, preserve the cached list and show a small message such as “Couldn’t refresh. Showing saved data.” Do not replace useful content with a blank error screen.

## 5. Queue user changes while offline

Reads and writes need different treatment. Showing an old list is usually safe. Silently losing a user’s new edit is not. Store pending writes before attempting network sync.

A simple queued operation might look like this:

```ts
type PendingOperation = {
  id: string;                 // unique operation ID
  type: 'create-task' | 'complete-task';
  payload: Record<string, unknown>;
  createdAt: number;
};

const operation: PendingOperation = {
  id: 'op-7f2a',
  type: 'create-task',
  payload: { title: 'Review offline sync' },
  createdAt: Date.now(),
};
```

The user interface can immediately show the new task with a `pending` status. Save the operation queue to persistent storage, then attempt to sync it when the app is online or reopened. Remove an operation only after the server confirms it.

For robust apps, use a database or a well-maintained synchronization library instead of inventing a queue around many unrelated key-value writes. Define what happens when the device is cleared, the app is reinstalled, or a request succeeds on the server but the response is lost.

## 6. Retry safely

Temporary failures may succeed on a later attempt. Use a limited retry policy with exponential backoff so the app does not hammer a failing server:

```ts
async function wait(ms: number) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function getWithRetry(url: string, attempts = 3) {
  for (let attempt = 0; attempt < attempts; attempt += 1) {
    try {
      const response = await fetch(url);
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return await response.json();
    } catch (error) {
      const lastAttempt = attempt === attempts - 1;
      if (lastAttempt) throw error;

      const delay = 500 * 2 ** attempt;
      await wait(delay);
    }
  }
}
```

This example intentionally keeps the retry policy small. Production code should also decide which errors are retryable, add a maximum delay, and consider jitter (a small random delay). Do not blindly retry every write: a payment or order request could be processed twice.

For operations that may be repeated, design the server API to be idempotent or send an idempotency key. A stable operation ID lets the server recognize that a retry is the same user action, rather than a second action.

## 7. Resolve conflicts instead of guessing

A conflict happens when the same record changes in two places before synchronization. Imagine a user edits a profile on a phone while another device updates it online. The app needs a rule.

Common policies include:

- **Last write wins:** compare timestamps. Easy, but one edit may disappear.
- **Server wins:** replace the local copy with the server version.
- **Client wins:** send the local edit, which can overwrite newer information.
- **Merge:** combine fields or ask the user to choose. Often best for important edits.

For learning projects, record a server version or `updatedAt` value and display a conflict message when the server says the record changed. For money, inventory, medical, or other critical data, conflict rules belong in the backend design and must not rely on a phone's clock alone.

## 8. Storage and privacy

AsyncStorage is convenient for small, non-secret values and cached JSON. It is not encrypted. Do not put passwords, access tokens, or private keys in it. Use a secure-storage solution for secrets, and use a database when you need queries, transactions, or many related records. See Chapter 023 for local persistence and Chapter 036 for security.

Also plan cache cleanup: remove expired entries, clear user-specific data on sign-out, and avoid retaining personal data longer than needed.

## 9. A practical screen state model

Represent the states your user can see instead of relying on one `loading` boolean:

```ts
type DataState<T> = {
  data: T | null;
  loading: boolean;
  refreshing: boolean;
  error: string | null;
  savedAt: number | null;
};
```

- `loading`: no cached data is available yet.
- `refreshing`: cached data is visible while a request runs.
- `error`: the latest request failed; cached data may still be usable.
- `savedAt`: tells the user how fresh the visible copy is.

Do not treat “offline” as the only possible error. A server can be down, authentication can expire, or a response can be invalid. Give users a useful retry action and preserve unsynced work.

## Exercises

1. Explain why a Wi-Fi icon does not prove that your API can be reached.
2. A cached list is available, but refresh fails. What should the screen show?
3. Which data is appropriate for AsyncStorage, and which should use secure storage?
4. Why is automatically retrying a payment request dangerous?

### Exercise answers

1. The device may be connected to a router or captive portal without internet, or the API itself may be unavailable. The request outcome is the real check.
2. Keep the saved list visible, indicate that it may be stale, show the last update time if available, and offer retry.
3. Small non-secret preferences or cached content can use AsyncStorage. Tokens and other secrets require secure storage; structured or large datasets may need a database.
4. The server might process the first request while its response is lost. A retry without idempotency could charge the user twice.

## Challenge: Build a resilient task list

Implement a task screen that loads a saved list immediately, refreshes from an API, lets a user add a task while offline, and labels pending changes. Add a retry button and show when the saved list was last refreshed.

### Challenge answer: suggested design

1. Read `{ data, savedAt }` from local storage and render it before starting the refresh.
2. Start the API request and show a subtle refreshing indicator while retaining existing rows.
3. On success, save the server response and timestamp, then clear the refresh error.
4. On failure, keep the visible list and show “Couldn’t refresh saved tasks.”
5. When adding a task, create a unique operation ID, persist it in a pending queue, and show the task with a “Waiting to sync” label.
6. Sync pending operations when connectivity is available, but remove each only after server confirmation. Use an idempotency key so retrying does not duplicate the task.
7. Test airplane mode, Wi-Fi without internet, a server error, and the app being closed and reopened before sync.

## Key takeaways

- Network status is an estimate; every request still needs error handling.
- A cache needs a freshness policy and an honest visual indicator.
- Persist offline writes before sending them, and keep them until confirmed.
- Retry reads carefully; make repeated writes idempotent.
- Choose explicit conflict rules and storage that matches the data's sensitivity.

## References

- [Expo Network](https://docs.expo.dev/versions/latest/sdk/network/)
- [React Native: Networking](https://reactnative.dev/docs/network)
- [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
- [AsyncStorage](https://react-native-async-storage.github.io/async-storage/)
