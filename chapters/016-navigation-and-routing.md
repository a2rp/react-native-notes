# Chapter 016: Navigation and Routing

## Goals

Learn how mobile apps move between screens, create routes with Expo Router, use stack and tab layouts, pass small route parameters, and keep navigation distinct from component state.

## 1. Navigation is part of the app structure

Most apps have more than one screen. A navigation system keeps track of which screen is visible, how a user arrived there, and how the Back action should behave.

Common patterns include:

- **Stack:** Open a detail screen above the current screen; Back returns to the previous one.
- **Tabs:** Switch between top-level areas such as Home, Search, and Settings.
- **Drawer:** Open a side panel of destinations.
- **Modal:** Present a focused task above the current screen.

Choose a pattern that matches the user's tasks. Do not add nested navigators unless they solve a real navigation problem.

## 2. Expo Router uses files as routes

New Expo projects commonly include Expo Router. It derives routes from files inside the project's `app/` or `src/app/` directory, depending on the template.

```text
src/app/
├── _layout.tsx       # Shared navigation layout
├── index.tsx          # Initial route: /
├── settings.tsx       # Route: /settings
└── notes/
    ├── index.tsx      # Route: /notes
    └── [id].tsx       # Dynamic route: /notes/:id
```

The initial `index` route is selected by the router. A `_layout.tsx` file defines a navigator or shared providers for its route group. Files outside the route directory are usually for components, hooks, utilities, and data logic—not screens.

If the project does not use Expo Router, use its existing navigation library and project conventions instead of copying this file-based setup.

## 3. Define a stack layout

An Expo Router stack can use the routes in its folder and configure screen options.

```tsx
// src/app/_layout.tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: 'Notes' }} />
      <Stack.Screen name="notes/[id]" options={{ title: 'Note' }} />
    </Stack>
  );
}
```

The `name` values correspond to route files relative to the layout. Start with the generated layout in your project; default templates can already include tabs or a stack.

## 4. Navigate with links or a router action

Use `Link` when a UI element represents a destination. It makes the destination explicit and works well for navigation the user can see.

```tsx
import { Link } from 'expo-router';
import { Text } from 'react-native';

<Link href="/settings" asChild>
  <Pressable accessibilityRole="button">
    <Text>Open settings</Text>
  </Pressable>
</Link>
```

For navigation triggered after an event, use the router API:

```tsx
import { useRouter } from 'expo-router';

function SaveAndOpenButton() {
  const router = useRouter();

  async function saveThenOpen() {
    await saveDraft();
    router.push('/settings');
  }

  return <Button title="Save and continue" onPress={saveThenOpen} />;
}
```

Use `push` when you want a new screen on the stack. Use other router actions such as `navigate` or `replace` only when their back-stack behavior matches the intended flow. Check the current Expo Router guide for distinctions.

## 5. Use tabs for top-level destinations

A tabs layout creates persistent top-level navigation. For Expo Router, the `_layout.tsx` file can return a `Tabs` navigator. The generated project may use native tabs or another tab implementation depending on its template and platform.

```tsx
import { Tabs } from 'expo-router';

export default function TabLayout() {
  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ title: 'Home' }} />
      <Tabs.Screen name="settings" options={{ title: 'Settings' }} />
    </Tabs>
  );
}
```

Keep the number of tabs focused on the main areas users visit often. Secondary tasks usually belong behind a screen or menu.

## 6. Dynamic route parameters

A file named `[id].tsx` represents a value in the route. Read the value with `useLocalSearchParams`.

```tsx
// src/app/notes/[id].tsx
import { useLocalSearchParams } from 'expo-router';
import { Text, View } from 'react-native';

export default function NoteDetails() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const note = findNoteById(id);

  if (!note) {
    return <Text>This note could not be found.</Text>;
  }

  return (
    <View>
      <Text>{note.title}</Text>
      <Text>{note.body}</Text>
    </View>
  );
}
```

Use a stable identifier in the route. A screen must handle missing, malformed, or deleted IDs instead of assuming the record exists.

## 7. Pass small parameters, load the data

Pass the identifier or a small filter in a route. The destination can use it to find the data in a store or request it from a service. Avoid passing large objects, secrets, or private content in the URL.

```tsx
router.push({ pathname: '/notes/[id]', params: { id: note.id } });
```

The route is a location, not the database. If the note changes after navigation, the destination should read the current source of truth.

## 8. Back behavior and navigation state

On mobile, users expect a visible back control or the platform's back gesture/button to return to the previous place. Test it on Android and iOS. Use `replace` for transitions where returning to the previous screen would be confusing, such as after completing a sign-in flow, but choose deliberately.

Keep screen-local values such as an unsaved search query in component state. Put shared data in a suitable shared store or data layer. Navigation parameters should not become an accidental substitute for app state.

## 9. React Navigation is another option

React Navigation lets you define navigators in code and remains a widely used community solution. Expo Router is file-based and integrates closely with Expo, including URL paths and deep-linking conventions. Choose the system already used by the project or the one that best fits your needs. Do not install both navigation systems for the same flow without a clear integration plan.

## Exercises

1. What does a stack navigator do when opening a detail screen?
2. In Expo Router, what route does `settings.tsx` usually represent?
3. What is the purpose of `_layout.tsx`?
4. Why is passing a note's ID usually preferable to passing the entire note and its private content in a URL?
5. When might `replace` be better than `push`?

### Exercise answers

1. It places the detail screen above the current screen so Back can return to the previous screen.
2. `/settings`.
3. It defines shared route layout or a navigator for the routes below it and can host shared providers or screen options.
4. An ID is small and stable; the destination can load current data. Large or private content in URLs can leak into logs, links, or diagnostics.
5. After a completed flow such as sign-in, when returning to the previous screen should not be part of the user's expected Back path.

## Challenge: notes stack and tabs

Plan a notes app with Home and Settings tabs, plus a note detail screen that opens above the tabs. Sketch a route tree and write a link that opens note ID `n42`.

### Challenge answer

One possible structure:

```text
src/app/
├── _layout.tsx              # Root stack
├── (tabs)/
│   ├── _layout.tsx          # Home and Settings tabs
│   ├── index.tsx            # Home
│   └── settings.tsx         # Settings
└── notes/
    └── [id].tsx             # Detail screen above the tabs
```

Open the detail route with:

```tsx
<Link href={{ pathname: '/notes/[id]', params: { id: 'n42' } }}>
  Open note
</Link>
```

The root stack can contain the `(tabs)` group and the `notes/[id]` screen. The note route should still handle a missing ID or a note that no longer exists.

## Key takeaway

Navigation describes how users move through an app. In Expo Router, route files and layouts define the structure; links or router actions move to screens, and small stable parameters identify the data a destination should load.

## References

- [React Native: Navigation](https://reactnative.dev/docs/navigation)
- [Expo Router: Core Concepts](https://docs.expo.dev/router/basics/core-concepts/)
- [Expo Router: Navigation](https://docs.expo.dev/router/basics/navigation/)
- [Expo Router: Stack](https://docs.expo.dev/router/advanced/stack/)
- [Expo Router: Tabs](https://docs.expo.dev/router/advanced/tabs/)
