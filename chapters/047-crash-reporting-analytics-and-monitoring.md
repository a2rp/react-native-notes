# Chapter 047: Crash Reporting, Analytics, and Monitoring

## Goals

By the end of this chapter, you will be able to:

- Explain the difference between a crash report, an application error, an analytics event, and a performance metric.
- Choose a small set of useful events and metrics for a mobile app.
- Add crash-reporting instrumentation without exposing private data.
- Read a production issue and turn it into a reproducible fix.
- Plan consent, retention, sampling, and alerting before collecting telemetry.

> SDK APIs, plan limits, and platform rules change. Follow the documentation for the exact versions in your app. This chapter uses Expo and Sentry as concrete examples; the concepts also apply to other monitoring services.

## 1. Why monitor an app after release?

Testing catches many problems, but it cannot cover every phone, operating-system version, network, account state, or user action. Monitoring helps answer questions such as:

- Does the app close unexpectedly on a particular Android version?
- Which screen was open immediately before an error?
- Did a release make startup slower?
- Can users finish checkout, saving, or sign-in?
- Is a problem affecting one device or a large part of the user base?

Telemetry is information an app sends about its operation. It should help you improve reliability and the user experience. Collect the minimum useful information, explain relevant collection in your privacy disclosures, and never treat telemetry as permission to collect secrets.

## 2. Know what each signal means

| Signal | Example | What it tells you |
| --- | --- | --- |
| Crash | The native process terminates unexpectedly | The app or a native dependency stopped running |
| Unhandled error | A rejected promise escapes an error handler | A failure was not handled at the point it occurred |
| Handled error | A request fails and the screen shows a retry message | The app detected and handled a failure; reporting may still help find patterns |
| Analytics event | `expense_saved` | A user-visible action occurred |
| Performance metric | Screen became interactive in 1.8 seconds | How quickly or smoothly the app behaved |
| Log/breadcrumb | “Opened expense form” before a failure | A short sequence of diagnostic context |

A crash-free-session percentage is a useful health signal, but it does not mean every task succeeded. Pair reliability measurements with a few product events that represent important user journeys.

## 3. Choose useful events before writing code

Start with questions, then define event names. Prefer stable, action-oriented names in `snake_case`:

```text
app_started
sign_in_succeeded
expense_created
expense_save_failed
receipt_upload_started
receipt_upload_succeeded
```

An event can include a small set of non-sensitive properties:

```json
{
  "name": "expense_created",
  "properties": {
    "currency": "USD",
    "has_receipt": true,
    "entry_method": "manual"
  }
}
```

Do not include the expense description, receipt image, email address, access token, password, full URL query string, or raw server response. If you need a user identifier to diagnose account-specific issues, use a deliberate pseudonymous identifier, document the purpose, and follow the product's consent and privacy rules.

### Keep the event vocabulary small

Before adding an event, write down:

1. What question will this event answer?
2. Which properties are necessary to answer it?
3. Could those properties identify a person or reveal sensitive information?
4. Who can access the data and how long is it retained?

If the team cannot name a useful question, do not collect the event yet.

## 4. Add crash reporting with Expo and Sentry

Sentry can collect unhandled JavaScript errors, native crash information where supported, release context, and stack traces. For an Expo project, use the current Expo guide and the setup instructions matching your Expo SDK. The following is a conceptual example; the initializer and configuration options can vary by SDK version.

Install the package using Expo's version-aware installer when the current Sentry guide recommends it:

```bash
npx expo install @sentry/react-native
```

Initialize the SDK as early as the framework's guide requires, and wrap the app entry point if the integration requires it:

```tsx
// Example shape only. Use the current Sentry + Expo setup guide
// for the initializer and app entry point used by your SDK.
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  environment: __DEV__ ? 'development' : 'production',
  enabled: !__DEV__,
  tracesSampleRate: 0.1,
});

export default Sentry.wrap(App);
```

Treat the DSN as a public project identifier, not as a secret that grants administrative access. Keep upload/authentication tokens such as `SENTRY_AUTH_TOKEN` in the build service's secret environment, never in source control or an `EXPO_PUBLIC_` variable. Review what the current SDK sends by default and configure filtering deliberately.

### Source maps make stack traces useful

Production JavaScript is often bundled and minified. A stack frame such as `index.android.bundle:1:84522` is difficult to debug. Source maps translate generated frames back to original files and lines. Native symbol files perform a similar job for native crash frames. Upload the correct artifacts for the exact app build or over-the-air update. A mismatched source map can produce misleading stack traces.

Expo's Sentry guide documents automatic source-map upload for EAS Build and separate upload steps for EAS Update. Follow that guide for the installed SDK and protect the Sentry authentication token in EAS secret variables.

## 5. Capture errors intentionally

Unhandled errors are important, but a handled failure can also reveal a widespread problem. Report an error after the app has taken the user-safe action, and avoid sending the same event repeatedly from a render loop.

```tsx
async function saveExpense(input: ExpenseInput) {
  try {
    await api.createExpense(input);
    return { ok: true as const };
  } catch (error) {
    // Keep the user experience clear even when telemetry is unavailable.
    Sentry.captureException(error, {
      tags: { feature: 'expense-save' },
      extra: { entryMethod: input.entryMethod },
    });

    return { ok: false as const, message: 'Could not save. Please try again.' };
  }
}
```

Only attach properties that are safe and necessary. The example deliberately omits the expense title and account data. Never make the user's ability to save depend on the monitoring service being reachable.

Error boundaries are useful for catching rendering failures in a part of the UI and showing a fallback screen. They do not catch every failure: asynchronous callbacks, event handlers, and native crashes need their own error-handling paths or platform instrumentation.

## 6. Performance monitoring

Useful mobile performance signals include:

- Cold and warm launch duration.
- Time until the first screen is interactive.
- Route or screen transition duration.
- Slow or failed network requests, measured without recording private payloads.
- Memory growth, frozen frames, and battery-heavy work where the platform tooling exposes them.

Look at distributions rather than only averages. If most launches take one second but a meaningful group takes six seconds, the average can hide the user impact. Percentiles such as p50 and p95 help describe typical and slower experiences. Compare the same metric across app versions and devices before concluding a release caused a regression.

Expo Observe is one Expo-oriented option for performance and, in supported SDK versions, error reporting. Its current documentation describes feature availability and preview requirements; verify support for your installed SDK before choosing it. You can also use Sentry or another monitoring provider. Avoid collecting the same signal in several tools unless you have a clear operational reason.

## 7. Privacy and security rules

Monitoring systems may receive stack traces, device details, app versions, route names, and custom context. Treat that data as user data.

- Never send passwords, authentication tokens, payment details, private messages, precise location, or full form contents.
- Avoid putting emails, names, or raw user IDs in event names, tags, breadcrumbs, or URLs.
- Redact query parameters and request/response bodies before recording network traces.
- Keep production credentials and source-map upload tokens in a secret manager or CI secret store.
- Set access controls and retention that match the purpose and the organization's policy.
- Explain analytics and diagnostics in the applicable privacy notices and request consent where required.
- Provide a way to disable optional analytics if the product or applicable rules require it.
- Test redaction with fake sensitive values before shipping.

An example of unsafe context is `extra: { email, token, expenseDescription }`. Safer context could be `extra: { entryMethod: 'manual', hasReceipt: true }`, if those properties are genuinely needed.

### Consent is not the same as crash safety

Products may make different choices for essential diagnostics and optional product analytics. Define that policy with the people responsible for privacy and legal requirements. If optional analytics is disabled, ensure event calls respect that setting. Do not silently use a crash SDK's analytics features as a workaround for a consent decision.

## 8. Sampling, volume, and alerting

High-volume events can create cost, noise, and privacy exposure. Sampling means collecting only a controlled portion of events or traces. Start with a low, documented performance-trace sample and adjust after checking that the remaining data still answers your questions. Fatal crash reporting usually deserves a different policy from high-volume successful network traces.

Set alerts around user impact, not every single error. For example:

- Alert when a new fatal issue affects multiple users in a production release.
- Alert when crash-free sessions drop below the team's agreed threshold.
- Alert when p95 startup time regresses substantially from the previous release.
- Route a non-urgent, low-volume issue to a daily review instead of paging someone immediately.

An alert should identify the environment, affected release, first-seen time, affected users, and an owner or next action. Tune alerts so that important notifications are not buried in noise.

## 9. A practical production investigation

When a report arrives:

1. Confirm whether it is production, staging, or a development build.
2. Group identical reports; count occurrences and affected users.
3. Check app version, platform, OS, device class, and the previous release.
4. Read the symbolicated stack trace and breadcrumbs; check the exact matching source map.
5. Reproduce with the reported route and a safe test account or fixture.
6. Fix the root cause and add a regression test where practical.
7. Release to internal testers, verify the signal, then roll out gradually.
8. Watch the same issue and performance indicators after rollout.

Do not close an issue merely because the latest event is old; verify whether the affected version is still in use and whether the fix reached users.

## 10. A small analytics wrapper

Centralizing event names makes privacy review and later provider changes easier:

```ts
type AppEvent =
  | { name: 'expense_created'; currency: string; hasReceipt: boolean }
  | { name: 'sign_in_succeeded'; method: 'email' | 'apple' | 'google' };

function track(event: AppEvent) {
  // Respect the app's analytics consent setting before sending.
  if (!analyticsConsent.isGranted()) return;

  analyticsClient.track(event.name, {
    ...event,
    appVersion: appInfo.version,
  });
}

track({ name: 'expense_created', currency: 'USD', hasReceipt: true });
```

This example shows a shape, not a specific analytics provider API. In a real app, validate event properties, remove the `name` field if the provider takes it separately, and ensure the consent value is loaded correctly before events are emitted.

## 11. Exercises with answers

### Exercise 1: Improve an unsafe event

This event sends `email`, `token`, and `description` when an expense is saved. What should change?

**Answer:** Remove all three. If analysis needs to distinguish expense types, prefer a small non-sensitive category enum. Use a pseudonymous account key only when needed for a documented purpose and permitted by the privacy policy. Never send the authentication token.

### Exercise 2: Crash or handled error?

The app catches a timeout, shows “Try again,” and stays open. Is it a crash?

**Answer:** No. It is a handled network failure. It can be counted as a failure event or reported as a non-fatal error, with safe context such as endpoint name and retry count.

### Exercise 3: Choose an alert

A harmless validation error happens once for a developer in a debug build. A fatal crash begins affecting 8% of production sessions after release. Which one deserves urgent alerting?

**Answer:** The production crash. Environment, severity, affected users, and release are essential parts of alert policy.

### Exercise 4: Source maps

The dashboard stack trace points to one generated line. What artifact helps map it to the original TypeScript source?

**Answer:** The source map uploaded for that exact app build or OTA update. Verify release/update identifiers so the artifact matches.

## 12. Challenges with answers

### Challenge A: Define an event plan

For a sign-in and expense app, define three events with safe properties.

**One possible answer:**

```text
sign_in_succeeded: method=email|apple|google
expense_created: currency=ISO currency code, has_receipt=true|false
expense_save_failed: failure_category=network|validation|server, retry_count=integer
```

Do not include email, password, token, expense title, or server response text.

### Challenge B: Write a release health checklist

**Answer checklist:**

- Confirm production environment and release identifier are set.
- Confirm crash reporting is enabled and debug-only events are filtered.
- Verify source maps or native symbols are uploaded for the build/update.
- Send a test event with fake data and confirm it is searchable.
- Confirm network bodies, secrets, and personal fields are redacted.
- Check the consent setting and privacy disclosure.
- Define the owner and thresholds for crash and performance alerts.

### Challenge C: Investigate a new crash

An issue appears only on Android 14 after a new release. What should you inspect first?

**Answer:** Compare affected and unaffected versions, inspect the symbolicated stack and breadcrumbs, verify Android 14/device breakdown, and reproduce with the same route and data fixture. Check recent native dependency or permission changes. Add a regression test or device check and verify the fix in a staged rollout.

## Key takeaways

- Crash reports, application errors, analytics events, and performance metrics answer different questions.
- Define events from product questions and collect only the properties needed to answer them.
- A useful production stack trace depends on correct source maps or native symbols for the exact release.
- Monitoring must not block core app behavior or expose secrets and personal data.
- Alerts should focus on user impact, and every production issue should have a path to reproduction, repair, and verification.

## Further reading

- [Expo: Using Sentry](https://docs.expo.dev/guides/using-sentry/)
- [Expo: Error reporting with Expo Observe](https://docs.expo.dev/eas/observe/errors/)
- [Expo: Introduction to Expo Observe](https://docs.expo.dev/eas/observe/)
- [Expo: Observe store privacy declarations](https://docs.expo.dev/eas/observe/reference/store-privacy-declarations/)
- [React Native: Debugging](https://reactnative.dev/docs/debugging)
