# Chapter 043: iOS Builds, Signing, and Release

## Goals

By the end of this chapter, you will be able to:

- Understand iOS bundle IDs, build numbers, certificates, and provisioning profiles.
- Create a production iOS build with EAS or Xcode.
- Distribute builds to testers with TestFlight.
- Protect signing credentials and App Store Connect access.
- Verify permissions, privacy information, and release behavior.

## 1. iOS release concepts

An iOS app needs a unique **bundle identifier**, such as `com.example.trailguide`. App Store Connect uses it to associate uploaded builds with an app record. Each upload also has a version and build number; the build number must distinguish the upload from earlier builds for that version.

The app must be signed with a valid Apple distribution identity and provisioning configuration for its intended distribution. Xcode can manage signing automatically. EAS can also manage the required credentials for cloud builds.

## 2. Configure bundle ID and version

In Expo app config:

```json
{
  "expo": {
    "name": "Trail Guide",
    "version": "1.0.0",
    "ios": {
      "bundleIdentifier": "com.example.trailguide",
      "buildNumber": "1"
    }
  }
}
```

These are sample values. Choose the actual unique bundle identifier before creating the App Store Connect record and keep it stable. `version` is the release version visible to users; `ios.buildNumber` identifies a particular build. Teams may manage build numbers manually or with EAS version management. See [Expo app versioning](https://docs.expo.dev/build-reference/app-versions/).

## 3. Certificates and provisioning profiles

An Apple distribution certificate identifies the developer/team that signs the app. A provisioning profile associates the app identifier, signing certificate, and allowed services/distribution configuration. For store distribution, Xcode or EAS can automate parts of this setup.

You do not need to memorize certificate file formats as a beginner. You do need to protect credentials, understand which team owns them, and ensure the bundle ID and entitlements match the app. Apple's [certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview/) and [distribution provisioning profile guide](https://developer.apple.com/help/account/provisioning-profiles/create-an-app-store-provisioning-profile/) explain the pieces.

## 4. Build with EAS

Configure a production profile in `eas.json`:

```json
{
  "build": {
    "production": {
      "channel": "production"
    },
    "preview": {
      "distribution": "internal",
      "ios": {
        "simulator": false
      }
    }
  }
}
```

Start a production iOS build with:

```bash
eas build --platform ios --profile production
```

EAS may ask to create or use Apple signing credentials. Review the selected Apple team and bundle identifier before continuing. EAS can manage credentials remotely, or a team can supply credentials manually. Do not commit certificates, private keys, provisioning profiles, or App Store Connect API keys to a public repository.

See [Expo's iOS production build guide](https://docs.expo.dev/tutorial/eas/ios-production-build/) and [app credentials documentation](https://docs.expo.dev/app-signing/app-credentials/).

## 5. Build locally with Xcode

Local iOS builds require Apple's development tools, including Xcode on macOS. In a project with native iOS files, open the workspace in Xcode, select the correct target/team, enable automatic signing or configure profiles, choose a release destination, and archive the app. Expo projects may generate or update native files through prebuild before local Xcode work (Chapter 041).

If you develop on Windows, EAS cloud builds are a common route for creating iOS artifacts; you still need access to the relevant Apple Developer and App Store Connect team/account for distribution tasks. Follow the current EAS/Xcode instructions for the chosen workflow.

## 6. Test with TestFlight

App Store Connect processes an uploaded build before it becomes available for testing. Once processed, distribute it through TestFlight to internal testers, and then to external testers when appropriate. TestFlight lets you validate the signed, store-oriented binary with real users and devices before public release.

Test a fresh install and an upgrade over a prior build. Verify sign-in, notifications, deep links, permissions, background behavior, and purchase flows as applicable. A build that works in the simulator can still fail on a device because of permissions, signing entitlements, hardware, or network differences.

Apple documents uploading builds in [App Store Connect](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds/) and the [App Store Connect workflow](https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-workflow/).

## 7. Permissions and privacy

When using camera, location, microphone, contacts, or photo access, the app must have a clear purpose string that explains the feature. Use the config plugin or native configuration supported by the package. Test the actual native prompt on a device, including denial and later changes in Settings.

Review the privacy information requested by App Store Connect and ensure it reflects the app and its third-party SDKs. Do not claim that data is not collected without checking analytics, crash reporting, advertising, and other dependencies. Store review requirements and supported build tool versions change; verify them in Apple's current developer documentation and App Store Connect before each release.

## 8. Protect access and signing assets

- Restrict App Store Connect roles to people who need them.
- Store certificates, private keys, and API keys in a managed credential system.
- Never paste credentials into chat, logs, screenshots, source code, or a public issue.
- Keep a documented recovery and renewal process for signing assets.
- Review who can submit builds and who can release them to the store.

App Store Connect API keys can automate uploads and metadata operations, but they are powerful credentials. Give them only the roles and access needed, and rotate or revoke them if exposed.

## 9. Release checklist

Before a production submission, confirm:

- The bundle identifier matches the app record.
- Version and build numbers are correct and unique.
- The build uses the expected Apple team and signing credentials.
- The app launches on supported iOS devices and handles upgrade installation.
- Permission prompts accurately describe feature use.
- Privacy declarations and store listing match actual behavior.
- Links, notifications, purchases, and native modules work in the signed build.
- Crash reports, support details, and rollback/rejection procedures are ready.

## 10. Common issues

- **Bundle ID mismatch:** update the project config or select the correct App Store Connect app record.
- **Build number already used:** increment the build number and upload a new build.
- **Signing failure:** check team access, certificate validity, profile, bundle ID, and entitlements.
- **Permission prompt missing:** verify the native permission description and rebuild the app.
- **Build not visible in TestFlight:** wait for processing and review App Store Connect's processing status or error details.
- **Works in development only:** inspect release environment variables, native configuration, and entitlement differences.

## Exercises

1. What uniquely associates an uploaded iOS build with its App Store Connect app record?
2. What is the difference between the app version and build number?
3. Why is testing only in the simulator insufficient?
4. What information should a camera permission prompt communicate?

### Exercise answers

1. The bundle identifier, along with version/build metadata used to associate the upload.
2. The version is the user-facing release version; the build number distinguishes a particular uploaded build.
3. Device hardware, permissions, signing entitlements, and real network conditions can behave differently from a simulator.
4. It should clearly explain that camera access is used for the relevant feature, such as scanning a QR code.

## Challenge: prepare an iOS build for TestFlight

Your app's first public beta is ready. Prepare a signed iOS build, upload it, and distribute it to a small internal group.

### Challenge answer: suggested plan

1. Create the App Store Connect app record and choose a stable bundle identifier.
2. Set the user-facing version and a new build number in project configuration or EAS version management.
3. Confirm required native permissions and privacy descriptions are present.
4. Start an EAS iOS production build and verify the Apple team and signing credentials.
5. Upload through EAS Submit or the supported App Store Connect workflow.
6. Wait for processing, inspect warnings/errors, and add the build to an internal TestFlight group.
7. Test install, upgrade, sign-in, permissions, links, and core workflows on actual iPhones/iPads.
8. Fix issues and upload a new build number when necessary; promote to external testing or App Review only after internal results are acceptable.

## Key takeaways

- Keep the bundle ID stable and ensure each upload has a distinct build number.
- Certificates and provisioning profiles authorize signing and distribution.
- EAS and Xcode can manage parts of signing; protect credentials either way.
- Test the signed build with TestFlight and real devices before public release.
- Permission purpose strings and privacy declarations must match actual app behavior.

## References

- [Expo: Create a production iOS build](https://docs.expo.dev/tutorial/eas/ios-production-build/)
- [Expo: App credentials](https://docs.expo.dev/app-signing/app-credentials/)
- [Expo: App version management](https://docs.expo.dev/build-reference/app-versions/)
- [Apple: Upload builds](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds/)
- [Apple: Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview/)
- [Apple: App Store Connect workflow](https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-workflow/)
