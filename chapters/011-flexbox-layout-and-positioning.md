# Chapter 011: Flexbox Layout and Positioning

## Goals

Understand the main and cross axes, place components with Flexbox, distribute available space, and debug common layout mistakes on different screen sizes.

## 1. Flexbox is the everyday layout tool

React Native uses Flexbox to arrange views. The default `flexDirection` is `column`, so children normally stack vertically. This differs from the browser default many web developers expect.

```tsx
<View style={{ flexDirection: 'row' }}>
  <Text>First</Text>
  <Text>Second</Text>
</View>
```

Use a row for items side by side and a column for items stacked from top to bottom.

## 2. Main axis and cross axis

`flexDirection` chooses the main axis:

- `column`: main axis is vertical; cross axis is horizontal.
- `row`: main axis is horizontal; cross axis is vertical.

Two properties control alignment:

- `justifyContent` distributes children along the **main axis**.
- `alignItems` aligns children along the **cross axis**.

For a column, `justifyContent: 'center'` centers vertically and `alignItems: 'center'` centers horizontally. For a row, those directions switch. If an alignment surprises you, first check `flexDirection`.

## 3. Center content

To center a message in the remaining screen area:

```tsx
const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 24,
  },
});

<View style={styles.screen}>
  <Text>Centered message</Text>
</View>
```

`flex: 1` asks the container to take available space from its parent. If the parent has no size, a child with `flex: 1` may not fill the screen. Check the full ancestor chain when a layout collapses.

## 4. Share space with `flex`

Children with flexible values share available space. For example, a two-panel row can give one side twice the flexible space of the other:

```tsx
<View style={{ flex: 1, flexDirection: 'row' }}>
  <View style={{ flex: 2, backgroundColor: '#dce8ff' }} />
  <View style={{ flex: 1, backgroundColor: '#ffe6d2' }} />
</View>
```

Here the first panel gets about twice the remaining flexible width of the second, subject to other constraints. `flex` is not a fixed pixel measurement.

For a common header row, use `flex: 1` on the flexible title so the action button remains its natural size:

```tsx
<View style={{ flexDirection: 'row', alignItems: 'center' }}>
  <Text style={{ flex: 1 }}>Weekly activity</Text>
  <Pressable onPress={onMore}><Text>More</Text></Pressable>
</View>
```

## 5. Distribute children

`justifyContent` supports values such as `flex-start`, `center`, `flex-end`, `space-between`, `space-around`, and `space-evenly` (check the versioned style reference for exact support).

```tsx
<View style={{ flexDirection: 'row', justifyContent: 'space-between' }}>
  <Text>Back</Text>
  <Text>Next</Text>
</View>
```

This places children at opposite ends of the available main-axis space. It does not add a fixed gap; if spacing must be consistent, use padding or supported gap styles.

## 6. Wrap content when it does not fit

`flexWrap: 'wrap'` lets children move onto another line when necessary. It is useful for tags or small tiles, but test how rows align on narrow screens.

```tsx
<View style={{ flexDirection: 'row', flexWrap: 'wrap' }}>
  {tags.map(tag => <Tag key={tag.id} label={tag.label} />)}
</View>
```

## 7. Positioning

Most layouts work best with normal Flexbox flow. Use `position: 'absolute'` for overlays that intentionally sit on top of a relative container, such as a badge on an avatar.

```tsx
<View style={{ width: 64, height: 64, position: 'relative' }}>
  <Image source={avatar} style={{ width: 64, height: 64, borderRadius: 32 }} />
  <View style={{ position: 'absolute', right: 0, bottom: 0 }}>
    <Text>●</Text>
  </View>
</View>
```

Absolute positioning removes the overlay from normal layout flow. If every screen element uses absolute coordinates, content can overlap when text grows or the device changes size.

## 8. A practical screen layout

This screen keeps a header at the top, allows content to take remaining space, and places an action at the bottom:

```tsx
function SummaryScreen() {
  return (
    <View style={{ flex: 1, padding: 20 }}>
      <Text style={{ fontSize: 24 }}>Your week</Text>
      <View style={{ flex: 1, justifyContent: 'center' }}>
        <Text>Your summary will appear here.</Text>
      </View>
      <Pressable onPress={openDetails}>
        <Text>View details</Text>
      </Pressable>
    </View>
  );
}
```

When a screen has enough content to scroll or the keyboard can cover fields, adapt the container rather than relying on a fixed height. Safe areas and keyboard behavior have dedicated chapters.

## 9. Debug layout systematically

When an item is missing or misplaced:

1. Temporarily add a background color or border to each parent and child.
2. Check whether each parent has a size. `flex: 1` depends on the parent's size.
3. Confirm the parent `flexDirection`, then interpret `justifyContent` and `alignItems` using its axes.
4. Remove conflicting fixed widths, heights, or absolute positions.
5. Test a narrow screen and longer text.

Temporary debug colors are useful; remove them before shipping.

## Exercises

1. In a column container, which axis does `justifyContent` control?
2. A row has `alignItems: 'center'`. Are children centered vertically or horizontally?
3. Why might `flex: 1` not fill the whole screen?
4. What is one risk of placing every element with absolute coordinates?
5. How can two children share the remaining width in a 2-to-1 proportion?

### Exercise answers

1. The vertical main axis.
2. Vertically, because the cross axis of a row is vertical.
3. Its parent or an ancestor may not have a defined available size, or another layout constraint may limit it.
4. Text can grow, screens can vary, and elements can overlap because the children are removed from normal layout flow.
5. Put them in a row and set `flex: 2` on the first child and `flex: 1` on the second, assuming no other constraints dominate their sizes.

## Challenge: build a flexible dashboard row

Create a row with a flexible “Monthly total” label, a total amount, and a small action button. Keep the row aligned vertically. The label should be allowed to take leftover space without pushing the button off screen.

### Challenge answer

```tsx
function TotalRow({ amount, onDetails }) {
  return (
    <View style={{ flexDirection: 'row', alignItems: 'center', padding: 16 }}>
      <Text style={{ flex: 1, fontWeight: '600' }}>Monthly total</Text>
      <Text style={{ marginRight: 12 }}>₹{amount}</Text>
      <Pressable onPress={onDetails} accessibilityRole="button">
        <Text>Details</Text>
      </Pressable>
    </View>
  );
}
```

The label's `flex: 1` consumes leftover row space. The amount and button keep the width their content needs. Test with a longer translated label to confirm the layout remains useful.

## Key takeaway

Flexbox arranges most React Native screens. Set the direction first, then reason about main-axis and cross-axis alignment. Flexible sizing is more resilient than hard-coded screen coordinates.

## References

- [React Native: Flexbox](https://reactnative.dev/docs/flexbox)
- [React Native: Layout with Flexbox](https://reactnative.dev/docs/height-and-width)
- [React Native: View Style Props](https://reactnative.dev/docs/view-style-props)
