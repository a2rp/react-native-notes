# Chapter 030: Audio, Video, and Media

## Goals

In this chapter, you will learn how to:

- Play a bundled or remote audio file.
- Display and control a video.
- Ask for microphone permission at the point it is needed.
- Record audio and understand where the recording is stored.
- Handle playback lifecycle, interruptions, privacy, and large media files.

## 1. Start with the user's task

Media features have different requirements. A sound effect may only need a short audio player. A podcast app needs playback progress, seeking, interruption handling, and background audio. A voice memo needs microphone permission, recording state, and a place to save the resulting file.

Choose the smallest API that meets the task. This chapter uses Expo's current `expo-audio` and `expo-video` packages. Their APIs and platform support evolve; install packages using `npx expo install` and check the documentation for your project's Expo SDK.

## 2. Play audio with `expo-audio`

Install the package:

```bash
npx expo install expo-audio
```

Put a short audio asset in your project and load it with `useAudioPlayer`:

```tsx
import { Button, View } from 'react-native';
import { useAudioPlayer } from 'expo-audio';

export function SoundExample() {
  const player = useAudioPlayer(require('./assets/short-sound.mp3'));

  return (
    <View>
      <Button title="Play sound" onPress={() => player.play()} />
      <Button title="Pause" onPress={() => player.pause()} />
    </View>
  );
}
```

The hook ties the player lifetime to the component. This is a safe default for a screen-specific player. For an app-wide audio service, decide explicitly who owns the player and how it is released. Avoid creating a new player on every render.

For remote audio, you can pass a URL instead of `require()`. A network stream can fail or buffer, so provide loading and error feedback. If the user expects offline playback, download and store the file intentionally, check available space, and follow the media provider's usage terms.

## 3. Playback state and controls

The player can report status such as whether it is playing and its playback position. Expo Audio provides hooks including `useAudioPlayerStatus(player)` for observing updates. Use the current documentation to check the status fields for your installed version.

Keep the interface honest:

- Use a button label that matches the actual state: “Play” or “Pause.”
- Disable seeking until a duration is known.
- Show a loading state while the file is preparing.
- Explain when a remote stream cannot be loaded.
- Do not update a React component every few milliseconds if a slower progress interval is sufficient.

Audio output can be interrupted by calls, another app, headphones disconnecting, or the app moving to the background. Test these cases on physical devices. Let the operating system and audio library handle platform-specific audio focus where possible.

## 4. Play video with `expo-video`

Install the video package:

```bash
npx expo install expo-video
```

Use the player hook with a view:

```tsx
import { StyleSheet, View } from 'react-native';
import { useVideoPlayer, VideoView } from 'expo-video';

export function LessonVideo() {
  const player = useVideoPlayer(
    require('./assets/lesson.mp4'),
    videoPlayer => {
      videoPlayer.loop = false;
    },
  );

  return (
    <View style={styles.container}>
      <VideoView
        style={styles.video}
        player={player}
        nativeControls
        contentFit="contain"
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { width: '100%', aspectRatio: 16 / 9 },
  video: { width: '100%', height: '100%' },
});
```

`useVideoPlayer` manages disposal when the component unmounts. Prefer it for normal screen use. Creating a player manually transfers lifecycle cleanup responsibility to your code. Check platform support for controls, picture-in-picture, fullscreen, and codecs before promising those features. See [Expo Video](https://docs.expo.dev/versions/latest/sdk/video/).

## 5. Recording audio requires permission

The microphone is sensitive. Tell the user why recording is needed before triggering the system prompt. Ask only when they start a recording task, and handle refusal gracefully.

Install `expo-audio`, then build a recording component. This example includes a permission request and recording state:

```tsx
import { useState } from 'react';
import { Alert, Button, View } from 'react-native';
import {
  requestRecordingPermissionsAsync,
  RecordingPresets,
  useAudioRecorder,
} from 'expo-audio';

export function VoiceMemoControls() {
  const recorder = useAudioRecorder(RecordingPresets.HIGH_QUALITY);
  const [recording, setRecording] = useState(false);

  async function start() {
    const permission = await requestRecordingPermissionsAsync();
    if (!permission.granted) {
      Alert.alert('Microphone access is needed to record a voice memo.');
      return;
    }

    await recorder.prepareToRecordAsync();
    recorder.record();
    setRecording(true);
  }

  async function stop() {
    await recorder.stop();
    setRecording(false);
    console.log('Recording URI:', recorder.uri);
  }

  return (
    <View>
      <Button
        title={recording ? 'Stop recording' : 'Start recording'}
        onPress={recording ? stop : start}
      />
    </View>
  );
}
```

The example's state illustrates the control flow. Production code should also handle errors, app interruptions, and component navigation during a recording. Expo Audio's recorder hook manages its native recorder lifecycle, but the app still needs to decide where to move or upload a completed file.

On mobile, a recording may initially be stored in a cache directory, which the operating system can clear when storage is low. If the recording must persist, move or save it to an appropriate document location using the supported file APIs. Do not assume a temporary URI is permanent.

## 6. Media permission and privacy

Request the narrow permission required by the feature: microphone for recording, photo-library access when selecting photos, or camera access for capturing. Chapter 025 covers device permissions; Chapter 026 covers camera and image picking.

Before recording, show a clear explanation and a visible recording indicator. Give the user a clear stop action. Avoid recording in the background unless the feature needs it, the platform supports it, and the user has explicitly started and understands it. Store recordings securely when they contain personal information, and define deletion and upload behavior.

For video, distinguish selecting a video from recording one. A video selected from the library may be large, may use an unsupported codec, or may be represented by a temporary URI. Validate file size and type before upload, and show upload progress for large files.

## 7. App lifecycle, interruptions, and cleanup

Consider these transitions:

- A user leaves the screen while audio is playing.
- The app goes to the background during playback.
- A call or another app interrupts playback.
- The device loses its network during a video stream.
- The user denies microphone access or changes permission in Settings.
- The app is killed while a recording is still in progress.

Choose expected behavior for each case. For example, a short tutorial clip may pause when the screen loses focus; a music player may continue with background audio enabled. Background modes and permissions require native configuration and platform review. Do not enable them unless the feature genuinely needs them.

Prefer hooks that automatically release players. If you use an imperative player API, explicitly release the player at the correct time to avoid holding native resources. Test resource usage when navigating repeatedly between media screens.

## 8. Accessibility for media controls

Native video controls are often a good starting point. For custom controls, use accessible buttons with labels such as “Pause video,” “Mute audio,” or “Seek forward 10 seconds.” Do not use an unlabeled icon alone. Ensure the controls have a usable touch target and that playback state is communicated to screen-reader users.

Provide captions or subtitles for spoken video when possible. Offer a transcript for important spoken content, and do not rely on sound alone to communicate an alert. Respect system reduced-motion settings for animated visualizers or transitions (Chapter 029).

## Exercises

1. Why is `useAudioPlayer` generally preferable to creating a player manually for a screen?
2. What should the app do if microphone permission is denied?
3. Why might a recorded file's URI stop working later?
4. Name two lifecycle cases to test for a video player.

### Exercise answers

1. The hook ties the player's cleanup to the component lifecycle, reducing the chance of leaking a native player.
2. Explain why access is needed, do not start recording, and keep the rest of the app usable. Offer a route to Settings only when useful.
3. It may be in a temporary cache location that the operating system can clear. Move it to persistent storage if it must remain.
4. Test navigation away from the screen and backgrounding/foregrounding the app. Also test interruptions and network loss for streaming video.

## Challenge: Build a voice memo screen

Create a small screen that explains microphone use, asks permission when the user taps Start, shows a recording indicator and elapsed time, stops and saves the recording, and lets the user play it back.

### Challenge answer: suggested plan

1. Add a short explanation and a Start button before showing the permission prompt.
2. Request microphone permission only after the user taps Start. Handle denial without crashing.
3. Prepare the recorder, start recording, and show a visible indicator and duration.
4. When Stop is tapped, stop the recorder and capture its returned URI.
5. Move the file to storage suitable for a voice memo, rather than relying on a cache URI.
6. Create a player for the saved file and offer Play/Pause controls with accessible labels.
7. Test permission denial, interruption, leaving the screen, low storage, and deleting the memo.
8. Explain whether the memo remains on-device or is uploaded, and provide a delete action.

## Key takeaways

- Use a lifecycle-managed player for ordinary screen playback.
- Ask for microphone or media permissions only when needed and explain why.
- Temporary media files may be cleared; persist important recordings deliberately.
- Design for interruptions, backgrounding, unsupported formats, and network failures.
- Provide accessible controls, captions where appropriate, and clear recording indicators.

## References

- [Expo Audio](https://docs.expo.dev/versions/latest/sdk/audio/)
- [Expo Video](https://docs.expo.dev/versions/latest/sdk/video/)
- [Expo FileSystem](https://docs.expo.dev/versions/latest/sdk/filesystem/)
- [React Native Accessibility](https://reactnative.dev/docs/accessibility)
