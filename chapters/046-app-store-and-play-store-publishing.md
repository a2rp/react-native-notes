# Chapter 046: App Store and Play Store Publishing

## Goals

By the end of this chapter, you will be able to:

- Prepare an app listing for Google Play and Apple's App Store.
- Separate store metadata, binary upload, review, and release.
- Complete privacy, content, and reviewer information accurately.
- Use internal testing before public distribution.
- Respond constructively to a store rejection or policy question.

> Store policies, form fields, accepted tool versions, and submission requirements change. Always review the current Play Console and App Store Connect instructions before release. This chapter is a practical overview, not legal advice.

## 1. Publishing is more than uploading a build

A mobile release includes:

1. A signed production binary (AAB for common Google Play publishing; IPA uploaded to App Store Connect).
2. A store listing: name, description, icon, screenshots, category, and support information.
3. Accurate privacy, data-safety, audience, content-rating, and permission declarations.
4. Testing and review information, such as a reviewer account or feature instructions.
5. A testing or production track and a rollout plan.

An upload can be successful while the app remains unavailable to the public. Store processing, review, metadata, testing tracks, and release controls are separate steps. Chapters 042–045 cover signing, EAS submission, and automation.

## 2. Create the app record and keep identifiers stable

Create the app entry in each store and make sure its Android package name or iOS bundle ID matches the signed build. Store records are tied to those identifiers; the wrong ID may create an unrelated app or cause an upload failure.

Choose a clear app name and subtitle/short description. Explain what the app does in plain language. Avoid keyword stuffing, unsupported claims, or content that does not match the actual app.

## 3. Prepare the store listing

Common listing materials include:

- App name and short/long description.
- App icon and feature graphics where required.
- Screenshots for supported device sizes and locales.
- Category, support email, and privacy policy URL.
- Release notes for the submitted version.

Screenshots should show real app functionality and readable text. Do not promise features that are absent from the submitted build. Review each localization to ensure that screenshots and descriptions match the language.

Apple requires screenshots that follow its current [screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/). Google's Play Console provides its own asset requirements; check the current store listing page when uploading.

## 4. Complete privacy and policy disclosures accurately

Inventory data collected by the app and its SDKs: account information, location, analytics, crash reports, photos, identifiers, and other data. Answer each store's privacy and data-safety questions based on what the app actually collects, transmits, shares, retains, and deletes.

Review third-party SDK behavior. A developer may not directly collect a field while an analytics or advertising SDK still does. Keep declarations aligned with the privacy policy and in-app notices. If your app requests sensitive permissions or processes personal data, explain the purpose and provide required disclosures.

Google Play's [Prepare your app for review](https://support.google.com/googleplay/android-developer/answer/9859455) guide explains the App content declarations. Review Apple's current [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) and privacy requirements.

## 5. Audience, content rating, and permissions

Answer questions about target age, ads, restricted content, health/finance claims, and user-generated content honestly. A rating or target-audience declaration can affect who may find or install the app and what policy requirements apply.

Request only permissions needed for the app. Make the feature work when a non-essential permission is denied, and explain permission use in the app and native prompt. If store reviewers cannot reach a feature without special access, provide accurate instructions and a test account.

Do not use a reviewer account tied to real users or sensitive production data. Give the review team the minimum access necessary and disable or rotate the account after review when appropriate.

## 6. Test before production

Use Google Play internal/closed testing tracks and Apple's TestFlight before public release. Test a store-signed build, not only Expo Go or a simulator. Verify:

- Fresh install and upgrade from the previous release.
- Sign-in, sign-out, password recovery, and account deletion when applicable.
- Permissions granted, denied, and later changed in device settings.
- Offline/error states, deep links, notifications, and native modules.
- Purchases, subscriptions, restore flows, and server-side entitlements if present.
- Accessibility, localized layouts, and supported device sizes.
- Privacy declarations, support URLs, and reviewer instructions.

Store review requires enough information to reach important features. Keep the backend/test account available during review and make instructions specific.

## 7. Submit and release

In App Store Connect, choose the correct build for the version, complete required metadata, and submit the item for review. A status such as “Ready for Review” may mean that metadata is complete but the final review submission step has not yet occurred. Apple documents [submitting an app](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app).

In Google Play Console, upload the AAB to the intended track, complete policy and store-listing tasks, and review the release before rollout. Start with a testing track or staged rollout where appropriate. Google and Apple may change their exact console steps and policy gates.

## 8. Respond to a rejection

A rejection is actionable feedback. Read the exact guideline or policy reference, reproduce the issue, and decide whether to fix the app, improve reviewer instructions, correct metadata, or appeal a misunderstanding.

When replying:

1. Address each item separately.
2. State the tested steps and build number.
3. Provide a demo account or test instructions if needed.
4. Do not claim a fix until it is in the submitted build.
5. Keep a record of the review discussion and the final resolution.

Apple provides a response channel in App Store Connect for review messages. Avoid repeatedly resubmitting the same unchanged issue without addressing the reason.

## 9. Plan rollouts and updates

For a new app, start with a small tester group. For an update, use a staged rollout if available, monitor crash reports and support requests, and pause or halt if the release causes serious problems.

A store release is a specific native binary; an OTA update can only change compatible JavaScript and assets (Chapter 044). Keep release notes clear and retain the commit, build number, artifact, and environment used for each submission.

## 10. Common publishing mistakes

- Bundle ID or package name does not match the store record.
- Build/version number is reused.
- App asks for permissions without a clear feature explanation.
- Privacy answers omit a third-party SDK's data collection.
- Screenshots show features not present in the submitted app.
- Reviewer cannot sign in or reach a required feature.
- Listing says “free” while a required purchase is hidden or unclear.
- Store upload is mistaken for public release.

## Exercises

1. Why is store submission not the same as public release?
2. What should the privacy declaration include besides data collected by your own code?
3. What makes a useful review account?
4. What information should you include when replying to a rejection?

### Exercise answers

1. The store still processes the binary, may require review and metadata, and controls testing tracks and production rollout.
2. Data collected or shared by third-party SDKs and services used by the app.
3. A dedicated, working test account with only the minimum permissions needed and safe test data, plus clear steps to reach the feature.
4. Address each policy item, identify the tested build, explain reproduction/fix steps, and provide access instructions where needed.

## Challenge: launch a small productivity app

Prepare a release plan for a task-planning app with sign-in, notifications, and optional analytics. It will launch on both Google Play and the App Store.

### Challenge answer: suggested plan

1. Confirm stable package name and bundle ID, version/build numbers, and signed production binaries.
2. Create accurate store descriptions, icons, screenshots, support details, and release notes for each platform and locale.
3. Inventory account, notification, and analytics data. Verify each SDK's collection and complete privacy/data-safety declarations truthfully.
4. Test notification permission denial, sign-in, account deletion, offline task creation, and app upgrades on physical devices.
5. Create reviewer instructions and a non-production test account with sample tasks.
6. Submit Android to an internal Play testing track and iOS to TestFlight; collect results before public review.
7. Complete the required console declarations and submit each app/version for review.
8. Roll out gradually, monitor crashes and feedback, and retain the exact artifacts and source commit for rollback or a follow-up release.

## Key takeaways

- Publishing includes metadata, declarations, testing, review, and release controls—not only a binary upload.
- Keep store identifiers aligned with the signed app.
- Disclose data collection by both your app and its SDKs.
- Provide working reviewer instructions and safe test accounts.
- Use internal testing and staged rollout before broad release.
- Treat rejection feedback as a concrete issue to resolve and document.

## References

- [Google Play: Prepare your app for review](https://support.google.com/googleplay/android-developer/answer/9859455)
- [Apple: App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Apple: Submit an app for review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app)
- [Apple: Screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/)
- [Expo: Submit to app stores](https://docs.expo.dev/deploy/submit-to-app-stores/)
