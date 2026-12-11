# Chapter 041: Expo Config Plugins and Native Projects

## Goals

By the end of this chapter, you will be able to:

- Explain app config, prebuild, and Continuous Native Generation (CNG).
- Configure common native settings with app config and config plugins.
- Understand when `android/` and `ios/` folders are generated or committed.
- Rebuild the app when native code or configuration changes.
- Avoid losing manual native changes during regeneration.

## 1. JavaScript code and native configuration

React Native screens run as JavaScript/TypeScript, but the app also has Android and iOS projects that compile into the installed application. A package that adds native code may need changes such as a permission, an app identifier, or an iOS plist value.

Expo provides app config (`app.json` or `app.config.js/ts`) for common settings, and config plugins for native settings that need generated project-file changes.

## 2. What CNG and prebuild mean

In Continuous Native Generation, native Android and iOS projects are generated from the app config, installed native libraries, and config plugins. Expo's `npx expo prebuild` command generates these native project folders.

Many CNG projects do not keep `android/` and `ios/` in version control. The build process can generate them from the checked-in source configuration. Some teams do commit native folders, especially when they maintain direct native customizations. Both workflows can be valid, but the team must understand which files are generated and how changes are reproduced.

The official [CNG guide](https://docs.expo.dev/workflow/continuous-native-generation/) explains the workflow.

## 3. App config for common settings

Basic native configuration belongs in app config:

```json
{
  "expo": {
    "name": "Trail Guide",
    "slug": "trail-guide",
    "ios": {
      "bundleIdentifier": "com.example.trailguide"
    },
    "android": {
      "package": "com.example.trailguide"
    }
  }
}
```

These identifiers are examples. Choose unique identifiers appropriate for your published app before release. App config can also describe icons, orientation, splash screens, permissions, and other supported options. Check the Expo configuration reference for the exact fields accepted by your SDK.

## 4. Use a package's config plugin

Some Expo packages provide a config plugin that writes native configuration during prebuild. For example, a camera package can add platform permission text:

```json
{
  "expo": {
    "plugins": [
      [
        "expo-camera",
        {
          "cameraPermission": "Allow Trail Guide to scan trail markers."
        }
      ]
    ]
  }
}
```

Use the plugin options documented by the package. A plugin only changes the native project during prebuild or a build process that performs prebuild. After changing a native setting, rebuild the native app; refreshing JavaScript alone does not update the installed binary.

## 5. What a config plugin does

A config plugin is JavaScript code that modifies Expo config and, when needed, uses a platform-specific mod to change generated native files. Mods are wrappers for modifying files such as Android's manifest or iOS's Info.plist during prebuild.

Conceptual flow:

```text
app.json/app.config.ts + installed packages
                 ↓
            config plugins
                 ↓
              prebuild
                 ↓
      generated android/ and ios/
                 ↓
          native app build
```

Most app developers should configure a package's existing plugin rather than writing one. A custom plugin is useful when your team needs a repeatable native project modification that should survive regeneration. Follow Expo's [config plugin introduction](https://docs.expo.dev/config-plugins/introduction/) and [plugin creation guide](https://docs.expo.dev/config-plugins/plugins/) before writing one.

## 6. Inspect and run prebuild

Useful commands include:

```bash
npx expo config --type prebuild
npx expo prebuild
npx expo run:android
```

`expo config --type prebuild` helps inspect evaluated configuration and plugin history. `expo prebuild` creates or updates native projects. `expo run:android` builds and launches locally when the Android toolchain is installed. iOS local builds require the appropriate Apple development environment, usually macOS and Xcode.

Treat `npx expo prebuild --clean` with care: it deletes and regenerates native project folders. Do not use it casually if you have manual native edits that are not represented in app config or a config plugin. Commit or back up native work first and confirm the team workflow.

## 7. Expo Go, development builds, and native code

Expo Go is a shared app binary with a fixed set of native modules. It cannot load arbitrary custom native code that was not built into Expo Go. If your app needs an additional native library, create a development build containing that library.

Changing only JavaScript can usually be tested with a fast refresh. Changing app identifiers, permissions, native package versions, config plugin options, or native source usually needs a new development or production build.

## 8. CNG versus directly maintained native projects

If your project uses CNG, keep native changes reproducible in app config or plugins. Direct edits inside generated folders may be overwritten the next time prebuild runs.

If your team chooses to maintain `android/` and `ios/` directly, review native diffs and commit those changes as normal application code. Be clear about whether prebuild is part of the build process; mixing generated and manually maintained files without a policy creates confusing results.

For native lifecycle hooks such as Android activity callbacks or iOS AppDelegate behavior, Expo recommends using the relevant Expo Modules APIs where appropriate rather than injecting ad hoc code through a config plugin. See [customizing native code](https://docs.expo.dev/workflow/customizing/).

## 9. Debug plugin configuration problems

When a native setting does not appear:

1. Confirm the package version supports your Expo SDK.
2. Verify the plugin name and option spelling against that package's docs.
3. Inspect the evaluated config with `npx expo config --type prebuild`.
4. Run prebuild or the relevant native build process.
5. Rebuild and reinstall the development app.
6. Check the generated manifest/Info.plist and native build logs.

Do not edit generated files first if the project uses CNG. Find the configuration source that should generate the change.

## Exercises

1. In a CNG project, what generates the `android/` and `ios/` folders?
2. Why does changing a config plugin option often require rebuilding the app?
3. Can Expo Go load any custom native module installed into your app?
4. What risk does `npx expo prebuild --clean` create?

### Exercise answers

1. Expo prebuild uses the app config, installed native packages, and config plugins to generate the native projects.
2. The option changes native project files and compiled app configuration; a JavaScript reload does not modify the installed native binary.
3. No. Expo Go contains a fixed set of native code. A custom module usually requires a development build containing it.
4. It deletes and regenerates native folders, potentially removing manual native edits that are not represented in config or a plugin.

## Challenge: add a camera permission message

Your Expo app needs camera access to scan QR codes. Configure it with a clear permission message, generate the native project, and verify the installed app uses the new configuration.

### Challenge answer: suggested steps

1. Install the camera package using `npx expo install expo-camera` so its version matches the Expo SDK.
2. Add the package's documented config plugin and a short explanation of why the camera is used.
3. Inspect `npx expo config --type prebuild` to confirm the plugin is included.
4. Run `npx expo prebuild` if that is part of the project workflow.
5. Build and install a development app with `npx expo run:android` or the supported iOS build process.
6. Trigger the scanning action and verify the native permission prompt and denied-permission behavior.
7. Review generated native settings and commit the source config/plugin changes. Commit generated folders only if the repository's workflow intentionally tracks them.

## Key takeaways

- App config and config plugins make native changes repeatable.
- CNG regenerates native project folders from configuration and installed packages.
- Generated native edits can be overwritten; represent them in config or plugins.
- Native configuration changes require a native rebuild.
- Expo Go cannot include arbitrary custom native code; use a development build when needed.
- Review the repository's policy before running clean prebuild commands.

## References

- [Expo: Continuous Native Generation](https://docs.expo.dev/workflow/continuous-native-generation/)
- [Expo: Config plugin introduction](https://docs.expo.dev/config-plugins/introduction/)
- [Expo: Create and use config plugins](https://docs.expo.dev/config-plugins/plugins/)
- [Expo: Customizing native code](https://docs.expo.dev/workflow/customizing/)
- [Expo: Development builds](https://docs.expo.dev/develop/development-builds/introduction/)
