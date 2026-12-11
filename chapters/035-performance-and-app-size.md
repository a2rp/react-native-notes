# Chapter 035: Performance and App Size

## Goals

After this chapter, you will be able to:

- Measure performance instead of optimizing by guesswork.
- Understand why development builds can feel slower than release builds.
- Improve long-list rendering with `FlatList` carefully.
- Reduce avoidable React work, oversized assets, and unused dependencies.
- Inspect the real app artifact to understand its size.

## 1. Performance is what the user experiences

Users notice slow launch, delayed taps, dropped animation frames, blank image areas, laggy scrolling, and long waits without feedback. These problems can come from different parts of the app: JavaScript work, native rendering, large images, network requests, storage, or the device itself.

Start with a user-visible symptom. “The app is slow” is too broad. “On a mid-range Android phone, the first scroll of the 500-row list freezes for half a second” gives you a place to investigate.

## 2. Measure in the right build

Development mode adds checks, warnings, and debugging tools. It can be much slower than a release build. Always verify performance in a release or release-like build on a representative device before deciding that a production problem exists (or that it is fixed).

React Native has a JavaScript thread and a native UI thread. Heavy JavaScript work can delay JS-driven updates and event handling. The native UI may still scroll or animate in some cases, but a delayed JS response can make the overall interaction feel unresponsive.

Use React Native DevTools' Profiler and platform tools to identify the work that takes time. Change one likely cause at a time and measure again. See the [React Native Performance guide](https://reactnative.dev/docs/performance).

## 3. Large lists: render only what is needed

For a long list, use `FlatList` or `SectionList` instead of placing hundreds or thousands of rows inside a `ScrollView`. Virtualized lists render a window of visible items and recycle work as the user scrolls.

```tsx
import { FlatList, Text } from 'react-native';

type Contact = { id: string; name: string };
const ROW_HEIGHT = 64;

export function ContactList({ contacts }: { contacts: Contact[] }) {
  return (
    <FlatList
      data={contacts}
      keyExtractor={contact => contact.id}
      renderItem={({ item }) => <Text style={{ height: ROW_HEIGHT }}>{item.name}</Text>}
      getItemLayout={(_, index) => ({
        length: ROW_HEIGHT,
        offset: ROW_HEIGHT * index,
        index,
      })}
    />
  );
}
```

`getItemLayout` is useful when every row has a known fixed size because the list can skip measuring each item. Do not copy this calculation for rows with variable height; incorrect measurements create scrolling and positioning bugs. Use stable IDs for keys and keep row content reasonably lightweight.

See [Optimizing FlatList Configuration](https://reactnative.dev/docs/optimizing-flatlist-configuration) and the [FlatList reference](https://reactnative.dev/docs/flatlist).

## 4. Avoid unnecessary renders

When a component re-renders, its children may also do work. This is normal React behavior and is not automatically a problem. First profile. Then consider whether:

- A state value belongs higher or lower in the component tree.
- A child receives a new object or function on every render and recalculates expensive work.
- A list item has expensive rendering that can be isolated or memoized.
- A large calculation can be done outside render or deferred.

`React.memo`, `useMemo`, and `useCallback` can help when they avoid measured expensive work. Adding them everywhere makes code harder to read and may not improve performance. Correctness comes first.

Avoid storing every animation frame in React state. For frame-by-frame motion, use an animation system designed for that purpose (Chapter 029). Avoid unnecessary `console.log` calls in performance-sensitive release code; debugging output can add overhead.

## 5. Images and media

Large source images can use a lot of memory even if they are displayed as small thumbnails. Prepare image sizes suitable for the UI, compress assets, and load remote images with a clear placeholder/error state. Consider image caching where it fits the app.

For an image displayed in a list, avoid loading an enormous original when a small thumbnail is available. If zooming an image, animate a transform rather than repeatedly changing its width and height when possible.

Review bundled videos, fonts, icons, audio, and other static assets. Expo's [asset guide](https://docs.expo.dev/develop/user-interface/assets/) explains asset handling; [optimizing Expo app size](https://docs.expo.dev/distribution/app-size/) explains how to inspect and reduce shipped content.

## 6. Network and startup costs

Do not block the first screen on data that can load later. Display a useful shell, load essential data first, and defer optional content. Cache appropriate data (Chapter 028), paginate large responses, and avoid sending the same request repeatedly due to effects or remounts.

Review startup imports and packages. A library may add JavaScript bundle weight, native binaries, or both. Remove unused dependencies and import only the modules you need. Use measurement rather than assuming a package's size from its name.

## 7. App size: measure the build artifact

The source `assets` folder does not tell the whole story. The shipped app also includes native libraries, fonts, images, JavaScript code, and platform-specific resources. Inspect actual build artifacts:

- Android: use Android Studio's APK Analyzer or appropriate bundle analysis tools.
- iOS: inspect the IPA/archive using Xcode tooling and Apple's app-size guidance.
- JavaScript bundle: Expo Atlas can help visualize bundle composition in Expo projects.

Potential improvements include compressing oversized assets, removing unused dependencies, avoiding multiple packages that solve the same problem, and disabling optional native image formats only when your app does not use them. Do not remove a format that users need just to reduce a build number.

## 8. A practical profiling workflow

1. Pick a specific interaction and device.
2. Record a baseline in a release-like build.
3. Use DevTools or platform profilers to identify expensive JS, React rendering, native rendering, memory, or network work.
4. Form one hypothesis, such as “row measurement causes the scroll hitch.”
5. Make one change, such as adding accurate `getItemLayout` for fixed-height rows.
6. Repeat the same measurement and compare results.
7. Test a slower device and check memory, battery, and accessibility effects too.

Optimizations trade off readability, memory, development complexity, and app size. Keep changes that solve a measured problem without causing worse behavior elsewhere.

## Exercises

1. Why should you test performance in a release build?
2. When is `getItemLayout` useful, and when should you avoid it?
3. Does adding `useMemo` to every component guarantee a faster app?
4. Why should app size be measured from a build artifact?

### Exercise answers

1. Development checks and debugging features add overhead, so development performance may not represent the shipped app.
2. It helps when row dimensions are known and fixed. Avoid it for variable-height rows unless you can provide correct measurements.
3. No. Memoization has costs and can add complexity. Profile first and apply it only where it avoids meaningful work.
4. A shipped app includes native dependencies, assets, fonts, and generated resources beyond the visible source folders.

## Challenge: diagnose a slow catalog screen

A catalog screen has 800 products, large images, and scrolling that stutters on a mid-range phone. Write a step-by-step plan to improve it without guessing.

### Challenge answer: suggested plan

1. Reproduce the hitch in a release-like build on the same phone and record the screen and baseline.
2. Confirm that the screen uses `FlatList`, stable product IDs, and a lightweight row component.
3. Profile scrolling and determine whether JS rendering, image decode/memory, layout measurement, or network work is responsible.
4. If row height is fixed, add accurate `getItemLayout`; otherwise optimize variable-height measurement and row complexity.
5. Use appropriately sized thumbnails and cache remote images; avoid downloading full-resolution media for list rows.
6. Avoid unnecessary state updates and expensive calculations in every row; memoize only after the profiler shows repeated costly work.
7. Compare performance and memory again, then test on both Android and iOS.
8. Inspect the built app size and remove assets or native dependencies only when unused.

## Key takeaways

- Measure a clear symptom in a release-like build before optimizing.
- Use virtualized lists and accurate row layout data for large lists.
- Optimize images and startup/network work based on evidence.
- Memoization is a tool, not a default requirement.
- Inspect actual app artifacts to understand app size.

## References

- [React Native Performance](https://reactnative.dev/docs/performance)
- [Optimizing FlatList Configuration](https://reactnative.dev/docs/optimizing-flatlist-configuration)
- [FlatList](https://reactnative.dev/docs/flatlist)
- [Expo: Understanding app size](https://docs.expo.dev/distribution/app-size/)
- [Expo: Assets](https://docs.expo.dev/develop/user-interface/assets/)
- [Expo: Optimize assets for updates](https://docs.expo.dev/eas-update/optimize-assets/)
