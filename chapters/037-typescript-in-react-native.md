# Chapter 037: TypeScript in React Native

## Goals

By the end of this chapter, you will be able to:

- Configure TypeScript in an Expo or React Native CLI project.
- Type component props, state, events, and lists.
- Model loading, success, and error states safely.
- Avoid common escapes such as `any` and unchecked JSON assumptions.
- Run a type check and understand what TypeScript does not check.

## 1. What TypeScript adds

TypeScript adds static types to JavaScript. The compiler can catch many mistakes while you write code, and your editor can provide better completion and navigation. TypeScript does not validate data received from a server at runtime, and it does not prevent every bug.

React Native transforms TypeScript for the app bundle, while `tsc` is commonly used to check types. A type check is a useful separate step from running the app.

## 2. Add TypeScript to the project

New Expo templates include TypeScript. To add it to an existing Expo app, use Expo's dependency installer and base config:

```bash
npx expo install typescript @types/react --dev
npx expo customize tsconfig.json
```

Expo's `tsconfig.json` normally extends `expo/tsconfig.base`. React Native CLI projects use the TypeScript config appropriate for their installed React Native version. Follow the [Expo TypeScript guide](https://docs.expo.dev/guides/typescript/) or [React Native TypeScript guide](https://reactnative.dev/docs/typescript) for exact setup.

Use `.tsx` for files containing JSX and `.ts` for files without JSX. Keep the platform entrypoint files expected by the app template unchanged unless the setup guide says otherwise.

## 3. Type component props

Describe the data a component accepts:

```tsx
import { Text, View } from 'react-native';

type GreetingProps = {
  name: string;
  messageCount?: number;
};

export function Greeting({ name, messageCount = 0 }: GreetingProps) {
  return (
    <View>
      <Text>Hello, {name}!</Text>
      <Text>You have {messageCount} messages.</Text>
    </View>
  );
}
```

`name` is required. `messageCount` is optional, and the component supplies a default. Use `type` or `interface` consistently with your team's preference. Let TypeScript infer straightforward values instead of adding redundant annotations everywhere.

For children, use React's `PropsWithChildren` or `ReactNode` as appropriate:

```tsx
import type { PropsWithChildren } from 'react';
import { View } from 'react-native';

type CardProps = PropsWithChildren<{ title: string }>;

function Card({ title, children }: CardProps) {
  return <View accessibilityLabel={title}>{children}</View>;
}
```

## 4. Type state and events

TypeScript can infer simple state from its initial value:

```tsx
import { useState } from 'react';
import { Button, Text } from 'react-native';

export function Likes() {
  const [likes, setLikes] = useState(0);

  return (
    <>
      <Text>Likes: {likes}</Text>
      <Button title="Like" onPress={() => setLikes(value => value + 1)} />
    </>
  );
}
```

If the state can contain different shapes, define that explicitly. Event handlers are often inferred from React Native component props. When extracting one, you can import the relevant event type from React Native, but prefer inference when it stays clear.

```tsx
import { useState } from 'react';
import { Text, TextInput, View } from 'react-native';

export function NameInput() {
  const [name, setName] = useState('');

  return (
    <View>
      <TextInput value={name} onChangeText={setName} placeholder="Your name" />
      <Text>Hello, {name || 'friend'}.</Text>
    </View>
  );
}
```

## 5. Use union types for screen states

Separate booleans can accidentally describe impossible states, such as `loading === true` and `error !== null` and `data === null` all at once. A discriminated union makes valid states explicit:

```ts
type Result<T> =
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };

function describeResult(result: Result<string[]>) {
  switch (result.status) {
    case 'loading':
      return 'Loading…';
    case 'success':
      return `Loaded ${result.data.length} items`;
    case 'error':
      return result.message;
  }
}
```

After checking `status`, TypeScript knows which other properties exist. This is called narrowing. It is useful for data loading screens, form submission, permission state, and navigation flows.

## 6. Type API data safely

This assertion does not validate the data:

```ts
const user = (await response.json()) as User;
```

The server could return a different shape. Start with `unknown`, then validate it at the boundary with a schema library or a small type guard:

```ts
type User = { id: string; displayName: string };

function isUser(value: unknown): value is User {
  if (typeof value !== 'object' || value === null) return false;
  const candidate = value as Record<string, unknown>;
  return typeof candidate.id === 'string' &&
    typeof candidate.displayName === 'string';
}

async function fetchUser(): Promise<User> {
  const response = await fetch('https://example.com/api/user');
  if (!response.ok) throw new Error('Could not load user');

  const body: unknown = await response.json();
  if (!isUser(body)) throw new Error('The server returned an unexpected user');
  return body;
}
```

This checks only the fields used in this example. For larger schemas, use a runtime validator and keep the client type aligned with the API contract.

## 7. Type lists and reusable data

Use a type for the record and let `FlatList` infer item types from its data:

```tsx
import { FlatList, Text } from 'react-native';

type Book = { id: string; title: string; author: string };

function BookList({ books }: { books: Book[] }) {
  return (
    <FlatList
      data={books}
      keyExtractor={book => book.id}
      renderItem={({ item }) => <Text>{item.title} — {item.author}</Text>}
    />
  );
}
```

Avoid using an array index as the key when records have stable IDs. Avoid `any[]`; it disables useful checking for every item.

## 8. Type navigation and native APIs

Navigation libraries provide their own route parameter types. Define valid route names and parameters according to the router you use, then use its typed hooks. Do not copy one library's navigation type into another library; APIs differ.

Native modules and Expo SDK packages often export TypeScript types. Prefer those over hand-written guesses. When using platform-specific APIs, check whether a type or feature exists on every target platform and provide a fallback or platform-specific implementation where needed (Chapter 020).

## 9. Avoid unsafe type escapes

Common escapes include:

- `any`: turns off type checking for a value.
- `as SomeType`: tells the compiler to trust you without runtime validation.
- `!`: says a value cannot be null without proving it.

Use them only at well-understood boundaries and explain why. Prefer `unknown` for external data, optional chaining or explicit checks for nullable values, and small types that describe real states.

## 10. Run a type check

Run the TypeScript compiler without emitting JavaScript:

```bash
npx tsc --noEmit
```

Some Expo projects provide an `npm run tsc` script; use the script configured in your repository. Add type checking to CI so a mistake is caught before merging. Type checking does not replace linting, tests, or device testing.

## Exercises

1. What file extension should a React component with JSX use: `.ts` or `.tsx`?
2. Why is `response.json() as User` not runtime validation?
3. What advantage does a discriminated union have over three unrelated booleans?
4. When might `unknown` be safer than `any`?

### Exercise answers

1. `.tsx`.
2. A type assertion only informs TypeScript; it does not inspect or reject the actual JSON at runtime.
3. The union restricts the value to known states and lets TypeScript narrow the available data for each state.
4. When data comes from an untrusted source such as a server or storage. `unknown` requires checking before use, while `any` allows unchecked operations.

## Challenge: type a search screen

Build a search screen with a text input and results. Model loading, empty results, success, and failure as explicit states. Validate server data before rendering it.

### Challenge answer: suggested design

1. Define `SearchResult` with stable `id` and `title` fields.
2. Define a union such as `idle | loading | success | error`; for success, store the results array.
3. Keep the search query as a string and use the controlled `TextInput` pattern.
4. When the request completes, validate the response from `unknown` into `SearchResult[]` before setting success state.
5. In rendering, switch on the state and show a useful loading, no-results, result-list, or retryable error UI.
6. Use `FlatList<SearchResult>` or inferred generic types with stable ID keys.
7. Run `npx tsc --noEmit`, add unit tests for the validator, and test the screen on a device.

## Key takeaways

- TypeScript checks relationships in code before runtime; it does not validate server data automatically.
- Type props and meaningful states, and allow simple values to be inferred.
- Use discriminated unions to describe mutually exclusive UI states.
- Treat API JSON and persisted data as `unknown` until validated.
- Avoid `any` and assertions when a small runtime check can protect the boundary.
- Run type checking in local development and CI.

## References

- [Expo: Using TypeScript](https://docs.expo.dev/guides/typescript/)
- [React Native: Using TypeScript](https://reactnative.dev/docs/typescript)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
