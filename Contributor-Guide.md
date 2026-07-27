How to build, test, and open pull requests for burp-exporter.

**Operators start at [Home](Home).** This page is for building, contributing, and implementation detail.

**Authoritative contributing requirements** (scope, etiquette, what belongs in issues and PRs) live in the repository [Contributing](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md) file. This page is the operational companion: Gradle commands, static analysis, local OpenSearch setup, integration tests, and CI differences.

Implementation detail (class names, log prefixes, batch controller API) lives here intentionally — it is expected to drift; verify against the repo when in doubt.

## Prerequisites

- **JDK 21** (Java 21 toolchain; CI uses Corretto 21)
- A clone of [AnomalousVectors/burp-exporter](https://github.com/AnomalousVectors/burp-exporter)
- Optional for full local integration tests: a reachable OpenSearch-compatible endpoint (see [Environment differences](#environment-differences-local-vs-ci))
- Library and API versions: [libs.versions.toml](https://github.com/AnomalousVectors/burp-exporter/blob/master/gradle/libs.versions.toml) in the repo (not mirrored here)

## Formatting and static analysis

From the repository root, these checks are good to run before you open or update a PR:

```shell
./gradlew compileJava compileTestJava
./gradlew spotlessCheck
./gradlew spotbugsMain spotbugsTest
```

On Windows, use `.\gradlew.bat` instead of `./gradlew`.

- `spotlessApply` can fix many Spotless formatting issues.
- Prefer `build/tmp/...` for test-created files instead of ad hoc OS temp directories (see [Contributing — Testing](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md#testing)).
- When adding exporter-managed file writes, align with the low-disk guard and managed temp root in [Stats Panel — Traffic and memory](Stats-Panel#traffic-and-memory-constraints); do not scatter spill or helper temp files across ad hoc directories.

## Full local build

```shell
./gradlew clean build -POPENSEARCH_USER=<user> -POPENSEARCH_PASSWORD=<password>
```

Pass credentials only when you intend to run OpenSearch integration tests against your own instance. Keep passwords out of the wiki, issues, and PR descriptions.

After a green build:

1. Load the built extension JAR into Burp Suite and confirm it starts without errors.
2. Validate UI changes visually when applicable.
3. Include reproduction steps for bug fixes where applicable ([Contributing — Testing](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md#testing)).

For a local OpenSearch test cluster, add `opensearch.url` to your hosts file (not `localhost`) and point it at your instance. Destination stack setup: [Anomalous Vectors OpenSearch wiki](https://github.com/AnomalousVectors/opensearch/wiki).

## Integration tests (OpenSearch)

Use `https://opensearch.url:9200` with test credentials locally (`skipped=0` expected when the cluster is reachable). Integration tests use the project's default index-base fixture (`tool-burp`); your Burp UI may show a different **Index Base Name**. Wiki curl and import examples use **`INDEX_BASE_NAME`** as the placeholder — see [Reference](Reference) intro.

### Export fidelity regression

- `FindingsIndexReporterIT` — informational export, `FALSE_POSITIVE` exclusion, periodic dedupe, detail fingerprint
- `SitemapIndexReporterIT` — periodic fingerprint dedupe
- `TrafficMisgateExportOpenSearchIT`
- `BodyContentEncodingOpenSearchIT` — gzip/brotli/zstd/deflate
- `ExporterIndexStatsReporterFinalPushIT` / unit final-push file-only path

### Certificate bulk (zero soft-skip)

`OpenSearchCertificateBulkIT` provisions `burp-exporter-client.pem` under `/certs` from the multi/opensearch stack `.env` (or `OPENSEARCH_CERT_PATH` / env). The client cert is signed by the current `root-ca.pem`; a `burp-exporter-client.ca-sha256` stamp avoids recreate when the CA is unchanged and a quick certificate `GET /` still returns 200. Missing PEMs fail the test (no JUnit assume/skip). When the cert is valid but auth returns 401, the helper enables local clientcert auth once (admin DN + securityadmin) so signing alone is not mistaken for a ready cluster.

## Environment differences (local vs CI)

| Environment | Typical command | OpenSearch integration tests |
| ----------- | --------------- | ---------------------------- |
| **GitHub Actions** | `./gradlew --no-daemon clean build` (no `-POPENSEARCH_*`) | Often **skipped** when no test cluster credentials/URL are available — `skipped > 0` on CI can be normal |
| **Local with credentials** | `clean build` plus `-POPENSEARCH_USER` / `-POPENSEARCH_PASSWORD` (and a resolvable test URL such as `opensearch.url` in your hosts file) | Expected to **run** when the cluster is reachable |
| **OS / timing** | Same Gradle tasks | A test can pass locally and fail on CI (or the reverse) due to timing or runner speed — compare against the workflow command when debugging |

A green CI build does not prove every OpenSearch IT passed. A full local credentialed build gives stronger coverage for database export paths but depends on your machine and cluster.

## Logger API conventions

Contributor quick reference (full Javadoc table in [Logger.java](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/Logger.java)):

| Method | Log tab | Burp console | Use for |
|--------|---------|--------------|---------|
| `logInfoPanelOnly` / `logWarnPanelOnly` / `logErrorPanelOnly` | yes | no | Operator milestones, recoverable sink issues, start/stop |
| `logInfoPanelAndBurp` | yes (panel text) | yes (burp text) | Extension load banner: clean Burp Output, prefixed Log tab |
| `logInfo` / `logWarn` / `logError` | yes | yes | Data loss and other messages that must use the same text in both consoles |
| `logDebug` | yes | no | Diagnostic detail (malformed doc fallback, OpenSearch push failure message) |
| `logTrace` | yes | no | High-volume or stop-cancelled paths (Repeater capture, `[OpenSearch] doPushDocument cancelled`) |
| `internalDebug` / `internalTrace` | no | no | LogPanel plumbing only; avoids feedback loops |

**Prefixes:** Export-related lines use a stable function-first shape: **`[Function] Source: message`**. Examples: `[StartupExport] Traffic: startup backlog complete`, `[SnapshotExport] Sitemap: snapshot complete`, `[PeriodicExport] Findings: no new issues; 1112 in-scope checked.`, `[LiveTraffic] Traffic: attribution summary`, `[OpenSearch] traffic: bulk completed`, `[TrafficSpill]`, `[TrafficExportQueue]`, `[BatchSize]`. Burp console stays quiet for DEBUG/TRACE; grep and support playbooks should key off the bracketed function name first.

**OpenSearch pushes:** Reporters emit one-line `logWarnPanelOnly` summaries. `OpenSearchClientWrapper` adds `[OpenSearch]`-prefixed `logDebug` for failure detail and `logTrace` when push was cancelled because export stopped (not WARN/ERROR). Do not use `logError` for routine per-document indexing failures.

**Traffic hot paths:** No per-request INFO/WARN. Scope-filtered WebSocket frames are silent (expected filter). Proxy History startup snapshots emit one aggregate `[SnapshotExport] ProxyHistory: backlog filters` line with `seen`, `exported`, and `skipped_scope` so operators can reconcile narrow export-scope runs without per-item noise. Unexpected null WebSocket document build logs `DEBUG` `[ToolWebSocketLive]`. Queue/spill data loss uses `logError`.

## Logging components

- **Logger** ([Logger.java](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/Logger.java)): SLF4J + Burp Logging + listener bus. Replay buffer for LogPanel after tab switch.
- **ExporterIndexConfigReporter**: Pushes one config_snapshot document when export is started (Start click). Fire-and-forget.
- **ExporterIndexLogForwarder**: Listener; enqueues each log event; worker thread pushes to the Exporter index. Fire-and-forget; no logging of push failures to avoid loops.
- **ExporterIndexStatsReporter**: Pushes stats_snapshot documents on the configured interval (default 30s) when export is running and the relevant sink is enabled. ENABLED = true.

## Adaptive batch size (implementation)

A single shared **batch-size controller** determines how many documents are sent per search database bulk request. It replaces fixed constants (e.g. 100) so that under high load we send larger batches when the cluster keeps up, and smaller batches when the cluster is under stress. All bulk export paths use this controller; payload byte cap is still enforced by callers (e.g. `BULK_MAX_BYTES` and `BulkPayloadEstimator`).

### Controller class and API

- **Class:** `BatchSizeController` in `utils.opensearch`. Single shared instance; thread-safe.
- **API:**
  — `int getCurrentBatchSize()` — used when building a bulk batch (reporters and drain thread).
  — `void recordSuccess(int docsSent)` — bulk fully succeeded; may increase size (with smoothing).
  — `void recordFailure(int attemptedDocs)` — bulk failed, 429, or timeout; decrease size.
  — Optional: `recordPartialSuccess(int successCount, int total)` — treated as failure for scaling (conservative).
- **Bounds:** Min and max batch size are fixed in code (e.g. 50-1000) as safeguards only. We do **not** expose configurable bounds; the effective range is determined only by **observations** (success/failure). No per-index state; one global batch size.

### Starting batch size

- **Fixed start:** Initial batch size is a constant (e.g. 100). No pre-measurement. Algorithm adjusts from there.

### Growth and decay

- **On full success:** Increase batch size (e.g. multiplicative or additive), capped at max. **Smoothing:** A running average of recent successful batch sizes is used before increasing, so one lucky large bulk doesn't drive size up too aggressively.
- **On failure:** Decrease (e.g. halve or subtract), floored at min. Partial success is treated as failure for scaling.

### Payload cap (bytes)

- The controller only decides **doc count**. Callers enforce **byte cap** (e.g. `BULK_MAX_BYTES`) using `BulkPayloadEstimator`: take up to `getCurrentBatchSize()` docs **and** stop when estimated payload exceeds the cap.

### Where it's used

- **Traffic drain:** [ChunkedBulkSender](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/opensearch/ChunkedBulkSender.java) (used by [TrafficExportQueue](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/TrafficExportQueue.java)) uses `getCurrentBatchSize()` and calls `recordSuccess` / `recordFailure` after each chunked bulk request.
- **Reporters:** SitemapIndexReporter, FindingsIndexReporter (incremental), ProxyWebSocketIndexReporter (live poll), ChunkedBulkSender / traffic drain, and IndexingRetryCoordinator drain call `getCurrentBatchSize()` and then `recordSuccess` / `recordFailure` after each bulk. **Snapshot startup paths** (Proxy History, Sitemap backlog, Findings backlog, Proxy WebSocket historic one-shot) use shared [`SnapshotBatchTuning`](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/SnapshotBatchTuning.java) for initial chunk targets, live-queue/GC backpressure, and success/failure target adjustment (in addition to [`SnapshotPacing`](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/concurrent/SnapshotPacing.java) per-item yields).
- **IndexingRetryCoordinator:** Drain loop uses `getCurrentBatchSize()` for batch size; after each bulk, reports success or failure to the controller.

### Tracking and display

- **StatsPanel:** Shows current batch size (e.g. "current batch size: 200"). Reads `getCurrentBatchSize()` on refresh.
- **Exporter index:** When batch size **changes**, an Exporter-index document (or stats payload) is emitted with e.g. `batch_size`, timestamp, so OpenSearch has a time series for tuning. Emit only on change (and optionally on a slow timer) to avoid flooding.
- **LogPanel:** Optionally log at DEBUG when batch size changes.

## Pull requests

Follow [Contributing — Pull Requests](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md#pull-requests) and [Good Reports and PRs](https://github.com/AnomalousVectors/burp-exporter/blob/master/.github/CONTRIBUTING.md#good-reports-and-prs). In short:

- Describe what changed and why; reference related issues or discussions.
- Call out user-facing impact, config or schema changes, and Burp-edition-specific behavior.
- Include screenshots for UI changes; use sanitized logs (no secrets).

Wiki or operator-facing behaviour changes should be reflected on the appropriate wiki page (Config, Log, Stats, or Reference).

## Export orchestration (implementation)

Operator outcomes: [Reference — Export efficiency](Reference#export-efficiency-stability-and-observability).

#### Startup export orchestration

On **Start**, the extension does not run a single global "export pipeline" scheduler. Instead, independent reporters and traffic paths begin in a defined sequence on a background worker after the UI acknowledges Start. There is **no cross-source startup budget** today: large snapshots may overlap in wall-clock time and contend for CPU, heap, file I/O, and OpenSearch ingest.

**Typical Start sequence** (after preflight and index/file creation):

| Phase | What starts | Notes |
| ----- | ----------- | ----- |
| Meta | Exporter config snapshot, exporter stats scheduler | When any sink is enabled |
| Settings | One-shot settings snapshot + 30 s scheduler | |
| Findings | 30 s periodic scheduler, then one-shot backlog snapshot | Snapshot uses `SnapshotExportEngine` |
| Sitemap | 30 s periodic scheduler, then one-shot backlog snapshot | Filter/dedupe inside parallel preparer |
| Proxy History | One-shot backlog snapshot on its own thread | Adaptive chunk target via `SnapshotBatchTuning` |
| Proxy WebSocket | Historic one-shot snapshot when proxy history tool is selected | History streamed through `SnapshotExportEngine`; completed chunks are handed to the async flusher without an extra defensive list copy, keeping 10k-100k-frame histories bounded by chunk size and in-flight flush caps |
| Live Proxy / WS | Live poll after historic seed (when Proxy tool selected) | Uses live traffic queue + single drain worker |
| Repeater Tabs | Async startup tab walk (scheduled from UI) | Queues into live traffic path; aggregate logged by `TrafficStartupBacklogSummary` |

**Shared controllers:**

- **Live / periodic / retry bulks** share `BatchSizeController` doc-count targets.
- **Startup snapshots** (Findings, Sitemap, Proxy WebSocket historic, Proxy History) share `SnapshotBatchTuning` for initial chunk target, live-queue/GC backpressure (`applyLiveBackpressure`), success/failure growth, and byte-aware target clamping.
- **Per-item yields** inside long snapshot preparers use `SnapshotPacing` (GC duty-cycle gate).

**Traffic startup completion** is coordinated separately: `TrafficStartupBacklogSummary` emits one `[StartupExport] Traffic: startup backlog complete` line after Repeater Tabs, Proxy WebSocket historic, and Proxy History each report done (file + OpenSearch failure totals).

**Stop behaviour:** `RuntimeConfig.isExportRunning()` is cleared first; snapshot build workers and the `SnapshotExportEngine` assembly loop exit cooperatively when the flag is false and the prepared queue drains; `ExportReporterLifecycle.stopAndClearPendingExportWork()` stops schedulers, the traffic drain worker, retry drain, and clears queues. User Stop interrupts the background retry drain and joins briefly (about 20 seconds max), then drains OpenSearch retry queues for a bounded budget (about 20 seconds) while connections remain open—including a second pass after the final exporter-stats push—then discards any remainder as Permanent Drops with a WARN and reports outstanding Failures. OpenSearch HTTP pool closure runs on a short-lived daemon (`releaseRunResourcesAsync`).

#### Cross-sink ordering contracts (design)

These are the ordering guarantees you can rely on. Multi-worker drain, startup budgeting, or pool reuse must preserve these semantics.

| Path | Ordering guarantee | Cross-sink behaviour |
| ---- | ------------------ | -------------------- |
| **Live traffic drain** | Single worker; FIFO within the in-memory queue; spill refill preserves prepared entries | Dual-sink: file chunk emission and search database bulk for the **same accepted batch** run in parallel inside one flush; both must succeed for `BatchSizeController` success scaling |
| **Snapshot export** | Build workers stripe items by index; assembly thread chunks in dequeue order | Each chunk flush may run file + OpenSearch in parallel (`dualSinkExecutor`); chunks may have up to two in-flight flushes on `flushExecutor` |
| **OpenSearch retry drain** | Per-index FIFO retry queues; prepared NDJSON reused | File export is **not** replayed from retry (OpenSearch-only recovery path) |
| **Periodic Findings/Sitemap** | In-run dedupe via `PeriodicExportSeenKeys`; full list walk each poll | Same prepare-once + dual-sink rules as other bulks when new rows export |
| **Stop / cancellation** | `OpenSearchPushCancellation` suppresses TRACE only for benign connector teardown causes; real HTTP/transport failures during Stop drain keep their causes in the Log | Pending live queue + spill cleared on Stop; in-flight retry bulk joined then retry queues drained (bounded budget ~20s; second pass after final stats) then discarded as Permanent Drops; outstanding Failures WARNed; repeater run state discarded |

**Explicit non-guarantees:**

- No global ordering between unrelated indexes (e.g. a Findings doc vs a Sitemap doc) beyond wall-clock interleaving.
- No guarantee that file lines appear before matching OpenSearch documents for the same live event when both sinks are enabled (only that they originate from the same prepared batch).
- Startup snapshots for different sources may complete in either order depending on project size and host load.

**Before any multi-worker live drain or global executor reuse:** re-read this table and add tests that fail if FIFO, dedupe, spill-refill, or Stop-cancellation contracts regress.

#### Stability signals validated in soak testing

Recent dual-sink soak runs on large Burp projects validated file and OpenSearch exported counts align, no queue drops under normal load, and startup traffic totals reconcile with per-source summaries. Under pressure, expect throttled overflow summaries ([Log Panel](Log-Panel#pressure-and-overflow-lines)) rather than per-document warnings.

Key takeaways:

- Use `[SnapshotExport]` and `[StartupExport]` completion lines when validating a run ([Log Panel — Run checklist](Log-Panel#run-checklist-startup-and-snapshot-lines)).
- Use Misc Stats OpenSearch subgroups before assuming a memory leak ([Stats Panel](Stats-Panel)).

## Traffic export path (offload and batching)

This section describes how live traffic, Proxy History, and best-effort Repeater Tabs get from Burp to OpenSearch without blocking the UI or HTTP thread. It summarizes the behaviour users can rely on; for implementation details see the code and Javadocs.

### Phase 1: Offload HTTP thread

- **Traffic (Proxy, Repeater, etc.):** When an in-scope response is received, the handler builds one document on Burp's HTTP thread and **offers** it to a bounded in-memory queue. No HTTP call to OpenSearch runs on that thread. A single daemon worker thread (`burp-exporter-traffic-export`) drains the queue and sends via the compatible `_bulk` API using **chunked** request body: NDJSON is written incrementally (one doc at a time) so no full batch list or full `BulkRequest` is held in memory ([ChunkedBulkSender](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/opensearch/ChunkedBulkSender.java)).
- **Proxy History:** The one-time snapshot on Start was already running on a background thread; it still does. No change to where that work runs.
- **Repeater Tabs:** Currently-open Repeater tabs are cached from Montoya editor/context hooks and then offered to the same bounded traffic queue. On Start, the exporter also performs two unsupported delayed Swing tab walks that try to select Burp's `Repeater` tool tab and recursively visit nested tab panes, then restore the original selection state. This is still a best-effort implementation that depends on Burp's current Swing layout, but repeated observation of the same Repeater tab is de-duplicated per run before export.
- **Proxy WebSocket (three paths):**
  — **Proxy History** (`proxy_history`): one-shot `api.proxy().history()` on Start via `SnapshotExportEngine` + `pushPreparedBulk`; 5 MB chunk caps; no recurring poll. Proxy WebSocket historic one-shot uses `api.proxy().webSocketHistory()` via the same engine pattern.
  — **Proxy** (`proxy`): recurring 10 s diff poll of `webSocketHistory()` using a per-run cursor (`liveHistoryCursor` / tail key); only frames after the cursor are offered to `TrafficExportQueue` (spill parity with HTTP). Poll stops on export stop or when Proxy is deselected (`refreshLivePollScheduleForCurrentState` from runtime config updates).
  — **Other tools** (Repeater, Intruder, Scanner, Extensions, etc.): `ToolWebSocketLiveHandler` on `api.websockets()`; documents enqueue to `TrafficExportQueue`; `websocket.id` / `websocket.message_id` are null (Montoya live types lack Burp history ids). PROXY toolSource is skipped (proxy covered by poll).
- **Integrity:** Live HTTP and live non-proxy WebSocket frames use the traffic queue (byte/headroom-aware mem capacity; spill-first). When Traffic Spill is Full, new live traffic is rejected (preserve earliest) instead of drop-oldest-on-spill-reject. Proxy History HTTP/WS snapshots and proxy WS historic one-shot use direct bulk. Time-based flush and bulk size caps do **not** drop or alter documents.

### Phase 2: Time-based flush, size cap, ramp-up

- **Time-based flush:** The traffic worker does not wait indefinitely for a 'full' batch. After a short max wait (e.g. 100 ms), the current batch is sent even if it is under the doc/size limits, so documents reach OpenSearch within a few seconds instead of waiting for more traffic.
- **5MB cap per bulk request:** Each Bulk API request is limited to about 5 MB (transport only; JSON payload size). The worker stops adding documents to the current batch when the estimated size would exceed that cap. If the next doc would exceed the cap and the batch is non-empty, that doc is re-queued and the batch is sent first.
- **Ramp-up on Start:** When export is started, the traffic worker waits a few seconds (e.g. 2–3 s) before draining, and the Proxy History snapshot is **scheduled** to run after the same kind of delay. That avoids hammering the UI and OpenSearch at the exact moment the user clicks Start.

### Phase 3: Snapshot export efficiency

- **Engine:** [SnapshotExportEngine](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/concurrent/SnapshotExportEngine.java) runs parallel `build + prepare` on worker threads; the assembly thread chunks prepared documents and overlaps up to two in-flight bulk flushes via [SnapshotFlushExecutor](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/concurrent/SnapshotFlushExecutor.java).
- **Dual-sink:** [OpenSearchClientWrapper.pushPreparedBulk](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/opensearch/OpenSearchClientWrapper.java) runs file chunk write and search database bulk HTTP in parallel when both sinks are active; [FileExportService.emitPreparedChunk](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/FileExportService.java) batches bulk-ndjson appends per chunk.
- **Prepare-once:** [ExportDocumentIdentity.prepare](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/export/ExportDocumentIdentity.java) filters fields, stamps `meta`, estimates bulk bytes from the actual prepared NDJSON length, and pre-serializes the bulk action/document pair (`bulkNdjsonBytes`). OpenSearch assigns document `_id`.
- **OpenSearch flush:** [PreparedBulkSender](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/opensearch/PreparedBulkSender.java) concatenates pre-serialized bytes and POSTs raw NDJSON (no Java-client `BulkRequest` rebuild on the flush path). Retry drain stores prepared documents and reuses the same fast path.
- **Live traffic:** Documents are prepared when offered to the queue; the drain worker streams prepared NDJSON to OpenSearch. Dual-sink runs batch file writes per bulk flush (not per-document file I/O). Spill overflow preserves prepared entries across disk round-trips.
- **Reporters on SnapshotExportEngine:** Proxy History, Sitemap initial backlog, Findings backlog, Proxy WebSocket historic one-shot. Incremental Sitemap/Findings polls batch `PreparedExportDocument` lists directly.
- **Metrics:** All snapshot reporters (`proxy_history`, `sitemap`, `findings`, `proxy_websocket`) record structured last-run stats via `ExportStats.recordSnapshotLastRun` (surfaced in Stats Panel and exporter `stats_snapshot` under `proxy_history_last_run` and `snapshot_last_runs`). Completion lines still use [SnapshotSummary](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/sinks/SnapshotSummary.java).

### Summary


| Aspect        | Behaviour                                                                                       |
| ------------- | ----------------------------------------------------------------------------------------------- |
| HTTP thread   | Build doc only; offer to queue; no push on HTTP thread                                          |
| Queue         | Byte/headroom-aware mem capacity; spill-first to disk; when spill is Full, reject new live traffic (preserve earliest) |
| Worker        | Single thread; chunked bulk (NDJSON written incrementally); batches by count, time, and 5MB cap |
| Proxy History | One-time HTTP + WS snapshots on Start; scheduled with delay (e.g. 2 s)                        |
| Proxy WS live | 10 s diff poll when Proxy selected; stops when export stops or Proxy deselected               |
| Other WS live | `ToolWebSocketLiveHandler` — traffic queue; null Burp WS ids                                    |
| Data loss     | Queue/spill path only (Full spill rejects new live traffic; Permanent Drops on Stop undrained retries) |


---
