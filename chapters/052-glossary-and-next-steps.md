# Chapter 052: Glossary and Next Steps

## How to use this chapter

Use the glossary to review unfamiliar terms, then follow the study plan to turn the notes into practice. A definition is a starting point: open the linked official documentation when you need exact current behavior or version-specific setup.

## 1. React Native glossary

### A–C

- **Accessibility:** Designing an app so people with different abilities can use it, including with screen readers, larger text, keyboard navigation, and appropriate contrast.
- **Android:** Google's mobile operating system. React Native apps can render native Android UI and include Android-specific native code.
- **API (application programming interface):** A defined way for two pieces of software to communicate. A component's props are one kind of API; an HTTP service is another.
- **Asset:** A file such as an image, font, or sound used by the app.
- **Async/await:** JavaScript syntax for writing code that waits for a Promise while keeping the code readable.
- **Bundle:** The JavaScript and assets packaged or served for the app to run.
- **CI (continuous integration):** Automated checks or builds that run when code is pushed or a pull request is opened.
- **Component:** A reusable piece of UI, commonly a function that returns JSX.
- **Config plugin:** Expo configuration code that applies native project settings during prebuild.
- **CNG (Continuous Native Generation):** An Expo workflow that generates native Android and iOS project files from app configuration and plugins.
- **Crash:** An unexpected termination of the app process, often requiring platform logs or crash reporting to investigate.

### D–H

- **Deep link:** A URL that opens a particular screen or content in an app.
- **Development build:** A custom app binary for development that includes the native code and tools needed by a project.
- **Effect:** A React mechanism, usually `useEffect`, for synchronizing a component with an external system such as a subscription or network request.
- **EAS (Expo Application Services):** Expo services and CLI workflows for building, submitting, and updating Expo apps.
- **Environment variable:** A configuration value supplied to a process or build. Client-side values shipped in an app are visible to users; never put secrets in them.
- **Expo Go:** A prebuilt app for trying Expo projects. It includes a fixed set of native modules and cannot load arbitrary native code.
- **Fast Refresh:** A development feature that applies many code changes quickly while trying to preserve component state.
- **Hook:** A React function such as `useState` or `useEffect` that provides component behavior.
- **HTTP status code:** A number returned by an HTTP server that indicates the result of a request, such as success or failure.

### I–M

- **iOS:** Apple's mobile operating system.
- **JSI (JavaScript Interface):** A mechanism used by React Native to let JavaScript communicate with native C++/platform code.
- **JSON:** A text format commonly used for structured API data and configuration.
- **Metro:** The JavaScript bundler and development server commonly used by React Native.
- **Migration:** A deliberate change from one schema, library, framework version, or architecture to another.
- **Module:** A file or package that exports functionality for other code to import.
- **Native module:** Code implemented for Android/iOS and exposed to JavaScript through React Native's native integration.
- **Navigation:** Moving between app screens and managing the navigation history or routes.
- **OTA (over-the-air) update:** A compatible JavaScript/assets update delivered to an already installed native app. It cannot add native code that the installed binary does not contain.

### N–R

- **Native stack trace:** A list of native calls that helps locate a failure in Android/iOS code.
- **Package:** A versioned unit of reusable code distributed through a package registry such as npm.
- **Permission:** A user- or system-controlled authorization for a capability such as camera, notifications, or location.
- **Platform-specific code:** Code or UI that intentionally differs on Android, iOS, or web.
- **Promise:** A JavaScript object representing a value that may be available later or may fail.
- **Props:** Inputs passed from a parent component to a child component.
- **Reconciliation:** React's process for determining what UI output needs to change when state or props change.
- **Release build:** An optimized app build intended for testing or distribution, which can behave differently from a development build.
- **Repository pattern:** An organization approach that keeps data access behind functions such as `listExpenses` and `addExpense`.
- **Runtime version:** A compatibility identifier that can be used to ensure an OTA update runs only on a native binary that supports it.

### S–Z

- **Safe area:** The visible screen region that is not covered by system UI such as a notch, status bar, or home indicator.
- **SDK (software development kit):** A set of tools and libraries for building software for a platform or service.
- **Source map:** A file that maps bundled/minified JavaScript back to original source files and lines for debugging.
- **State:** Data that changes over time and affects what a component renders.
- **StyleSheet:** A React Native API for defining style objects; styles use JavaScript values and do not implement every browser CSS feature.
- **Test fixture:** Known sample data used to make a test repeatable.
- **TypeScript:** JavaScript with a static type system that catches many mistakes before runtime.
- **View:** A basic React Native container component used to lay out other UI.
- **Waterfall render / re-render:** A component rendering again after relevant props, state, or context change.
- **Yarn / npm / pnpm:** Package managers that install JavaScript dependencies and maintain a lockfile.

## 2. Important distinctions to remember

### State versus props

Props arrive from a parent and should be treated as read-only inputs. State belongs to a component or state owner and changes over time. A child should request a change through a callback rather than mutate a prop.

### Expo Go versus a development build

Expo Go is a convenient prebuilt playground with a fixed native module set. A development build is tailored to the project's native dependencies. If a library adds native code that Expo Go does not contain, use a development build.

### Local storage versus a server

Local storage stays on a device and supports offline use, but it does not automatically sync across devices or protect data from device loss. A server enables shared data and sync but introduces authentication, authorization, network failure, privacy, and conflict-handling concerns.

### Crash, handled error, and analytics event

A crash terminates the app. A handled error is detected and given a user-facing response. An analytics event records a meaningful user action. Keep the data collected for each purpose minimal and appropriate.

### Development build versus release build

Development builds include debugging support and connect to a development server. Release builds are optimized and use production configuration. Always test a release build before publishing.

## 3. A practical learning path after this course

The course covered a broad foundation. Continue by building small projects that deepen one skill at a time:

### Project 1: Habit tracker

Practice forms, reusable components, local persistence, dates, accessibility, and empty states. Add reminders only after reviewing notification permissions and platform setup.

### Project 2: Offline notes app

Practice database queries, search, editing, migrations, data export, and a clear local-data deletion action.

### Project 3: API-powered catalogue

Practice loading, pagination, cancellation, retry, error states, image performance, and filtering. Keep API secrets on a server rather than in the app bundle.

### Project 4: Shared team app

Practice authentication, server-side authorization, sync, conflict handling, crash reporting, analytics consent, staged release, and CI. Start with a threat model and privacy plan.

For every project, build the simplest version, write down expected behavior, test on both platforms, and improve based on real failures rather than adding libraries for their own sake.

## 4. A four-week practice schedule

Adapt the pace to your available time; the milestones matter more than the calendar.

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Components, TypeScript, layout, and accessibility | A list/detail app with reusable UI |
| 2 | Forms, navigation, network states, and persistence | A create/edit flow that survives restart |
| 3 | Testing, error handling, performance, and security | Tests for core logic and one full user journey |
| 4 | Native builds, signing, monitoring, and release | A tested internal build with release notes |

At the end of each week, explain one thing you learned in your own words and record one bug you found and how you diagnosed it.

## 5. A checklist for every new project

- Can a new developer install dependencies from the committed lockfile and run the app?
- Are supported platforms and minimum OS versions documented?
- Are inputs validated and loading/error/empty states visible?
- Can a screen reader understand the main controls and results?
- Are secrets kept out of source control and the client bundle?
- Are storage, networking, offline, retry, and deletion behaviors clear?
- Are key rules tested, and are important flows checked on devices?
- Are privacy disclosures accurate for permissions, analytics, crash reports, and data retention?
- Can you create a signed build and describe how to roll it back?

## 6. Exercises with answers

### Exercise 1: Explain a component

In your own words, what is a component?

**Answer:** A component is a reusable unit of UI and behavior. It receives inputs, can manage or read state, and returns a description of what React Native should display.

### Exercise 2: Choose the build type

You added a native module that is not included in Expo Go. What should you install on your test device?

**Answer:** A development build containing that module. Expo Go's native contents are fixed.

### Exercise 3: Decide where a secret belongs

Can a private API key be safely hidden inside a mobile app's environment variable?

**Answer:** No. A value bundled into a client app can be extracted. Keep privileged secrets on a backend and expose only appropriately scoped public configuration to the app.

### Exercise 4: Pick a test type

You want to verify that a pure function turns 1299 cents into `$12.99`. Which test is a good starting point?

**Answer:** A unit test for the currency-formatting function, with an explicit locale and currency so the result is deterministic.

## 7. Final challenges with answers

### Challenge A: Teach the core loop

Explain how a React Native screen updates when a user taps a button.

**One possible answer:** The button's `onPress` callback runs. It asks a state owner to update state. React renders the component again with the new state, and React Native updates the visible native UI that changed.

### Challenge B: Diagnose a broken feature

An expense-save button appears to work but the new row disappears after app restart. What layers would you investigate?

**One possible answer:** Check whether the handler ran, whether validation passed, whether the database insert succeeded, whether the list query reloads, and whether the same database/file is opened on the next launch. Add a repository test and inspect a device build if the issue is native storage setup.

### Challenge C: Plan your next project

Choose one project from the learning path. Write five user stories and one test for each.

**Example answer for a habit tracker:**

1. As a user, I can create a habit with a name so I can track it. Test that a valid name saves and an empty name shows an error.
2. I can mark today's habit complete. Test that a tap changes today's completion state.
3. I can see my habits after restarting. Test persistence across app launch.
4. I can edit a habit. Test that the updated name appears in the list and details.
5. I can delete a habit after confirmation. Test Cancel preserves it and Delete removes it.

## Key takeaways

- Use the glossary as a quick reference, but confirm exact APIs and setup in version-specific official docs.
- A good learning plan uses progressively harder projects, not only more reading.
- Make accessibility, privacy, testing, and release behavior part of every project from the start.
- Debug by observing, reproducing, forming one hypothesis, and verifying the fix.
- Keep building, documenting decisions, and learning from real app behavior.

## Further reading

- [React Native documentation](https://reactnative.dev/docs/getting-started)
- [React Native: Environment setup](https://reactnative.dev/docs/environment-setup)
- [Expo: Get started](https://docs.expo.dev/get-started/introduction/)
- [Expo: Using libraries](https://docs.expo.dev/workflow/using-libraries/)
- [React Native: Testing](https://reactnative.dev/docs/testing-overview)
- [React Native: Accessibility](https://reactnative.dev/docs/accessibility)
