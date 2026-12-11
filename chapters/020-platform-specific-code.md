# Chapter 020: Platform-Specific Code

## Goals

Share code across Android and iOS where it makes sense, add small platform differences with `Platform`, and split a component into platform-specific files only when the implementation truly differs.

## 1. Start with shared behavior

React Native is valuable partly because common interface and business logic can be shared. Start with one implementation. Test it on each target platform, then add a small platform adjustment only when a real difference requires it.

Avoid adding branches based on guesses such as “Android always needs this.” Test the supported devices and document why a platform-specific choice exists.

## 2. Read the current platform

The `Platform` module provides the current OS, commonly `ios` or `android` for mobile. Use a simple condition for a small difference.

```tsx
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  card: {
    padding: 16,
    ...Platform.select({
      ios: { shadowOpacity: 0.12 },
      android: { elevation: 3 },
      default: {},
    }),
  },
});
```

`Platform.select` returns the value for the best matching platform key. `default` is useful when the app has another platform target such as web. Check the style property reference for platform support.

## 3. Use platform selection for small values

`Platform.select` can choose a component value, style, or other configuration.

```tsx
const buttonPadding = Platform.select({
  ios: 14,
  android: 12,
  default: 12,
});
```

Use this for a small, well-understood difference. If the component becomes a maze of conditions, separate the platform implementations.

## 4. Use platform-specific file extensions

For a larger difference, create files with platform suffixes and import them without the suffix:

```text
DatePicker.ios.tsx
DatePicker.android.tsx
```

```tsx
import DatePicker from './DatePicker';
```

The bundler selects the matching file. Keep the public component API the same in both implementations so the rest of the app can use it without knowing which platform file loaded.

For shared native code with a separate web implementation, projects may also use `.native.tsx` and `.web.tsx`. Confirm the resolution rules for the project's bundler and framework before adding suffix patterns.

## 5. Example: platform-specific picker

Suppose the app requires a date picker whose native experience differs substantially. Keep a shared contract:

```tsx
type DatePickerProps = {
  value: Date;
  onChange: (value: Date) => void;
};
```

Then provide `DatePicker.ios.tsx` and `DatePicker.android.tsx`, each exporting a default component that accepts the same props. The platform-specific file can wrap an appropriate native or community implementation. Confirm each dependency supports the platform and installed framework version.

If the UI is nearly the same, a single component with a small `Platform.select` style may be simpler.

## 6. Do not scatter OS version checks

Sometimes a capability is available only on certain OS versions. Avoid repeating raw version checks across the app. Prefer a library's feature support or a capability check when available. If a version check is required, centralize it, document the reason, and test the boundary versions.

The meaning of `Platform.Version` differs by operating system. For example, Android reports an API version while iOS reports a version string. Do not compare them as if they were one shared number.

## 7. Platform-specific design is not a failure

Android and iOS have different system conventions, controls, navigation, and permission prompts. Shared business logic does not require an identical visual treatment. Use the platform's expected interaction where that improves usability, while preserving the product's recognizable design.

## 8. Keep shared logic separate from UI differences

If only the presentation differs, keep data rules in shared modules and make the UI platform-specific. For example, both date picker implementations should return the same `Date` value. Then the rest of the app does not need separate date-saving logic for each OS.

## Exercises

1. What is a good use for `Platform.select`?
2. When might `.ios.tsx` and `.android.tsx` files be clearer than one conditional-heavy component?
3. Why should both platform versions export the same props?
4. What is risky about comparing `Platform.Version` with one shared threshold for Android and iOS?
5. Should shared business logic usually be duplicated just because the UI is different?

### Exercise answers

1. A small platform-specific style or configuration value with a clear reason.
2. When the component implementation differs substantially between platforms and many branches make one file difficult to maintain.
3. The app can import one component and use the same API regardless of which platform file the bundler selects.
4. The value represents different kinds of version information on Android and iOS, so the same number does not mean the same thing.
5. No. Keep shared rules in one place when possible; isolate only the presentation or capability that genuinely differs.

## Challenge: platform-aware shadow card

Create a card style that uses a subtle iOS shadow and Android elevation, while retaining shared padding, radius, and background. Include a default style for any other supported platform.

### Challenge answer

```tsx
const styles = StyleSheet.create({
  card: {
    padding: 16,
    borderRadius: 12,
    backgroundColor: '#ffffff',
    ...Platform.select({
      ios: {
        shadowColor: '#000000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.12,
        shadowRadius: 5,
      },
      android: { elevation: 3 },
      default: {},
    }),
  },
});
```

Visual properties can render differently by OS version and theme. Check contrast and shadows on physical devices or simulators; do not rely on the style alone to communicate meaning.

## Key takeaway

Share the common path first. Use `Platform` for small differences and platform-specific files for larger implementations. Keep interfaces consistent and avoid scattered, undocumented OS version checks.

## References

- [React Native: Platform-Specific Code](https://reactnative.dev/docs/platform-specific-code)
- [React Native: Platform](https://reactnative.dev/docs/platform)
- [React Native: Using Libraries](https://reactnative.dev/docs/libraries)
