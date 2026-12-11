# Chapter 045: Continuous Integration and Delivery

## Goals

By the end of this chapter, you will be able to:

- Explain continuous integration (CI), continuous delivery (CD), and deployment.
- Automate checks for a React Native repository.
- Separate pull-request validation from store publishing.
- Use GitHub Actions or Expo Workflows for builds and releases.
- Protect CI secrets and restrict workflow permissions.

## 1. What CI/CD means

**Continuous Integration (CI)** runs checks whenever code changes, often on every pull request. It helps catch type errors, lint failures, broken tests, and build problems before changes are merged.

**Continuous Delivery** keeps a verified app ready to release, but a person may approve the store release. **Continuous Deployment** automatically releases changes to users after checks pass. Mobile teams often use continuous delivery and keep an explicit approval before public store rollout.

Automation should make releases repeatable. It should not remove review of risky changes or publish every pull request to a production channel.

## 2. A useful pipeline for a mobile app

```text
Pull request → install dependencies → lint → type-check → unit/component tests
             → optional preview build/device tests
Merge/release tag → production build → internal store testing → approval → rollout
```

Start with quick checks. Native builds take longer and may consume build minutes, so run them when they give meaningful confidence: for example, on merge to a release branch, on a release tag, or for changes to native dependencies.

## 3. Run basic checks with GitHub Actions

Create `.github/workflows/ci.yml`:

```yaml
name: React Native CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - name: Check out source
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Type-check
        run: npx tsc --noEmit

      - name: Run tests
        run: npm test -- --runInBand
```

This example assumes an npm lockfile, a `tsconfig.json`, and a Jest script. Add your linter command if the project uses one. Use the Node version required by the React Native/Expo version in the repository; the example version is not a permanent requirement.

For stronger supply-chain protection, pin third-party GitHub Actions to reviewed commit SHAs and update them deliberately. Keep token permissions at the minimum necessary. GitHub's [secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) describes these practices.

## 4. Preview builds and test artifacts

CI can create a preview build for testers or a pull request. Decide who can access that artifact and how long it should remain available. A preview should use a non-production channel, safe test accounts, and a staging API when appropriate.

Do not expose production signing credentials to untrusted pull requests or forked repositories. Secret contexts are often unavailable to fork-triggered workflows for a reason. Keep privileged release jobs separate from ordinary validation jobs.

## 5. Expo Workflows

Expo Workflows are Expo-hosted CI/CD jobs for builds, updates, submissions, and tests. Workflow definitions live in `.eas/workflows/` and can be triggered manually or from a connected GitHub repository.

Example workflow for a manual Android production build:

```yaml
name: Android production build

on:
  workflow_dispatch:

jobs:
  build_android:
    type: build
    params:
      platform: android
      profile: production
```

This starts a build; it does not necessarily upload it to a store or release it publicly. Add a submit job only when the workflow and credentials are configured for that action. See [Expo Workflows](https://docs.expo.dev/eas/workflows/) and [getting started](https://docs.expo.dev/eas/workflows/get-started/).

Use Expo Workflows when you want prepackaged mobile jobs and a common dashboard for builds and artifacts. GitHub Actions is more general and may fit pipelines that also run backend tests, Docker builds, or organization-specific scripts. Teams can use both, but avoid duplicating the same expensive build in two systems without a reason.

## 6. Store releases should have a gate

Build and upload automation is useful, but public release should be explicit. A safer pattern is:

1. A release branch or tag triggers a signed production build.
2. The binary goes to an internal or beta testing track.
3. Automated checks and human testers verify the app.
4. A protected environment or authorized person approves promotion.
5. The release is rolled out gradually and monitored.

Use protected branches, required reviews, and environment approvals for the jobs that can publish to production. Keep store metadata, screenshots, and privacy declarations current.

## 7. Secrets and permissions

Store credentials in GitHub Actions secrets, Expo-managed credentials, or another approved secret system. Keep separate credentials for development, preview, and production where possible. Give tokens only the access they need.

Never print secrets in logs. Do not pass an untrusted pull-request value into a privileged shell command. Review third-party actions before allowing them access to repository secrets. Use read-only `GITHUB_TOKEN` permissions for validation jobs unless a job genuinely needs more.

## 8. Caching and artifacts

Dependency caching can speed up CI, but do not cache signing keys or private data. Cache package-manager downloads or other reproducible outputs with a key tied to lockfile changes.

Upload build artifacts to the intended service, label them with commit/build identifiers, and set a retention policy. Artifacts should be traceable to the exact source commit and environment that produced them.

## 9. Debug failed pipelines

- **Install fails:** compare lockfile and Node/package-manager versions; use `npm ci` instead of an unconstrained install.
- **Type-check fails only in CI:** check generated types, local uncommitted changes, and dependency versions.
- **Native build fails:** inspect the first compiler error and confirm SDK, credentials, and plugin configuration.
- **Secrets missing:** verify the workflow event, environment protection, secret scope, and environment name.
- **Update reached the wrong users:** inspect the channel/branch/runtime version and require review for production update jobs.

Make failure output clear. A pipeline that marks every step green while skipping meaningful tests does not provide confidence.

## Exercises

1. Which checks commonly run on every pull request?
2. Why should a production signing secret not be available to a forked pull request?
3. Does a successful Expo Build automatically mean users can download the app from a store?
4. What is the difference between continuous delivery and continuous deployment?

### Exercise answers

1. Dependency install, lint, type-checking, unit/component tests, and sometimes preview builds.
2. Forked code is untrusted and could attempt to expose or misuse the credential. Release secrets should be isolated to trusted jobs and protected events.
3. No. The artifact still needs to be submitted, processed, configured with store metadata, and released or promoted through the store.
4. Continuous delivery keeps changes ready for an authorized release; continuous deployment automatically releases changes after required checks pass.

## Challenge: design a safe mobile release pipeline

Design CI for a React Native app that runs checks on pull requests, builds Android and iOS on a release tag, sends builds to beta testing, and requires approval before public release.

### Challenge answer: suggested workflow

1. On pull requests, run `npm ci`, lint, TypeScript checking, and unit/component tests using a read-only token.
2. Do not expose production secrets to PR jobs, especially forked PRs.
3. On a protected release tag, build signed Android and iOS binaries using production profiles and managed credentials.
4. Upload to internal/closed testing or TestFlight, not directly to public production.
5. Run E2E smoke tests and collect tester feedback on the release artifacts.
6. Require a protected environment approval from an authorized release owner.
7. Promote to production with a staged rollout and record the commit, version, build IDs, and release notes.
8. Monitor crashes and define who can halt rollout or submit a fix.

## Key takeaways

- CI catches issues early; CD makes verified releases repeatable.
- Run fast checks on pull requests and expensive signed builds at deliberate release points.
- Keep production credentials away from untrusted code and limit workflow permissions.
- A successful build, store submission, and public release are separate events.
- Use an approval gate and beta testing before broad rollout.
- Keep artifacts traceable to their source commit and environment.

## References

- [Expo Workflows](https://docs.expo.dev/eas/workflows/)
- [Expo Workflows: Get started](https://docs.expo.dev/eas/workflows/get-started/)
- [Expo: Building on CI](https://docs.expo.dev/build/building-on-ci/)
- [GitHub Actions secure use](https://docs.github.com/en/actions/reference/security/secure-use)
- [GitHub Actions secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
