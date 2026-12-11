# Chapter 017: Safe Areas, Status Bars, and Screen Layout

## Goals

Keep important content clear of notches, rounded corners, system bars, and home indicators; understand status-bar configuration; and avoid adding safe-area spacing twice.

## 1. What is a safe area?

The visible app window may extend behind system interface areas. A notch, camera cutout, status bar, navigation bar, rounded corner, or home indicator can cover content near an edge. A safe-area inset describes the space the app should reserve so important content remains visible.

Safe areas are not identical on every phone or orientation. Use a library that reads the platform's current insets instead of hard-coding a top padding such as `StatusBar.currentHeight` for every screen.

## 2. Prefer `react-native-safe-area-context`

The built-in React Native `SafeAreaView` is deprecated in current React Native documentation. For new apps, use the maintained `react-native-safe-area-context` library, following the install steps for the app's framework and version.

An Expo Router project generally configures the provider for you. In another setup, wrap the app with `SafeAreaProvider` before using its components or hooks.

```tsx
import { SafeAreaView } from 'react-native-safe-area-context';
import { Text } from 'react-native';

export default function HomeScreen() {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <Text>Content stays inside the safe area.</Text>
    </SafeAreaView>
  );
}
```

The library's `SafeAreaView` applies insets as padding. Add your own padding as needed; it is added to the safe-area spacing.

## 3. Choose which edges to protect

By default, the library can apply all edges. A screen inside a tab navigator may already have bottom inset handling, so adding another bottom inset could create excess space. Use the `edges` option when the screen intentionally needs only some sides.

```tsx
<SafeAreaView edges={['top', 'left', 'right']} style={{ flex: 1 }}>
  <ScreenContent />
</SafeAreaView>
```

Check whether your navigation library or native tab component already handles safe areas. Avoid wrapping every nested component with another safe-area view without a reason.

## 4. Read insets directly when needed

`useSafeAreaInsets` exposes numeric values for each edge. Use it when a component must calculate custom spacing, such as a floating action button above the home indicator.

```tsx
import { useSafeAreaInsets } from 'react-native-safe-area-context';

function FloatingAction() {
  const insets = useSafeAreaInsets();

  return (
    <Pressable
      style={{ position: 'absolute', right: 16, bottom: insets.bottom + 16 }}
      onPress={createItem}
    >
      <Text>New</Text>
    </Pressable>
  );
}
```

For general screen content, the library's `SafeAreaView` is simpler. The hook can require a provider and may update after layout changes, so use it only where direct inset values help.

## 5. Status bar basics

The status bar displays system information such as time, signal, and battery. React Native's `StatusBar` component can configure supported presentation options, for example the foreground icon/text style.

```tsx
import { StatusBar } from 'react-native';

function Screen() {
  return (
    <>
      <StatusBar barStyle="dark-content" />
      <SafeAreaView style={{ flex: 1 }}>
        <ScreenContent />
      </SafeAreaView>
    </>
  );
}
```

Status-bar behavior differs by OS version and edge-to-edge configuration. Do not rely on setting a status-bar background color to create layout spacing; use safe-area handling and check the current platform documentation. If using Expo's `expo-status-bar`, follow its API and the project's existing configuration.

## 6. Edge-to-edge design

Some apps draw backgrounds behind system bars while keeping controls and text in safe areas. This can create a polished edge-to-edge screen, but it requires deliberate layering:

1. Let a background image or color extend to the screen edge if desired.
2. Keep interactive content and essential text within the safe-area insets.
3. Ensure status-bar icons have enough contrast against the background.
4. Test gesture navigation, system bars, and orientation on target devices.

Do not assume the status bar has one fixed height across all Android devices.

## 7. Modals, navigation, and tabs

Navigation libraries often include safe-area behavior. Modals and full-screen presentations may have different roots or inset requirements. Follow the navigator's documentation and test the actual presentation mode. A safe-area view inside a screen and one around the entire app can interact; avoid duplicate top or bottom spacing.

## 8. Safe areas on web

If the same Expo project targets web, browser safe-area spacing is handled with CSS environment variables and project-specific setup. Do not assume native inset hooks behave exactly like a browser viewport. Follow Expo's web guidance for the installed SDK and rendering mode.

## Exercises

1. Why should an app not hard-code the same top padding for every device?
2. Which safe-area library is recommended by current React Native guidance instead of the deprecated core `SafeAreaView`?
3. Why might a screen inside a tab navigator need no additional bottom inset?
4. What is one good use for `useSafeAreaInsets`?
5. Does status-bar configuration replace safe-area layout?

### Exercise answers

1. Insets vary with device hardware, orientation, system UI, and window mode.
2. `react-native-safe-area-context`.
3. The tab navigator may already reserve space for the bottom system area; adding it again can create excessive padding.
4. Positioning a floating button above the home indicator or calculating custom edge spacing.
5. No. Status bar changes appearance; safe-area layout keeps content clear of covered regions.

## Challenge: safe-area-aware screen

Create a screen with a full-width header, scrollable content, and a floating “Add” action above the bottom system area. Use a safe-area component for the screen and inset data for the floating action. State which edges your safe-area wrapper handles and why.

### Challenge answer

```tsx
function NotesScreen() {
  const insets = useSafeAreaInsets();

  return (
    <SafeAreaView edges={['top', 'left', 'right']} style={{ flex: 1 }}>
      <View style={{ padding: 16 }}>
        <Text style={{ fontSize: 24 }}>Notes</Text>
      </View>
      <FlatList data={notes} keyExtractor={note => note.id} renderItem={renderNote} />
      <Pressable
        onPress={createNote}
        accessibilityRole="button"
        accessibilityLabel="Create a note"
        style={{ position: 'absolute', right: 20, bottom: insets.bottom + 16 }}
      >
        <Text>＋ Add</Text>
      </Pressable>
    </SafeAreaView>
  );
}
```

The wrapper protects the top and horizontal edges; the floating action uses the bottom inset directly. In a real navigation layout, check whether a tab bar already handles that bottom region and adjust accordingly.

## Key takeaway

Safe areas protect content from device and system UI. Use `react-native-safe-area-context`, check what navigation already handles, and treat status-bar appearance separately from content positioning.

## References

- [React Native: SafeAreaView (deprecated)](https://reactnative.dev/docs/SafeAreaView)
- [Expo: Safe Areas](https://docs.expo.dev/develop/user-interface/safe-areas/)
- [Expo: react-native-safe-area-context](https://docs.expo.dev/versions/latest/sdk/safe-area-context/)
- [React Native: StatusBar](https://reactnative.dev/docs/statusbar)
