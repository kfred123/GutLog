# Tasks

## 1. Build job

- [x] 1.1 Create `.github/workflows/android-debug-apk.yml` triggered on `push` with `branches: ['**']`, top-level `permissions: contents: read`, and a `build` job on `ubuntu-latest` with checkout, temurin JDK 21, `android-actions/setup-android@v3`, and `gradle/actions/setup-gradle@v4`. Verify the YAML parses (for example with `python -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" .github/workflows/android-debug-apk.yml`).
- [x] 1.2 Add a step that fails with an explicit `DEBUG_KEYSTORE_BASE64 secret is not configured` error when the secret is empty, and otherwise decodes it to `$HOME/.android/debug.keystore`. Verify by reading the step that the keystore is written outside the workspace and is never uploaded.
- [x] 1.3 Run `./gradlew :androidApp:assembleDebug`, compute the UTC commit timestamp with `TZ=UTC git show -s --date=format-local:%Y%m%d-%H%M%S --format=%cd "$GITHUB_SHA"`, copy `androidApp/build/outputs/apk/debug/androidApp-debug.apk` to `gutlog-debug-<timestamp>.apk`, expose the timestamp as a job output, and upload the APK with `actions/upload-artifact@v4` (`if-no-files-found: error`). Verify locally that `.\gradlew.bat :androidApp:assembleDebug` still succeeds and the shell timestamp command prints a `yyyyMMdd-HHmmss` value.

## 2. Publish job

- [x] 2.1 Add a `publish` job (`needs: build`, `permissions: contents: write`, `concurrency: { group: debug-release, cancel-in-progress: false, queue: max }`) that downloads the APK artifact and writes release notes with the timestamp, branch (`github.ref_name`), full SHA, and the workflow run URL. Verify by reviewing that the build job keeps read-only permissions.
- [x] 2.2 Implement the rolling-release update with `gh`, as in design decision 5. If no `debug` release exists, create the pre-release with `--target "$GITHUB_SHA" --prerelease --latest=false`. Otherwise force-move `refs/tags/debug`, upload with `--clobber`, delete every other `*.apk` asset, and edit the title (`Debug build (<yyyy-MM-dd HH:mm> UTC)`) and notes. Verify that the script runs with `set -euo pipefail` and that the old-asset filter never deletes the newly uploaded file name.

## 3. Documentation

- [x] 3.1 Add a README section in German, matching the existing README language. It explains that every push publishes `gutlog-debug-<timestamp>.apk` to the moving `debug` pre-release. It also covers the one-time setup: base64-encode the local `%USERPROFILE%\.android\debug.keystore`, for example `[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:USERPROFILE\.android\debug.keystore"))`, and store it as the repository secret `DEBUG_KEYSTORE_BASE64`. Verify that the documented PowerShell command produces base64 output locally.

## 4. Integration check

- [x] 4.1 After the repository owner has set `DEBUG_KEYSTORE_BASE64` and pushed this branch, check with `gh run list --workflow android-debug-apk.yml` that the run succeeded. With `gh release view debug --json tagName,isPrerelease,assets,name`, check that the release is a pre-release, has exactly one asset named `gutlog-debug-<timestamp>.apk`, and that its tag points to the pushed commit.
- [x] 4.2 Push a second commit, then check that the `debug` release still has exactly one APK, with the newer timestamp, and that the tag moved to the new commit.
