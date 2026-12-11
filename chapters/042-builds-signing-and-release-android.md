# Chapter 042: Android Builds, Signing, and Release

## Goals

By the end of this chapter, you will be able to:

- Distinguish debug, preview, and production builds.
- Choose an APK for direct testing or an AAB for Google Play.
- Understand Android signing keys and Play App Signing.
- Configure versioning and create a release build with EAS.
- Protect signing credentials and test before production rollout.

## 1. Build types and release flow

A **debug build** is for development and debugging. A **preview/internal build** lets a team or testers install an app outside the public Play listing. A **production build** is prepared for store distribution.

A release flow often looks like:

```text
Test code → build signed artifact → verify on devices → upload to a testing track
         → review crash/feedback → promote to production gradually
```

Do not treat “the build succeeded” as the same thing as “the app is ready.” Test login, permissions, updates, offline behavior, and the flows people rely on.

## 2. APK and AAB

- **APK:** installable package that can be installed directly on a device or emulator. Useful for preview and internal distribution.
- **AAB (Android App Bundle):** publishing format commonly used for Google Play. Play generates device-optimized APKs from the bundle.

For Expo/EAS, Android App Bundle is the default production artifact. An EAS profile can request an APK for internal testing. See [Expo Android build types](https://docs.expo.dev/build-reference/apk/) and the [Android App Bundle guide](https://developer.android.com/guide/app-bundle).

## 3. Application ID and versioning

The Android package name identifies your app in the store and on devices. Choose it deliberately before publishing; changing the ID later generally creates a different app listing.

Expo app config can include:

```json
{
  "expo": {
    "name": "Trail Guide",
    "android": {
      "package": "com.example.trailguide",
      "versionCode": 1
    },
    "version": "1.0.0"
  }
}
```

These are illustrative values. `version` is the user-facing app version; Android's `versionCode` is an integer used to distinguish uploads and must increase for each release. Teams can manage build numbers manually or use EAS app-version management. Check current [Expo app config](https://docs.expo.dev/versions/latest/config/app/) and [EAS versioning](https://docs.expo.dev/build-reference/app-versions/) guidance.

## 4. Signing keys and Play App Signing

Android release artifacts must be signed. In a common Google Play workflow:

1. You sign the upload artifact using an **upload key**.
2. You enroll in **Play App Signing**.
3. Google protects the app-signing key and signs APKs that are delivered to users.

Keep the upload keystore and passwords private. Never commit signing keys or passwords to a public repository. Back them up securely and restrict access. If an upload key is lost, Play Console provides recovery/update processes, but you should not rely on an emergency recovery as your routine plan.

Google's [app signing documentation](https://developer.android.com/studio/publish/app-signing) explains the signing roles and Play App Signing.

## 5. Build with Expo Application Services (EAS)

Install and configure EAS CLI following Expo's current setup guide, then create an `eas.json` profile. A minimal production profile may look like:

```json
{
  "build": {
    "production": {
      "channel": "production"
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    }
  }
}
```

Build an Android production artifact with:

```bash
eas build --platform android --profile production
```

Build a preview APK with:

```bash
eas build --platform android --profile preview
```

When asked about credentials, EAS can manage Android signing credentials or use credentials you manage. Read the prompt and choose the workflow your team intends. EAS build profiles are documented in [eas.json](https://docs.expo.dev/build/eas-json/) and [Android build process](https://docs.expo.dev/build-reference/android-builds/).

## 6. Protect build secrets

Signing credentials, Play service-account keys, and private API credentials must not be put in Git or in a client-side `EXPO_PUBLIC_` variable. Use EAS-managed credentials or an appropriate secret store and restrict access to the people and CI jobs that need it.

Before sharing build logs or artifacts, check that they do not contain passwords, tokens, private keys, or personal test data. Keep local credential files excluded from Git.

## 7. Test a release-like Android build

Development and release builds behave differently. Before uploading:

- Install the APK on a physical Android device and test a clean launch.
- Test upgrade installation over the previous version, not only a fresh install.
- Confirm permissions, notifications, links, fonts, and native modules work.
- Test on the minimum Android version and a representative current device.
- Verify app icons, display name, orientation, and package ID.
- Check the app does not depend on a development server or debug-only setting.
- Review logs and a crash-reporting flow.

Use a Play testing track before production. An internal test catches store-signing and distribution issues without exposing the release to every user. Google Play Console's current workflow and policy checks can change; follow the current console prompts and official Play documentation.

## 8. Upload and staged release

Upload the signed AAB to the appropriate Play Console track. Review app content, store listing, data safety declarations, permissions, target API requirements, and policy warnings in Play Console. These requirements may change, so verify them at release time.

Start with an internal or closed test, collect crash and user feedback, and promote only after the release behaves as expected. A staged rollout limits exposure while you monitor results. If a serious issue appears, use the console's available halt or rollback process and prepare a corrected build with an incremented version code.

## 9. Common problems

- **Version code rejected:** increase the Android `versionCode` or configure EAS version management correctly.
- **Wrong package listing:** confirm `android.package` matches the Play Console app.
- **Signing mismatch:** verify that the build uses the expected upload key for this app.
- **Artifact cannot install:** confirm APK/AAB choice and Android version; an AAB is not installed directly like a normal APK without a bundle tool or store delivery.
- **Native module missing:** rebuild the app after adding or changing native dependencies.
- **Works only in development:** test release environment variables, API endpoints, permissions, and production build settings.

## Exercises

1. Which format is normally uploaded to Google Play: APK or AAB?
2. What is the difference between an upload key and the Play app-signing key?
3. Why should `versionCode` increase with each Android store upload?
4. Why is a preview build useful before production?

### Exercise answers

1. AAB is the common Google Play publishing format; Play generates device-specific APKs from it.
2. The upload key signs the bundle you submit. With Play App Signing, Google protects the app-signing key and signs delivered APKs.
3. Android/Play uses it to distinguish releases; a new upload must have a higher version code.
4. It allows testers to validate a production-like binary and distribution flow before the public release.

## Challenge: prepare version 1.0.1 for internal testing

Your app is already in Play Console. Prepare an Android update that fixes a permission bug, verify it, and release it to internal testers first.

### Challenge answer: suggested plan

1. Fix the permission flow and add regression coverage for granted and denied cases.
2. Confirm `android.package` still matches the published listing and bump `versionCode` above the previous release.
3. Keep the user-facing version name consistent with the team's versioning policy.
4. Build a signed production-format AAB with the expected upload credentials.
5. Install and test a preview/release-like build, including an upgrade over the prior version.
6. Upload the AAB to an internal Play testing track and verify store processing and tester access.
7. Test the permission fix on supported Android versions and review crash reports.
8. Promote to a wider track only after results are acceptable; keep a rollback plan and the prior artifact available.

## Key takeaways

- Use APKs for direct installation/testing and AABs for typical Play Store publishing.
- Android release files must be signed; protect upload keys and passwords.
- Play App Signing separates your upload key from Google's app-signing key.
- Keep the package ID stable and increment `versionCode` for new uploads.
- Test a release-like binary and use internal/staged testing before production.

## References

- [Expo: Build for Android and app stores](https://docs.expo.dev/deploy/build-project/)
- [Expo: Configure EAS Build with eas.json](https://docs.expo.dev/build/eas-json/)
- [Expo: Android build process](https://docs.expo.dev/build-reference/android-builds/)
- [Android: Sign your app](https://developer.android.com/studio/publish/app-signing)
- [Android App Bundle](https://developer.android.com/guide/app-bundle)
- [Google Play: Upload your app](https://developer.android.com/studio/publish/upload-bundle)
