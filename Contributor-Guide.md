# Contributing to Burp Exporter

Thanks for helping improve burp-exporter.

Start with the repository [Contributing guide](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md). It covers discussions, issues, pull requests, testing expectations, and the information that helps maintainers review a change.

This page is a short local-development companion. Users can start at [Home](Home).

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

`spotlessApply` handles many formatting changes. Compilation uses **`-Xlint:all -Werror`**; warnings fail the gate. Spotless is wired into `check`; still run the explicit quality tasks first.

The CI/unit lane excludes integration-tagged tests but includes assembled-JAR/resource and attribution checks:

```shell
./gradlew --no-daemon clean build -PexcludeIntegration
```

Production Java/Javadoc changes also need Pages parity; `build` does not generate Javadoc:

```shell
./gradlew --no-daemon --stacktrace clean javadoc
```

Run the canonical full build afterward so the final normal JAR comes from that lane.

For a full local build with OpenSearch integration tests, inspect the destination index inventory before and after the build. On Linux and macOS:

```shell
curl -sk -u "<user>:<password>" "https://opensearch.url:9200/_cat/indices?v" \
  && ./gradlew clean build -POPENSEARCH_USER=<user> -POPENSEARCH_PASSWORD=<password> \
  && curl -sk -u "<user>:<password>" "https://opensearch.url:9200/_cat/indices?v"
```

On Windows (PowerShell):

```powershell
curl.exe -sk -u "<user>:<password>" "https://opensearch.url:9200/_cat/indices?v"; if ($LASTEXITCODE -eq 0) { .\gradlew.bat clean build "-POPENSEARCH_USER=<user>" "-POPENSEARCH_PASSWORD=<password>" }; if ($LASTEXITCODE -eq 0) { curl.exe -sk -u "<user>:<password>" "https://opensearch.url:9200/_cat/indices?v" }
```

The test setup uses `https://opensearch.url:9200`; map that name to a local test cluster if you use one. The suite's cleanup targets **`tool-burp*`**. Use a disposable test cluster: current exporter indexes can be deleted at setup and teardown. Root-owned final cleanup does not depend on class order. A green full build leaves no matching indexes; unrelated/legacy indexes remain outside cleanup. Use `_count` for logical document totals; `_cat/indices` includes nested Lucene documents. Gradle `-P` credentials are forwarded into the test JVM; omitting them can leave live tests skipped. Credential-free CI artifacts are CI/unit-verified, not fully integration-verified. The [OpenSearch wiki](https://github.com/AnomalousVectors/opensearch/wiki) covers a local destination stack.

For UI changes, loading the built JAR in Burp provides a quick visual check. The repository [Contributing guide](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md#testing) has the fuller testing guidance, including temporary-file and reproduction-step conventions.

## Artifact and release verification

Use the normal `build/libs/burp-exporter-0.0.1.jar`; assembled-JAR tests cover isolated loading, application resources, duplicate classes, and required service providers.

The JAR includes `META-INF/burp-exporter/THIRD-PARTY.json`, explanatory `THIRD-PARTY.txt`, the project `LICENSE.txt`, and owner-qualified upstream notices/licenses/POMs. Inventory labels distinguish embedded texts from `POM_ONLY_REVIEW_REQUIRED`; this is attribution evidence, not legal/BApp certification.

CI verification and write-capable publication are separate. Publication verifies the same-run artifact identity, SHA-256 digest, and source commit. Build owns shared Gradle-cache writes; Pages/CodeQL consume that cache read-only. Maintain action pins deliberately. Development tag replacement and Pages publication remain separate release-policy choices.

## Regression and fixture ownership

- Await worker completion before flushing Swing's queue or asserting replay; an EDT barrier alone does not finish background work.
- Propagate background failures through bounded Futures/latches/watchdog events. Release and join exact test-owned workers before resetting shared globals.
- Restore dependencies such as the edition API before reapplying state normalized against them.
- Keep client fixtures in fixed disposable indexes, clean on failure and success, and reacquire clients after transport close/rebuild.
- Pressure-fit tests verify original serialized source bytes, stable operation ID/route, and unchanged full Files output through the actual fitter.
- Internal-spill tests cover non-object/empty roots, continued FIFO/source/ID/route, and committed allocation accounting for resized, missing, and undeletable files. These are disposable queues, not a user Files-import workflow or replay guarantee.
- Smaller totals can reflect duplicate discovery removal or retired implementation paths; review behavior coverage, not totals alone.
- Java analysis does not certify Kotlin build scripts, upstream actions, every OS integration, or BApp/legal requirements.

## Implementation map

The code and Javadocs are the current source for implementation detail. These summaries help orient a contributor without duplicating them:

- **Live HTTP:** [TrafficHttpHandlerSupport](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/TrafficHttpHandlerSupport.java) owns all live HTTP tools, including Proxy. General HTTP IDs pair callbacks within a run; no native-to-History join, Notes writer, content/FIFO guessing or duplicate native export is permitted. Explicit Proxy History uses each row's own ID.
- **Config input limits:** `ConfigImportPolicy` centralizes bounded UTF-8 reads, JSON resource limits, and the shared custom-scope entry cap. Rejection does not apply partial state.
- **Logging:** [Logger.java](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/Logger.java) sends runtime events to the Log panel. Burp Output receives only extension initialization/unload messages and initialization failures. Exporter-index forwarders add config, log, and stats documents without creating logging loops.
- **Sinks and retries:** File and database exports share prepared documents where possible. The Log and Stats panels describe the user-facing result; the relevant sender and reporter classes show the current mechanics.
- **Run-scoped snapshot workers:** [SnapshotFlushExecutor](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/concurrent/SnapshotFlushExecutor.java) owns startup, flush, and dual-sink pools for one export generation. Stop/unload retires old workers before a later Start installs usable replacements; late completions are fenced by run tokens.
- **Endpoint parsing:** [SearchEndpoint](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/search/SearchEndpoint.java) is the single canonical parser/resolver for database Base URLs. Path/query/fragment/user-info rejection and trailing-slash normalization stay centralized here rather than rebuilt with ad hoc URL strings.
- **Destination diagnostics:** [SearchDiagnosticText](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/search/SearchDiagnosticText.java) is the credential-redaction and UTF-8 byte-boundary for search-destination messages, response previews, headers, and exception chains. Transport logs go through this boundary.
- **HTTP body evidence:** [BodyContentEncodingSupport](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/BodyContentEncodingSupport.java) preserves exact wire bytes and progressively removes up to eight encoding layers. Mapping changes live in `src/main/resources/search/mappings/` and cover Traffic, Sitemap, and Findings HTTP shapes together.
- **Managed temporary storage:** [ManagedDiskPaths](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/ManagedDiskPaths.java) owns the protected instance/project tree; [ManagedStorageQuota](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/ManagedStorageQuota.java) provides cross-process per-project quotas. New paths stay under that tree and reuse the ownership, symlink, permission, low-disk, and quota checks.
- **Transactional whole-file output:** [WholeFileSave](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/WholeFileSave.java) implements sibling-temporary writes and replacement semantics for configuration export. Whole-file writes reuse it instead of truncating the destination in place.
- **Repeater tab traversal:** [RepeaterSwingTabWalker](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/RepeaterSwingTabWalker.java) owns best-effort EDT traversal, logical-slot identity, cancellation, and selection restoration. Exportable slots exclude Burp tool tabs, Repeater group containers, and editor sub-tabs.
- **UI-facing documentation:** Config, Log, Stats, and Reference are the places to update when a behavior that users see changes.

Dependency and plugin versions live in the Gradle version catalog, `gradle/libs.versions.toml`. Catalog entries and their lock/verification effects stay updated together rather than scattering ad hoc version strings through source or build logic.

## Adaptive batch size (implementation)

[BatchSizeController](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/opensearch/BatchSizeController.java) provides one shared document-count target for bulk work. Successful bulks let the target grow; failures and capacity pressure reduce it. Payload builders still apply their byte limits, so document count is only one part of request sizing.

Traffic, periodic reporters, snapshots, and retry drains use this feedback alongside their own pacing and byte-aware limits. Stats and Exporter-index snapshots expose the resulting state for troubleshooting.

## Export orchestration (implementation)

**Start** schedules the selected reporters, snapshots, and live traffic paths after preflight. Snapshot preparation uses bounded chunks and shared pacing; live traffic uses a queue and one drain worker. File and database work for the same prepared batch can run together, while retry recovery is database-only.

Source completion is reported through `[SnapshotExport]` and `[StartupExport]` lines. The [Log Panel](Log-Panel#run-checklist-startup-and-snapshot-lines) and [Stats Panel](Stats-Panel) describe how those results appear to users.

## Traffic export path (offload and batching)

General HTTP handlers, including Proxy, build an in-scope traffic document and offer it to a bounded queue rather than making a database call on Burp's HTTP thread. A dedicated worker drains that queue through chunked NDJSON bulk requests, with time and byte limits keeping latency and memory bounded.

Live HTTP uses the general response callback and its initiating sent request, not a History lookup. Run-scoped request admission prevents pre-Start/old-run or duplicate responses entering a later run. Notes remain read-only, with no marker cleanup or export redaction. Final run-token queue admission is serialized with discard. Request-only timeouts release payload maps but retain small run receipts so a late response can still be captured; Stop/unload clears them.

Traffic Spill provides disk-backed headroom during destination pressure. Proxy History and historic WebSocket data use snapshot paths; live Proxy WebSocket callbacks and other live tool events join the traffic queue. The current implementation is in [TrafficExportQueue](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/TrafficExportQueue.java), [ChunkedBulkSender](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/opensearch/ChunkedBulkSender.java), and [SnapshotExportEngine](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/concurrent/SnapshotExportEngine.java).
