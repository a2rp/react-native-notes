# Chapter 038: Theming, Dark Mode, and Design Systems

## Goals

After this chapter, you will be able to:

- Organize colors and spacing as reusable design tokens.
- Respond to the device's light or dark preference.
- Let a user choose system, light, or dark mode.
- Share theme values through React Context.
- Review themes for consistency, accessibility, and persistence.

## 1. What is a theme?

A theme is a set of visual choices an app uses consistently: colors, typography, spacing, borders, and sometimes elevation or icon styles. A design system adds reusable rules and components so multiple screens look and behave consistently.

Instead of choosing a different gray on every screen, define a semantic token such as `surface` and assign it a light and dark value. Semantic names describe a purpose; they are more useful than names such as `gray700` in app UI code.

## 2. Define light and dark palettes

```ts
export const palettes = {
  light: {
    background: '#FFFFFF',
    surface: '#F3F4F6',
    text: '#171717',
    mutedText: '#555B66',
    border: '#D5D8DE',
    primary: '#2457C5',
    onPrimary: '#FFFFFF',
    danger: '#B42318',
  },
  dark: {
    background: '#121417',
    surface: '#20242A',
    text: '#F4F5F7',
    mutedText: '#B8BEC8',
    border: '#3A4049',
    primary: '#9BB8FF',
    onPrimary: '#111A30',
    danger: '#FF8A80',
  },
} as const;

export type ColorScheme = keyof typeof palettes;
export type Palette = (typeof palettes)[ColorScheme];
```

Define the roles your screens need. A dark theme should be designed intentionally; simply inverting every color can produce poor contrast, overly bright surfaces, or confusing emphasis.

## 3. Follow the system preference

React Native's `useColorScheme` hook subscribes to changes in the active system appearance:

```tsx
import { Text, View, useColorScheme } from 'react-native';
import { palettes } from './palettes';

export function ThemedGreeting() {
  const systemScheme = useColorScheme();
  const scheme = systemScheme === 'dark' ? 'dark' : 'light';
  const colors = palettes[scheme];

  return (
    <View style={{ flex: 1, backgroundColor: colors.background, padding: 20 }}>
      <Text style={{ color: colors.text }}>Welcome</Text>
    </View>
  );
}
```

The system preference can change while the app is running, such as when a scheduled dark-mode setting switches at sunset. `useColorScheme` re-renders when the preference changes. See [Appearance](https://reactnative.dev/docs/appearance) and [`useColorScheme`](https://reactnative.dev/docs/usecolorscheme).

## 4. Add a user-selectable theme

Some apps let users choose **System**, **Light**, or **Dark**. Store the user's choice as an override; use the system preference only when the choice is `system`.

```tsx
import { createContext, useContext, useState } from 'react';
import type { ReactNode } from 'react';
import { useColorScheme } from 'react-native';
import { palettes, type ColorScheme, type Palette } from './palettes';

type ThemeMode = 'system' | 'light' | 'dark';
type ThemeContextValue = {
  mode: ThemeMode;
  scheme: ColorScheme;
  colors: Palette;
  setMode: (mode: ThemeMode) => void;
};

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const systemScheme = useColorScheme() ?? 'light';
  const [mode, setMode] = useState<ThemeMode>('system');
  const scheme: ColorScheme = mode === 'system' ? systemScheme : mode;

  return (
    <ThemeContext.Provider value={{ mode, scheme, colors: palettes[scheme], setMode }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const value = useContext(ThemeContext);
  if (!value) throw new Error('useTheme must be used inside ThemeProvider');
  return value;
}
```

Wrap the app once near its root:

```tsx
<ThemeProvider>
  <AppNavigation />
</ThemeProvider>
```

Then a screen can use semantic values:

```tsx
import { Text, View } from 'react-native';
import { useTheme } from './ThemeProvider';

function SettingsCard() {
  const { colors } = useTheme();
  return (
    <View style={{ backgroundColor: colors.surface, borderColor: colors.border, borderWidth: 1, padding: 16 }}>
      <Text style={{ color: colors.text }}>Appearance</Text>
    </View>
  );
}
```

This example shows the central pattern. In a larger app, add typed tokens for spacing, text styles, radii, and other shared values. Avoid importing palette constants directly in every component if you want user overrides to work consistently.

## 5. Persist a user's choice

If the theme setting should survive app restarts, save the `ThemeMode` value using a local preference store such as AsyncStorage. On app launch, read it and apply it before displaying the main screen if you want to avoid a brief theme flash. Validate saved data because local storage can be missing or malformed.

Theme preference is generally non-sensitive and can use ordinary key-value storage. See Chapter 023 for persistence patterns and Chapter 036 for choosing storage by sensitivity.

## 6. Build a small design system

A design system helps when it reduces repeated decisions:

- **Tokens:** colors, spacing, typography, radii, and shadows.
- **Components:** buttons, cards, text fields, badges, and alerts.
- **Rules:** interaction states, accessibility expectations, and platform-specific behavior.

Example spacing tokens:

```ts
export const spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
} as const;
```

Avoid creating a generic component for every single `View`. Abstract repeated patterns that have a meaningful shared design or behavior. Keep the system easy to change and document its intended use.

## 7. Contrast and accessibility

Check text against its background in both themes. Do not rely on color alone to communicate status; include labels, icons, or shape differences. Make focus, disabled, pressed, selected, and error states visible in both palettes. Test text at larger accessibility sizes and test real devices with screen readers and high-contrast settings.

Small muted text is especially likely to become unreadable. A color that looks good on a laptop may fail in outdoor lighting or on a low-quality display. Review combinations with an accessibility contrast checker and follow applicable accessibility guidance. Chapter 019 covers inclusive interaction in more detail.

## 8. Platform and system UI

Your app's content, navigation bars, status bar, alerts, pickers, and system dialogs may use separate configuration. Check your navigation and status-bar libraries for theme settings, and test both schemes on Android and iOS. `useColorScheme` reports the active preference, but your custom components still need to apply the chosen tokens.

Avoid forcing the app to a fixed theme if the product intends to follow the system. If you do offer a manual override, make the setting easy to find and restore to “System.”

## Exercises

1. Why are semantic tokens such as `surface` useful?
2. What should happen when `ThemeMode` is `system` and the device switches to dark mode?
3. Why is inverting every light-theme color often insufficient?
4. Name two accessibility checks to perform in a dark theme.

### Exercise answers

1. They express the role of a color and let you change a design consistently without editing every screen.
2. The app should use the current system preference. `useColorScheme` subscribes to preference changes and triggers a render.
3. Some colors become too bright, contrast can fail, and the visual hierarchy can change. Dark palettes need intentional values.
4. Check text contrast and verify that status is not communicated by color alone. Also test larger text and screen readers.

## Challenge: add theme selection to settings

Create a Settings section with System, Light, and Dark options. Apply the selection app-wide, persist it between launches, and ensure the screen remains readable in all modes.

### Challenge answer: suggested plan

1. Create a typed `ThemeMode` union and provide it through a root-level theme context.
2. Use `useColorScheme` when the selected mode is `system`; otherwise use the explicit override.
3. Persist only the mode string, and validate it on load before accepting it.
4. Provide a clear selected state and accessible labels for the three options.
5. Apply semantic tokens to screens, cards, navigation, text inputs, and status bars.
6. Check contrast and test system changes while the app is open.
7. Test restart behavior, missing preference, corrupted preference, and both platform targets.

## Key takeaways

- Use semantic design tokens to keep screens consistent.
- `useColorScheme` follows system appearance and updates when it changes.
- Keep `system`, `light`, and `dark` modes distinct when offering an override.
- Persist non-sensitive preferences carefully and avoid a startup theme flash where possible.
- Design and test dark mode for contrast, hierarchy, and accessibility.

## References

- [React Native Appearance](https://reactnative.dev/docs/appearance)
- [React Native `useColorScheme`](https://reactnative.dev/docs/usecolorscheme)
- [React Native Accessibility](https://reactnative.dev/docs/accessibility)
- [AsyncStorage documentation](https://react-native-async-storage.github.io/async-storage/)
