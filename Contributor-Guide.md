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
  && ./gradlew clean build '-POPENSEARCH_USER=<user>' '-POPENSEARCH_PASSWORD=<password>' \
  && curl -sk -u "<user>:<password>" "https://opensearch.url:9200/_cat/indices?v"
```

On Windows (PowerShell):

```powershell
curl.exe -sk -u "<user>:<password>" "https://opensearch.url:9200/_cat/indices?v"; if ($LASTEXITCODE -eq 0) { .\gradlew.bat clean build "-POPENSEARCH_USER=<user>" "-POPENSEARCH_PASSWORD=<password>" }; if ($LASTEXITCODE -eq 0) { curl.exe -sk -u "<user>:<password>" "https://opensearch.url:9200/_cat/indices?v" }
```

The test setup uses `https://opensearch.url:9200`; map that name to a local test cluster when one is used. The suite's cleanup targets **`tool-burp*`**. Use a disposable test cluster: current exporter indexes can be deleted at setup and teardown. Root-owned final cleanup does not depend on class order. A green full build leaves no matching indexes; unrelated/legacy indexes remain outside cleanup. Use `_count` for logical document totals; `_cat/indices` includes nested Lucene documents. Gradle `-P` credentials are forwarded into the test JVM; omitting them can leave live tests skipped. Credential-free CI artifacts are CI/unit-verified, not fully integration-verified. The [OpenSearch wiki](https://github.com/AnomalousVectors/opensearch/wiki) covers a local destination stack.

For UI changes, loading the built JAR in Burp provides a quick visual check. The repository [Contributing guide](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md#testing) has the fuller testing guidance, including temporary-file and reproduction-step conventions.

## Artifact and release verification

Use the normal `build/libs/burp-exporter-0.0.1.jar`; assembled-JAR tests cover isolated loading, application resources, duplicate classes, and required service providers.

The JAR includes `META-INF/burp-exporter/THIRD-PARTY.json`, explanatory `THIRD-PARTY.txt`, the project `LICENSE.txt`, and owner-qualified upstream notices/licenses/POMs. Inventory labels distinguish embedded texts from `POM_ONLY_REVIEW_REQUIRED`; this is attribution evidence, not legal/BApp certification.

CI verification and write-capable publication are separate. Downloads use one rolling `v0.0.1` release and the normal `burp-exporter-0.0.1.jar` filename. Publication verifies the same-run artifact identity, SHA-256 digest, and source commit before updating that existing release; it does not create a separate release or tag for each build.

The new JAR is uploaded under a temporary asset name within the same release and checked again before the final filename swap. The previous download remains available during the build and upload; the final filename swap can briefly interrupt the normal download URL. After the replacement and matching source tag are verified, publication removes its temporary assets, leaving one uploaded JAR. An interrupted publication may retain temporary assets for recovery rather than discard verified download bytes.

Build owns shared Gradle-cache writes; Pages/CodeQL consume that cache read-only. Maintain action pins deliberately. Javadoc's Pages deployment remains separate from JAR publication, while Javadoc generation also gates the release build.

## Regression and fixture ownership

- Await worker completion before flushing Swing's queue or asserting replay; an EDT barrier alone does not finish background work.
- Propagate background failures through bounded Futures/latches/watchdog events. Release and join exact test-owned workers before resetting shared globals.
- Restore dependencies such as the edition API before reapplying state normalized against them.
- Keep client fixtures in fixed disposable indexes, clean on failure and success, and reacquire clients after transport close/rebuild.
- Pressure-fit tests verify original serialized source bytes, stable operation ID/route, and unchanged full Files output through the actual fitter.
- Streaming replacement tests also cover stable capture ID/external revision through fitting and spill, stale/equal replay, independent captures, split-response accounting, and both database sender paths. A resolved version conflict is not another successful write.
- Internal-spill tests cover non-object/empty roots, continued FIFO/source/ID/route, and committed allocation accounting for resized, missing, and undeletable files. These are disposable queues, not a user Files-import workflow or replay guarantee.
- Smaller totals can reflect duplicate discovery removal or retired implementation paths; review behavior coverage, not totals alone.
- Java analysis does not certify Kotlin build scripts, upstream actions, every OS integration, or BApp/legal requirements.

## Implementation map

The code and Javadocs are the current source for implementation detail. These summaries help orient a contributor without duplicating them:

- **Live HTTP:** [TrafficHttpHandlerSupport](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/TrafficHttpHandlerSupport.java) shares capture and lifecycle handling between native Proxy callbacks (`live_proxy_callback`) and general HTTP callbacks for other tools (`live_http_callback`). Each API's IDs pair callbacks only within its own namespace and run; no native-to-History join, Notes writer, content/FIFO guessing or duplicate general/native Proxy export is permitted. Explicit Proxy History and independent stream observations use each row's own ID.
- **Live WebSockets:** `ProxyWebSocketLiveHandler` and `ToolWebSocketLiveHandler` share `LiveWebSocketRegistry` for run-bound message registrations. Creation notifications remember connections while stopped; selected, ready sources attach message handlers, Stop/source deselection detach them, and unload forgets session state without closing sockets. Old attachment generations cannot publish into a later run. Scope filtering does not bypass Burp's text continuation path; see [WebSocket text fidelity](Reference#websocket-text-fidelity).
- **Streaming live Proxy recovery:** [StreamingProxyRecovery](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/StreamingProxyRecovery.java) owns one lazy run-scoped observer. `StreamingPollPolicy` controls deadlines/cost pacing, `StreamingResponseRules` reads project streaming selection without changing it, and `SnapshotFingerprint` hashes prepared source content before capture metadata is added. This path does not enrich or suppress the independent callback document.
- **Config input limits:** `ConfigImportPolicy` centralizes bounded UTF-8 reads, JSON resource limits, and the shared custom-scope entry cap. Rejection does not apply partial state.
- **Logging:** [Logger.java](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/Logger.java) sends runtime events to the Log panel. Burp Output receives only extension initialization/unload messages and initialization failures. Exporter-index forwarders add config, log, and stats documents without creating logging loops.
- **Sinks and retries:** File and database exports share prepared documents where possible. The Log and Stats panels describe the user-facing result; the relevant sender and reporter classes show the current mechanics. Amazon database transports also own their AWS credential providers: transport shutdown and failed connection initialization close those providers and any credential-service clients they created. Authentication modes are unchanged.
- **Run-scoped snapshot workers:** [SnapshotFlushExecutor](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/concurrent/SnapshotFlushExecutor.java) owns startup, flush, and dual-sink pools for one export generation. Stop/unload retires old workers before a later Start installs usable replacements; late completions are fenced by run tokens.
- **Shared snapshot admission:** `SnapshotMemoryBudget` owns estimated reservations for startup/periodic snapshots, recovery replay, background Repeater preparation and stream preparation. Direct batches hold ownership through delivery; streams try admission without waiting and transfer accepted work to traffic delivery. Estimates can reconcile above the admission envelope, so the Stats value is not a hard heap ceiling. Repeater's UI walk captures inputs; document preparation runs off the EDT and remains cancellation/run-bound.
- **Endpoint parsing:** [SearchEndpoint](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/search/SearchEndpoint.java) is the single canonical parser/resolver for database Base URLs. Path/query/fragment/user-info rejection and trailing-slash normalization stay centralized here rather than rebuilt with ad hoc URL strings.
- **Shared diagnostics:** [DiagnosticText](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/DiagnosticText.java) centralizes credential redaction and UTF-8 byte limits for transport messages, response previews, configuration values, labels, and exception summaries. It does not shorten exported traffic fields.
- **HTTP body evidence:** `RequestResponseDocBuilder` unconditionally omits classified video response payloads before encoding; no UI, configuration, or runtime flag enables them. Required omission metadata survives optional field filtering without creating unrelated empty containers. [BodyContentEncodingSupport](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/BodyContentEncodingSupport.java) preserves included wire bytes and progressively removes up to eight encoding layers. Mapping changes live in `src/main/resources/search/mappings/` and cover Traffic, Sitemap, and Findings HTTP shapes together.
- **Managed temporary storage:** [ManagedDiskPaths](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/ManagedDiskPaths.java) owns the protected instance/project tree; [ManagedStorageQuota](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/ManagedStorageQuota.java) provides cross-process per-project quotas. New paths stay under that tree and reuse the ownership, symlink, permission, low-disk, and quota checks.
- **Transactional whole-file output:** [WholeFileSave](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/WholeFileSave.java) implements sibling-temporary writes and replacement semantics for configuration export. Whole-file writes reuse it instead of truncating the destination in place.
- **Repeater tab traversal:** [RepeaterSwingTabWalker](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/RepeaterSwingTabWalker.java) owns best-effort EDT traversal, logical-slot identity, cancellation, and request-selection/group-presentation restoration. `RepeaterTabsIndexReporter` schedules one normal startup pass and at most one retry for an unavailable root, recoverable planning/selection failure, or unobserved editor bindings. After a completed pass, only unobserved slots are retried; request-only bindings count as observed. Restoration failure prevents further selection work. Exportable slots exclude Burp tool tabs, Repeater group containers, editor sub-tabs, sidebar tabs, and controls.
- **UI-facing documentation:** Config, Log, Stats, and Reference are the places to update when a behavior that users see changes.

Dependency and plugin versions live in the Gradle version catalog, `gradle/libs.versions.toml`. Catalog entries and their lock/verification effects stay updated together rather than scattering ad hoc version strings through source or build logic.

## Adaptive batch size

[BatchSizeController](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/search/BatchSizeController.java) provides one shared document-count target for bulk work. Successful bulks let the target grow; failures and capacity pressure reduce it. Payload builders still apply their byte limits, so document count is only one part of request sizing.

Traffic, periodic reporters, snapshots, and retry drains use this feedback alongside their own pacing and byte-aware limits. Stats and Exporter-index snapshots expose the resulting state for troubleshooting.

## Export orchestration

**Start** schedules the selected reporters, snapshots, and live traffic paths after preflight. Snapshot preparation uses bounded chunks and shared pacing; live traffic uses a queue and one drain worker. File and database work for the same prepared batch can run together, while retry recovery is database-only.

Source completion is reported through `[SnapshotExport]` and `[StartupExport]` lines. The [Log Panel](Log-Panel#run-checklist) and [Stats Panel](Stats-Panel) describe how those results appear to users.

## Traffic export path

Native Proxy handlers and general HTTP handlers for other tools capture readable metadata, parameter provenance and owned raw-body inputs. `LiveTrafficPreparation` owns capacity before exporter body copies, including malformed-request fallback, and shares the existing admission budget with pending captures and prepared delivery. One bounded preparation worker completes Base64/text, serialization and queue/spill admission. A separate drain worker batches accepted entries for the standard Bulk API, not the Streaming Bulk API. Each bulk body is materialized before signing and sending; this is batch chunking, not HTTP chunked transfer. Source API reads, parameter collection and admitted raw copying still cost time on Burp's callback thread, but spill-file I/O and destination sends do not run there.

Each callback prepares its request representation once and shares it between URL-dependent scope checks and document construction. Disabled sources, exporter-destination traffic, and requests excluded by Burp scope can be rejected before body preparation. Custom scope retains the prepared URL's narrowed-query and malformed-request fallback behavior. Prepared request data is not reused across request and response callbacks: the response stage reads its initiating sent request afresh so later request changes remain visible. Parameter-integrity accounting runs with the actual preparation, not an additional scope-only copy.

Live HTTP uses its source's response-received callback and initiating sent request, not a History lookup. Native Proxy captures its listener directly; general HTTP IDs are never used to infer a native association. Run-scoped request admission prevents pre-Start/old-run or duplicate responses entering a later run. Notes remain read-only, with no marker cleanup or export redaction. Final memory admission shares the discard lock; spill checks the captured run under its own ownership fence without holding that lock during disk I/O. Request-only publication releases payload maps but retains small run receipts so a late response can still be captured, subject to the shared 100,000-entry receipt limit; Stop/unload clears them.

Receipt membership and reclaimable ordering are serialized by the orphan lifecycle lock. Capacity pressure removes only the oldest eligible receipt after two minutes and completed payload handling; active request preparation and in-flight orphan queue handling are protected. Both receipt indexes are bounded, with no full-cache scan or wait for a slot on admission. New capture is rejected before body preparation when nothing can be reclaimed. Stats distinguishes retained/peak/reclaimed/rejected receipts, and panel-only warnings aggregate pressure instead of logging each request. This count bound is separate from pending payloads and queue/spill budgets; see [Reference — lifecycle](Reference#delivery-lifecycle-and-validation).

Streaming recovery is separate from callback pairing and explicit startup History export. A payload-free request notification coalesces discovery on its worker. Metadata-only enumeration excludes the pre-Start baseline (up to 250,000 row-context keys containing History ID, received instant and listener port); at most 256 new candidates retain descriptors, not old response views. Fresh reads use `finalRequest()` and `originalResponse()`, classify the actual Content-Type header rather than Burp's inferred MIME, and retire proven ordinary or response-present out-of-scope rows. No-response candidates wait without publishing a provisional sent-request/response pair. Failure to initialize warns and leaves ordinary callback capture active.

Observation targets taper from 5 to 10/20/30 seconds at ages 30/120/180 seconds, with an absolute five-minute request-receipt deadline. Per-stream byte pacing uses the larger of that interval and observed wire bytes divided by 256 KiB/s, capped at five minutes. Due rows are ordered by their least recent attempted read to avoid repeatedly placing a growing large stream ahead of unread small exchanges. A completed API/read/build pass is also charged at ten times its measured duration to pace the single worker; this is an occupied-time target, not a CPU or hard call-duration limit. A costly public API call cannot be preempted. Large bodies, enumeration cost, and competing candidates can reduce coverage even below 256 tracked rows. Do not infer complete recovery from successful client delivery or zero sink failures.

Discovery has its own five-second target, extended by the same cost pacing; row metadata filtering still visits the full public History enumeration. Cheap due reads share an enumeration, while a pass that has already spent about 100 ms stops before starting another response read. That is a scheduling checkpoint, not a 100 ms timeout on the first API call. Acquiring/classifying an ordinary response can itself copy bytes, even though ordinary bodies are not built/hashed/exported by recovery. Stream snapshots contain full current selected content, so neither candidate count nor snapshot deduplication is a total memory/output-byte bound.

Logging has a separate volume contract: run-owned `StreamingRecoveryLog` coalesces candidate/admission/unchanged activity into 30-second DEBUG summaries and a final flush. Warning reasons have independent throttles; capacity recovery is a state transition rather than an inference from cumulative rejections. `SearchBodyTruncationLog` separately aggregates first/interval/final search-fitting notices without changing operation-deduplicated counters. Retire producers and drain owners before flushing/resetting these counters; fence late completions so they cannot reopen a closed log window. Stats Copy mirrors observer status, including admitted source-body byte totals and final unread rows; it does not add these counters to a structured exporter `stats_snapshot` object. See [Log](Log-Panel#live-proxy-capture).

Changed observations have one exact-row capture UUID and increasing revisions, with independent prepared-operation UUIDs. Queue admission advances the revision/fingerprint. Producer-owned `SearchDocumentRevision` keeps database ID/version separate from per-operation accounting and field-filtered `_source`. The shared codec writes the capture UUID as `_id` with strict `version_type: external`; ordinary operations retain their own `_id`. Preserve this metadata through spill, search fitting, retry, and every serialization path. Files append all successfully written snapshots, while each database capture retains only its latest successfully indexed revision. New rows/runs remain independent; no callback-to-History content match or cross-source suppression occurs.

Request-aware Bulk parsing acknowledges a streaming version conflict as a noop only for an owned versioned index operation, exact response cardinality, matching returned `_id`, HTTP `409`, and `version_conflict_engine_exception`. Preserve raw item-error information for top-level response-flag validation before normalizing the owned conflict. Noop positions must survive batch splitting/refitting and route attribution: they can resolve retry recovery, but do not add created/updated write or exported-byte credit. Do not infer version ownership from a source field or generalize this exception to ordinary conflicts. `StreamingReplacementIT` exercises newer-before-older, equal replay, latest replacement, and independent captures through both live and prepared senders.

For History-backed gRPC, status availability describes only the public response header view; do not infer RPC success or attach trailers from another unproven identity.

For unchanged-observation detection, capture deferred request and response inputs with fresh metadata, then compare both raw-body digests and every body-preparation input, including MIME hints and offset. Defer both sides' Base64 encoding, decompression and body-text preparation until that comparison changes. Reuse the acquired response body's length for pacing instead of obtaining its body twice. Reuse the normal body builder and retain the full-document fingerprint as the final deduplication authority. Do not cache complete payloads across polls, compare only byte lengths, ignore same-length edits, or advance an accepted signature/revision when queue admission fails. A final stopped observation still prepares the full representation even when the bytes are unchanged.

Stop submits one final worker pass within the existing shared 20-second shutdown budget. Its caller wait is the smaller of half the remaining time and the remaining time minus six seconds: five seconds reserved for delivery/cleanup and one for worker teardown. At six seconds or less, skip the final pass. Enforce the same monotonic final-read deadline at publication, rather than relying only on an interruptible caller wait. The pass bypasses normal pacing and the regular 100 ms work slice, but not exact-run admission, the five-minute capture deadline, force-abort, or closure. Normal UI Stop keeps its run token valid while accepted work drains; final observation must recognize that exact stopping token as well as the teardown path's exact last-invalidated token with no newer active run. Invalidating globally before accepted drains would break their ownership. Count final unread rows conservatively and fence non-cooperative late reads before publication/status updates. A final stopped snapshot is best-effort, not guaranteed. Run deadlines never terminate traffic. The user-facing behavior, fields, and resource/retention limitations are in [Reference](Reference#streaming-observations-and-coverage).

Traffic Spill provides disk-backed headroom during destination pressure. Proxy History and historic WebSocket data use snapshot paths; live Proxy WebSocket callbacks and other live tool events join the traffic queue. The current implementation is in [TrafficExportQueue](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/TrafficExportQueue.java), [ChunkedBulkSender](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/search/ChunkedBulkSender.java), and [SnapshotExportEngine](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/concurrent/SnapshotExportEngine.java).
