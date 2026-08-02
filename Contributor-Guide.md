# Contributing to Burp Exporter

Thanks for helping improve burp-exporter.

Start with the repository [Contributing guide](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md). It covers discussions, issues, pull requests, testing expectations, and the information that helps maintainers review a change.

This page is a short local-development companion. Operators can start at [Home](Home).

## Quick local setup

- **JDK 21** (CI uses Corretto 21)
- A clone of [AnomalousVectors/burp-exporter](https://github.com/AnomalousVectors/burp-exporter)
- Optional: a reachable OpenSearch-compatible endpoint for integration tests

Library and API versions live in [libs.versions.toml](https://github.com/AnomalousVectors/burp-exporter/blob/master/gradle/libs.versions.toml).

From the repository root. On Linux and macOS use `./gradlew`; on Windows use `.\gradlew.bat` (same tasks either way):

```shell
./gradlew compileJava compileTestJava
./gradlew spotlessCheck
./gradlew spotbugsMain spotbugsTest
```

`spotlessApply` handles many formatting changes.

For a full local build with OpenSearch integration tests:

```shell
./gradlew clean build -POPENSEARCH_USER=<user> -POPENSEARCH_PASSWORD=<password>
```

The test setup uses `https://opensearch.url:9200`; map that name to a local test cluster if you use one. A cluster that is unavailable simply leaves the relevant integration tests skipped in CI. The [OpenSearch wiki](https://github.com/AnomalousVectors/opensearch/wiki) covers a local destination stack.

For UI changes, loading the built JAR in Burp provides a quick visual check. The repository [Contributing guide](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md#testing) has the fuller testing guidance, including temporary-file and reproduction-step conventions.

## Implementation map

The code and Javadocs are the current source for implementation detail. These summaries help orient a contributor without duplicating them:

- **Logging:** [Logger.java](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/Logger.java) sends runtime events to the Log panel. Burp Output receives only extension initialization/unload messages and initialization failures. Exporter-index forwarders add config, log, and stats documents without creating logging loops.
- **Sinks and retries:** File and database exports share prepared documents where possible. The Log and Stats panels describe the operator-facing result; the relevant sender and reporter classes show the current mechanics.
- **UI-facing documentation:** Config, Log, Stats, and Reference are the places to update when a behavior that users see changes.

## Adaptive batch size (implementation)

[BatchSizeController](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/opensearch/BatchSizeController.java) provides one shared document-count target for bulk work. Successful bulks let the target grow; failures and capacity pressure reduce it. Payload builders still apply their byte limits, so document count is only one part of request sizing.

Traffic, periodic reporters, snapshots, and retry drains use this feedback alongside their own pacing and byte-aware limits. Stats and Exporter-index snapshots expose the resulting state for troubleshooting.

## Export orchestration (implementation)

**Start** schedules the selected reporters, snapshots, and live traffic paths after preflight. Snapshot preparation uses bounded chunks and shared pacing; live traffic uses a queue and one drain worker. File and database work for the same prepared batch can run together, while retry recovery is database-only.

Source completion is reported through `[SnapshotExport]` and `[StartupExport]` lines. The [Log Panel](Log-Panel#run-checklist-startup-and-snapshot-lines) and [Stats Panel](Stats-Panel) describe how those results appear to operators.

## Traffic export path (offload and batching)

The HTTP handler builds an in-scope traffic document and offers it to a bounded queue rather than making a database call on Burp's HTTP thread. A dedicated worker drains that queue through chunked NDJSON bulk requests, with time and byte limits keeping latency and memory bounded.

Traffic Spill provides disk-backed headroom during destination pressure. Proxy History and historic WebSocket data use snapshot paths; live Proxy WebSocket polling and other live tool events join the traffic queue. The current implementation is in [TrafficExportQueue](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/TrafficExportQueue.java), [ChunkedBulkSender](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/opensearch/ChunkedBulkSender.java), and [SnapshotExportEngine](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/concurrent/SnapshotExportEngine.java).
