# Chapter 051: Troubleshooting and Common Errors

## Goals

By the end of this chapter, you will be able to:

- Separate a JavaScript error from a bundler, native build, device, or network problem.
- Find the first useful error in a long log.
- Make a minimal reproduction and test one change at a time.
- Resolve common Expo and React Native setup problems safely.
- Ask for help with enough information for someone else to reproduce the issue.

## 1. Start with a repeatable debugging routine

When something fails, avoid changing several files or clearing every cache at once. Use a short loop:

1. **Describe the symptom:** What action did you take, and what did you expect?
2. **Classify the failure:** Does it happen in the editor, Metro, a native build, app startup, or a particular screen?
3. **Capture evidence:** Copy the complete error and the first stack frame that points to your code.
4. **Reproduce it:** Write down device, OS, app version, development/production mode, and exact steps.
5. **Form one hypothesis:** Change one relevant thing, then run the same reproduction again.
6. **Verify the fix:** Run the failing command and a nearby app flow; don't stop at hiding the message.

The first error in a build log is often more useful than the many later errors caused by the first failure. Read surrounding context; output on `stderr` can be a warning rather than the root cause.

## 2. Know which layer failed

| Symptom | Likely layer | First place to inspect |
| --- | --- | --- |
| Redbox with a file and line | JavaScript/runtime | Stack trace and the named source file |
| `Unable to resolve module` | Metro/import graph | Import path, filename case, package install |
| Device cannot reach Metro | Network/dev server | Dev-server address, Wi-Fi, firewall, tunnel/LAN mode |
| Gradle or Xcode fails | Native build | Earliest failing task and native dependency/tool versions |
| App builds but closes on launch | Release runtime/native | Device logs, crash report, release configuration |
| UI differs between devices | Platform/layout | Platform-specific style, safe area, fonts, OS behavior |

Classifying the layer prevents trying JavaScript fixes for a native build error or reinstalling packages for a Wi-Fi issue.

## 3. “Unable to resolve module” or import not found

Check these in order:

1. Confirm the file exists and the path is relative to the importing file.
2. Match filename letter case exactly. A case-insensitive Windows machine can hide a mismatch that fails on a case-sensitive build machine.
3. Confirm the file extension and default/named export match the import.
4. If it is a package, confirm it is installed in this app and that the lockfile was committed.
5. Confirm the package supports React Native and your platform.

```tsx
// File: src/components/ExpenseCard.tsx
export default function ExpenseCard() {
  return null;
}

// From: app/index.tsx
import ExpenseCard from '../src/components/ExpenseCard';
```

If the file is actually `expenseCard.tsx`, this import may appear to work on one computer and fail in Linux CI or a remote build. Rename it consistently and check Git's recorded casing.

## 4. Metro cannot connect to the device

Metro serves the JavaScript bundle during development. A phone and computer usually need to communicate over a reachable network. Check:

- The development server is still running and shows no bundle error.
- The phone and computer are on a network that permits device-to-device traffic.
- A VPN, proxy, firewall, or guest Wi-Fi network is not blocking the connection.
- The QR code or development URL belongs to the current server session.
- LAN mode works; if not, try the current Expo CLI's tunnel option as a diagnostic.

Do not expose a development server to an untrusted public network. If the device cannot reach the server, first check the connection and the server output rather than reinstalling the app.

## 5. Stale JavaScript or a cache problem

Caches can produce a mismatch between the current source and what the bundler serves. First restart the server. If the evidence points to stale Metro state, clear only the relevant cache:

```bash
npx expo start --clear
```

Restart the app after the server is ready. Clearing a cache is a diagnostic step, not a universal fix. If the issue remains, record the error and investigate the code, package versions, or native build instead of repeatedly deleting caches and lockfiles.

## 6. “Native module cannot be found”

The JavaScript package may be installed while the native binary does not contain its native code. This often happens when a library is not included in Expo Go or when a native dependency was added after the development build was created.

1. Check the library's platform support and setup guide.
2. Check whether it requires a config plugin or native configuration.
3. Create a new development build containing the native module.
4. Install that build on the device and restart Metro.

An OTA JavaScript update cannot add native code to an already installed binary. Build a new native app when the change requires it.

## 7. Expo SDK and React Native version mismatch

An Expo SDK expects compatible versions of React Native and Expo packages. If the app reports a version mismatch:

```bash
npx expo install --check
npx expo-doctor
```

Read the report and align versions using the current Expo upgrade guide. Do not copy an arbitrary React Native version from another project's `package.json`; different Expo SDK versions expect different combinations.

## 8. Native build failures

### Android / Gradle

Inspect the first failed Gradle task and the complete error immediately above it. Check JDK, Android Gradle Plugin, Kotlin, SDK, and native package requirements for the versions your project uses. A message that the Gradle daemon disappeared can also be caused by memory pressure during JavaScript bundling.

Useful checks include:

```bash
npx expo-doctor
npx expo export
```

For Expo projects, `expo export` can reveal JavaScript bundling/import errors before waiting for a full native build. Check the build logs for the earliest failure and confirm the intended source files were included.

### iOS / CocoaPods

When a pod install or Xcode build fails, check the first actionable error, Xcode version, iOS deployment target, podspec requirements, and whether pods need to be installed after dependency changes. Follow the target library's instructions and the current Expo/React Native upgrade notes. Do not change several Podfile versions at once without understanding the error.

## 9. App works in development but fails in a release build

Development and release builds differ: release bundles are minified, developer tools are removed, environment variables may differ, and native configuration can change. Try to reproduce the production JavaScript bundle locally where supported:

```bash
npx expo start --no-dev
```

For a full native release failure, use device logs and the build's complete logs. Compare environment variables and build profiles. Never put secrets into client-side variables to “fix” a missing build variable; values shipped in the app can be extracted.

## 10. Port already in use

Metro commonly uses port 8081. If another process already owns it, either stop the old development server or use a different port supported by your project scripts. Verify that the device is connecting to the port the server actually uses. Avoid killing an unknown process before identifying it.

## 11. UI works on one platform but not another

React Native targets different native UI systems. Inspect:

- Safe-area and status-bar behavior.
- Keyboard resize/avoidance and scroll behavior.
- Font availability and text scaling.
- Permission prompts and platform configuration.
- Native module support and minimum OS versions.
- Touch target and screen reader behavior.

Use `Platform.select` only for intentional platform differences. A platform branch should have a reason and should be tested on that platform.

## 12. Network and API failures

For a failing request, capture status code, request method, a safe endpoint name, and timing. Do not log authorization headers, passwords, full response bodies, or personal data. Check:

- Whether the device has network access.
- Whether the URL is reachable from a real phone rather than only from your computer.
- Development HTTP/HTTPS and certificate requirements.
- Server CORS/configuration for web builds.
- Request timeout, retry, and cancellation behavior.
- Whether the API is returning an error that the app mistakenly treats as success.

Show the user a recoverable message and retry action where appropriate. Log technical details safely for debugging.

## 13. When to clear or reinstall things

Use destructive cleanup only when the evidence points to local generated state:

- Restart Metro for a stuck development server.
- Use `npx expo start --clear` for suspected stale Metro cache.
- Reinstall dependencies from the lockfile when installation is corrupted; keep the lockfile.
- Rebuild a development client after native module/config changes.
- Re-run pod installation after iOS dependency changes when required.

Deleting lockfiles, native folders, or project configuration without a backup can create new problems and erase useful evidence. Commit or stash work first, and know how to restore the files.

## 14. Ask for help with a reproducible report

Include:

- What you expected and what happened.
- Exact commands and steps to reproduce.
- React Native/Expo and package versions.
- Platform, OS version, device/emulator, and build type.
- The first useful error plus relevant log context.
- A minimal example or repository when safe to share.
- What you already tried and what changed.

Remove tokens, passwords, private URLs, customer information, and signing files from logs before sharing. A precise report is more useful than “it doesn't work.”

## 15. Exercises with answers

### Exercise 1: Find the layer

The app shows `Unable to resolve module ../components/Header`. Where should you start?

**Answer:** Check the import path from the importing file, exact filename casing, file extension, and whether the file is committed. This is most likely a Metro import-resolution problem.

### Exercise 2: Device cannot load the app

The app loads on the developer's phone yesterday but cannot connect today. What should you check before changing source code?

**Answer:** Check that Metro is running, scan the current session QR code, confirm the phone and computer network can communicate, and inspect VPN/firewall/proxy settings.

### Exercise 3: Native module missing

You installed a native camera package but still get a missing-module error in an old development client. Why?

**Answer:** The installed binary was built before the native module was included. Build and install a new development client, then start Metro.

### Exercise 4: CI-only import failure

An import works on Windows but fails on a Linux build server. What common cause should you inspect?

**Answer:** Filename case. Linux filesystems are typically case-sensitive, so the import must match the tracked filename exactly.

## 16. Challenges with answers

### Challenge A: Debug a release-only crash

Write a first-pass investigation plan for an app that runs in development but closes after a production build.

**One possible answer:** Confirm exact app version, device, and reproduction steps; inspect crash reporting/device logs; compare release environment variables and native configuration; run a minified JavaScript bundle test; inspect the earliest native build/runtime error; reproduce with the same profile; fix one cause and verify on a release build.

### Challenge B: Make a safe troubleshooting issue

What should be included when filing a bug report, and what should be removed?

**Answer:** Include expected/actual behavior, steps, versions, device/OS/build type, relevant sanitized logs, and a minimal reproduction. Remove tokens, passwords, signing credentials, private customer data, and unnecessary personal information.

### Challenge C: Choose cleanup steps

Metro appears to serve stale JavaScript, but the dependency tree is correct. What focused cleanup should you try first?

**Answer:** Stop and restart Expo with `npx expo start --clear`, then reload the app. Preserve the lockfile and project configuration; do not delete broad folders without evidence.

## Key takeaways

- Classify a failure before changing code: JavaScript, Metro, network, native build, or runtime.
- Read the earliest actionable error and reproduce the problem consistently.
- A JavaScript package install does not add native code to an existing app binary.
- Clear only the cache or generated state that evidence implicates; preserve lockfiles and custom configuration.
- Share useful logs safely, with secrets and personal data removed.

## Further reading

- [Expo: Common development errors](https://docs.expo.dev/workflow/common-development-errors/)
- [Expo: Troubleshooting overview](https://docs.expo.dev/troubleshooting/overview/)
- [Expo: Troubleshoot build errors and crashes](https://docs.expo.dev/build-reference/troubleshooting/)
- [Expo: Errors and warnings](https://docs.expo.dev/debugging/errors-and-warnings/)
- [React Native: Troubleshooting](https://reactnative.dev/docs/troubleshooting)
