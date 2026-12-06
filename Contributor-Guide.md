# Contributing to Burp Exporter

Thanks for helping improve Burp Exporter. Bug reports, ideas, documentation fixes and small, focused pull requests are all welcome.

## Ways to contribute

- **Report a bug or request a feature:** use the [issue forms](https://github.com/AnomalousVectors/burp-exporter/issues/new/choose).
- **Ask a question or discuss an idea:** start a [Discussion](https://github.com/AnomalousVectors/burp-exporter/discussions). Discuss larger changes before starting work.
- **Suggest a fix:** submit a [pull request](https://github.com/AnomalousVectors/burp-exporter/compare).
- **Report a security issue:** use [private vulnerability reporting](https://github.com/AnomalousVectors/burp-exporter/security/advisories/new), not a public issue.

For bug reports, include reproduction steps, Burp version and edition, OS, affected destination, and sanitized logs or screenshots. Never include credentials or sensitive captured traffic.

## Submit a pull request

1. Fork the repository and create a branch for the change.
2. Keep the PR focused and follow the surrounding code's style. Add or update tests for changed behavior.
3. Run the applicable checks below. For extension code changes, verify the built JAR loads in Burp; check UI changes visually.
4. Describe what changed, why, and what was tested. Link related issues or discussions, include screenshots for UI changes, and call out configuration, exported-data or edition-specific changes.

The repository [Contributing guide](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md) has the contribution guidelines.

## Quick local setup

Install **JDK 21** and clone [the repository](https://github.com/AnomalousVectors/burp-exporter). Use the included Gradle wrapper; a separate Gradle installation is not needed.

Run commands from the repository root. The examples use `./gradlew` for Linux/macOS; on Windows, use `.\gradlew.bat` with the same arguments.

### Quality checks

```shell
./gradlew compileJava compileTestJava
./gradlew spotlessCheck
./gradlew spotbugsMain spotbugsTest
```

`spotlessApply` fixes many formatting issues. Compilation treats Java warnings as errors.

When changing production Java or Javadoc, also check documentation generation before the build:

```shell
./gradlew --no-daemon --stacktrace clean javadoc
```

### Build without a test cluster

```shell
./gradlew --no-daemon clean build -PexcludeIntegration
```

This runs the CI/unit and packaged-JAR checks, excluding integration-tagged tests. It does not replace database integration testing.

### Test with OpenSearch

Use a **disposable test cluster**: integration tests can delete indexes whose names begin with `tool-burp`. Do not point them at valuable exported data.

The test setup uses `https://opensearch.url:9200`; map that hostname to the test cluster. The [OpenSearch wiki](https://github.com/AnomalousVectors/opensearch/wiki) covers a local Docker setup.

```shell
./gradlew clean build "-POPENSEARCH_USER=<user>" "-POPENSEARCH_PASSWORD=<password>"
```

Check the cluster's `_cat/indices?v` inventory before and after testing. A successful full build should leave no `tool-burp*` indexes. Without credentials, database tests may be skipped; mention which checks ran in the PR.

### Try the build in Burp

Load `build/libs/burp-exporter-0.0.1.jar` through **Extensions → Installed → Add**. Follow [Quick Start](Home#quick-start) to configure an export, then check Log and Stats for errors.

For a bug fix, repeat its reproduction steps with the new JAR. Include the result in the PR.
