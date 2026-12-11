# Chapter 009: Core Components and APIs

## Goals

Recognize the core React Native components, combine them into a screen, and choose components based on what the user needs to do.

## 1. Start with the building blocks

React Native includes components for common interface tasks. You import them from `react-native` and compose them as React elements.

```tsx
import {
  ActivityIndicator,
  Image,
  Pressable,
  ScrollView,
  Switch,
  Text,
  TextInput,
  View,
} from 'react-native';
```

The core components below are enough to build many beginner screens. Some projects add framework or community components for navigation, gestures, icons, and other features.

## 2. `View`: group and lay out content

`View` is a container. Use it to group components, apply layout styles, and build sections of a screen.

```tsx
<View style={{ padding: 16, gap: 8 }}>
  <Text>Account</Text>
  <Text>Signed in as Mina</Text>
</View>
```

React Native layout uses Flexbox by default. A `View` is not an HTML `<div>`; use React Native properties and supported styles.

## 3. `Text`: display and nest text

Use `Text` for visible text. Nested `Text` can style portions of a sentence. Unlike on the web, plain text generally must be inside a `Text` component.

```tsx
<Text>
  Total: <Text style={{ fontWeight: '700' }}>₹240</Text>
</Text>
```

For long text, test wrapping and scaling on small screens and with larger system font settings.

## 4. `Pressable` and `Button`: respond to an action

`Pressable` gives control over the content and press states. It is a common choice for custom buttons or tappable rows.

```tsx
<Pressable
  onPress={saveChanges}
  accessibilityRole="button"
  accessibilityLabel="Save changes"
  style={({ pressed }) => ({ opacity: pressed ? 0.65 : 1, padding: 12 })}
>
  <Text>Save</Text>
</Pressable>
```

The core `Button` is a simple platform-styled control with limited customization. Use it for a basic action when its platform appearance is acceptable. For either component, ensure the label communicates the action and the target is comfortable to tap.

## 5. `TextInput`: collect text

`TextInput` accepts text from the keyboard. In a controlled field, keep the value in state and update it with `onChangeText`.

```tsx
const [email, setEmail] = useState('');

<TextInput
  value={email}
  onChangeText={setEmail}
  placeholder="name@example.com"
  keyboardType="email-address"
  autoCapitalize="none"
  autoCorrect={false}
/>
```

Set keyboard options to help the user enter the expected value. They do not replace validation: the app still needs to check input before using or submitting it.

## 6. `Image`: display local and remote images

For a bundled image, use a static `require` so the bundler can find the asset. A remote image uses a URI and needs explicit dimensions or a layout that gives it a size.

```tsx
<Image
  source={require('./assets/cover.png')}
  style={{ width: 120, height: 160, borderRadius: 8 }}
  accessibilityLabel="Blue book cover"
/>

<Image
  source={{ uri: 'https://example.com/avatar.png' }}
  style={{ width: 48, height: 48, borderRadius: 24 }}
  accessibilityLabel="Profile picture"
/>
```

Remote images can fail to load or be slow. Provide an appropriate placeholder or fallback when images are important to the task. Avoid embedding private information in a public image URL.

## 7. `ScrollView` and virtualized lists

`ScrollView` is suitable for a short page with a bounded amount of content. It renders all of its children, so a very long list can use too much memory and work.

```tsx
<ScrollView contentContainerStyle={{ padding: 16 }}>
  <Text>Profile details</Text>
  <Text>Additional information…</Text>
</ScrollView>
```

For a long or changing collection, prefer `FlatList` or `SectionList`. They render visible items efficiently and support useful list behaviors. We cover them in Chapter 015.

## 8. `Switch`: represent a setting

`Switch` represents an on/off value. Keep it controlled with a boolean state value and `onValueChange`.

```tsx
const [notificationsEnabled, setNotificationsEnabled] = useState(false);

<View>
  <Text>Notifications</Text>
  <Switch value={notificationsEnabled} onValueChange={setNotificationsEnabled} />
</View>
```

The setting label should make clear what the switch changes. If a preference must persist after the app closes, save it using an appropriate storage mechanism; state alone only lasts as long as its owner remains mounted.

## 9. `ActivityIndicator`: communicate loading

Use `ActivityIndicator` to show that work is in progress, such as a request. Also provide useful context for assistive technology and handle success, empty, and error states.

```tsx
{loading ? (
  <View accessibilityLabel="Loading your orders">
    <ActivityIndicator />
    <Text>Loading orders…</Text>
  </View>
) : (
  <OrderList orders={orders} />
)}
```

Do not show a spinner forever if work fails. Stop loading and explain what the user can do next.

## 10. Put components together

Here is a compact contact card. The example uses several core components and keeps the action in a callback.

```tsx
function ContactCard({ name, email, onMessage }) {
  return (
    <View style={{ flexDirection: 'row', alignItems: 'center', gap: 12, padding: 16 }}>
      <Image
        source={require('./assets/avatar-placeholder.png')}
        style={{ width: 52, height: 52, borderRadius: 26 }}
        accessibilityLabel="Contact avatar"
      />
      <View style={{ flex: 1 }}>
        <Text style={{ fontWeight: '700' }}>{name}</Text>
        <Text>{email}</Text>
      </View>
      <Pressable onPress={onMessage} accessibilityRole="button">
        <Text>Message</Text>
      </Pressable>
    </View>
  );
}
```

In a full app, define prop types, styles, and accessibility details appropriate for the app. This small example demonstrates composition, not a finished production design.

## Exercises

1. Which component would you choose for a long list of hundreds of records: `ScrollView` or `FlatList`? Why?
2. What is the difference between `Pressable` and the core `Button`?
3. What two props connect a controlled text field to state?
4. Why should a remote `Image` have a known layout size?
5. A loading spinner stays visible after a request error. What state or behavior should be changed?

### Exercise answers

1. `FlatList`, because it virtualizes the list and avoids rendering every row at once.
2. `Pressable` allows custom children and styling based on press state; `Button` is a simpler, platform-styled control with limited customization.
3. `value` receives the current state and `onChangeText` updates that state.
4. The layout needs space to render the image; explicit dimensions also make the screen layout predictable while the remote image loads.
5. Set loading to false in both success and error paths and display an error message or retry action.

## Challenge: build a profile summary

Compose a profile summary with a local avatar, a name, a short status message, and a “Follow” pressable. Include an accessibility label for the image and a meaningful button role. Do not put unrelated text outside `Text`.

### Challenge answer

```tsx
function ProfileSummary({ name, status, onFollow }) {
  return (
    <View style={{ padding: 16, gap: 8 }}>
      <Image
        source={require('./assets/avatar.png')}
        style={{ width: 72, height: 72, borderRadius: 36 }}
        accessibilityLabel={`${name}'s profile picture`}
      />
      <Text style={{ fontSize: 20, fontWeight: '700' }}>{name}</Text>
      <Text>{status}</Text>
      <Pressable onPress={onFollow} accessibilityRole="button">
        <Text>Follow</Text>
      </Pressable>
    </View>
  );
}
```

The parent supplies `name`, `status`, and `onFollow`, so this component can be reused for different profiles.

## Key takeaway

React Native core components give you building blocks for containers, text, input, images, presses, scrolling, settings, and loading feedback. Choose a component that matches the amount of data and the user's task, then make its state and accessibility clear.

## References

- [React Native: Core Components and APIs](https://reactnative.dev/docs/components-and-apis)
- [React Native: View](https://reactnative.dev/docs/view)
- [React Native: Text](https://reactnative.dev/docs/text)
- [React Native: Pressable](https://reactnative.dev/docs/pressable)
- [React Native: TextInput](https://reactnative.dev/docs/textinput)
- [React Native: Image](https://reactnative.dev/docs/image)
- [React Native: FlatList](https://reactnative.dev/docs/flatlist)
