# Chapter 006: JSX, Components, and Props

## Goals

By the end, you can build a screen from small React Native components, pass values through props, render children, and choose component boundaries that make code easier to reuse.

## 1. JSX describes a tree

JSX is a syntax for describing what a component should render. It is written inside JavaScript or TypeScript and compiled into React calls. Curly braces let you insert a JavaScript expression.

```jsx
const city = 'Jaipur';

function CityLabel() {
  return <Text>Current city: {city}</Text>;
}
```

React Native core UI uses native components such as `View`, `Text`, and `Pressable`. Ordinary strings must appear inside `Text`; use `View` to group layout. A fragment (`<>...</>`) can group components without adding a view.

```jsx
import { Text, View } from 'react-native';

function Greeting() {
  return (
    <View>
      <Text>Hello!</Text>
      <Text>Welcome back.</Text>
    </View>
  );
}
```

## 2. A component is a reusable function

A function component returns UI. Give it a name that begins with a capital letter so React can distinguish it from a normal function or a built-in platform component.

```jsx
function SectionTitle() {
  return <Text>My saved places</Text>;
}
```

Use the component inside another component as an element: `<SectionTitle />`. A component should describe one coherent piece of UI. A title, row, button, card, or screen can each be a component when that boundary helps explain or reuse the interface.

## 3. Pass information with props

Props are inputs from a parent. A child reads them but should not mutate them.

```jsx
function PlaceCard({ name, distance }) {
  return (
    <View>
      <Text>{name}</Text>
      <Text>{distance} km away</Text>
    </View>
  );
}

function PlacesScreen() {
  return (
    <View>
      <PlaceCard name="City Garden" distance={1.2} />
      <PlaceCard name="Riverside Walk" distance={3.5} />
    </View>
  );
}
```

The values are different for each card, but the presentation is shared. Use braces for non-string JavaScript values: `distance={1.2}`, `isOpen={true}`, or `onPress={handlePress}`.

You can provide a default when a prop is missing:

```jsx
function Greeting({ name = 'there' }) {
  return <Text>Hello, {name}!</Text>;
}
```

## 4. Pass behavior with callback props

A reusable child can notify its parent that something happened by calling a callback prop. The parent decides what to do.

```jsx
function RemoveButton({ onRemove }) {
  return (
    <Pressable onPress={onRemove} accessibilityRole="button">
      <Text>Remove</Text>
    </Pressable>
  );
}

function FavoriteRow() {
  function removeFavorite() {
    console.log('Parent handles removing the favorite');
  }

  return <RemoveButton onRemove={removeFavorite} />;
}
```

This keeps the button reusable. It does not need to know where favorites are stored.

## 5. The special `children` prop

Content written between a component's opening and closing tags is passed as `children`. This is useful for reusable containers such as panels.

```jsx
function Panel({ children }) {
  return <View style={{ padding: 16, borderRadius: 12 }}>{children}</View>;
}

function HelpScreen() {
  return (
    <Panel>
      <Text>Need help?</Text>
      <Text>Choose a topic to continue.</Text>
    </Panel>
  );
}
```

`children` can be text or other elements. A component should document or constrain what it expects when arbitrary children would not make sense.

## 6. Conditional UI

Use JavaScript conditions to describe different states of a screen. A readable ternary works for two alternatives; `&&` is convenient when a section is either shown or hidden.

```jsx
function SyncMessage({ isSyncing, error }) {
  if (error) {
    return <Text>Sync failed. Please try again.</Text>;
  }

  return isSyncing ? <Text>Syncing…</Text> : <Text>All changes saved.</Text>;
}
```

Avoid putting a number directly before `&&`, because `0 && <Text />` evaluates to `0`. A safer version is `{unreadCount > 0 && <Text>New messages</Text>}`.

## 7. List components need stable keys

When mapping data to elements, provide each element a stable key. The key helps React match an item across updates. Prefer a unique identifier from your data; avoid using an array index when items can be inserted, removed, or reordered.

```jsx
function PlaceList({ places }) {
  return (
    <View>
      {places.map(place => (
        <PlaceCard key={place.id} name={place.name} distance={place.distance} />
      ))}
    </View>
  );
}
```

For long mobile lists, use `FlatList` rather than rendering an unbounded array of rows in a `ScrollView`. That component is covered later.

## 8. Type component props

In TypeScript, write a type for the component's inputs. This makes required and optional values clear.

```tsx
type PlaceCardProps = {
  name: string;
  distanceKm: number;
  isOpen?: boolean;
};

function PlaceCard({ name, distanceKm, isOpen = false }: PlaceCardProps) {
  return (
    <View>
      <Text>{name}</Text>
      <Text>{distanceKm} km away</Text>
      {isOpen ? <Text>Open now</Text> : <Text>Hours unavailable</Text>}
    </View>
  );
}
```

## Exercises

1. Create a `BookTitle` component that accepts a `title` string and displays it in `Text`.
2. Why should a child component not directly change one of its props?
3. Add a `children` prop to a reusable `Card` that wraps its content in a `View`.
4. An array of users has stable `id` values. What should you use as the key when rendering each row?
5. What can go wrong with `{messages.length && <Text>Messages</Text>}` when the list is empty?

### Exercise answers

1. `function BookTitle({ title }) { return <Text>{title}</Text>; }`
2. Props belong to the parent. Mutating them breaks one-way data flow and makes it hard to understand which component owns a value. The child should request a change through a callback.
3. `function Card({ children }) { return <View style={{ padding: 16 }}>{children}</View>; }`
4. Use `key={user.id}` because it identifies the same user when the array changes.
5. When length is zero, the expression evaluates to `0`, which may be rendered as text. Use `{messages.length > 0 && <Text>Messages</Text>}` or a conditional expression.

## Challenge: reusable status card

Build a `TaskStatus` component with props `title`, `completed`, and `onToggle`. It should show the title, a short status, and a pressable label that calls the callback. Use it twice with different values.

### Challenge answer

```jsx
function TaskStatus({ title, completed, onToggle }) {
  return (
    <View>
      <Text>{title}</Text>
      <Text>{completed ? 'Complete' : 'Not complete'}</Text>
      <Pressable onPress={onToggle} accessibilityRole="button">
        <Text>{completed ? 'Mark incomplete' : 'Mark complete'}</Text>
      </Pressable>
    </View>
  );
}

function TaskScreen() {
  return (
    <View>
      <TaskStatus title="Read a chapter" completed={false} onToggle={() => {}} />
      <TaskStatus title="Take a break" completed onToggle={() => {}} />
    </View>
  );
}
```

In a real screen, replace the empty callbacks with functions that update parent-owned state. The example focuses on component structure and props.

## Key takeaway

Components break a screen into named, reusable pieces. Props carry data and callbacks from parent to child; `children` lets a component wrap content. Keep ownership of changing data clear and provide stable keys for lists.

## References

- [React: Your First Component](https://react.dev/learn/your-first-component)
- [React: Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [React: Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [React Native: Core Components](https://reactnative.dev/docs/components-and-apis)
