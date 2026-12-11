# Chapter 048: Dependencies, Libraries, and Maintenance

## Goals

By the end of this chapter, you will be able to:

- Explain direct, transitive, production, and development dependencies.
- Evaluate a React Native library for compatibility, maintenance, security, and fit.
- Install dependencies using Expo's version-aware tools where appropriate.
- Understand why the lockfile belongs in source control.
- Update and audit packages without blindly accepting breaking changes.

## 1. What is a dependency?

A dependency is code your project uses but does not maintain itself. A navigation library, an icon package, and a test runner are all dependencies. Your app's dependency tree includes:

- **Direct dependencies:** packages your code imports directly.
- **Transitive dependencies:** packages required by your direct dependencies.
- **Production dependencies:** packages needed to build or run the shipped app.
- **Development dependencies:** tools needed during development or CI, such as formatters and test runners.

For example, your app can directly depend on a navigation library, which in turn depends on a gesture library. The gesture library is transitive from your app's perspective.

## 2. Find a library and check whether it fits

Do not install the first package returned by a search. Check these items:

1. **Platform support:** Does it support Android, iOS, and web if your app needs them?
2. **Runtime fit:** Does it work with your React Native and Expo SDK versions?
3. **Native requirements:** Does it include native code, config plugins, or manual linking steps?
4. **Maintenance:** Are releases and issue responses recent enough for your needs? Are known issues resolved?
5. **Compatibility:** Does the documented peer dependency range match your versions?
6. **Security and license:** Is the package's security posture and license suitable for your project?
7. **Alternatives:** Could a built-in React Native or Expo API solve the problem with fewer dependencies?

Expo recommends checking React Native Directory and the package's own documentation. Directory tags can help identify Expo Go compatibility, but verify details yourself. A package that requires native code may work in a development build even when it cannot run in Expo Go.

## 3. Install packages the right way

For an Expo project, prefer `npx expo install` for Expo SDK libraries and many React Native packages. Expo CLI can choose a compatible version where possible and warn about known incompatibilities:

```bash
npx expo install expo-camera expo-image-picker
npx expo install @react-navigation/native
```

For a package that is purely a JavaScript development tool and is not tied to native or Expo compatibility, use the package manager consistently:

```bash
npm install --save-dev eslint
```

For a bare React Native project, follow the package's installation guide and the React Native version you use. Native packages may require CocoaPods, Gradle changes, permissions, a config plugin, or a new native build. After installing, follow every required setup step; a successful package install does not mean native configuration is complete.

### Expo Go and development builds

Expo Go contains a fixed set of native modules. A package that adds native code may not be present there. If a library needs custom native code, use a development build that contains your app's native dependencies. Check the package's platform support and current Expo instructions before deciding which workflow fits.

## 4. `package.json` and the lockfile

`package.json` records declared dependency ranges and project scripts. A lockfile (such as `package-lock.json`, `yarn.lock`, or `pnpm-lock.yaml`) records the resolved dependency tree used for an install. Keep the lockfile for the package manager your team uses under version control so teammates and CI can reproduce installs.

Use the same package manager consistently. Do not casually mix npm, Yarn, and pnpm commands in one repository; competing lockfiles make it unclear which dependency tree should be installed.

For an npm project, CI should generally use the lockfile-preserving install command:

```bash
npm ci
```

`npm ci` installs from the lockfile and fails when the lockfile and manifest disagree. When deliberately changing dependencies locally, update the manifest and lockfile together, then review the resulting diff.

## 5. Version ranges in plain language

Semantic versioning commonly represents a version as `major.minor.patch`, for example `4.2.1`:

- A patch release usually fixes bugs without adding planned features.
- A minor release usually adds compatible features.
- A major release can contain breaking changes.

The range in `package.json` determines which versions a package manager may resolve. The lockfile then pins the actual resolved versions. Do not assume a `^` or `~` range guarantees that every future version is risk-free; read the release notes and run your checks.

You can inspect installed versions with:

```bash
npm ls --depth=0
```

The exact command differs by package manager. In an Expo project, you can ask Expo to check package compatibility:

```bash
npx expo install --check
npx expo-doctor
```

Review the report and understand each suggested change before applying it.

## 6. Safe dependency updates

Make updates in a small, reviewable batch:

1. Start from a clean Git working tree and record the current app version.
2. Read the package's changelog and migration guide, especially for major releases.
3. Update a focused set of related packages.
4. Inspect the manifest and lockfile diff.
5. Run type checks, lint, unit tests, and an app build for the platforms you support.
6. Test important flows on a device or simulator, not only in a web preview.
7. Commit the update separately so it is easy to review or revert.

Avoid updating every package without understanding the changes. When an update breaks the app, revert the focused commit, identify the breaking change, and plan the migration.

## 7. Security audits and vulnerability reports

For npm projects, run:

```bash
npm audit
```

An audit checks the dependency tree against known advisories. Read the affected package, severity, dependency path, available fix, and whether the vulnerable code is reachable in your app. A clean report means no matching known advisories were found at that moment; it is not a guarantee of absolute security.

`npm audit fix` can update packages within allowed ranges, so inspect its changes and test the app. Avoid `npm audit fix --force` as a reflex: it may accept semver-major updates that break APIs. If no compatible fix exists, review the advisory, consider whether your app uses the affected code, and plan a deliberate migration or replacement.

Keep credentials out of package files and repositories. Review packages that execute install scripts, minimize unnecessary dependencies, and use your organization's approved package sources and security process.

## 8. Common maintenance problems

### A package works on web but fails on a phone

The package may rely on browser APIs or lack native support. Check platform tags, package documentation, and the error on a development build. Use a platform-specific implementation or a compatible library when necessary.

### Expo Go reports a missing native module

The module is not included in the Expo Go binary. Confirm that the library supports your SDK and create a development build containing it, or choose a library supported by Expo Go for a quick learning project.

### Two versions of a native package appear

The dependency tree may contain incompatible versions. Inspect `npm ls package-name`, review peer dependency requirements, and align versions using the documented package-manager or Expo workflow. Do not delete the lockfile as a first troubleshooting step; that can produce a different tree and obscure the cause.

### An install changed many files

Inspect `git diff` and identify whether the package manager changed the lockfile, generated native projects, or ran a formatting script. Restore unrelated generated changes and keep the dependency change focused.

## 9. A dependency decision record

For an important package, a short note helps future maintainers:

```text
Package: expo-camera
Purpose: Scan receipts in the expense tracker
Platforms: Android and iOS
Native setup: Follow Expo config and permission instructions
Alternatives checked: Manual photo upload only
Owner/review: Recheck compatibility during each Expo SDK upgrade
```

You do not need a formal record for every tiny utility. Use one when a library affects native code, security, user data, app size, or a core product feature.

## 10. Exercises with answers

### Exercise 1: Choose an installer

Your Expo app needs `expo-image-picker`. Which command is the best starting point?

**Answer:** `npx expo install expo-image-picker`. It chooses a version compatible with the project's Expo SDK when possible.

### Exercise 2: Is it a development dependency?

Should a test runner that is used only in CI be installed as a production dependency?

**Answer:** Usually no. It belongs in development dependencies because the shipped app does not import it. Confirm how the project builds and packages its code.

### Exercise 3: Native module missing in Expo Go

The package documentation says it adds native code, and Expo Go says the native module is missing. What are two reasonable options?

**Answer:** Create a development build that includes the package's native code, or choose an alternative that is available in the current Expo Go binary if the project does not need the native feature.

### Exercise 4: Audit fix proposes a major upgrade

What should you do before accepting it?

**Answer:** Read the advisory and package migration notes, inspect the proposed manifest and lockfile diff, determine whether the update is compatible, and run tests/builds. Do not automatically force a major version change.

## 11. Challenges with answers

### Challenge A: Review a library before adopting it

Write a quick review plan for a camera package.

**One possible answer:** Check supported platforms and React Native/Expo versions; confirm Expo Go versus development-build support; inspect native permissions and config plugin requirements; read maintenance and issue history; review its license and known vulnerabilities; install using Expo CLI where appropriate; build Android and iOS; test permission denial, cancellation, and camera failure paths.

### Challenge B: Make an update reproducible

After updating a package, another developer gets a different resolved version. What repository practice helps?

**Answer:** Commit the correct lockfile, use the same package manager, and use a lockfile-based CI install such as `npm ci` for npm. Review the manifest and lockfile together.

### Challenge C: Respond to a security audit

An audit finds a high-severity issue in a transitive package, but no compatible fix exists. What is a responsible response?

**Answer:** Identify the dependency path and advisory, determine whether the affected functionality is included or reachable, check for a patched upstream release or mitigation, document the risk and owner, and schedule an upgrade or replacement. Do not claim that deleting the lockfile fixes the vulnerability.

## Key takeaways

- Check platform compatibility, native requirements, maintenance, security, and license before choosing a package.
- Expo projects should usually use `npx expo install` for SDK and React Native packages that need version alignment.
- Commit one package-manager lockfile so local installs and CI resolve the same dependency tree.
- Review changelogs, lockfile diffs, and app behavior for every meaningful update.
- Security audit output is a starting point for investigation; do not blindly force major upgrades.

## Further reading

- [Expo: Using libraries](https://docs.expo.dev/workflow/using-libraries/)
- [Expo: Expo SDK reference](https://docs.expo.dev/versions/latest/)
- [Expo: Package.json configuration and version checks](https://docs.expo.dev/versions/latest/config/package-json/)
- [npm: Auditing package dependencies](https://docs.npmjs.com/getting-started/running-a-security-audit/)
- [npm: `npm audit` command](https://docs.npmjs.com/cli/commands/npm-audit/)
