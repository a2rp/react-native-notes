# Chapter 012: Responsive Design and Dimensions

## Goals

Build screens that adapt to different phones, tablets, orientations, and text settings. Use flexible layouts first, then use measured dimensions when a design truly depends on window size.

## 1. Design for changing space

Mobile devices do not all have the same usable area. A user can rotate the device, open split-screen, use a tablet, or increase system text size. A layout that looks good only at one fixed width can clip labels or hide actions.

Prefer these strategies:

- Let Flexbox divide available space.
- Use padding and margins instead of hard-coding every coordinate.
- Allow text to wrap and content to scroll when necessary.
- Keep important controls reachable on narrow screens.
- Test with long text and larger accessibility font settings.

## 2. Density-independent dimensions

React Native layout dimensions are generally expressed in density-independent units rather than raw physical pixels. The operating system maps these units to each device's display density. As a result, a width of `100` in a style is not necessarily 100 physical screen pixels.

For most layouts, use numeric style values and let Flexbox size the content. Use `PixelRatio` only when you need to reason about device pixel density or image resolution; do not convert every style measurement manually.

## 3. Read the current window size

Use the `useWindowDimensions` hook when a component needs the current app window dimensions. It updates when the window changes, unlike reading a dimension once at module load.

```tsx
import { useWindowDimensions, View, Text } from 'react-native';

function ResponsivePanel() {
  const { width } = useWindowDimensions();
  const isWide = width >= 700;

  return (
    <View style={{ flex: 1, flexDirection: isWide ? 'row' : 'column', padding: 16 }}>
      <View style={{ flex: 1 }}><Text>Main content</Text></View>
      {isWide ? <View style={{ width: 280 }}><Text>Side panel</Text></View> : null}
    </View>
  );
}
```

The threshold is a product design choice, not a universal phone/tablet boundary. Test layouts around the threshold and ensure content still works on smaller windows.

## 4. Why window size matters

The application window can be smaller than the full physical screen. System UI, split-screen, foldable devices, and app presentation can change available size. `useWindowDimensions` describes the current app window, which is usually the value a component wants for layout.

Avoid this pattern for responsive render logic:

```js
const width = Dimensions.get('window').width; // Read once when this module loads
```

If the window later changes, the module-level value does not automatically trigger a component render. Prefer the hook for reactive layout decisions.

## 5. Use percentages carefully

Percentages can be useful for a component relative to its parent, but they require a parent with a meaningful size. Flexbox is often easier for distributing space.

```tsx
<View style={{ width: '100%', paddingHorizontal: 16 }}>
  <View style={{ width: '70%', minHeight: 48 }} />
</View>
```

If percentage sizing appears broken, check the parent's dimensions and layout constraints. A child cannot calculate 70% of an unknown parent size.

## 6. Keep content readable

Do not assume text will always use the exact size shown on your development device. Users may enlarge system text. Let labels wrap where possible, avoid fixed-height text containers, and provide scroll behavior on content-heavy screens.

For images, preserve aspect ratio and size the containing view deliberately. If a graphic is decorative, make sure it does not push critical content off-screen.

## 7. A responsive card grid

This example shows a simple switch from one column to two columns when enough window width is available. `flexWrap` lets cards move to a new line; each card uses a proportion of the row.

```tsx
function CardGrid({ cards }) {
  const { width } = useWindowDimensions();
  const columns = width >= 700 ? 2 : 1;

  return (
    <View style={{ flexDirection: 'row', flexWrap: 'wrap', padding: 8 }}>
      {cards.map(card => (
        <View key={card.id} style={{ width: columns === 2 ? '50%' : '100%', padding: 8 }}>
          <Card title={card.title} description={card.description} />
        </View>
      ))}
    </View>
  );
}
```

Check whether internal padding and borders reduce the usable content area. A production grid may use a maximum width and a centered container on large screens.

## 8. Test useful scenarios

Try at least:

- A narrow phone width.
- A wider phone or tablet.
- Portrait and landscape if the app supports rotation.
- A longer translated label.
- Larger system text settings.
- A keyboard-visible form.
- An empty state and a screen with the longest realistic content.

Simulator previews help, but test on real devices too when the feature depends on platform behavior or touch.

## Exercises

1. Why is `useWindowDimensions` generally more appropriate than a one-time `Dimensions.get('window')` for responsive logic?
2. What does a numeric style width represent in React Native: always physical pixels, or a density-independent layout unit?
3. Give two ways to reduce clipping on a narrow phone.
4. A percentage width has no visible effect. What should you inspect first?
5. Why should a screen with user-generated text usually avoid a fixed height?

### Exercise answers

1. The hook updates when the app window changes and causes the component to render with the new dimensions.
2. It represents a density-independent layout unit; the platform maps it to physical pixels.
3. Allow text wrapping, use flexible widths, reduce unnecessary fixed sizes, let content scroll, or move secondary content below the main content.
4. Inspect the parent container's size and layout. Percentages need a meaningful parent dimension.
5. Text length and accessibility font scaling vary. A fixed height can clip content or hide controls.

## Challenge: adaptive account screen

Design an account screen with a profile summary and a list of settings. On a narrow window, stack them vertically. On a wider window, place them side by side. Keep the settings area flexible and allow the profile panel to have a comfortable maximum width.

### Challenge answer

```tsx
function AccountScreen() {
  const { width } = useWindowDimensions();
  const wide = width >= 760;

  return (
    <View style={{
      flex: 1,
      flexDirection: wide ? 'row' : 'column',
      padding: 16,
      alignItems: 'stretch',
    }}>
      <View style={{ width: wide ? 300 : '100%', maxWidth: 420, padding: 12 }}>
        <ProfileSummary />
      </View>
      <View style={{ flex: 1, padding: 12 }}>
        <SettingsList />
      </View>
    </View>
  );
}
```

The wider layout gives the settings list remaining room. The threshold and panel width should be tested with actual content, long labels, and the target devices.

## Key takeaway

Responsive React Native layouts adapt to the current app window and the user's content settings. Prefer Flexbox and content-aware sizing; use `useWindowDimensions` when layout decisions depend on width or height, then test the edge cases.

## References

- [React Native: useWindowDimensions](https://reactnative.dev/docs/usewindowdimensions)
- [React Native: Dimensions](https://reactnative.dev/docs/dimensions)
- [React Native: Height and Width](https://reactnative.dev/docs/height-and-width)
- [React Native: Flexbox](https://reactnative.dev/docs/flexbox)
