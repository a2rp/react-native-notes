# Chapter 025: Device APIs, Permissions, and Capabilities

## Goals

Understand how React Native apps use device capabilities, request permissions at the right moment, handle denial and limited access, and configure native permissions for builds.

## 1. Device APIs are a partnership with the OS

React Native exposes some platform APIs directly and uses libraries for many others. An API may access location, camera, media library, contacts, sensors, or notifications. The operating system controls access and may show a permission prompt.

An app should not assume access is granted. Permission can be denied, limited, revoked later in Settings, unavailable on a device, or different between platforms.

## 2. Ask only when the feature needs it

Request a permission in context, when the user starts a feature that needs it. Before showing the system dialog, explain why the capability helps the user. Request the narrowest access that is enough.

For example, a map that shows the user's current position may need foreground location access. It does not automatically need background tracking. Ask for background access only if a core feature truly needs it and explain the consequences.

Poor timing: ask for camera, contacts, location, and notifications on the first launch before the user knows what the app does.

Better timing: the user taps “Use my location,” the app explains why, then requests foreground location permission.

## 3. Check and request permission

Libraries usually provide methods to check current permission and request it. Read the API documentation for the exact result shape and platform behavior. With Expo Location, a foreground request can look like this:

```tsx
import * as Location from 'expo-location';

async function findNearbyPlaces() {
  const permission = await Location.requestForegroundPermissionsAsync();

  if (permission.status !== 'granted') {
    setLocationMessage(
      permission.canAskAgain
        ? 'Location is off. You can still search by city.'
        : 'Enable location in system settings to use nearby search.'
    );
    return;
  }

  try {
    const position = await Location.getCurrentPositionAsync({});
    setCoordinates(position.coords);
  } catch {
    setLocationMessage('Could not get your location. Try again or search by city.');
  }
}
```

Permission approval does not guarantee the sensor returns data immediately. Location may be unavailable indoors, services may be disabled, or the request may fail. Handle those cases separately from denial.

## 4. Provide a useful fallback

If the user denies access, keep the rest of the app usable when possible. Offer a manual search, a limited feature, or a button that opens system settings when the user has permanently blocked future prompts.

Do not repeatedly show a permission prompt without explaining why. The operating system may not show it again after denial; the user may need to change the choice in Settings.

## 5. Runtime permission and build-time configuration

Permission work can involve two stages:

1. **Build-time configuration:** Native projects may need permission declarations or human-readable usage messages in Android or iOS configuration.
2. **Runtime request:** The app asks the user while it is running.

Doing only one stage may not be enough. Expo libraries and config plugins can add declarations during native generation, but verify the generated configuration and follow current documentation. Changes to native permission configuration often require a new app build; reloading JavaScript may not apply them.

## 6. Permission prompts should be truthful

The system usage message should describe the feature honestly and plainly. “We need your location to show nearby clinics” is more useful than “Allow access to improve your experience.” Do not ask for a capability that the app does not use.

If the feature works with approximate location, consider whether precise location is necessary. Collect only what the feature needs, use it for the stated purpose, and avoid retaining it without a reason.

## 7. Expo Go and development builds

Expo Go includes a curated set of native modules. A package that adds native code may require an app-specific development build. Some permission changes also require rebuilding the native app. Check the package's Expo SDK compatibility and current permission setup before implementation.

## 8. Test all permission outcomes

For each sensitive capability, test:

- First request and grant.
- Denial while the user can ask again.
- Denial when the user must go to Settings.
- Permission revoked in Settings after previously granting it.
- Feature use when device services are disabled or unavailable.
- Platform-specific prompt wording and behavior.
- App behavior when the feature is skipped.

Permission state can be reset by reinstalling or changing OS settings, depending on platform and permission type. Follow the platform's testing instructions.

## Exercises

1. When should an app request camera permission?
2. Does permission approval guarantee that a location reading will succeed?
3. What is the difference between build-time permission configuration and a runtime permission prompt?
4. If a user denies location, name one fallback that keeps the app useful.
5. Why should an app avoid requesting background location for a one-time nearby search?

### Exercise answers

1. When the user starts a feature that needs the camera, after the app explains why it is needed.
2. No. The location service may be disabled or unavailable, and a sensor request can fail independently of permission.
3. Build-time configuration declares capabilities and platform usage text in the native app; runtime asks the user for access while the app runs.
4. Let the user search by city or enter a location manually.
5. It asks for broader, more sensitive access than the feature needs and can reduce user trust or violate platform requirements.

## Challenge: location permission flow

Design the flow for a “Find nearby libraries” button. Explain the feature before asking, request only foreground access, handle denial and sensor failure separately, and offer a manual city search.

### Challenge answer

```tsx
async function handleNearbySearch() {
  setMessage('We use your location to find libraries near you.');
  const permission = await Location.requestForegroundPermissionsAsync();

  if (permission.status !== 'granted') {
    setMessage(permission.canAskAgain
      ? 'Location was not allowed. Search by city instead.'
      : 'Location is disabled for this app. You can change it in Settings or search by city.');
    return;
  }

  setLoading(true);
  try {
    const result = await Location.getCurrentPositionAsync({});
    await loadLibrariesNear(result.coords.latitude, result.coords.longitude);
  } catch {
    setMessage('Could not read your current location. Search by city instead.');
  } finally {
    setLoading(false);
  }
}
```

Also provide a visible manual city search that does not require location permission. Configure native permission messages for the installed platform libraries and test both grant and denial paths on devices.

## Key takeaway

Device features are optional capabilities controlled by the operating system. Ask in context, request the least access needed, handle refusal and sensor errors independently, and test the full permission lifecycle.

## References

- [Expo: Permissions](https://docs.expo.dev/guides/permissions/)
- [Expo: Location](https://docs.expo.dev/versions/latest/sdk/location/)
- [React Native: Security](https://reactnative.dev/docs/security)
