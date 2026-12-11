# Chapter 010: Styling and StyleSheet

## Goals

Learn how React Native styles differ from browser CSS, organize styles with `StyleSheet.create`, combine and conditionally apply styles, and build a readable visual hierarchy.

## 1. Styles are JavaScript objects

React Native does not use a browser CSS file for its core components. A style is a JavaScript object passed to the component's `style` prop.

```tsx
<Text style={{ color: '#24324a', fontSize: 20, fontWeight: '700' }}>
  Reading list
</Text>
```

Style property names use camelCase: `backgroundColor`, `borderRadius`, `marginTop`. Most dimensions are numbers measured in density-independent units; use strings for values such as percentages where the property supports them. Do not copy every CSS property directly—check the React Native style reference.

## 2. Use `StyleSheet.create`

For more than a tiny inline style, define styles outside the component. This keeps the component's JSX focused on structure and makes styles easier to reuse.

```tsx
import { StyleSheet, Text, View } from 'react-native';

function WelcomeCard() {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>Welcome</Text>
      <Text style={styles.body}>Your notes are ready.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 20,
    borderRadius: 12,
    backgroundColor: '#ffffff',
  },
  title: {
    fontSize: 22,
    fontWeight: '700',
    color: '#172033',
  },
  body: {
    marginTop: 8,
    fontSize: 16,
    color: '#4d5b73',
  },
});
```

`StyleSheet.create` helps organize styles and can provide editor/type checking benefits. It is not required for every style; a small dynamic value may be clearer inline.

## 3. Combine styles

The `style` prop can accept an object or an array of style objects. Later entries override earlier entries for the same property.

```tsx
<View style={[styles.button, disabled && styles.buttonDisabled]}>
  <Text style={styles.buttonLabel}>Continue</Text>
</View>
```

This example applies `buttonDisabled` only when `disabled` is true. Another common pattern is a function that selects a style from a state:

```tsx
<Pressable
  style={({ pressed }) => [styles.button, pressed && styles.buttonPressed]}
  onPress={onContinue}
>
  <Text style={styles.buttonLabel}>Continue</Text>
</Pressable>
```

## 4. Reuse design values

Repeated colors, spacing, and typography are easier to maintain when named once.

```tsx
const colors = {
  primary: '#2457c5',
  text: '#172033',
  muted: '#667085',
  surface: '#ffffff',
};

const spacing = { small: 8, medium: 16, large: 24 };

const styles = StyleSheet.create({
  screen: { flex: 1, padding: spacing.medium, backgroundColor: colors.surface },
  heading: { color: colors.text, fontSize: 24, marginBottom: spacing.small },
  caption: { color: colors.muted, fontSize: 14 },
});
```

This is a simple start for a design system. Later you can place tokens in a separate module or connect them to a theme.

## 5. Text and platform rendering

Text styles can inherit through nested `Text` elements. Layout styles belong on containers such as `View`. Verify font families, weights, shadows, and platform-specific appearance on both platforms if your app supports both.

```tsx
<Text style={styles.paragraph}>
  You saved <Text style={styles.emphasis}>three notes</Text> today.
</Text>
```

## 6. Avoid fixed layouts where possible

Fixed width and height can be useful for icons or predictable controls, but a whole screen designed around one phone size can clip or leave awkward gaps on another. Prefer Flexbox, padding, maximum widths, and content-aware sizing. We cover detailed layout in Chapter 011 and responsive design in Chapter 012.

## 7. Styles are not all of accessibility

Color contrast, text size, touch target size, and visible focus/pressed feedback affect usability. Do not communicate status with color alone. A red error should also have explanatory text or an accessible label. Accessibility is discussed in Chapter 019.

## 8. Common CSS differences

- Property names use camelCase (`fontSize`, not `font-size`).
- Values are generally numbers or supported strings, not CSS text.
- There is no browser DOM, CSS selector cascade, or arbitrary `className` in core components.
- Layout uses Flexbox, but React Native defaults differ from browser CSS; for example, flex direction defaults to a column.
- Some visual properties vary by platform or component. Check the style property documentation.

## Exercises

1. Change the browser CSS property `background-color` to its React Native style name.
2. In `[styles.card, isSelected && styles.selected]`, what happens when `isSelected` is false?
3. Why might `StyleSheet.create` be useful?
4. A screen uses `width: 390` for every device. Give two more flexible layout choices.
5. Why should an error message not rely only on red text?

### Exercise answers

1. `backgroundColor`.
2. The second entry evaluates to `false`, so the base `styles.card` remains applied and no selected style is added.
3. It separates presentation from JSX, supports reuse, and can provide editor/type checking assistance.
4. Use `flex: 1`, percentage sizing where supported, `maxWidth` with centered content, or let content determine its size with padding.
5. Some people cannot distinguish the color, and colors can appear differently across displays. Include text or another non-color indicator.

## Challenge: design a reusable card

Create styles for a white card with rounded corners, comfortable padding, a bold title, muted description text, and a blue action label. Use named colors and spacing values. Include a selected variant that adds a border without replacing the base card styles.

### Challenge answer

```tsx
const palette = {
  surface: '#ffffff',
  text: '#172033',
  muted: '#667085',
  primary: '#2457c5',
  outline: '#2457c5',
};
const space = { card: 16, small: 6 };

const styles = StyleSheet.create({
  card: {
    padding: space.card,
    borderRadius: 12,
    backgroundColor: palette.surface,
    borderWidth: 1,
    borderColor: 'transparent',
  },
  selected: { borderColor: palette.outline },
  title: { color: palette.text, fontSize: 18, fontWeight: '700' },
  description: { color: palette.muted, marginTop: space.small },
  action: { color: palette.primary, fontWeight: '600', marginTop: space.card },
});

function InfoCard({ selected, title, description, onOpen }) {
  return (
    <View style={[styles.card, selected && styles.selected]}>
      <Text style={styles.title}>{title}</Text>
      <Text style={styles.description}>{description}</Text>
      <Pressable onPress={onOpen} accessibilityRole="button">
        <Text style={styles.action}>Open</Text>
      </Pressable>
    </View>
  );
}
```

The selected style is added on top of the base card, so it changes the border while retaining padding and background color.

## Key takeaway

React Native styles are JavaScript objects, not browser CSS. Use clear names, reusable design values, and style arrays for state variations. Build flexible layouts and check appearance on the actual platforms and screen sizes you support.

## References

- [React Native: Style](https://reactnative.dev/docs/style)
- [React Native: StyleSheet](https://reactnative.dev/docs/stylesheet)
- [React Native: View Style Props](https://reactnative.dev/docs/view-style-props)
- [React Native: Text Style Props](https://reactnative.dev/docs/text-style-props)
