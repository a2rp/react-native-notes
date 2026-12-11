# Chapter 032: New Architecture, Fabric, JSI, and TurboModules

## Goals

By the end of this chapter, you will be able to:

- Explain why React Native changed its internal architecture.
- Describe JSI, Fabric, TurboModules, and Codegen in plain language.
- Understand what changes for an app developer and a library author.
- Plan a safe architecture and dependency compatibility check.

## 1. Why React Native has a New Architecture

React Native lets JavaScript describe UI and call native Android and iOS capabilities. The older architecture worked for many apps, but communication between JavaScript and native code often involved an asynchronous bridge and serialized messages. That model could add overhead for frequent or complex interactions.

The New Architecture updates how JavaScript, rendering, and native modules work together. It introduces JSI, a new renderer called Fabric, and a redesigned native module system called TurboModules. These pieces are related, but they solve different parts of the problem.

If you are building app screens with ordinary React Native components, you do not need to understand every internal detail to be productive. These concepts become more useful when you choose libraries, debug native builds, write a custom module, or evaluate performance.

## 2. A simple mental model

Think about an app screen that displays a camera preview and reads a sensor:

- **Fabric** concerns how React Native renders and updates UI.
- **TurboModule** concerns how JavaScript accesses a native capability such as a sensor API.
- **JSI** is a lower-level interface that lets JavaScript and native C++ objects communicate more directly.
- **Codegen** generates supporting interfaces and glue code from a typed API specification.

This is a teaching model, not a complete description of the runtime. The [React Native New Architecture overview](https://reactnative.dev/architecture/landing-page) explains the goals and implementation at more depth.

## 3. JSI: a more direct interface

JSI means JavaScript Interface. It provides an interface between the JavaScript runtime and C++ objects. The New Architecture uses it to avoid relying on the old serialized bridge for all communication.

Why does this matter? Passing a small event occasionally is different from passing large image frames many times per second. A more direct interface can enable lower-overhead integrations and richer native capabilities.

JSI is not a switch that automatically makes every app fast. A screen that renders too many items, makes expensive calculations, or fetches data inefficiently may still be slow. Measure the actual bottleneck first (see Chapter 035).

## 4. Fabric: the rendering system

Fabric is React Native's newer renderer. It coordinates React's rendering work with native platform views. It was designed to improve consistency between React and native UI, and to support capabilities such as concurrent rendering and synchronous access to layout information in appropriate situations.

You usually interact with Fabric by writing normal React components. Library authors who wrap a custom Android or iOS view use Fabric Native Components and typed component specifications. Chapter 031 introduced that integration surface.

Fabric does not mean that every screen must be rewritten. For ordinary app code, continue to use supported React Native components and libraries. Validate any custom native view or older library against your app's React Native version and architecture.

## 5. TurboModules: native APIs with a typed contract

TurboModules are the New Architecture's native module system. A module is appropriate when JavaScript needs a native capability that does not render a view. A typed specification describes the methods and data shapes. Native implementations provide behavior for each platform, and Codegen helps create the interfaces that connect them.

Conceptual example:

```ts
// This is an API-shape example, not a complete TurboModule implementation.
type DeviceSummary = {
  platformName: string;
  hasCamera: boolean;
};

interface DeviceInfoModule {
  getSummary(): Promise<DeviceSummary>;
}
```

The specification helps both sides agree that `getSummary` returns a promise containing a `platformName` and `hasCamera`. If the native implementation returns an incompatible shape, type generation and build checks can catch problems earlier than discovering a mismatch in production.

## 6. Codegen: generate repetitive integration code

Codegen reads typed module or component specifications and generates boilerplate interfaces. It does not write the feature itself: developers still implement the actual native behavior and design the JS API.

A simplified workflow looks like this:

```text
Typed API specification
          ↓
        Codegen
          ↓
Generated native interfaces and glue
          ↓
Platform implementation + JavaScript app
```

React Native normally invokes Codegen during native app builds. Library development guides may ask you to run it explicitly to inspect generated artifacts. Avoid hand-editing generated files; update the specification or configuration and regenerate them instead. See [What is Codegen?](https://reactnative.dev/docs/the-new-architecture/what-is-codegen).

## 7. What changes for an application developer?

Most application code remains React components, hooks, and JavaScript or TypeScript. The practical changes are often in dependencies and native build compatibility:

- Use library releases that support the React Native architecture in your app.
- Rebuild native binaries when adding or upgrading native dependencies.
- Test custom native integrations on Android and iOS.
- Avoid relying on old architecture flags or setup instructions without checking the React Native version.
- Profile the app rather than assuming a new architecture alone solves performance issues.

React Native's architecture status changes across releases. The React Native team documented that the New Architecture became the default in 0.76, and React Native 0.82 became New-Architecture-only. Check the release notes for your installed version; old instructions to turn the architecture on or off may not apply to current releases. See the [React Native 0.82 announcement](https://reactnative.dev/blog/2025/10/08/react-native-0.82).

## 8. Compatibility planning

Before a migration or a major upgrade, inventory dependencies that include native code. For each one, check:

1. Which React Native versions does it support?
2. Does it support Fabric or TurboModules, or use a compatibility layer?
3. Does it require a custom config plugin, pod install, or native rebuild?
4. Are Android and iOS both maintained and tested?
5. Are there known limitations, migration steps, or unmaintained APIs?

Test a small build before changing many packages. For an Expo app, use Expo's dependency installer and SDK compatibility information; config plugins and development builds may be required.

## 9. Performance: use evidence

Architecture improvements may lower overhead or unlock new features, but a specific app does not automatically become faster. Poor list virtualization, repeated React renders, large images, unnecessary network work, or JavaScript computation may dominate instead.

Use a reproducible measurement:

1. Pick a user-visible slow interaction.
2. Measure it on a representative device and build type.
3. Use React Native DevTools or platform profilers to identify the work taking time.
4. Change one likely cause and measure again.

Keep the user experience as the goal. Benchmark numbers matter when they explain a real problem, not as a substitute for testing the app.

## Exercises

1. Which piece is mainly responsible for rendering UI: Fabric or TurboModules?
2. Which piece provides a more direct interface between JavaScript and native C++ objects?
3. Does Codegen implement a feature's native behavior?
4. Why should an app measure performance after moving to the New Architecture?

### Exercise answers

1. Fabric is the renderer.
2. JSI (JavaScript Interface).
3. No. Codegen creates supporting interfaces and glue code. Developers still implement native behavior.
4. Architecture improvements do not guarantee that the app's actual bottleneck has changed. Measurement identifies where time is spent.

## Challenge: evaluate an app's architecture readiness

An app uses React Native, a camera library, a native database, and a custom map view. Make a migration-readiness checklist before updating the React Native version.

### Challenge answer: suggested checklist

1. Record the current React Native and Expo versions, architecture setting, build tools, and deployment targets.
2. List every native dependency and its current version.
3. Read each library's compatibility and migration notes, including architecture support and platform limitations.
4. Confirm the custom map view's component implementation and Codegen configuration are supported.
5. Upgrade in a branch and address one native dependency at a time.
6. Build both Android and iOS from clean native state; run Codegen through the documented build flow.
7. Test camera permission, database persistence, map rendering, navigation, and app restart on physical devices.
8. Profile important screens and compare against a baseline instead of assuming a speedup.
9. Keep a rollback point and document unresolved package limitations before release.

## Key takeaways

- Fabric is the renderer; TurboModules expose native APIs; JSI is the lower-level interface; Codegen generates integration boilerplate.
- The New Architecture primarily changes React Native internals and native integration patterns.
- New architecture support and migration instructions depend on the React Native version.
- A new architecture does not automatically optimize every app; measure real behavior.
- Check native library compatibility before upgrading and test both platforms.

## References

- [About the New Architecture](https://reactnative.dev/architecture/landing-page)
- [React Native Architecture Overview](https://reactnative.dev/architecture/overview)
- [Fabric Renderer](https://reactnative.dev/architecture/fabric-renderer)
- [What is Codegen?](https://reactnative.dev/docs/the-new-architecture/what-is-codegen)
- [React Native 0.82: New Architecture Only](https://reactnative.dev/blog/2025/10/08/react-native-0.82)
