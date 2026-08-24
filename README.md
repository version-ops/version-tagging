# Version Ops Tagging Plugin

`version-tagging` is an automated Git versioning and release tagging Gradle plugin for Version Ops projects.

## Features

- **Automated Version Calculation**: Calculates snapshot and release versions automatically based on Git tags (`git describe` / rev-walk) and working tree cleanliness.
- **Strict SemVer Support**: Enforces Semantic Versioning conventions (`v1.2.3` or `1.2.3`).
- **Release Property Triggers**: Triggers clean release versions (`vops.release=patch`, `minor`, `major`) via Gradle or system properties.
- **Git Tag Creation & Push**: Registers a `createReleaseTag` task that automatically creates and pushes Git release tags on release builds.
- **Console Version Logging**: Registers a `printVersion` task that logs the calculated version string during build evaluation and execution.

## Usage

### Apply to Settings (`settings.gradle.kts`)

```kotlin
plugins {
    id("version-ops-tagging") version "0.1.0-SNAPSHOT"
}

versionOpsTagging {
    defaultVersion.set("0.1.0")
    strictSemVer.set(true)
    logVersion.set(true)
    bumpLevel.set("patch")
    requireCleanWorkingTree.set(true)
}
```

### Apply to Project (`build.gradle.kts`)

```kotlin
plugins {
    id("version-ops-tagging")
}
```

## Extension Properties Reference

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `defaultVersion` | `Property<String>` | `"0.1.0"` | Default version fallback when no Git tags exist. |
| `strictSemVer` | `Property<Boolean>` | `true` | Enforces SemVer format without leading `v` prefix. |
| `logVersion` | `Property<Boolean>` | `true` | Logs version string to console during build execution. |
| `bumpLevel` | `Property<String>` | `"patch"` | Default release bump level (`patch`, `minor`, `major`). |
| `releaseProperty` | `Property<String>` | `"vops.release"` | Property name used to trigger a clean release version. |
| `requireCleanWorkingTree` | `Property<Boolean>` | `true` | Fails release build if Git working tree has uncommitted changes. |
| `createGitTag` | `Property<Boolean>` | `true` | Enables Git tag creation on release. |
| `pushGitTag` | `Property<Boolean>` | `false` | Enables pushing created Git tag to remote on release. |
| `gitRemote` | `Property<String>` | `"origin"` | Git remote name to push release tags to. |

## Release Triggers

Perform a patch, minor, or major release build:

```bash
# Release patch version (e.g. 1.0.0 -> 1.0.1)
./gradlew publishToMavenLocal -Dvops.release=patch

# Release minor version (e.g. 1.0.0 -> 1.1.0)
./gradlew publishToMavenLocal -Dvops.release=minor

# Release major version (e.g. 1.0.0 -> 2.0.0)
./gradlew publishToMavenLocal -Dvops.release=major
```

## Building & Testing

```bash
# Run tests and validations
./gradlew check

# Publish to local Maven repository (~/.m2/repository)
./gradlew publishToMavenLocal
```
# version-tagging
