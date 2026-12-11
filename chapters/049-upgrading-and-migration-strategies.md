# Chapter 049: Upgrading and Migration Strategies

## Goals

By the end of this chapter, you will be able to:

- Plan a React Native or Expo SDK upgrade as a sequence of reviewable changes.
- Use the correct upgrade references for managed Expo, generated native projects, and bare React Native.
- Align React, React Native, native modules, and tool versions.
- Test an upgrade on real build targets and roll it out safely.
- Avoid mixing an upgrade with unrelated product changes.

> Upgrade instructions are version-specific. Always read the release notes and official guide for the exact versions you are moving between. Commands below use placeholders when a version changes over time.

## 1. Why upgrades need a plan

A mobile app is more than JavaScript packages. It can include React, React Native, Metro, Expo packages, Android Gradle files, Kotlin, iOS project files, CocoaPods, native libraries, and build tools. Changing one version may require matching changes elsewhere.

Upgrades can provide bug fixes, security fixes, platform support, and new APIs. They can also change defaults or remove deprecated APIs. A plan lets the team find the source of a problem and makes a rollback understandable.

## 2. Identify the project workflow first

Before changing versions, determine how native projects are maintained:

- **Expo with Continuous Native Generation (CNG):** Native `android` and `ios` projects are generated from app configuration and config plugins during prebuild/build. Treat generated files as generated unless the project deliberately keeps custom native changes there.
- **Expo project with maintained native directories:** The repository contains native projects that developers edit and upgrade deliberately.
- **Bare React Native:** The project directly maintains the Android and iOS projects and follows React Native's native template changes.

This distinction determines whether a native project should be regenerated, compared, or manually migrated. Never delete `android` or `ios` directories until you have confirmed they are generated and all customizations are represented in app configuration or plugins.

## 3. Prepare the upgrade

Start with a clean working tree and a dedicated branch:

```bash
git status --short
git switch -c upgrade/react-native-sdk
```

Record a baseline before changing anything:

- App version, Expo SDK, React Native, and React versions.
- Package manager and committed lockfile.
- Current build and test results.
- Supported iOS and Android versions/devices.
- Important native configuration and config plugins.
- Known errors or performance measurements before the update.

Read the target release notes, breaking-change notes, deprecation list, and migration guide. Check whether navigation, storage, notifications, camera, maps, crash reporting, and other native dependencies support the target version. Make sure a rollback build or store release is possible if the upgrade causes a production issue.

## 4. Upgrade an Expo SDK project

Expo recommends upgrading one SDK version at a time so that failures are easier to locate. Use the current Expo upgrade walkthrough for the exact target version. A typical manual sequence is:

```bash
# Replace TARGET with the target SDK version from the current Expo guide.
npm install expo@^TARGET
npx expo install --fix
npx expo-doctor
```

Use the corresponding commands for the package manager already used by the project. Then:

1. Read the target SDK release notes and follow any extra migration steps.
2. Check dependency versions and peer dependency warnings.
3. If using CNG, review app config and config plugins; regenerate native projects through the project's normal prebuild/build workflow.
4. If maintaining native project directories, apply the documented native changes and install iOS pods when required.
5. Run the app and build both supported platforms.

Do not copy an old version-specific command from a blog without checking the current official walkthrough. Do not mix package-manager lockfiles while upgrading.

## 5. Upgrade a bare React Native project

Use the React Native Upgrade Helper to compare the template files from your current version to the target version. The tool shows changes in `package.json` and native template files. It is a reference diff, not a command to overwrite your project wholesale.

Use this sequence:

1. Select the current and target React Native versions in Upgrade Helper.
2. Review the `package.json` dependency changes and supported React version.
3. Apply native template changes file by file, preserving app identifiers, signing, permissions, custom native modules, and project-specific build configuration.
4. Install dependencies and regenerate/update iOS pods as directed by the release guide.
5. Build on Android and iOS, then exercise core app flows.

For example, after adjusting package versions according to the official version diff, a project may run:

```bash
npm install
npx pod-install
```

These commands are not universal: use the target version's instructions and the package manager used by your project. Keep the diff small and review every native file change.

## 6. Upgrade native libraries and tools together

Native modules often have constraints on the React Native architecture, Android Gradle Plugin, Kotlin, Xcode, iOS deployment target, or Expo SDK. When an upgrade fails, inspect the first meaningful error rather than repeatedly changing unrelated versions.

Check:

- Package peer dependencies and platform support.
- Expo config plugin and permission changes.
- Android Gradle and Kotlin compatibility notes.
- iOS podspec requirements and Xcode support.
- Minimum OS versions supported by the library.
- Whether a development build must be recreated after native changes.

Do not solve a version conflict by forcing an unsupported dependency tree. An install that succeeds can still produce a broken native app.

## 7. Make migrations in small steps

Split work into focused commits when practical:

1. Update the framework and its required matching packages.
2. Apply native project changes.
3. Migrate deprecated APIs and app code.
4. Update third-party native libraries.
5. Update build scripts and CI images/toolchains.
6. Remove temporary compatibility code after the app works.

Avoid adding a feature or a large refactor to the same change. A focused diff helps answer “which change caused this regression?” and makes rollback safer.

## 8. Test the upgrade beyond the development server

The app starting in a local simulator is only an early check. Test:

- A clean install and an upgrade install over the previous app.
- Android and iOS builds on supported minimum and recent OS versions.
- Sign-in, navigation, data persistence, network retry, notifications, and permissions.
- Background/resume behavior and deep links.
- Offline behavior and app update behavior if using OTA updates.
- Release-mode builds, since debug and release can behave differently.
- Crash reporting, source maps, and analytics after release configuration changes.

Use automated unit and integration tests plus hands-on device checks. Confirm the build artifact has the expected app identifier, signing, version, and native modules.

## 9. Native changes and over-the-air updates

An OTA update can deliver compatible JavaScript/assets to an already installed native binary. It cannot add a native module or change the native code already inside that binary. If a change requires new native code, publish a new app build and use a runtime compatibility policy that prevents incompatible JavaScript from reaching an older binary.

Before releasing an OTA update after an upgrade, verify:

- The installed native binary contains all modules and permissions the update uses.
- The update is associated with a compatible runtime version/channel.
- Rollback or staged rollout behavior is understood.
- The app can recover from a failed update and still launch.

## 10. Diagnose and roll back carefully

If the upgraded app fails:

1. Save the complete error output and identify the first actionable error.
2. Check whether the failure is JavaScript, dependency resolution, native compilation, signing, or runtime behavior.
3. Compare the current diff with the official template diff and migration notes.
4. Revert the most recent focused change or fix the specific compatibility problem.
5. Re-run the failing build/test before continuing.

If production users are affected, stop or reduce rollout according to the release process, restore a known-good compatible binary/update, and communicate the incident. Do not delete the lockfile or clear every cache as a substitute for finding the version mismatch.

## 11. Exercises with answers

### Exercise 1: Identify the workflow

Your Expo repository has `android/` and `ios/` folders. Does that prove you should delete them during an SDK upgrade?

**Answer:** No. First determine whether they are generated CNG output or intentionally maintained native projects. Check repository instructions, app config, config plugins, and the team's native workflow before regenerating or deleting anything.

### Exercise 2: Choose an upgrade tool

You maintain a bare React Native app and need to upgrade its native templates. Which reference should you consult?

**Answer:** React Native Upgrade Helper for the from/to version diff, plus the target React Native release notes and native dependency instructions.

### Exercise 3: Native dependency and OTA update

An update imports a camera module that the installed native binary does not contain. Can an OTA update add that module?

**Answer:** No. Build and distribute a new native app binary containing the module, then deliver only compatible updates to that runtime.

### Exercise 4: Diagnose an upgrade failure

The app compiles on Android but fails during iOS pod installation. What should you inspect before changing random versions?

**Answer:** The first pod error, package podspec requirements, Xcode/iOS deployment target, React Native/Expo version compatibility, and the target release's migration notes. Make a focused correction and rerun pod installation.

## 12. Challenges with answers

### Challenge A: Write a pre-upgrade checklist

**One possible answer:**

- Clean working tree and dedicated branch.
- Current build/test baseline recorded.
- Target release notes reviewed.
- Expo SDK or React Native upgrade path identified.
- Every native library checked for target compatibility.
- Native project ownership (CNG versus maintained files) confirmed.
- Store identifiers, signing, and runtime update policy documented.
- Rollback plan and test devices identified.

### Challenge B: Make a migration sequence

Your app needs a framework update, a new notifications library, and a redesigned settings screen. What sequence makes failures easiest to diagnose?

**Answer:** Upgrade the framework and required compatible packages first, build and test; then add the notifications library and test native permission/build behavior; then implement the settings redesign. Keep each stage in a separate commit or pull request.

### Challenge C: Review an OTA release

The JavaScript update includes a new native module and changes a native permission. What should the release plan do?

**Answer:** Create and distribute a new native binary with the module and permission, validate it on target platforms, then publish the JS update only to a compatible runtime. Do not send it to existing binaries that lack the native changes.

## Key takeaways

- First identify whether the project uses Expo CNG, maintained Expo native projects, or bare React Native.
- Follow the official from/to migration instructions and upgrade incrementally.
- Preserve custom native configuration and inspect every template diff.
- Test release builds and real platform workflows, not only the JavaScript development server.
- OTA updates cannot add native code; match updates to compatible native runtimes.

## Further reading

- [Expo: Upgrade the Expo SDK](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/)
- [Expo: Native project upgrade helper](https://docs.expo.dev/bare/upgrade/)
- [React Native: Upgrading to new versions](https://reactnative.dev/docs/upgrading)
- [React Native Upgrade Helper](https://react-native-community.github.io/upgrade-helper/)
- [React Native release schedule](https://reactnative.dev/releases/overview)
