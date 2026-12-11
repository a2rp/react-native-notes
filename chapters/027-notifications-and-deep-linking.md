# Chapter 027: Notifications and Deep Linking

## Goals

Distinguish local and push notifications, understand the server/device token flow, respond safely when a user taps a notification, and open a specific app route through a deep link.

## 1. Local versus push notifications

- **Local notification:** Scheduled by the app on the device, such as a reminder created by the user.
- **Push notification:** Sent from a server through a provider such as Apple Push Notification service (APNs), Firebase Cloud Messaging (FCM), or an intermediary such as Expo's push service.

Push delivery depends on operating-system permissions, credentials, network availability, device state, and provider behavior. Do not treat push as a guaranteed real-time communication channel. Store important information on your server and refresh it when the app opens.

## 2. Ask permission when notifications make sense

Explain the benefit before asking the user to allow notifications. A reminder feature can ask when the user creates a reminder; an app should not necessarily ask on its first screen before the user understands the value.

The user can deny or later revoke permission. The app should still work and provide important information in its own interface when possible.

## 3. Push notification flow

A typical flow looks like this:

1. The app requests notification permission.
2. The app obtains a push token for this installation.
3. The app sends that token to its backend, associated with the signed-in account as appropriate.
4. The backend sends a notification through Expo Push Service, FCM, or APNs.
5. The operating system displays or routes the notification according to app state and user settings.
6. If the user taps it, the app handles the response and may navigate to relevant content.

For Expo Push Service, follow the current setup guide for `expo-notifications`, `expo-constants`, platform credentials, and development builds. A push token identifies an installation endpoint; it is not proof that the user is authenticated.

```tsx
import * as Notifications from 'expo-notifications';
import Constants from 'expo-constants';

async function registerForPush() {
  const permission = await Notifications.requestPermissionsAsync();
  if (!permission.granted) return null;

  const projectId = Constants.expoConfig?.extra?.eas?.projectId;
  if (!projectId) throw new Error('Missing Expo project ID');

  const tokenResult = await Notifications.getExpoPushTokenAsync({ projectId });
  return tokenResult.data;
}
```

The project ID lookup and configuration can vary by SDK and project. Check the current Expo guide. After obtaining the token, send it securely to your backend and handle token refresh or invalidation.

## 4. Local reminders

Local notifications are useful for user-requested reminders that can be planned on the device. They still require permission and platform configuration where applicable. Use the installed library version's documented scheduling API, and test the schedule after restarting the app and changing time zones where relevant.

Do not schedule recurring notifications without giving the user a way to review, change, or cancel them.

## 5. Handle a notification tap

Register a response listener and remove it when its owner unmounts. Treat notification data as untrusted input: validate its shape and allow only known destinations.

```tsx
useEffect(() => {
  const subscription = Notifications.addNotificationResponseReceivedListener(response => {
    const data = response.notification.request.content.data;
    const noteId = data?.noteId;

    if (typeof noteId === 'string' && /^[a-zA-Z0-9_-]+$/.test(noteId)) {
      router.push({ pathname: '/notes/[id]', params: { id: noteId } });
    } else {
      router.push('/');
    }
  });

  return () => subscription.remove();
}, [router]);
```

In a real app, also handle a notification that launched the app from a terminated state using the library's documented initial-response API. Make sure listeners are registered once in a stable app-level location, not repeatedly in every row or screen.

## 6. Keep notification payloads small and safe

A notification payload should usually carry a stable identifier or a short routing hint, not private account data. The destination screen can fetch the latest authorized data after opening. A notification can be stale, duplicated, or delivered after an account switch; check current authentication and access before displaying protected content.

Never include passwords, access tokens, or sensitive medical/financial data in a push payload or URL.

## 7. Deep links open a route

A deep link is a URL that opens a particular screen in an app. With Expo Router, routes can map to URL paths. A dynamic route such as `app/products/[id].tsx` can correspond to `/products/42`.

For a custom scheme, configure a unique scheme in the app configuration, then create a new native build so the operating system knows the scheme. For example, a scheme `pocketnotes` can open a route like `pocketnotes://notes/n42`.

```json
{
  "expo": {
    "scheme": "pocketnotes"
  }
}
```

Choose a unique scheme to reduce collisions with other apps. For production links opened from email or a website, consider Android App Links and iOS Universal Links using an HTTPS domain with the required domain association files.

## 8. Validate incoming links

External URLs can be malformed or crafted by another app. Validate route parameters, handle missing records, and require authentication before showing private data. Do not trust a link merely because it uses your custom scheme.

Test links when:

- The app is already open.
- The app is in the background.
- The app is terminated.
- The user is signed out.
- The referenced resource no longer exists.
- The link contains malformed or unexpected parameters.

## 9. Development and production testing

Push notifications require native capabilities and credentials. Current Expo guidance requires a development build for push notification testing; Expo Go does not provide push functionality in current SDKs. Test on a supported physical device or emulator and configure production credentials before release.

Local notifications and push notifications can behave differently in foreground, background, and terminated states. Test all three and follow current provider guidance for credentials, token cleanup, and delivery receipts.

## Exercises

1. What is the difference between a local notification and a push notification?
2. Should an app treat a push token as proof of user identity?
3. What should the app do with an invalid `noteId` from a notification payload?
4. Why should private data usually be fetched after a notification opens the app rather than embedded in the payload?
5. What extra setup do HTTPS Universal Links require compared with an internal `Link` component?

### Exercise answers

1. A local notification is scheduled on the device; a push notification is sent from a server through a delivery provider.
2. No. It identifies a delivery endpoint, not an authenticated user.
3. Ignore it or navigate to a safe fallback, such as the home screen.
4. Payloads can be exposed, stale, or delivered after an account changes. Fetching lets the backend verify current authorization and data.
5. The app needs domain association configuration on the relevant platforms, in addition to route handling.

## Challenge: reminder notification opens a detail screen

Design a weekly reminder for a user-created task. The payload should contain only the task ID. When tapped, validate the ID, check that the user is signed in, load the current task, and show a useful fallback if the task was deleted.

### Challenge answer

```tsx
async function openTaskFromNotification(data: Record<string, unknown>) {
  const taskId = data.taskId;
  if (typeof taskId !== 'string' || !/^[a-zA-Z0-9_-]+$/.test(taskId)) {
    router.replace('/');
    return;
  }

  if (!session.isSignedIn) {
    router.replace('/sign-in');
    return;
  }

  const task = await loadAuthorizedTask(taskId);
  if (!task) {
    router.replace('/tasks');
    setNotice('That task is no longer available.');
    return;
  }

  router.push({ pathname: '/tasks/[id]', params: { id: task.id } });
}
```

The notification itself carries only a routing identifier. Authorization remains in the normal data-loading path; the app does not assume the payload is trustworthy.

## Key takeaway

Notifications bring users back to an app, and deep links select a destination. Treat tokens, payloads, and URLs as untrusted, validate destinations, fetch current authorized data, and test delivery and opening behavior across app states.

## References

- [Expo: Push Notification Overview](https://docs.expo.dev/push-notifications/overview/)
- [Expo: Push Notification Setup](https://docs.expo.dev/push-notifications/push-notifications-setup/)
- [Expo: Handle Incoming Notifications](https://docs.expo.dev/push-notifications/receiving-notifications/)
- [Expo: Linking Overview](https://docs.expo.dev/linking/overview/)
- [Expo: Linking into Your App](https://docs.expo.dev/linking/into-your-app/)
