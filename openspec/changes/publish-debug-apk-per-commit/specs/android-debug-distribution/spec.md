# Spec Delta

## Purpose

Makes the current Android debug build of any branch installable directly from the repository's GitHub releases, so testers can try every commit without building the app locally.

## ADDED Requirements

### Requirement: Build a debug APK for every pushed commit

The repository MUST automatically build the Android debug APK whenever commits are pushed to any branch. A failing build MUST fail the run and MUST NOT change the published release.

#### Scenario: Push to a feature branch

- **WHEN** a commit is pushed to any branch, including branches other than `main`
- **THEN** an automated run builds the Android debug APK for that commit

#### Scenario: Build fails

- **WHEN** the debug APK cannot be built for a pushed commit
- **THEN** the run is reported as failed and the previously published debug release stays unchanged

### Requirement: Sign debug builds with a stable key

Published debug APKs MUST be signed with the same debug key on every run, so a newer published APK installs as an update over an older one without uninstalling the app and losing local diary data. If the key is not configured, the run MUST fail without publishing.

#### Scenario: Update an installed debug build

- **WHEN** a person who has installed a previously published debug APK installs a newer published debug APK
- **THEN** Android accepts it as an update and the existing local entries remain

#### Scenario: Signing key missing

- **WHEN** the debug signing key is not configured for the repository
- **THEN** the run fails with a message naming the missing configuration, and nothing is published

### Requirement: Name the published APK with a timestamp

The published APK file name MUST have the form `gutlog-debug-<yyyyMMdd-HHmmss>.apk`. The timestamp MUST be the UTC commit time of the built commit, so re-running the same commit produces the same name.

#### Scenario: Timestamped file name

- **WHEN** a commit made at 2026-12-21 07:54:00 UTC is built and published
- **THEN** the release contains an APK named `gutlog-debug-20261221-075400.apk`

### Requirement: Publish to a single rolling debug pre-release

Each successful run MUST publish its APK to one GitHub pre-release with the tag `debug`. The tag MUST point to the built commit, the release MUST contain only the newest APK, and it MUST never be marked as the latest release.

#### Scenario: First publication

- **WHEN** a run succeeds and no `debug` release exists yet
- **THEN** a `debug` pre-release is created for the built commit, contains the timestamped APK, and is not marked as the latest release

#### Scenario: Subsequent publication

- **WHEN** a run succeeds while a `debug` release already exists
- **THEN** the `debug` tag is moved to the built commit, the older APK is removed, and the new timestamped APK is the only APK in the release

#### Scenario: Concurrent pushes

- **WHEN** several pushes finish while publishers are running, with no more than 100 publishers waiting
- **THEN** all queued publications run one after another, and the release ends up containing exactly one APK

#### Scenario: Publisher queue limit reached

- **WHEN** more than 100 publisher jobs are waiting in the GitHub Actions concurrency queue
- **THEN** GitHub cancels the excess publisher jobs while leaving the running publisher untouched

### Requirement: Describe the published build

The `debug` release title MUST include the build timestamp. The release notes MUST state the timestamp, branch, full commit SHA, and a link to the workflow run that produced the APK.

#### Scenario: Identify the build behind the APK

- **WHEN** a person opens the `debug` release
- **THEN** they can see when the build was made, from which branch and commit, and follow a link to its workflow run
