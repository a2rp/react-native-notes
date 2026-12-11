# Chapter 014: Images, Assets, Fonts, and Icons

## Goals

Learn how to bundle local images, show remote images, select the right resize behavior, load a custom font, and choose icons without making the interface inaccessible.

## 1. What is an asset?

An asset is a file used by the app, such as an image, font, sound, or illustration. A static asset included in the project can be bundled with the app. A remote asset is downloaded while the app runs and therefore depends on network availability and server behavior.

Keep assets organized in clear folders, for example:

```text
assets/
├── images/
│   ├── book-cover.png
│   └── avatar-placeholder.png
└── fonts/
    └── Inter-Regular.ttf
```

The exact folder structure is a project convention, not a React Native requirement.

## 2. Bundle a local image

For a static image, use a literal `require` path so the bundler can discover the file at build time.

```tsx
import { Image } from 'react-native';

<Image
  source={require('./assets/images/book-cover.png')}
  style={{ width: 120, height: 160, borderRadius: 8 }}
  resizeMode="cover"
  accessibilityLabel="Cover of the blue gardening book"
/>
```

The path must point to a real file and is relative to the source file. Do not construct a require path from a variable because the bundler cannot reliably discover arbitrary file names.

For a small set of alternatives, create a static map:

```tsx
const icons = {
  active: require('./assets/images/star-filled.png'),
  inactive: require('./assets/images/star-outline.png'),
};

<Image source={isFavorite ? icons.active : icons.inactive} />
```

## 3. Image density and resizing

The bundler can use density-specific image files such as `icon.png`, `icon@2x.png`, and `icon@3x.png`. Provide files with the same base name and appropriate dimensions when you need crisp results across device densities.

`resizeMode` controls how an image fits its frame:

- `cover`: Fill the frame while preserving aspect ratio; some edges may be cropped.
- `contain`: Show the whole image while preserving aspect ratio; empty space may remain.
- `stretch`: Fill the frame but may distort the image.
- `center`: Center the image and scale down when needed.

For example, use `cover` for a photo card and `contain` for a logo that must remain fully visible.

## 4. Display a remote image

For a network image, pass a URI. Give the image a known layout size, handle slow or failed loading when it matters, and use an accessible description if the image carries meaning.

```tsx
<Image
  source={{ uri: 'https://example.com/photos/park.jpg' }}
  style={{ width: '100%', height: 220, borderRadius: 12 }}
  resizeMode="cover"
  accessibilityLabel="A green park beside a lake"
/>
```

Do not assume the image will always load. The server may be unavailable, the user may be offline, or the URL may expire. For a profile avatar, use a placeholder when no image is available. For critical content, show an error or retry path.

## 5. Decorative and meaningful images

Ask whether the image communicates information or only decorates the screen. Meaningful images need a description usable by assistive technology. Decorative images should not create repeated or distracting announcements. React Native accessibility props can differ by platform; test the screen with a screen reader.

Do not place important instructions only inside an image. Provide equivalent text.

## 6. Load a custom font with Expo

Use the system font unless the design needs a custom one. If using a local font in an Expo project, install and configure the font according to the current Expo guide. One runtime-loading pattern uses `expo-font`'s `useFonts` hook:

```tsx
import { useFonts } from 'expo-font';
import { Text, View } from 'react-native';

function App() {
  const [loaded, error] = useFonts({
    Inter: require('./assets/fonts/Inter-Regular.ttf'),
  });

  if (error) return <Text>Could not load the app font.</Text>;
  if (!loaded) return <Text>Loading…</Text>;

  return (
    <View>
      <Text style={{ fontFamily: 'Inter', fontSize: 20 }}>Readable heading</Text>
    </View>
  );
}
```

Use a font family name that matches the loaded font map. If the app should show a branded splash screen until the font is ready, follow the current Expo font and splash-screen guidance. Test fallback behavior and text rendering on both Android and iOS.

## 7. Use icons thoughtfully

React Native does not define one universal icon set. A project may use a maintained icon library, bundled image assets, or a small custom drawing. Before installing an icon package, check its platform support, compatibility with the project's framework and version, maintenance status, and licensing.

An icon button needs an accessible name that explains its action. A star image by itself may not communicate whether tapping it adds or removes a favorite.

```tsx
<Pressable
  onPress={toggleFavorite}
  accessibilityRole="button"
  accessibilityLabel={isFavorite ? 'Remove from favorites' : 'Add to favorites'}
>
  <FavoriteIcon filled={isFavorite} />
</Pressable>
```

If an icon is decorative beside visible text that already names the action, avoid announcing the same information twice. Check the icon library's accessibility instructions.

## 8. Keep asset use practical

- Compress large images to a size appropriate for their rendered dimensions.
- Prefer local assets for essential artwork that must be available offline.
- Avoid putting huge original photos into the app bundle when a smaller optimized version is enough.
- Use a placeholder for remote content and preserve layout space while it loads.
- Keep font files and icon packages limited to the weights and glyphs the app needs where possible.
- Check the license before distributing artwork, fonts, or icons.

## Exercises

1. What is the difference between `source={require('./photo.png')}` and `source={{ uri: imageUrl }}`?
2. Which `resizeMode` shows the entire image without cropping: `cover` or `contain`?
3. Why should a local image use a static `require` path?
4. What should the accessibility label for a favorite icon button describe?
5. What can happen if the app assumes a remote image always loads?

### Exercise answers

1. The first is a bundled static asset discovered during build; the second points to a URI loaded at runtime, often over a network.
2. `contain`.
3. The bundler needs to discover the asset at build time so it can include it in the app.
4. The action and current meaning, such as “Add to favorites” or “Remove from favorites.”
5. The user may see a blank area or broken content when offline, when the server is down, or when the URL is invalid. Add a placeholder or failure state.

## Challenge: accessible book tile

Build a book tile that uses a bundled cover image, title, author, and a favorite action. The cover must preserve the full image, and the action label must change based on whether the book is a favorite.

### Challenge answer

```tsx
function BookTile({ book, isFavorite, onToggleFavorite }) {
  return (
    <View style={{ flexDirection: 'row', alignItems: 'center', padding: 12 }}>
      <Image
        source={require('./assets/images/book-cover.png')}
        style={{ width: 64, height: 88 }}
        resizeMode="contain"
        accessibilityLabel={`Cover of ${book.title}`}
      />
      <View style={{ flex: 1, marginLeft: 12 }}>
        <Text style={{ fontWeight: '700' }}>{book.title}</Text>
        <Text>{book.author}</Text>
      </View>
      <Pressable
        onPress={onToggleFavorite}
        accessibilityRole="button"
        accessibilityLabel={isFavorite ? 'Remove from favorites' : 'Add to favorites'}
      >
        <FavoriteIcon filled={isFavorite} />
      </Pressable>
    </View>
  );
}
```

The image path and `FavoriteIcon` must exist in the actual app. If the title already makes the cover description redundant, decide whether the screen reader should announce the image separately; test rather than assuming.

## Key takeaway

Bundle local assets with static paths, give remote images a size and fallback, and choose image fitting deliberately. Fonts and icons are dependencies with platform and licensing details; make controls understandable to everyone.

## References

- [React Native: Images](https://reactnative.dev/docs/images)
- [React Native: Image](https://reactnative.dev/docs/image)
- [Expo: Assets](https://docs.expo.dev/develop/user-interface/assets/)
- [Expo: Fonts](https://docs.expo.dev/develop/user-interface/fonts/)
- [Expo: Icons](https://docs.expo.dev/develop/user-interface/icons/)
