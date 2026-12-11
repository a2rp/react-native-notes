# Chapter 023: Async Storage and Local Persistence

## Goals

Understand the difference between temporary state and persisted data, save small non-sensitive values locally, load them safely, and select secure storage for secrets.

## 1. State disappears; persistence survives launches

React state belongs to a mounted component or state owner. When the app closes, ordinary in-memory state is lost. **Persistence** writes data to device storage so it can be read after another launch.

Examples of non-sensitive data to persist:

- A theme or language preference.
- A small draft or list of recently viewed IDs.
- A cached preference that can be downloaded again.

Examples that need secure handling:

- Authentication tokens.
- Private keys or credentials.
- Sensitive personal information.

## 2. AsyncStorage is a community package

AsyncStorage is no longer included in React Native core. It is an asynchronous, unencrypted key-value store maintained as a community package. For an Expo app, install a compatible version with:

```sh
npx expo install @react-native-async-storage/async-storage
```

In a React Native project without Expo, follow the package's current installation instructions for the project's native setup.

## 3. Store and load a string

AsyncStorage stores strings. Store structured data as JSON and parse it when reading.

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';

const THEME_KEY = 'preferences.theme';

async function saveTheme(theme: 'light' | 'dark') {
  await AsyncStorage.setItem(THEME_KEY, theme);
}

async function loadTheme() {
  const savedTheme = await AsyncStorage.getItem(THEME_KEY);
  return savedTheme === 'dark' ? 'dark' : 'light';
}
```

`getItem` returns `null` when the key is not present. Always define a sensible default.

## 4. Store a small collection as JSON

```tsx
type Note = { id: string; title: string; body: string };
const NOTES_KEY = 'notes.v1';

async function saveNotes(notes: Note[]) {
  await AsyncStorage.setItem(NOTES_KEY, JSON.stringify(notes));
}

async function loadNotes(): Promise<Note[]> {
  const raw = await AsyncStorage.getItem(NOTES_KEY);
  if (raw === null) return [];

  try {
    const parsed: unknown = JSON.parse(raw);
    if (!Array.isArray(parsed)) return [];
    // Validate each object before relying on its fields in a real app.
    return parsed as Note[];
  } catch {
    return [];
  }
}
```

Data can be corrupted, written by an older app version, or changed unexpectedly. Parse errors and schema changes should not crash the screen. Runtime validation is important for production data.

## 5. Load persisted data when a screen starts

Loading is asynchronous. Keep a loading state so the UI does not briefly claim the list is empty before storage has been read. Avoid setting state if the component has unmounted.

```tsx
function NotesScreen() {
  const [notes, setNotes] = useState<Note[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    let active = true;

    async function load() {
      try {
        const saved = await loadNotes();
        if (active) setNotes(saved);
      } catch {
        if (active) setError('Could not read saved notes.');
      } finally {
        if (active) setLoading(false);
      }
    }

    load();
    return () => { active = false; };
  }, []);

  if (loading) return <ActivityIndicator />;
  if (error) return <Text>{error}</Text>;
  return <NoteList notes={notes} />;
}
```

## 6. Save changes and handle errors

Storage calls can fail. Do not ignore a rejected Promise when losing the data would surprise the user. For a simple app, save after a user action and show a useful message if it fails.

```tsx
async function handleSave() {
  const nextNotes = [...notes, newNote];
  setNotes(nextNotes);

  try {
    await saveNotes(nextNotes);
  } catch {
    setNotice('The note is visible, but could not be saved to this device.');
  }
}
```

This optimistic example updates the screen before storage finishes. A production app may need to roll back, mark unsaved changes, or queue the write. Decide what behavior is appropriate for the value.

## 7. AsyncStorage is not secure storage

AsyncStorage is unencrypted. Do not store passwords, authentication tokens, private keys, or sensitive data there. In Expo, `expo-secure-store` offers encrypted key-value storage intended for small secrets. Use it according to its platform limitations and current documentation.

```tsx
import * as SecureStore from 'expo-secure-store';

await SecureStore.setItemAsync('session.token', token);
const tokenAgain = await SecureStore.getItemAsync('session.token');
```

Secure storage is not a general database for large collections. The operating system or library may impose size and lifecycle limits. The app should also handle values that are unavailable, invalidated, or removed.

## 8. Choose a store for the size and shape of data

- **Async key-value storage:** Small, non-sensitive preferences or simple serialized app state.
- **Secure key-value storage:** Small credentials or tokens that need platform-protected storage.
- **Database:** Larger structured data, queries, relationships, and transactions.
- **File system:** Documents, downloads, and larger binary content.
- **Server:** Shared account data that must sync across devices.

Do not serialize a huge, frequently changing database into one key. It can become slow and difficult to update safely.

## 9. Version stored data

As an app changes, the shape of stored data may change. Include a version or use a migration strategy so a new release can read or transform older data.

```ts
type SavedNotesV1 = { version: 1; notes: Note[] };

const record: SavedNotesV1 = { version: 1, notes };
await AsyncStorage.setItem(NOTES_KEY, JSON.stringify(record));
```

When loading, check the version and migrate or reset carefully. Preserve user data whenever possible.

## Exercises

1. What happens to `useState` values when the app process ends?
2. Is AsyncStorage encrypted?
3. Why should JSON parsing be wrapped in error handling?
4. Which is a better fit for a small auth token in an Expo app: AsyncStorage or SecureStore?
5. When should you consider a database instead of serializing everything into one key?

### Exercise answers

1. In-memory component state is lost; it must be reloaded from a persistent source if it should survive.
2. No. It is unencrypted key-value storage.
3. Stored data may be invalid, corrupted, or written in an older format; a parse error should not crash the app.
4. SecureStore, because it is intended for small secrets and uses platform-protected storage. Follow its current platform guidance.
5. When the data is large, frequently updated, queried, related, or needs transactional guarantees.

## Challenge: persistent reading list

Create a small service with `loadBooks` and `saveBooks`. Store a list of `{ id, title }` records under a versioned key. Return an empty list when no saved value exists, handle malformed JSON, and explain why you would not use this storage for a private token.

### Challenge answer

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';

type Book = { id: string; title: string };
const BOOKS_KEY = 'reading-list.v1';

export async function saveBooks(books: Book[]) {
  await AsyncStorage.setItem(BOOKS_KEY, JSON.stringify({ version: 1, books }));
}

export async function loadBooks(): Promise<Book[]> {
  const raw = await AsyncStorage.getItem(BOOKS_KEY);
  if (!raw) return [];

  try {
    const parsed = JSON.parse(raw) as { version?: number; books?: unknown };
    if (parsed.version !== 1 || !Array.isArray(parsed.books)) return [];
    return parsed.books.filter(
      (item): item is Book =>
        typeof item === 'object' && item !== null &&
        typeof (item as Book).id === 'string' &&
        typeof (item as Book).title === 'string'
    );
  } catch {
    return [];
  }
}
```

AsyncStorage is unencrypted, so a private token should use a secure storage mechanism instead. The example's reset-on-unknown-version behavior is simple; an app with valuable user data should implement migrations rather than silently dropping it.

## Key takeaway

Use the right persistence tool for the data. AsyncStorage is asynchronous and unencrypted; SecureStore is for small secrets; databases and files suit larger data. Handle missing, invalid, old, and failed storage operations explicitly.

## References

- [React Native: Security (Async Storage)](https://reactnative.dev/docs/security)
- [React Native: AsyncStorage is removed from core](https://reactnative.dev/docs/asyncstorage)
- [Expo: Store data](https://docs.expo.dev/develop/user-interface/store-data/)
- [Expo: SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
