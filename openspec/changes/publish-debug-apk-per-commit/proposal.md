# Proposal

## Why

There is currently no CI in GutLog, so the only way to try a new build on a phone is to build the debug APK locally and copy it over. The sibling project `kfred123/schulbuddy` already publishes an installable APK for every push to a single rolling GitHub pre-release. GutLog should do the same for its debug build, so the latest state of any branch can be installed directly from the releases page. The APK file name should show when the build was made.

## What Changes

- Add a GitHub Actions workflow that runs on every push to every branch and builds `:androidApp:assembleDebug`.
- Sign the debug APK with a fixed debug keystore provided through a repository secret, so each new build installs as an update over the previous one without uninstalling the app or losing local diary data.
- Name the published APK with a UTC timestamp, for example `gutlog-debug-20261221-075400.apk`.
- Publish the APK to one rolling pre-release with the tag `debug` (modeled on schulbuddy's `beta` release). Each run moves the tag to the built commit, replaces the previous APK asset, and updates the release title and notes with the timestamp, branch, commit, and a link to the workflow run.
- Document the workflow and the one-time keystore secret setup in `README.md`.

Out of scope: signed release builds, Play Store distribution, version code automation, iOS builds, and running tests in CI.

## Capabilities

### New Capabilities
- `android-debug-distribution`: How the Android debug build is automatically built, signed, named, and published as a rolling GitHub pre-release for testers.

### Modified Capabilities
<!-- None: no existing app behavior changes. -->

## Impact

- New file `.github/workflows/android-debug-apk.yml`.
- New repository secret `DEBUG_KEYSTORE_BASE64`, which the repository owner sets up once.
- GitHub releases: a `debug` tag and pre-release that are rewritten on every push. The tag is force-moved, so nobody should rely on it as a stable reference.
- `README.md`: new section on the CI debug APK and secret setup.
- No changes to app code, Gradle build scripts, or dependencies.
