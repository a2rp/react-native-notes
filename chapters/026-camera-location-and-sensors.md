# Chapter 026: Camera, Location, and Sensors

## Goals

Explore common device features through Expo libraries, request access only when needed, handle unavailable hardware and denied permissions, and stop sensor subscriptions when they are no longer used.

## 1. Device capabilities need an app-level plan

Camera, location, and sensors can make useful features: scan a code, attach a photo, locate nearby places, or measure motion. They also affect privacy, battery life, testing, native configuration, and app-store review.

Before adding one, answer:

- What user task needs it?
- Can the user accomplish the task another way?
- What is the least permission required?
- Does the feature need foreground use only or background operation?
- Does the package work in the project's Expo SDK and development build?

The permission principles from Chapter 025 apply to every example here.

## 2. Choose a photo from the library

`expo-image-picker` opens the system UI so the user can choose media. When the user presses the button, open the picker and check its result. The user can cancel; a canceled result has no selected asset.

```tsx
import * as ImagePicker from 'expo-image-picker';

async function choosePhoto() {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ['images'],
    allowsEditing: true,
    quality: 0.8,
  });

  if (result.canceled) return;
  const selectedUri = result.assets[0]?.uri;
  if (selectedUri) setPhotoUri(selectedUri);
}
```

Install Expo packages with the version-aware command recommended by Expo, such as `npx expo install expo-image-picker`. Current platform privacy behavior can vary based on media type and configuration; check its current documentation before adding permission prompts. Do not request broad photo access if the system picker provides the needed selection flow.

## 3. Use the camera preview

`expo-camera` provides a native camera preview component such as `CameraView`. Request camera permission when the user chooses the camera feature, display a clear denied state, and render the preview only when permission is available.

```tsx
import { CameraView, useCameraPermissions } from 'expo-camera';

function CameraScreen() {
  const [permission, requestPermission] = useCameraPermissions();

  if (!permission) return <Text>Checking camera access…</Text>;
  if (!permission.granted) {
    return (
      <View>
        <Text>Use the camera to scan a label.</Text>
        <Button title="Allow camera" onPress={requestPermission} />
      </View>
    );
  }

  return <CameraView style={{ flex: 1 }} facing="back" />;
}
```

Only one camera preview should be active at a time. Unmount or pause it when its screen is no longer focused. A simulator may not have a usable camera; test camera features on a physical device.

## 4. Take a photo and handle the result

If the product only needs a one-time photo, the system camera picker may be simpler than a custom live preview. If capturing from `CameraView`, follow the current camera API and ensure the camera ref is ready before taking a picture. Treat the returned URI as a local temporary file unless the library says otherwise.

If the user needs the photo after app restart, copy or upload it to an appropriate persistent location. A cache URI can be removed by the system; do not assume it is permanent.

## 5. Read a foreground location

For a “near me” action, request foreground location, then read one position. Explain how it will be used. Do not begin continuous tracking for a one-time lookup.

```tsx
import * as Location from 'expo-location';

async function getNearbyCoordinates() {
  const permission = await Location.requestForegroundPermissionsAsync();
  if (permission.status !== 'granted') {
    setMessage('Location is unavailable. Search by area instead.');
    return;
  }

  try {
    const position = await Location.getCurrentPositionAsync({});
    setCoordinates({
      latitude: position.coords.latitude,
      longitude: position.coords.longitude,
    });
  } catch {
    setMessage('Could not determine location. Try again or search manually.');
  }
}
```

Location may take time or fail indoors. Choose accuracy appropriate to the feature; high precision can use more power. Treat coordinates as sensitive data and avoid logging them unnecessarily.

## 6. Subscribe to motion sensors carefully

`expo-sensors` exposes sensor subscriptions such as the accelerometer. Sensor callbacks can fire frequently. Subscribe only while the feature is active and remove the subscription during cleanup.

```tsx
import { Accelerometer } from 'expo-sensors';

function MotionReading() {
  const [reading, setReading] = useState({ x: 0, y: 0, z: 0 });

  useEffect(() => {
    const subscription = Accelerometer.addListener(next => setReading(next));
    Accelerometer.setUpdateInterval(250);

    return () => subscription.remove();
  }, []);

  return <Text>x: {reading.x.toFixed(2)}</Text>;
}
```

The sample interval is a trade-off: higher frequency can create more work and use more battery. Use only the rate the feature needs. Sensor values are measurements, not guaranteed exact ground truth.

## 7. Clean up when the screen is hidden

Unmounting a component cleans up its React effect, but some navigation systems keep screens mounted when they are not visible. For a camera or sensor that should stop when a screen loses focus, connect the subscription to the navigation focus lifecycle or conditionally render the feature only while focused.

## 8. Configure and test native behavior

Some permissions and usage descriptions are configured when creating a native build. Check the Expo config plugin and platform-specific documentation for the installed package version. After changing build-time configuration, create a new development or release build when required; reloading JavaScript does not rewrite a native binary.

Test:

- Permission grant and denial.
- No camera or sensor on a simulator.
- Location services turned off.
- A user canceling the image picker.
- App switching while the camera or sensor is active.
- A large image and storage limitations.
- Battery use during continuous sensor or location updates.

## Exercises

1. What should the app do when the user cancels the photo picker?
2. Why should a camera preview be unmounted or paused when its screen is hidden?
3. Should a one-time nearby search start continuous location tracking?
4. What is the purpose of calling `subscription.remove()` for a sensor listener?
5. Why might a photo URI from a cache not be suitable for permanent storage?

### Exercise answers

1. Keep the current screen state and return without treating cancellation as an error.
2. Only one preview should be active; stopping it releases hardware and avoids unnecessary resource use.
3. No. Request foreground access and read one position for a one-time lookup.
4. It stops callbacks when the feature is no longer active, reducing resource use and preventing stale updates.
5. The operating system or app may clear cached files. Copy it to persistent storage or upload it if the product needs long-term access.

## Challenge: photo-based field report

Design a screen where a user can attach a photo to a field report. Offer both “Choose photo” and “Take photo,” handle cancellation and denied camera access, preview the selected image, and explain how you would keep the image after the app restarts.

### Challenge answer

```tsx
async function chooseReportPhoto() {
  const result = await ImagePicker.launchImageLibraryAsync({ mediaTypes: ['images'] });
  if (!result.canceled && result.assets[0]) setPhotoUri(result.assets[0].uri);
}

async function takeReportPhoto() {
  const permission = await ImagePicker.requestCameraPermissionsAsync();
  if (!permission.granted) {
    setMessage('Camera access is off. You can choose an existing photo instead.');
    return;
  }

  const result = await ImagePicker.launchCameraAsync({ mediaTypes: ['images'] });
  if (!result.canceled && result.assets[0]) setPhotoUri(result.assets[0].uri);
}
```

Show the preview with `Image` when `photoUri` exists. To keep it after restart, copy it into app document storage or upload it to the report service, then persist the durable URI or server identifier. Handle upload failure and avoid assuming a temporary cache URI is permanent.

## Key takeaway

Camera, location, and sensors are powerful but optional. Use platform libraries that fit the project, ask permission in context, handle cancellation and unavailable hardware, stop ongoing subscriptions, and treat device data with care.

## References

- [Expo: Camera](https://docs.expo.dev/versions/latest/sdk/camera/)
- [Expo: ImagePicker](https://docs.expo.dev/versions/latest/sdk/imagepicker/)
- [Expo: Location](https://docs.expo.dev/versions/latest/sdk/location/)
- [Expo: Sensors](https://docs.expo.dev/versions/latest/sdk/sensors/)
- [Expo: Permissions](https://docs.expo.dev/guides/permissions/)
