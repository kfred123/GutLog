# Design

## Context

- GutLog has no `.github/workflows` yet. The reference is `kfred123/schulbuddy`'s `.github/workflows/android-apk.yml`: it triggers on `push` to `'**'`, then a build job, a sign job, and a publish job that updates the rolling `beta` pre-release with `gh` (create it, or force-move the tag with `PATCH git/refs/tags/beta`, then `gh release upload --clobber` and `gh release edit`). Its publish job uses `concurrency: current-beta-release` with `cancel-in-progress: false`.
- GutLog has a single Android application module, `androidApp`, with no product flavors. `.\gradlew.bat :androidApp:assembleDebug` writes `androidApp/build/outputs/apk/debug/androidApp-debug.apk` (see `README.md`).
- Toolchain: Gradle 9.2.1, AGP 9.0.0, Kotlin 2.4.21, `compileSdk = 36`. `README.md` requires JDK 21.
- `shared` also declares iOS targets (`iosArm64`, `iosSimulatorArm64`). They can't be built on Linux and are skipped when only an Android task runs.
- `versionCode` is a fixed `1`. Android allows installing an APK with the same versionCode and the same signer as an update.

## Goals / Non-Goals

**Goals:**
- Publish a debug APK that can be installed as an update after every push to any branch, under one `debug` pre-release.
- Put a UTC timestamp in the APK file name and the release title.
- Need no changes to the Gradle build or app code.

**Non-Goals:**
- Release builds, release signing, Play Store, or app versioning.
- Running unit or instrumented tests in CI (could be added later as a separate job).
- iOS builds.
- Keeping a history of older debug APKs.

## Decisions

1. **One workflow file, `.github/workflows/android-debug-apk.yml`, triggered by `push` on `branches: ['**']`.** This matches schulbuddy. A branch filter does not match tag pushes, so moving the `debug` tag doesn't re-trigger the workflow. Tags pushed with `GITHUB_TOKEN` don't trigger workflows anyway.

2. **Two jobs, `build` and `publish`, instead of schulbuddy's three.**
   - A debug build is already signed by Gradle, so a separate `zipalign` or `apksigner` job isn't needed.
   - `build` gets `contents: read` and uploads the renamed APK as a workflow artifact. `publish` gets `contents: write`, downloads the artifact, and updates the release. Only `publish` holds write permission.
   - Alternative considered: a single job with `contents: write`. It's simpler, but it gives write permission to the whole Gradle build.

3. **Stable signing through Android's default debug keystore location.**
   - AGP signs debug builds with `~/.android/debug.keystore` (alias `androiddebugkey`, store and key password `android`), so the workflow writes `secrets.DEBUG_KEYSTORE_BASE64` to that path before running Gradle.
   - This needs one secret and no change to `androidApp/build.gradle.kts`. If the developer's local `debug.keystore` is used, CI builds can also update local Android Studio installs and the other way round.
   - If the secret is empty, the step fails with an explicit error before building, because an APK signed with a temporary key would break updates.
   - Alternative considered: a `signingConfigs` block that reads keystore paths and passwords from environment variables. It's more flexible, but it changes the build script and needs four secrets, with no benefit for debug builds.

4. **Timestamp source: UTC commit time.**
   - The name comes from `TZ=UTC git show -s --date=format-local:%Y%m%d-%H%M%S --format=%cd "$GITHUB_SHA"`, which gives a deterministic `gutlog-debug-<ts>.apk` for re-runs.
   - The same timestamp, shown as `yyyy-MM-dd HH:mm UTC`, is used in the release title `Debug build (<timestamp>)`.
   - The checkout must include the commit metadata, which the default `fetch-depth: 1` already provides.
   - Alternative considered: wall-clock build time. A re-run would then rename the APK of the same commit.

5. **Rolling-release update algorithm (in `publish`, using `gh` with `GH_TOKEN: ${{ github.token }}`):**
   - Find the release with `tag_name == "debug"`.
   - If it's absent, run `gh release create debug <apk> --target "$GITHUB_SHA" --prerelease --latest=false --title ... --notes-file ...`.
   - If it exists:
     1. Force-move the tag with `gh api --method PATCH repos/$GH_REPO/git/refs/tags/debug -f sha=$GITHUB_SHA -F force=true`.
     2. Upload the new APK with `--clobber`.
     3. Delete every other `*.apk` asset with `gh release delete-asset debug <name> --yes`.
     4. Run `gh release edit debug --prerelease --latest=false --title ... --notes-file ...`.
   - Uploading before deleting means the release always has at least one APK. Deleting old assets is needed because timestamped names differ, so `--clobber` alone would keep adding files.

6. **Serialize publishing with `concurrency: { group: debug-release, cancel-in-progress: false, queue: max }`** on the `publish` job. This prevents interleaved asset deletion and upload while retaining up to 100 pending publishers instead of replacing the default single pending run. GitHub cancels additional publisher jobs when that 100-job queue is full.

7. **Runner setup:** `ubuntu-latest`, `actions/checkout@v4`, `actions/setup-java@v4` (temurin, `21`), `android-actions/setup-android@v3` with `packages: platform-tools`, `gradle/actions/setup-gradle@v4` for caching, and `sdkmanager "platforms;android-36" "build-tools;36.0.0"` before running `chmod +x gradlew` and `./gradlew :androidApp:assembleDebug`. Installing the compile SDK explicitly follows the existing schulbuddy workflow and avoids depending on Gradle to download a missing SDK package.

## Risks / Trade-offs

- **Last finished wins, not last pushed:** with several branches, the release shows whichever run publishes last, which may be an older commit or another branch. → Accepted, as in schulbuddy. The release notes name the branch and commit, so testers can tell which build they have.
- **Concurrency queue is bounded:** GitHub Actions retains at most 100 pending publishers; additional pending jobs are canceled by GitHub. → Accepted as the platform limit; `queue: max` avoids dropping jobs under ordinary concurrent pushes.
- **Force-moved tag:** `debug` is rewritten on every push, so local clones may report tag conflicts on `git fetch --tags`. → Document in `README.md` that `debug` is a moving tag.
- **Keystore secret exposure:** the debug keystore uses well-known passwords and only signs debug builds. It isn't a release key. → It's still stored only as a secret and written outside the workspace (`~/.android`), so it can't be committed or uploaded as an artifact.
- **Debug app is shareable from a public repo:** if the repository is public, anyone can download the debug APK. → Acceptable: the app has no backend and personal data stays on the device.
- **Same versionCode across builds:** Android accepts equal-versionCode updates with the same signer, so no version automation is needed. Installing an older debug APK over a newer one still works for the same reason.
