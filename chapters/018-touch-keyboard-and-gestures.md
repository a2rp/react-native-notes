# Chapter 018: Touch, Keyboard, and Gestures

## Goals

Make touch interactions understandable and forgiving, keep forms usable while the keyboard is visible, and know when a simple press is enough versus when a gesture library is appropriate.

## 1. Touch interactions with `Pressable`

`Pressable` supports press-in, press-out, press, and long-press events. Use `onPress` for the main action and `onLongPress` only when a longer press has a clear purpose.

```tsx
<Pressable
  onPress={openNote}
  onLongPress={showNoteActions}
  accessibilityRole="button"
  accessibilityLabel={`Open note: ${note.title}`}
  style={({ pressed }) => ({
    padding: 16,
    opacity: pressed ? 0.65 : 1,
  })}
>
  <Text>{note.title}</Text>
</Pressable>
```

Use `hitSlop` to increase the area that can receive a press when there is room, and avoid placing overlapping touch targets. `pressRetentionOffset` can help a press remain active when a finger moves slightly. Verify behavior on physical devices; finger precision is limited.

## 2. Give touch targets clear feedback

Users should know which part of the screen is interactive and whether a press registered. Use pressed styling, a state change, a loading indicator, or a confirmation message. Do not rely on color alone to explain an action.

Avoid nesting pressable controls inside another pressable control unless the behavior is intentional and tested. Nested touch areas can create confusing event handling.

## 3. Keyboard-aware forms

When a keyboard opens, it can cover fields or a submit button. A common approach is a scrollable form with a keyboard-aware container. `KeyboardAvoidingView` can adjust layout on supported platforms, but its behavior needs platform testing.

```tsx
import { KeyboardAvoidingView, Platform, ScrollView } from 'react-native';

function EditProfileScreen() {
  return (
    <KeyboardAvoidingView
      style={{ flex: 1 }}
      behavior={Platform.OS === 'ios' ? 'padding' : undefined}
    >
      <ScrollView
        contentContainerStyle={{ padding: 20 }}
        keyboardShouldPersistTaps="handled"
      >
        <ProfileFields />
        <Pressable onPress={saveProfile}><Text>Save profile</Text></Pressable>
      </ScrollView>
    </KeyboardAvoidingView>
  );
}
```

The right `behavior` can depend on the app's window configuration and platform. Do not blindly copy one setting to every project. Test the focused field, scrolling, submit action, and keyboard dismissal on Android and iOS.

`keyboardShouldPersistTaps` affects whether taps inside a scroll view are handled while the keyboard is visible. Choose a value that lets the user tap a button when appropriate.

## 4. Move between fields

For a multi-field form, use the keyboard's return action to move focus or submit. A ref to a `TextInput` can focus the next field.

```tsx
const passwordRef = useRef<TextInput>(null);

<TextInput
  value={email}
  onChangeText={setEmail}
  returnKeyType="next"
  onSubmitEditing={() => passwordRef.current?.focus()}
/>
<TextInput
  ref={passwordRef}
  value={password}
  onChangeText={setPassword}
  secureTextEntry
  returnKeyType="done"
  onSubmitEditing={submit}
/>
```

Import `useRef` and `TextInput` in a complete component. Ensure the final action is reachable even when the keyboard's return key is not used.

## 5. Dismiss the keyboard intentionally

Users often expect the keyboard to close after submitting or when tapping outside a field. React Native's `Keyboard` API can dismiss it, and scroll view props can control dismissal while scrolling. Choose behavior that does not make it difficult to continue editing.

```tsx
import { Keyboard } from 'react-native';

async function submitSearch() {
  Keyboard.dismiss();
  await runSearch(query);
}
```

Do not dismiss the keyboard after every character or on an unrelated state update.

## 6. Simple presses versus gestures

Use `Pressable` for taps and long presses. For swipes, pans, pinch, rotation, or coordinated gestures, use a maintained gesture library compatible with the project's React Native version and framework. Gesture handling interacts with scrolling and native controls; check installation and platform support before adding it.

For example, a swipe-to-delete row must also remain accessible to people who cannot perform the gesture. Provide a visible menu or delete button as an alternative. A gesture should improve an action, not make it the only way to reach the action.

## 7. Avoid accidental interactions

- Keep unrelated touch targets separated.
- Prevent a save action from being triggered repeatedly while a request is pending.
- Make destructive actions explicit and reversible where practical.
- Avoid relying only on a hidden long-press behavior.
- Test with slower touch, screen readers, and both platform gesture systems.
- Keep rows scrollable; a swipe handler should not accidentally block vertical scrolling.

## Exercises

1. What is the difference between `onPress` and `onLongPress`?
2. Name two ways to help keep a form usable with the keyboard open.
3. Why should a swipe-only delete action have another way to delete?
4. What is a possible problem with overlapping `Pressable` components?
5. When should you choose a gesture library instead of `Pressable`?

### Exercise answers

1. `onPress` responds to a normal press; `onLongPress` responds after the user holds the press long enough.
2. Use a scrollable form, test `KeyboardAvoidingView`, configure `keyboardShouldPersistTaps`, and provide a way to move between fields.
3. Some users cannot perform the gesture or may not discover it. A visible accessible alternative makes the action available to more people.
4. The wrong handler may receive the touch, or the interaction may be hard to predict.
5. For complex motions such as swipe, pan, pinch, or coordinated gestures; first check library compatibility and test interactions with scrolling.

## Challenge: accessible note editor

Plan an edit screen with title and body fields, a Save button, and a long body that may require scrolling. Explain how the user can reach Save while the keyboard is visible and how they can save without relying on a keyboard shortcut.

### Challenge answer

```tsx
function NoteEditor() {
  return (
    <KeyboardAvoidingView style={{ flex: 1 }} behavior={Platform.OS === 'ios' ? 'padding' : undefined}>
      <ScrollView contentContainerStyle={{ padding: 16 }} keyboardShouldPersistTaps="handled">
        <Text>Title</Text>
        <TextInput value={title} onChangeText={setTitle} returnKeyType="next" />
        <Text>Body</Text>
        <TextInput value={body} onChangeText={setBody} multiline style={{ minHeight: 180 }} />
        <Pressable onPress={save} accessibilityRole="button">
          <Text>Save note</Text>
        </Pressable>
      </ScrollView>
    </KeyboardAvoidingView>
  );
}
```

The user can scroll to Save and tap it while the keyboard is open because taps are handled. They can also use the visible Save button after dismissing the keyboard. Test actual platform behavior and adjust the keyboard container as needed.

## Key takeaway

Presses, keyboards, and gestures are central to mobile usability. Make targets clear, keep form actions reachable, test platform behavior, and provide accessible alternatives to gesture-only actions.

## References

- [React Native: Pressable](https://reactnative.dev/docs/pressable)
- [React Native: Keyboard](https://reactnative.dev/docs/keyboard)
- [React Native: KeyboardAvoidingView](https://reactnative.dev/docs/keyboardavoidingview)
- [React Native: TextInput](https://reactnative.dev/docs/textinput)
