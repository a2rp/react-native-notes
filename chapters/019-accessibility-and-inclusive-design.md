# Chapter 019: Accessibility and Inclusive Design

## Goals

Learn practical ways to make an app usable with screen readers, large text, different input methods, and diverse visual needs. Accessibility is a design and testing practice, not a final switch you turn on.

## 1. What accessibility means

Accessibility helps people with different abilities use an app. This includes people who are blind or have low vision, people who are deaf or hard of hearing, people with limited mobility or dexterity, and people with cognitive or learning disabilities. Temporary situations matter too: bright sunlight, a broken speaker, or one hand holding a bag can change how someone interacts with a phone.

Start with four questions:

1. Can the user perceive the information?
2. Can the user operate each control?
3. Can the user understand what happened?
4. Does the app work with the platform's assistive technology?

## 2. Support screen readers

Android TalkBack and iOS VoiceOver read accessible elements and allow users to navigate by touch or keyboard. Interactive elements should have an understandable label, role, and current state.

```tsx
<Pressable
  onPress={toggleFavorite}
  accessibilityRole="button"
  accessibilityLabel={isFavorite ? 'Remove from favorites' : 'Add to favorites'}
  accessibilityState={{ selected: isFavorite }}
>
  <StarIcon filled={isFavorite} />
</Pressable>
```

This communicates the action even though the visible control is only an icon. Use a role that matches the actual behavior. For an in-app action use a button role; reserve a link role for opening an external URL or web page.

## 3. Label fields and controls

Text next to a field may be visible but not necessarily associated with it in a useful way for every platform. Provide a clear accessible label and test it.

```tsx
<Text nativeID="email-label">Email address</Text>
<TextInput
  accessibilityLabel="Email address"
  value={email}
  onChangeText={setEmail}
  keyboardType="email-address"
/>
```

Some platforms support label references such as `accessibilityLabelledBy`; API behavior differs across iOS and Android. A direct `accessibilityLabel` is a simple cross-platform fallback. Avoid redundant labels that cause the screen reader to repeat the same text twice.

## 4. Communicate state and errors

State tells a user whether a control is selected, disabled, checked, expanded, or busy. Use `accessibilityState` for controls where it applies.

```tsx
<Pressable
  onPress={toggleDone}
  accessibilityRole="checkbox"
  accessibilityLabel={task.title}
  accessibilityState={{ checked: task.done }}
>
  <Text>{task.done ? '✓' : '○'} {task.title}</Text>
</Pressable>
```

Do not communicate an error only by turning a field red. Add a message that explains the problem and how to fix it. When status changes dynamically, consider whether the update should be announced. Some live-region APIs are platform-specific; test the actual screen reader experience rather than expecting identical behavior everywhere.

## 5. Preserve readable text

Users may increase system font size. Avoid fixed-height text containers, tiny labels, and layouts that clip content. Prefer wrapping and scrolling. Keep line spacing and contrast comfortable, and do not disable font scaling without a strong, documented reason.

Color contrast matters for text and controls. Status should not depend only on hue: combine color with a label, shape, icon, or other signifier.

## 6. Make controls operable

- Provide touch targets that are easy to hit.
- Keep actions in a predictable order.
- Avoid requiring a fast gesture or precise swipe as the only way to complete a task.
- Make disabled state both visible and programmatically clear.
- Ensure keyboard and switch-control users can reach the same actions.
- Give destructive actions clear names and an opportunity to correct mistakes where practical.

`hitSlop` can enlarge a touchable area's hit region, but it does not change the visual size. Do not let enlarged hit regions overlap neighboring controls.

## 7. Reduce unnecessary motion

Motion can help explain navigation or state changes, but intense or continuous animation can cause discomfort. Respect the user's reduced-motion preference for nonessential motion. React Native's `AccessibilityInfo` can report some accessibility preferences, and animation libraries may expose their own reduced-motion support. Check the current APIs and test the behavior.

## 8. Accessibility is platform-specific

React Native offers cross-platform accessibility props, but Android and iOS differ in how roles, labels, focus, hints, and live updates are interpreted. A screen that seems correct in one platform may announce differently in another.

Test a realistic flow with:

- TalkBack on Android.
- VoiceOver on iOS.
- Large text and display scaling.
- The device keyboard or an external keyboard where available.
- Touch exploration and platform navigation gestures.

Ask people who use assistive technology to test when possible. Automated checks can find some issues, but they cannot tell you whether an interaction makes sense.

## 9. Example: accessible favorite toggle

```tsx
function FavoriteToggle({ favorite, onToggle, title }) {
  return (
    <Pressable
      onPress={onToggle}
      accessibilityRole="togglebutton"
      accessibilityLabel={`${favorite ? 'Remove' : 'Add'} ${title} ${favorite ? 'from' : 'to'} favorites`}
      accessibilityState={{ checked: favorite }}
      hitSlop={8}
      style={({ pressed }) => ({ opacity: pressed ? 0.6 : 1, padding: 8 })}
    >
      <StarIcon filled={favorite} />
    </Pressable>
  );
}
```

The label describes the action, the state describes whether it is on, and the visual feedback reflects a press. If the role or state does not match your target versions, follow the current React Native accessibility reference and verify with screen readers.

## Exercises

1. Why should an icon-only button have an accessibility label?
2. What information does `accessibilityState` provide?
3. Name two ways to communicate an error beyond red color.
4. Why is it important to test both TalkBack and VoiceOver?
5. What can go wrong when a text field has a fixed height?

### Exercise answers

1. The icon's appearance may not explain its purpose to a screen reader user; a label names the action.
2. It describes states such as selected, checked, disabled, expanded, or busy, depending on the control.
3. Show explanatory text, an icon with a label, or a programmatically announced message where appropriate.
4. iOS and Android interpret some accessibility behavior differently; one platform's behavior does not prove the other is correct.
5. Large system text or a long translated value can be clipped or overlap nearby content.

## Challenge: accessible task row

Design a task row with a title, completion control, and delete action. Make completion discoverable as a checkbox, include its current checked state, label the delete action with the task title, and do not make swipe the only deletion method.

### Challenge answer

```tsx
function TaskRow({ task, onToggle, onDelete }) {
  return (
    <View style={{ flexDirection: 'row', alignItems: 'center', padding: 12 }}>
      <Pressable
        onPress={onToggle}
        accessibilityRole="checkbox"
        accessibilityLabel={task.title}
        accessibilityState={{ checked: task.done }}
        style={{ flex: 1, padding: 8 }}
      >
        <Text>{task.done ? '✓' : '○'} {task.title}</Text>
      </Pressable>
      <Pressable
        onPress={onDelete}
        accessibilityRole="button"
        accessibilityLabel={`Delete ${task.title}`}
        hitSlop={8}
      >
        <Text>Delete</Text>
      </Pressable>
    </View>
  );
}
```

The visible Delete action provides an alternative to any optional swipe interaction. Test focus order and announcements with TalkBack and VoiceOver, and adjust roles or labels if they are confusing in practice.

## Key takeaway

Accessible interfaces give controls clear names, roles, and states; preserve readable content; and provide alternatives to color-only or gesture-only interactions. Validate the experience with real platform assistive technology.

## References

- [React Native: Accessibility](https://reactnative.dev/docs/accessibility)
- [React Native: AccessibilityInfo](https://reactnative.dev/docs/accessibilityinfo)
- [Android: Accessibility principles](https://developer.android.com/guide/topics/ui/accessibility/principles)
- [Apple: Accessibility](https://developer.apple.com/accessibility/)
