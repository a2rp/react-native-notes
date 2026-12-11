# Chapter 031: Native Modules and Native Components

## Goals

By the end of this chapter, you will understand:

- When JavaScript needs a native platform feature.
- The difference between a native module and a native UI component.
- How typed specifications and Codegen fit into the New Architecture.
- Why existing libraries should be checked before writing native code.
- What to test and rebuild after adding native code.

## 1. What does “native” mean here?

React Native lets you write app screens in JavaScript or TypeScript while rendering platform UI and calling platform capabilities. The app still runs with native Android and iOS code underneath. Sometimes your JavaScript needs a capability that React Native does not expose directly, or needs to show a specialized native view.

There are two broad integration types:

- A **native module** exposes functions or data to JavaScript without rendering a view. Examples include reading a platform setting or using a device capability.
- A **native component** exposes a native view that appears on screen. Examples include a platform map view or a specialized camera preview.

The official [Native Platform guide](https://reactnative.dev/docs/native-platform) describes these concepts and the current architecture.

## 2. First search for an existing library

Writing and maintaining native code creates work on both platforms. Before starting, check:

1. Is there a built-in React Native API?
2. Is there an Expo SDK module or a maintained community package?
3. Does the package support your React Native version, architecture, and platforms?
4. Does it meet your permission, privacy, and performance needs?

If an established library meets the requirement, use it and follow its installation guide. A custom native module is reasonable when the required API is unavailable, the integration is unique, or a library cannot meet a justified need.

## 3. Native module: a platform function with no UI

Imagine an app needs a platform capability called “read the current battery mode.” The JavaScript-facing API might be a function:

```ts
export type BatteryMode = 'normal' | 'low-power' | 'unknown';

export interface BatteryModule {
  getBatteryMode(): Promise<BatteryMode>;
}
```

This TypeScript declaration describes what JavaScript expects. It does not implement the Android or iOS behavior. Native code must implement the function for each supported platform (or a shared C++ implementation where appropriate), and the package must connect those implementations to React Native.

The app might then use the module like any other asynchronous API:

```ts
async function showBatteryMode(battery: BatteryModule) {
  try {
    const mode = await battery.getBatteryMode();
    console.log(`Battery mode: ${mode}`);
  } catch (error) {
    console.error('Could not read battery mode', error);
  }
}
```

This is a conceptual interface example, not a built-in battery API. It illustrates the separation between a typed JS contract and a native implementation. Include clear errors for unsupported platforms and expected permission failures.

## 4. Native component: a platform view

A native component is appropriate when JavaScript must display or coordinate with a native view. For example, a mapping library may wrap Android's map view and iOS's map view behind a React component.

At a high level, the library defines:

- A typed component specification: supported props and events.
- A native implementation for Android and iOS.
- Codegen/build configuration connecting the spec to the native implementation.
- A JavaScript wrapper with a familiar React API.

The app then renders the component much like another React Native component:

```tsx
<MapView
  initialRegion={region}
  onRegionChange={handleRegionChange}
  accessibilityLabel="Map of nearby parks"
/>
```

That example represents a library component; `MapView` is not a React Native core component. Its exact props depend on the library. A well-designed native component should expose a small, documented surface instead of leaking every platform-specific detail into the app.

## 5. The New Architecture: specs and Codegen

For new integrations, React Native's New Architecture provides Turbo Native Modules for non-UI APIs and Fabric Native Components for UI. You write a typed JavaScript specification. Codegen reads it and generates native interfaces and glue code. Then the platform implementation supplies the actual behavior.

The workflow is roughly:

1. Define the module or component API in TypeScript or Flow.
2. Configure package metadata and Codegen.
3. Generate native interfaces.
4. Implement the Android side, commonly in Kotlin or Java.
5. Implement the iOS side, commonly in Swift or Objective-C++.
6. Build, test, and expose the integration to JavaScript.

The exact file names, registration, and build commands depend on the React Native release and whether you are building an app-local module or a reusable library. Follow the matching official guide rather than copying setup from an older tutorial. See [Turbo Native Modules](https://reactnative.dev/docs/turbo-native-modules-introduction) and [Fabric Native Components](https://reactnative.dev/docs/fabric-native-components-introduction).

## 6. Legacy integrations and migration

Many existing packages still use older native module or component APIs. React Native's interop layers allow many older libraries to keep working, but new work should check whether a package has first-class New Architecture support. For a new library, prefer the current TurboModule or Fabric guides. For an older app, review the library's compatibility notes before migrating.

Do not upgrade React Native, a native module, and the app architecture simultaneously unless you can test each change. Make one change at a time so build failures are easier to trace.

## 7. Expo projects and custom native code

Expo's managed workflow provides many native capabilities through SDK packages, and config plugins can apply native configuration during prebuild. If you add custom native code, use a development build and the supported Expo workflow; Expo Go cannot contain arbitrary native code that was not included in its binary.

After installing a package with native code, a Metro reload alone may not be enough. Regenerate or rebuild the native app as its installation guide requires. This applies to Android and iOS native dependencies.

## 8. Platform-specific behavior and permissions

The same API may behave differently across platforms. Document and test:

- What happens on Android and iOS.
- What happens when the device or OS does not support the capability.
- Whether runtime permission is required and how denial is handled.
- Whether calls can fail, time out, or return unavailable data.
- Whether the module needs background execution or a special entitlement.

Ask for permission as part of the user action that needs it. Return typed errors or clear result states rather than crashing when permission is denied. Avoid exposing more device data than the feature requires.

## 9. Testing and debugging

Native integrations need more than a JavaScript unit test:

- Build Android and iOS after installing the package.
- Test real devices where simulators do not provide the hardware feature.
- Test permission granted, denied, and revoked in Settings.
- Test app backgrounding, repeated mounting/unmounting, and failure paths.
- Test behavior with the architecture and build mode your app will ship.
- Confirm listeners and native resources are removed when no longer needed.

Common problems include a JavaScript spec that does not match the implementation, Codegen not running, stale native build artifacts, missing iOS pods, a missing Android permission, or a package that does not support the app's architecture. Start with the first build error and the library's official installation notes.

## Exercises

1. Would a native module or a native component be appropriate for a function that reads a device capability and returns a value?
2. Which type fits a native map view displayed on a screen?
3. What role does Codegen play in the New Architecture?
4. Why might reloading Metro fail to make a newly installed native library available?

### Exercise answers

1. A native module, because the API returns data and does not render a view.
2. A native component, because it displays a platform view.
3. It reads a typed JavaScript specification and generates native interfaces and glue code used to connect the implementation.
4. Native dependencies are compiled into the app binary. The app usually needs a native rebuild or development build update.

## Challenge: Design a native integration

Suppose your app must display a specialized barcode scanner view that an existing library does not support. Sketch the public JavaScript API and list the native, permission, and testing work needed.

### Challenge answer: suggested design

1. Define a Fabric component API with a small set of props, such as `torchEnabled`, and events such as `onScan` and `onError`.
2. Specify the shape of scan results and errors in TypeScript so app code gets type checking.
3. Implement camera preview and barcode detection for each supported native platform, using platform camera APIs.
4. Request camera permission only when the user opens the scanner. Show a clear denied state and a route to Settings if needed.
5. Handle camera unavailable, permission revoked, and scanner closed while processing.
6. Test on real Android and iOS devices, different camera orientations, low light, repeated mounting, and screen readers.
7. Rebuild the native app and package the implementation with exact supported React Native versions and architecture notes.

## Key takeaways

- Native modules provide non-UI capabilities; native components render platform views.
- Search built-in and community solutions before writing platform code.
- New integrations should follow current TurboModule or Fabric guidance.
- A typed specification defines the contract; native code still implements it.
- Native dependencies require native builds and tests on supported platforms.

## References

- [React Native: Native Platform](https://reactnative.dev/docs/native-platform)
- [Turbo Native Modules introduction](https://reactnative.dev/docs/turbo-native-modules-introduction)
- [Fabric Native Components introduction](https://reactnative.dev/docs/fabric-native-components-introduction)
- [React Native: Native Modules overview](https://reactnative.dev/docs/native-platform#native-modules)
