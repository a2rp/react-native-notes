# Chapter 029: Animations and Reanimated

## Goals

After this chapter, you will be able to:

- Pick a simple animation tool for the job.
- Animate values with React Native's built-in `Animated` API.
- Use Reanimated shared values, animated styles, and timing or spring animations.
- Keep motion understandable, responsive, and respectful of accessibility needs.

## 1. Why animation helps

Animation can show cause and effect: a button presses, a card expands, or a loading indicator signals progress. Good motion helps a person understand what changed. Motion that is constant, slow, or purely decorative can distract and make an app harder to use.

Start with a question: “What will this movement help the user understand?” If you do not have a good answer, the screen may not need the animation.

## 2. Choose an animation approach

React Native includes the `Animated` API. It is suitable for common transitions, such as fading or moving a view, especially when the animation can use the native driver. For more interactive motion tied to gestures, scroll, or rapidly changing values, Reanimated offers shared values and worklets designed to run animation updates on the UI thread.

Do not install an animation library just because an app has one animated icon. Keep dependencies small and verify that the library version matches the React Native and Expo versions in your project.

## 3. Built-in `Animated`: a fade example

This example fades a message in when the component mounts:

```tsx
import { useEffect, useRef } from 'react';
import { Animated, Text } from 'react-native';

export function FadeMessage() {
  const opacity = useRef(new Animated.Value(0)).current;

  useEffect(() => {
    const animation = Animated.timing(opacity, {
      toValue: 1,
      duration: 250,
      useNativeDriver: true,
    });
    animation.start();
    return () => animation.stop();
  }, [opacity]);

  return (
    <Animated.View style={{ opacity }}>
      <Text>Welcome back!</Text>
    </Animated.View>
  );
}
```

`Animated.Value` stores the value being animated. `Animated.timing` moves it toward the target over time. The native driver can run supported property animations without sending every frame through JavaScript. Opacity and transforms are common supported choices. Check the current React Native documentation before trying to animate layout properties with the native driver.

An animated value should consistently use the same driver. Avoid starting one animation on a value with `useNativeDriver: true` and a later one on the same value with a different driver. See [React Native Animated](https://reactnative.dev/docs/animated).

## 4. Install Reanimated in an Expo project

For a compatible current Expo SDK, use Expo's installer so it chooses matching package versions:

```bash
npx expo install react-native-reanimated react-native-worklets
```

Reanimated 4 requires the React Native New Architecture. A Community CLI project needs the Worklets Babel plugin configured according to the current setup guide, and native dependencies may need a rebuild after installation. These setup details can change, so use the [official Reanimated installation page](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/getting-started/) for the version your project actually uses.

## 5. Reanimated's basic pieces

- A **shared value** stores a value that can be read by animation work on the UI thread.
- `useAnimatedStyle` creates a style that responds to a shared value.
- `withTiming` animates at a specified duration.
- `withSpring` animates with spring-like movement.
- A **worklet** is a function that Reanimated can run in its animation runtime. Most beginner examples are marked automatically by the library's tooling.

The following button grows while pressed and springs back when released:

```tsx
import { Pressable, Text } from 'react-native';
import Animated, {
  useAnimatedStyle,
  useSharedValue,
  withSpring,
} from 'react-native-reanimated';

export function SpringButton() {
  const scale = useSharedValue(1);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));

  return (
    <Pressable
      accessibilityRole="button"
      onPressIn={() => { scale.value = withSpring(0.94); }}
      onPressOut={() => { scale.value = withSpring(1); }}
      onPress={() => console.log('Button activated')}
    >
      <Animated.View
        style={[
          { backgroundColor: '#3157d5', padding: 16, borderRadius: 10 },
          animatedStyle,
        ]}
      >
        <Text style={{ color: 'white' }}>Press me</Text>
      </Animated.View>
    </Pressable>
  );
}
```

The `Pressable` still performs a normal accessible press action; animation is feedback, not a replacement for functionality. The animated style reads `scale.value`, and the event handlers update it. In this example, the shared value changes in event callbacks rather than during render.

## 6. Timing, springs, and sequences

Use timing when duration and progression should feel predictable, such as a fade. Use a spring when an element should feel physically responsive, such as a panel settling into place.

```tsx
import { useSharedValue, withSequence, withTiming } from 'react-native-reanimated';

function ProgressExample() {
  const progress = useSharedValue(0);

  function showProgress() {
    progress.value = withSequence(
      withTiming(1, { duration: 300 }),
      withTiming(0.7, { duration: 150 }),
    );
  }

  // Call showProgress from a button's onPress handler.
  return null;
}
```

`withSequence` runs animations in order. Other useful tools include `withRepeat` for a deliberate loop and `withDelay` for a delayed start. Stop or reset animations when a screen is dismissed if the animation could continue doing unnecessary work. Avoid endless, high-contrast movement unless it communicates an active state.

## 7. Animate only what needs to move

Prefer animating `opacity` and `transform` for simple movement or scale. Repeatedly measuring layout or triggering React renders on every animation frame is usually unnecessary. Let the animation system update the animated property, and use React state for meaningful application state such as whether a panel is expanded.

For example, React state can decide whether a panel should be open, while an animated value controls how it enters. Do not copy every frame of animation into React state; that can cause avoidable rendering work.

## 8. Gestures and scroll-linked motion

Gesture-driven animation can make interactions feel direct, but it introduces coordination between touch handling and the UI thread. Reanimated is often paired with React Native Gesture Handler for draggable cards and swipe gestures. Learn the gesture library's current setup before composing a production gesture; see the [Reanimated gesture fundamentals](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/handling-gestures/).

Start with a small interaction:

1. Define the allowed movement range.
2. Update the visual position during the gesture.
3. On release, choose a destination based on the final position or velocity.
4. Provide a non-gesture way to do the same task when the action matters.

Never make a critical command discoverable only by swiping. Keep a visible button or other accessible control.

## 9. Accessibility and reduced motion

Some people experience discomfort from motion, parallax, scaling, or rapid transitions. Follow the platform's reduced-motion preference when possible. Reanimated provides reduced-motion APIs; consult its current [accessibility guide](https://docs.swmansion.com/react-native-reanimated/docs/guides/accessibility/) and [useReducedMotion reference](https://docs.swmansion.com/react-native-reanimated/docs/device/useReducedMotion/) for the installed version.

When reduced motion is enabled, consider removing decorative movement or replacing it with a quick opacity change. Do not rely on animation alone to communicate success, error, or selection: include text, labels, color/shape cues, and accessibility announcements as appropriate.

Also test that animated controls remain reachable by screen readers and retain their correct roles and labels. Chapter 019 covers accessibility in more depth.

## 10. Debugging animation issues

- **The animation does not run:** check that the component is mounted and the event handler fires.
- **The app warns about a driver:** use one driver consistently for a given `Animated.Value`.
- **Reanimated reports a worklet/plugin issue:** confirm package compatibility, plugin setup, and that Metro/native builds were refreshed as directed by the install guide.
- **It works in development but not on a device:** test a development build and the target platform; native dependencies may need rebuilding.
- **Motion feels sluggish:** shorten the transition, reduce the number of simultaneous animations, and avoid causing React renders on every frame.

## Exercises

1. When might the built-in `Animated` API be enough? When might Reanimated be a better fit?
2. In the spring button example, what does the shared value store?
3. Why is it a problem to use different drivers for animations on the same `Animated.Value`?
4. Name two ways to make an animation more accessible.

### Exercise answers

1. A simple fade or transform can often use `Animated`. Reanimated is useful for interactive or gesture-linked motion and complex UI-thread updates.
2. It stores the scale factor used by the animated transform.
3. An animated value is expected to use one driver consistently; mixing drivers can produce warnings or unsupported behavior.
4. Respect reduced-motion settings and do not communicate meaning through motion alone. Keep controls labeled and operable without gestures.

## Challenge: Animate an expandable card

Create a card with an accessible button that expands to reveal details. Animate its opacity or scale, provide a visible “Show details” / “Hide details” label, and make the information available even when motion is reduced.

### Challenge answer: suggested implementation plan

1. Store `expanded` as React state because it describes the content visibility.
2. Use a shared value for the visual transition, and update it when `expanded` changes.
3. Wrap the trigger in a `Pressable` with `accessibilityRole="button"` and an accessibility label that includes the current action.
4. Keep the detail content logically available to assistive technology; do not make an animation the only way to discover it.
5. If the reduced-motion preference is enabled, show the same final state with little or no movement.
6. Test repeated taps, navigation away during a transition, small screens, and screen-reader navigation.

## Key takeaways

- Animate to explain an interaction or state change.
- Built-in `Animated` is useful for common transitions; Reanimated adds powerful interactive motion.
- Shared values and animated styles keep frame-by-frame updates out of React render state.
- Match animation packages and configuration to the project's React Native/Expo version.
- Respect reduced motion and provide accessible ways to use every important action.

## References

- [React Native Animations](https://reactnative.dev/docs/animations)
- [React Native Animated API](https://reactnative.dev/docs/animated)
- [Reanimated: Getting started](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/getting-started/)
- [Reanimated: Your first animation](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/your-first-animation/)
- [Reanimated: Accessibility](https://docs.swmansion.com/react-native-reanimated/docs/guides/accessibility/)
