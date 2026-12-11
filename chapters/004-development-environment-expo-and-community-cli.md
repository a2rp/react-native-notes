# Chapter 004: Development Environment — Expo and Community CLI

## Goals

You will learn what you need before creating an app, start a beginner-friendly Expo project, run it on a device or emulator, and understand when you may need native build tools.

## 1. Pick a development path

For a new app, the React Native team recommends starting with a framework such as Expo. A framework supplies a tested set of tools and common mobile capabilities. React Native can also be used without a framework when a project has special constraints or needs direct native project ownership.

For this course, start with Expo. It lets you learn React Native screens before setting up every native toolchain. Later chapters explain native projects, Android and iOS builds, and release workflows.

| Path | Good first use | You will need |
| --- | --- | --- |
| Expo Go | Learning basic UI and APIs supported by Expo Go | Node.js LTS, project dependencies, Expo Go on a phone or an available simulator |
| Expo development build | Testing an app that uses custom native modules or app-specific native configuration | A development build and the platform build tools or a suitable build service |
| React Native without a framework | Special constraints or a project that deliberately manages its own framework setup | Platform-specific toolchains such as Android Studio and, for local iOS builds, macOS with Xcode |

Expo Go is a convenient learning playground. It is not a general replacement for testing the actual app binary, especially when native modules or production configuration matter.

## 2. Install the basic tools

1. Install a supported **Node.js LTS** release from the official Node.js download page.
2. Use a code editor and a terminal such as PowerShell, Terminal, or a supported shell.
3. Install Expo Go on an Android or iOS device if you want to test on a physical phone.
4. If you prefer a simulator, install and configure the required platform tools. Android development uses Android Studio and an Android emulator. Local iOS simulator builds require macOS and Xcode.

Check that Node and npm are available:

```sh
node --version
npm --version
```

If either command is not recognized, close and reopen the terminal after installation. If it still fails, check that the installer added Node to your system path.

## 3. Create an Expo project

From the folder where you keep projects, run the current Expo project generator:

```sh
npx create-expo-app@latest
```

Follow the prompts to choose a project name and template. The default template may include example screens and routing, so inspect its files before replacing anything. You can also give the project a name directly:

```sh
npx create-expo-app@latest PocketNotes
cd PocketNotes
```

If the generator asks you to choose a compatible SDK or template, follow the current prompt and official Expo instructions. Do not copy an old version number from a tutorial without checking compatibility.

To start the development server from the project directory:

```sh
npx expo start
```

The terminal shows connection information and a QR code. On a phone, open Expo Go and scan the code. Your computer and phone usually need to be on the same local network. If the network blocks local device connections, consult Expo's current troubleshooting guide for an alternate connection mode.

## 4. Run on a simulator

If an Android emulator or iOS simulator is installed and running, start the Expo server and use its terminal shortcut to open the app on that platform. The shortcut is shown by the current Expo CLI. You can also use its command-line options; check `npx expo start --help` for the installed version.

You do not need to configure every platform before writing your first component. Pick one target, get a reliable feedback loop, and add another target early enough to discover platform differences.

## 5. Make the first change

Templates have different file layouts. A simple project might render its root component from `App.tsx`; a routed template may place screens under an `app/` directory. Find the file that currently renders the welcome screen and edit that file rather than assuming every template has the same structure.

For example, the rendered component could be replaced with this small screen:

```tsx
import { StyleSheet, Text, View } from 'react-native';

export default function App() {
  return (
    <View style={styles.screen}>
      <Text style={styles.title}>My first screen</Text>
      <Text>I am running a React Native app.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, alignItems: 'center', justifyContent: 'center', padding: 24 },
  title: { fontSize: 24, fontWeight: '700', marginBottom: 8 },
});
```

Save the file. The development server normally refreshes the app when it detects the change. If it does not, confirm you edited the active screen file, then review the terminal and device logs.

## 6. Know when you need a development build

Expo Go contains a set of native libraries selected by Expo. If a library requires native code that is not included in Expo Go, the app may need a **development build**: your own app binary with a development client and the native modules your project uses.

A practical progression is:

1. Learn components and React state with the default Expo project.
2. Add a library that is supported by your chosen Expo SDK.
3. If it requires native code outside Expo Go, create a development build using the library's and Expo's current instructions.
4. Test the actual build on the platforms you plan to release.

Do not install a library based only on its name. Check its current maintenance status, platform support, Expo SDK compatibility, permissions, and setup instructions.

## 7. Expo versus a project without a framework

When using Expo, the Expo CLI and project configuration manage much of the development workflow. A project created without a framework is configured with native Android and iOS project files and their toolchains. This can be appropriate for certain integrations, but it requires more platform setup.

The React Native documentation keeps separate setup instructions for each path. Follow one path consistently; do not combine random commands from unrelated tutorials.

## Troubleshooting checklist

- **Command not found:** Check Node installation and restart the terminal.
- **Package install fails:** Read the first meaningful error, check the project directory, and use the package manager indicated by the project lockfile.
- **Phone cannot connect:** Confirm both devices are on a reachable network; then check the Expo connection mode and firewall guidance.
- **App opens the wrong screen:** Inspect the template's entry point and routing structure.
- **Native module is unavailable in Expo Go:** Check whether the package requires a development build.
- **A tutorial's steps do not match:** Check its framework, SDK version, and template; use the current official documentation for your project.

## Exercises

1. Which development path will you use first in this course, and why?
2. What are the minimum basic tools needed to create and run an Expo app?
3. Why might editing `App.tsx` do nothing in a project whose screens use file-based routing?
4. When might Expo Go be insufficient?
5. A phone cannot open the QR code project. Name two checks you would make before reinstalling packages.

### Exercise answers

1. Expo, because it provides a framework and quick feedback loop while you learn components and mobile UI.
2. Node.js LTS, a terminal, an editor, and either a compatible Expo Go device or an appropriately configured simulator. Some native build workflows require additional platform tools.
3. The active screen may be defined by the router in another file. You need to edit the file that actually renders the route you opened.
4. When the app needs a custom native module or native configuration not included in Expo Go; use a development build or another appropriate workflow.
5. Check that the dev server is still running, the phone and computer can reach each other on the network, the QR code belongs to the current project, and firewall or VPN settings are not blocking the connection.

## Challenge: first-run checklist

Create a small checklist for a teammate who has never run this project. Include the project-generation command, the command to start development, how to open it on a phone, and one reason they may need a development build. Keep the commands in the order they are used.

### Challenge answer

```text
1. Install Node.js LTS and Expo Go on the phone.
2. Create a project: npx create-expo-app@latest PocketNotes
3. Enter the project: cd PocketNotes
4. Start it: npx expo start
5. Scan the displayed QR code in Expo Go while the phone can reach the computer.
6. If a required native module is not included in Expo Go, follow current Expo instructions to create a development build.
```

The precise template prompts and platform steps can change. Keep the official setup links below in the project documentation.

## Key takeaway

Start with a framework such as Expo for a new learning project. Use Expo Go for the first UI experiments, and move to a development build or native toolchain when the app's native dependencies require it. Always follow the setup instructions matching the current project and platform.

## References

- [React Native: Get Started](https://reactnative.dev/docs/environment-setup)
- [React Native: Set Up Your Environment](https://reactnative.dev/docs/set-up-your-environment)
- [Expo: Create a Project](https://docs.expo.dev/get-started/create-a-project/)
- [Expo: Set Up Your Environment](https://docs.expo.dev/get-started/set-up-your-environment/)
- [Expo: Start Developing](https://docs.expo.dev/get-started/start-developing/)
