# Chapter 044: EAS Build, Update, and Submit

## Goals

By the end of this chapter, you will be able to:

- Explain what EAS Build, EAS Update, and EAS Submit each do.
- Build Android and iOS app binaries with profiles.
- Publish an over-the-air update only when it is compatible with the installed native app.
- Submit a binary to a store without confusing submission with public release.
- Use channels, runtime versions, and rollback workflows safely.

> Expo has updated the names of its cloud services: EAS Build is now called Expo Build, EAS Update is Expo Update, and EAS Submit is Expo Submit. The CLI commands still use `eas`. Older tutorials may use the EAS names; see [Expo's service name guide](https://docs.expo.dev/eas-to-expo/).

## 1. Three different jobs

| Service | Main job | Example result |
| --- | --- | --- |
| **Build** | Compile native Android/iOS app binaries and sign them | `.aab`, `.apk`, or `.ipa` |
| **Update** | Publish compatible JavaScript and asset changes to an installed app | An OTA update downloaded by `expo-updates` |
| **Submit** | Upload a signed binary to Google Play Console or App Store Connect | A store processing/testing build |

Submitting does not automatically make the app public. The store still processes the binary, requires metadata and review steps, and controls testing tracks or production rollout.

## 2. Configure build profiles

Install and configure EAS CLI according to the current [Expo Build setup](https://docs.expo.dev/build/setup/). A project commonly has development, preview, and production profiles in `eas.json`:

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "channel": "preview",
      "android": { "buildType": "apk" }
    },
    "production": {
      "channel": "production"
    }
  }
}
```

This is a starting point; your app may need environment variables, version settings, or platform-specific configuration. Build one platform at a time:

```bash
eas build --platform android --profile preview
eas build --platform ios --profile preview
```

For store-oriented production builds:

```bash
eas build --platform all --profile production
```

Expo Build can manage signing credentials or use credentials configured by your team. Protect them as described in Chapters 042 and 043.

## 3. What an OTA update can change

Expo Update can send compatible JavaScript bundle and asset changes to installed builds. For example, a wording change, a JavaScript bug fix, or an image asset update may not require a new store binary.

An OTA update cannot add a native module that is absent from the installed binary, change native permissions or entitlements, or safely change the native interface expected by JavaScript. Those changes require a new build and store distribution. Think of the binary as the native foundation and the OTA bundle as compatible app code on top of it.

## 4. Runtime versions protect compatibility

Every build and update targets platforms and a runtime version. Expo Update serves an update only when the platform and runtime version match. This prevents JavaScript that expects a newer native API from being sent to a binary that does not contain it.

A common app config policy is:

```json
{
  "expo": {
    "runtimeVersion": {
      "policy": "appVersion"
    }
  }
}
```

The exact policy depends on the project's release workflow. When native code or native dependencies change, create a new compatible binary and use a runtime version strategy that prevents old binaries from receiving incompatible updates. See [How Expo Update works](https://docs.expo.dev/eas-update/how-it-works/).

## 5. Channels and branches

A build contains an update **channel**, such as `preview` or `production`. The channel maps to an Expo Update **branch**. Publishing to a branch makes an update available to compatible builds that use the mapped channel.

Example:

```text
Preview build → preview channel → preview branch
Production build → production channel → production branch
```

Publish an update with a descriptive message:

```bash
eas update --channel preview --message "Fix settings screen spacing"
```

Recent Expo SDK releases may require an explicit `--environment` when publishing; follow the current CLI prompt and [Expo Update getting started guide](https://docs.expo.dev/eas-update/getting-started/) for the SDK in your project.

Never test a change by accidentally publishing to the production channel. Verify the channel, branch, runtime version, platform, and environment before publishing.

## 6. A safe update workflow

1. Make a JavaScript or asset change that does not require native code.
2. Test it locally and run the relevant automated tests.
3. Publish to a preview channel/branch.
4. Install or open a compatible preview build and verify that it downloads the update.
5. Confirm the runtime version and environment values are correct.
6. Publish to production only after preview checks pass.
7. Monitor crashes and user reports after release.

The app may download an update and apply it on a later launch, depending on update configuration and policy. Tell users what to expect for critical changes and avoid relying on an update to fix a broken first-launch path before it can connect to the update service.

## 7. Roll back a bad update

If an OTA update has a serious issue, Expo Update supports republishing a previous stable update so it becomes the latest available update on the intended branch. Review the current [rollback and republish commands](https://docs.expo.dev/eas-update/eas-cli/) and verify branch, platform, and runtime version before acting.

Rollback is not a substitute for testing. A client may not have downloaded the bad update yet, may be offline, or may be using a different runtime. For problems that require native changes, publish a corrected binary through the stores.

## 8. Submit a build to stores

Submit an existing build with EAS CLI:

```bash
eas submit --platform android
eas submit --platform ios
```

For a combined build-and-submit flow, configure the appropriate submit profile or use the supported auto-submit option for your workflow. Check what the command will upload and to which app record/track.

Expo Submit uploads the Android `.aab` to Google Play Console or the iOS `.ipa` to App Store Connect. It does not create all store listing assets or release notes, and it does not automatically complete every review or public-release step. On iOS, a processed submission can become available in TestFlight; an upload is not itself an App Store release. See [Submit to app stores](https://docs.expo.dev/deploy/submit-to-app-stores/).

## 9. Environment variables and build identity

Build-time and update-time environment values must be consistent. A release update built with the wrong API endpoint can send users to staging or break authentication. Review the selected environment before building or publishing. Client-side environment values are readable by app users; never put private server secrets in a bundled variable.

Confirm that the update channel and runtime version correspond to the intended installed builds. Expo dashboard build and update pages can help verify this mapping.

## 10. Troubleshooting

- **Update not received:** check that the binary uses `expo-updates`, that its channel maps to the expected branch, and that platform/runtime version match.
- **Update contains a native API error:** the installed binary may not include the native module/configuration; build and distribute a new binary.
- **Wrong API environment:** compare the build/update environment and the inlined client config.
- **Submission goes to the wrong app:** verify Android package name, iOS bundle ID, store credentials, and selected build.
- **Store upload succeeds but users cannot install:** the store may still be processing the build or the release has not been promoted to a testing/production track.

## Exercises

1. Which service creates an `.aab` or `.ipa`?
2. Can an OTA update add a native camera module to a binary that does not include it?
3. What two compatibility properties must match for an update to apply?
4. Does `eas submit` automatically make an app publicly available?

### Exercise answers

1. Expo Build (EAS Build).
2. No. Adding native code or configuration requires a new native build.
3. The target platform and runtime version must match; the build's channel must resolve to a branch containing that update.
4. No. It uploads the binary to the store. Processing, metadata, testing/review, and promotion remain separate steps.

## Challenge: release a JavaScript-only bug fix safely

Your production app has a typo in a settings screen. Fix it with Expo Update while preventing preview users from getting an untested change.

### Challenge answer: suggested plan

1. Confirm the change only affects JavaScript or static assets and does not require a native rebuild.
2. Fix the text, run tests, and review the built output.
3. Publish to the preview channel with a descriptive message and correct environment.
4. Verify the branch, platform, and runtime version in the dashboard and test on a compatible preview build.
5. Publish the tested update to the production channel only after review.
6. Monitor update delivery and crashes; if the update is faulty, republish the previous known-good update to the correct branch/runtime.
7. If the fix unexpectedly needs native code, stop and create a new binary rather than trying to force it through OTA.

## Key takeaways

- Build creates signed native binaries; Update ships compatible JavaScript/assets; Submit uploads binaries to stores.
- OTA updates must match platform and runtime version and require the right channel/branch.
- Native code, permissions, and entitlements require a new app build.
- A store upload is not the same as a public release.
- Test preview channels and verify environment before publishing to production.
- Keep a rollback plan and monitor after every release.

## References

- [Expo Build](https://docs.expo.dev/build/introduction/)
- [Expo Update: Getting started](https://docs.expo.dev/eas-update/getting-started/)
- [How Expo Update works](https://docs.expo.dev/eas-update/how-it-works/)
- [Expo Update debugging](https://docs.expo.dev/eas-update/debug/)
- [Submit to app stores](https://docs.expo.dev/deploy/submit-to-app-stores/)
- [EAS and Expo service names](https://docs.expo.dev/eas-to-expo/)
