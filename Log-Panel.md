The **Log** tab shows extension log lines for the current session — status and errors during a run.

The Burp **Extensions → Output** console stays quiet for routine export work; detailed lines go here. During an export run, selected log levels can also be forwarded through **Exporter** to **Files** and/or **Database**.

![Log tab overview](images/log-panel.png)

## Log panel UI

Scrollable log with **level** filter (includes **TRACE**), **search**, and toolbar controls for **Copy**, **Pause autoscroll**, and **Clear**. The context menu can copy the selection, current line, or all retained entries. There is no log-save command; **Copy all** preserves the panel contents outside the session. Pause autoscroll and incremental rendering keep the tab responsive under load.

The visible model retains at most **5,000 entries**. Replay and live listener delivery preserve committed order under concurrent producers; re-entrant listener logs join that stream. Delivery is time-sliced onto Swing's event thread so sustained logging does not monopolize the UI. **Clear** fences already queued UI delivery so pre-clear lines cannot reappear; it does not erase independently exported log events from Files or the database Exporter index. The Log panel and Exporter output are separate destinations with separate purposes.

Consecutive identical events are compacted with a repeat count rather than displayed repeatedly. A multiline event is compared and retained as a whole: different details do not merge merely because the first line matches, and trimming removes whole events rather than leaving orphan continuation lines. Long exception and configuration-value diagnostics use bounded, redacted previews; this does not shorten captured traffic fields.

## Where logs go

| Destination | What goes there |
| ----------- | --------------- |
| **Burp console** | Extension initialization/unload messages and initialization failures only |
| **Log panel** (this tab) | Extension package log lines (DEBUG+ by default) |
| **Exporter output** (Files and/or Database) | Config snapshot on **Start**, log events, and stats snapshots according to the selected **Exporter** sub-options during the run; written to the enabled Files and/or Database destinations |

## What to expect

- Ordinary live HTTP export uses shared traffic delivery summaries rather than routine per-request or skip-reason lines. Streaming recovery coalesces routine DEBUG activity into interval summaries, including under concurrent streaming load.
- Indexing failures at **ERROR**.
- Search-destination HTTP diagnostics appear at **DEBUG** for connection tests, index setup, and transport troubleshooting. Authorization and other known credential material is redacted. Response bodies are diagnostic previews (up to **4 KiB**), and the complete assembled response diagnostic is capped at **8 KiB**; complete arbitrary response bodies and Java stack traces are not emitted by these paths.
- The final **Test Connection result** is one log entry on one line. Config's multiline status and the separate readable request/response diagnostic blocks remain multiline.
- Empty abandoned temporary-directory/zero-byte cleanup is DEBUG housekeeping. INFO reports discarded artifact contents; actual cleanup failures remain WARN. Empty-tree cleanup alone does not mean traffic evidence was lost.
- During large snapshots, [EdtMonitor](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/concurrent/EdtMonitor.java) may log EDT stack traces here if the tick budget is missed (panel-only; not indexed to OpenSearch).
- After `[Export] Stopped.` or force-stop, run-scoped Log-panel output stays silent until the next **Start**; late transport completions cannot resume the finished run's accounting.
- **Stop** and a later **Start** preserve the visible session log. **Clear** empties the panel; Stop/Start alone retain the session log. Extension unload/reload or Burp restart creates a fresh extension session and does not restore the previous panel contents.

## Run health

Log and [Stats Panel](Stats-Panel) together show whether a run is caught up:

| Signal | Where | Meaning |
| ------ | ----- | ------- |
| Backlog complete | `[StartupExport]` / `[SnapshotExport]` completion lines | Capture/enqueue finished for that source — not proof every document reached the database |
| Push failures | Stats **Failures** vs **Recovered Failures** | **Failures** counts failed database pushes and does not decrease on later success; **Recovered Failures** tracks retry-drain successes |
| Retry activity | Minimum level **DEBUG** | **DEBUG** per retry drain push; **INFO** when a retry fails or recovers |

**Remote / non-local Database destinations:** **WARN** and **ERROR** provide the clearest view of capacity pressure, soft outage, and shared cooldown. Runtime interpretation: [Config - Monitoring remote database exports](Config-Panel#monitoring-remote-database-exports). Line catalog: [Amazon OpenSearch signals](#amazon-opensearch-signals).


## Files integrity and Stop lines

A Files run logs whether each selected output was created or opened for append, including its baseline size. The normalized export directory is locked for the run so another exporter process cannot write there concurrently. Transient append failures can be retried only after a partial append is rolled back; File Counts / Copy expose Retry Attempts.

Graceful **Stop** reports these phases: closing new live request intake, draining accepted traffic, clearing remaining queued traffic and run-scoped spill/request
state, draining retries when applicable, pushing final exporter stats, validating file
artifacts, and closing destination connections. Final Files validation checks file identity and
expected `baseline + appended` size. Deletion, replacement, truncation, or unexpected growth logs
an error and leaves that artifact **Integrity: Failed**; healthy artifacts finish **Integrity: OK**.

Stop logs `file_counts` and `misc_stats` session summaries but does not call database `_refresh` or `_count`. A second Stop force-aborts remaining retry, final-stats, file-validation, and connection-close waits.

## Run checklist

On **Start**, major export paths log completion totals for a run checklist:

| When | Log shape (examples) | Meaning |
| ---- | -------------------- | ----------------- |
| Traffic startup backlog finishes | `[StartupExport] Traffic: startup backlog complete` | Aggregate startup traffic docs across Repeater Tabs, Proxy WebSocket history, and Proxy History, with per-source counts and file/OpenSearch failure totals |
| Adaptive startup slice completes | `[StartupExport] <source>: slice lane=... range=... count=... bytes=... elapsedMs=... nextTarget=... reason=...` | Findings, Sitemap, Proxy History, and Proxy WebSocket each start at **50** items, target about **15 s** per completed slice, and adapt independently within **1-250** items from per-lane prepared-byte and throughput history before yielding to the next lane |
| Per traffic source completes | `[StartupExport] Repeater Tabs:` / `[SnapshotExport] Proxy WebSocket:` / `Proxy History:` | Per-source captured, file-written, and OpenSearch-exported counts |
| Findings / Sitemap / Proxy WS historic snapshots | `[SnapshotExport] Findings:` / `Sitemap:` / `Proxy WebSocket: snapshot complete` | Snapshot captured vs written vs exported; zero failures on a clean run |
| Sitemap scope/dedupe | `[SnapshotExport] Sitemap: backlog filters:` | How many site-map rows were seen, exported, skipped for scope, or skipped as duplicates within the run |

Findings startup summaries also reconcile **seen vs exported** issue counts, including severity-filter skips.

**Key takeaways:** `[SnapshotExport]` and `[StartupExport]` completion lines provide the authoritative per-source totals. A Repeater Tabs `capture complete` line may temporarily show a nonzero `delivery_pending` count; the aggregate Traffic completion line refreshes its delivery counters and reconciles Repeater Tabs + Proxy WebSocket + Proxy History.

## Periodic and live traffic lines

- **Findings** and **Sitemap** re-poll Burp's full in-memory lists on a 30 s interval while export runs.
- Quiet cycles log `[PeriodicExport] Findings:` or `[PeriodicExport] Sitemap:` with how many in-scope rows were checked and whether anything new was exported.
- When export **stops**, a sparse `[LiveTraffic] Traffic: attribution summary` line may list live traffic by Burp tool source, with OpenSearch and file sinks reported separately (for example `openSearch={Scanner=256}; file={Scanner=256}`).
- **Repeater Tabs startup** is a one-time snapshot, not live Repeater stream traffic — it does not appear in `[LiveTraffic]` on Stop (Scanner and other live tools do).

## Live Proxy capture

Ordinary live Proxy uses native Proxy callbacks with no callback-side History lookup; other live HTTP tools use general HTTP callbacks. Streaming recovery separately reads new retained History rows on a cost-paced background worker. Notes stay strictly read-only in all paths.

Traffic's Proxy Counts, shared queue/spill/retry state, delivery failures, and Stop summaries show export progress. Callback observations omit History IDs; explicit **Proxy History** snapshots and independent History-backed stream observations retain their own real row IDs.

`[StreamingRecovery]` lines report observation coverage separately from destination delivery:

- **WARN** identifies tracking capacity, unreadable/unsupported streaming URL rules, unavailable stored responses, initialization/read failures, or a final observation that could not finish within Stop's budget. These warnings do not remove already delivered data; an initialization failure leaves ordinary live HTTP capture running without recovery.
- A **Stop summary** reports `tracking`, `snapshots`, `cutoff`, `capacity_checks`, `removed`, `failures`, `snapshot_wire_bytes`, and `final_unread`. Snapshot counts mean queue admission, not successful indexing or distinct requests. Capacity checks can count the same rejected row repeatedly. Wire bytes sum observed source-body lengths across admitted revisions, not serialized output size.
- A **DEBUG Activity** summary is emitted at most once per 30-second activity window, plus a final flush at Stop. It combines `candidates`, snapshot `attempts`, `admitted`, `unchanged`, `memory_deferred`, and `per_item_events_suppressed`. `memory_deferred` counts preparation attempts postponed while shared snapshot memory admission was busy; it is not a unique-stream count or a destination failure. A deferred stream remains eligible for a later attempt within its original five-minute window. These are interval counts, not cumulative totals or unique-request counts. Candidate/revision details are not logged individually, and quiet empty windows emit no activity line.
- **Final refresh incomplete** warns when Stop could not successfully refresh all tracked rows. `unread` can be a count or `not_attempted`. The last successfully delivered database observation and written file snapshots remain available, but response tails may be absent. A separate **Final observation exceeded its Stop allowance** warning means the refresh used its share of the shutdown budget; remaining time is reserved for delivery and cleanup. **Final observation failed** identifies a worker failure instead of an allowance timeout. See [Reference — polling and resource behavior](Reference#polling-and-resource-behavior) for the bounded final-read policy.

Initialization, History-read, observation, and capacity warnings each have their **own 30-second throttle**, so one reason does not hide another. `repeated_events` reports suppressed repetitions; Stop flushes outstanding repeated-reason counts. Capacity warnings describe pressure observed during discovery, and an INFO **Tracking capacity pressure cleared** line reports the transition back to a discovery pass without rejection. Cumulative `capacity_checks` remains available after recovery. Streaming-setting warnings are emitted when settings are read at Start; final Stop-budget/coverage warnings are separate from these throttles.

For a quieter visible Log panel, use the INFO/WARN/ERROR level filters. Filtering the panel does not disable streaming capture or prevent DEBUG summaries from being generated. If **Exporter → DEBUG** export is selected, eligible activity summaries can also add exporter documents; leaving that selection off avoids that destination copy. Streaming summaries contain counters, not bodies or chunks. The panel's 5,000-entry retention limit bounds visible history, separately from the event-production throttles.

Changed snapshots replace the same database document for that capture and append new Files snapshots. Streaming diagnostic log entries, snapshot admissions, successful writes, and stored-record counts describe different things; none alone is a count of unique browser requests. A normal replacement does not add a per-revision log line. Existing activity aggregation and warning throttles still apply under high-volume streaming.

Five-minute cutoff is an observation limit, not a declaration of response completion. Review [Stats — Streaming Recovery](Stats-Panel#streaming-recovery) and [Reference — coverage](Reference#streaming-observations-and-coverage) when assessing whether response evidence is complete.

See [Reference — source contract](Reference#live-proxy-capture-and-history-ids).

## Live WebSocket capture

Live Proxy and selected other-tool WebSocket capture resume on still-open observed connections after **Start**. **Stop** and source deselection detach message handlers without closing the connections; messages exchanged while stopped are not replayed. See [Config — WebSocket export paths](Config-Panel#websocket-export-paths).

- `[WebSocketCapture] Message-handler attachment failed` is a panel **WARN**: that connection's live capture may be incomplete.
- `[WebSocketCapture] Message-handler detachment failed` is a panel **WARN**: export observation is disabled, but Burp may continue invoking the forwarding handler until the connection closes. The [known text-encoding limitation](Reference#websocket-text-fidelity) can therefore remain relevant even while export is stopped.
- `[WebSocketCapture] Frame observation failed safely` is an **ERROR**: a frame could not be prepared or observed for export. Forwarding continues through Burp's existing continuation path; this does not correct the known text-encoding limitation. Check destination counts rather than assuming a complete capture.

## Pressure and overflow lines

- `[Traffic] Live request receipt pressure` is a **WARN** for the shared live HTTP pairing limit. It reports cumulative `retained/limit`, `peak`, `reclaimed`, and `rejected` values: the first pressure event immediately, subsequent changes at most once per 30 seconds, and any remaining update at Stop. It is panel-only, not a separate Exporter-index event. Reclaimed receipts no longer admit late responses; rejected requests were not admitted to callback capture. Neither counter is a destination write-failure count. Burp traffic continues without waiting for receipt capacity. See [Stats — Live HTTP Capture](Stats-Panel#live-http-capture).
- Request-only export preparation/queue failures produce an aggregate orphan-flush error rather than silently stopping future checks. The message identifies failed handling attempts, not proven lost responses or successful destination delivery; a later response can still be captured while its run receipt remains eligible.
- `[LiveTrafficPreparation]` uses aggregate **WARN** notices for `capture_capacity` or `preparation_capacity`, and **ERROR** notices for unexpected `capture_failed` or `preparation_failed` events. Unexpected failures identify the snapshot, body-representation or delivery-admission stage and exception type without including traffic or exception-message contents. Capacity and unexpected failures have separate throttles: the first event is immediate, then changed totals are summarized at most about every 30 seconds. A new run gets fresh first-event notices. Affected captures are not exported; forwarding continues without waiting for capacity.

- When spill, queue-drop, or retry-capacity pressure occurs, `[TrafficExportQueue]` and `[OpenSearchRetry]` emit throttled **Overflow summary** lines (first event immediately, then cumulative reason keys and queue/spill context about every 30 seconds) instead of one line per document. Under deliberate pressure or outage, expect those summaries — not thousands of per-document warnings.
- When **Traffic Spill** is **Full**, Log warns that **new live traffic is rejected** so the earliest backlog is preserved (not drop-oldest-on-spill-reject).
- Storage/serialization failures are distinct from full/low-disk rejection. `[TrafficSpill]` aggregates repeated write or serialization failures at **ERROR**, with a safe exception type. Traffic drop reasons distinguish `spill_failure_reject_new` and `spill_failure_reject_requeue` from capacity rejection. **Traffic Spill → Drop Reasons** shows rejected new documents / rejected requeues / expired pruning; the first two include storage failures. When losses occurred, Stop's `misc_stats` JSON includes a `traffic_drop_reasons` map with all reason totals, including capture/preparation failures, even when individual repeated events were throttled.
- `[TrafficSpill]` summaries with `parse_failed` or `read_delete_failed` identify queued records that could not be recovered. Each skipped record increments **Traffic Spill → Dropped**, with `spill_parse_failed` or `spill_read_failed` in Stop's reason map; following valid records can continue draining. These errors share the bounded spill-error log throttle. They are separate from file-append or database-indexing failures, so check spill drops even when destination failure totals are zero.
- A chunk flush exception logs `[SnapshotExport] Chunk flush failed for <index>` and counts the chunk as failed instead of aborting the whole snapshot run. A flush-slot watchdog warns after ~**120 s**, but does not abandon a live request: the snapshot waits for the transport timeout/retry outcome so one layer owns indexing and retry accounting. **Stop** still cancels active run work.
- Historic startup lanes yield only after a completed `SnapshotExportEngine` slice. The ~15 s target adjusts the next item allowance; it never cancels an in-flight database request to enforce a deadline.

## Amazon OpenSearch signals

When the database destination is **Amazon OpenSearch**, these Log-panel lines are worth knowing during long runs:

| Signal | Meaning |
| ------ | ------- |
| `Waiting N ms for shared bulk rate-limit cooldown...` (**INFO**, waits ≥ 1 s) | Shared capacity cooldown — intentional pacing, not a hung worker. Escalates **5s → 15s → 30s → 60s** under repeated pressure (honors `Retry-After` up to 60s). |
| `Soft outage: entering from bulk pressure` / `Soft outage: capacity probe failed` | Soft capacity outage started; export stays enabled while pacing and draining retries. |
| `Soft outage cleared: destination reachable` | Soft outage ended after successful reachability / meaningful payload or retry-drain progress (not exporter log/stats singles alone). |
| `Authorization recovery paused after repeated 401/403 responses` | Database sends and snapshot production pause without stopping the run. Retry documents remain queued while automatic probes use increasing backoff. |
| `Authorization recovery probe starting` / `Authorization recovery restored` | A background authorization check is running, or access has returned. Recovery revalidates selected indexes and may replay reproducible snapshots when the cluster identity changed or indexes were recreated. |
| `Bulk capacity pressure:` / `Bulk item capacity pressure:` | HTTP `429`/`502`/`503`/`504`, transport timeout-style failures, or per-item `circuit_breaking` / throttled on HTTP `200`. |
| `Snapshot flush slot wait: ... waitedMs=...` (**INFO**, waits ≥ 1 s) | Snapshot senders blocked because in-flight flush slots are busy — usual cause of a multi-tens-of-seconds throughput chart gap. |
| `Snapshot flush slot watchdog: ... action=await_transport_outcome` (**WARN**, ~120 s) | A live request is unusually slow. The snapshot keeps waiting for the transport-owned timeout/retry result instead of cancelling independently and risking duplicate outcome accounting. |
| `[StartupExport] ... slice lane=... elapsedMs=... nextTarget=... reason=...` (**DEBUG**) | One completed adaptive startup slice. `grow`, `shrink`, `shrink_fast`, `hold`, `hold_no_bytes`, and clamp reasons explain the next per-lane item allowance. `shrink_fast` means a completed, byte-producing slice exceeded the wall-time target by at least 3x, so the next allowance moved directly to the predicted lower target. |
| `Bulk HTTP response received: ... elapsedMs=...` (**INFO** when ≥ 5 s) | Slow Amazon bulk that held a flush slot; correlate with requestId and chart gaps. |
| `Amazon bulk pressure applied: ...` | Adaptive byte budget / in-flight flush serialization after rate-limit pressure (Amazon starts near **1 MiB**, floor **512 KiB**, grows toward **5 MiB**). |
| `Amazon capacity symptom (client-observed): ...` | Throttled WARN after capacity HTTP status or transport failure (CloudWatch verify hint). |
| `Bulk HTTP transport failure ... timeoutClass=... requestId=... elapsedMs=...` (**WARN**) | Wire failure: connect, connection-request/lease, or response, plus cause chain. |
| recovery lines with `evidence=bulk_item_success` | Retry-drain recovery proof for previously failed items. |

A long gap on the Stats throughput chart during remote Database export is usually **flush-slot waits** or a shared cooldown — not a quiet retry poll, and not an automatic export stop. Shared AIMD applies across OpenSearch / Amazon OpenSearch / Elasticsearch. Mild capacity may log `scope=index`; hard `429`/`502`/`503`/`504` remains `scope=cluster`. Soft-outage drain keeps a normal cadence while the retry queue is non-empty. Exporter log/stats success alone does **not** clear Soft Outage / shared AIMD. Stop-path cooldown waits are capped at **2 s**; graceful Stop aims for ~**20 s** wall-clock, with undrained retries reported as **Permanent Drops**. Classic Amazon bulks are bounded: **15 s** connect, **30 s** connection-request (pool lease), **2 min** response. Misc Stats gauges: [Stats - Database Capacity](Stats-Panel#database-capacity).

## Indexing failures

**ERROR** lines and `[PERMANENT]` drops mean OpenSearch rejected or dropped documents. Cross-panel validation and OpenSearch queries: [Reference — Data Integrity](Reference#data-integrity).

- Immense term / `ignore_above` — `immense_term_rejected`
- Nested document limit — `nested_document_limit_exceeded`
- Permanent drops — grep `[PERMANENT]`; `permanent_drops`
- Maximum-fit rejection - `Permanently rejected search document that cannot fit the absolute bulk ceiling`. One **ERROR** is emitted per affected search document with index/index key, stable operation ID, full request URL (including query string), original bytes, smallest fitted bytes, the **5 MiB** absolute ceiling, and reason `max_fit_exceeded`. The Files copy remains unchanged.
- Search-prefix fitting - `Prefix-truncated N document(s); latest live budget=... bytes` is an aggregate **INFO** notice: the first newly fitted work is reported immediately, later counts are coalesced over 30-second windows when fitting continues, and outstanding counts flush during lifecycle cleanup. It is not one line per document. **Body Truncations** retains operation-deduplicated totals; the notice does not shorten Files or describe the separate unconditional video-body omission policy.
- Bulk response consistency - `Bulk response outcome mismatch` is a **WARN** emitted when a successful Bulk API response's top-level `errors` flag disagrees with its parsed item outcomes. The line includes the local `requestId`, index, reported flag, parsed failure count, and response item count for correlation with nearby HTTP diagnostics; it does not include the response body or credentials. Item-level outcomes remain the basis for export accounting.
- Bulk response item-count mismatch - `bulk_response_item_count_mismatch` means the response contained more item results than the exporter sent, so request-order identity is unsafe. Every attempted operation is treated as retryable rather than trusting surplus successes or permanent rejections; retries keep the original operation IDs. See [Reference — document identity](Reference#document-identity-dedupe-and-re-import).

Symptom routing: [Reference — Troubleshooting](Reference#troubleshooting).

DEBUG `[ParameterIntegrity]` lines usually mean raw evidence was preserved. **Hover** Stats **Parameter Integrity** rows. Log lines with `Wiki: Reference#…`: [Parameter integrity messages](Reference#parameter-integrity-messages).

### Ingestion error catalog

OpenSearch does not, on its own, generate errors users commonly hit during normal use. Parsing/storage limits (Lucene immense term, nested document limit, Jackson string limit) surface in the **Log panel** at ingestion time, or in **Dashboards/Kibana** at view time — search by the visible message.

**OpenSearch Dashboards / Kibana:** Discover can fail on very large nested bodies (especially **findings** with many evidence pairs). Not an export failure — writes and `_doc` fetches still work. See [Dashboards — Known limits](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch-Dashboards).

## Export retries and outage

All index pushes go through [IndexingRetryCoordinator](https://github.com/AnomalousVectors/burp-exporter/blob/master/src/main/java/ai/anomalousvectors/tools/burp/utils/search/IndexingRetryCoordinator.java).

- **Live traffic:** A background worker sends bounded bulks; retryable failed items enter the shared per-index retry queues. Destination sends do not run on Burp's HTTP callback thread.
- **Single-document reporters (settings, exporter):** One initial attempt; retryable failures enter the per-index queue, subject to run and shutdown ownership.
- **Snapshot bulks (findings, sitemap, historical traffic):** Up to three initial attempts with backoff; partial failures queue retryable failed items only. Outage or active capacity cooldown can hand work to the retry queue earlier rather than stacking immediate attempts.
- **Retry fidelity and size classification:** The centrally byte-bounded retry queue keeps the original `PreparedExportDocument`. Each send derives a search-only fitted copy, preserving the original for later recovery attempts and the Files sink. If the live budget shrinks while a bulk waits in the offered-load governor, the sender re-fits and re-splits the derived search copies before HTTP instead of reporting a transport failure. A document that misses only the current adaptive budget remains transient; one that still cannot fit the absolute **5 MiB** ceiling is a deterministic `max_fit_exceeded` Permanent Drop and is not re-queued forever.
- **Streaming revision acknowledgments:** Equal or older recovery revisions can receive an item-level `409` version conflict because that capture's revision or a newer one is already stored. The exporter recognizes only its exact owned, ID-matched version conflicts as noops: no additional write, routine failure log, or retry loop. An acknowledgment can resolve a prior queued failure without increasing **Exported**. `Traffic route retry acknowledgments` reports resolved work, not necessarily new database writes. Unrelated conflicts and malformed/ambiguous responses retain normal failure handling.
- **Capacity pressure (soft outage):**
    - **Triggers** — HTTP `429`/`502`/`503`/`504`, timeout / failed-to-respond transport failures, and per-item `circuit_breaking` / throttled results (even on HTTP `200`) on prepared and chunked bulk paths. Classified as transient **CAPACITY**.
    - **Shared cooldown** — Recorded by the response handler without sleeping on the HTTP connection; the next bulk send waits once. Escalates **5s → 15s → 30s → 60s** (honors `Retry-After` up to 60s).
    - **Soft outage behaviour** - Database destination stays **enabled**; export paces and drains retries. Repeated AUTH (`401`/`403`) enters Authorization Recovery, retains queued work, and probes automatically instead of auto-disabling or force-stopping the run.
    - **Batch / recovery** — `BatchSizeController` shrinks the next batch on failure. Live-traffic NDJSON bulks that fail after draining the in-memory queue hand failed prepared documents to `IndexingRetryCoordinator` (same path as snapshot prepared bulks).
    - **Shared AIMD (all search destinations)** - Every adaptive destination starts near **1 MiB** with one snapshot flush in flight. Healthy completed bulks can grow toward **5 MiB** and **1 / 2 / 3** in-flight snapshot flushes; hard pressure floors the budget near **512 KiB** and serializes flushes. Cooldown waits ≥ 1 s log INFO (`Waiting N ms for shared bulk rate-limit cooldown...`). Stop-path cooldown waits are capped at **2 s**. Capacity-symptom WARNs on Amazon include a CloudWatch verify hint. Line catalog: [Amazon OpenSearch signals](#amazon-opensearch-signals).
- **Bounded queue:** Retry admission uses shared and per-index byte budgets derived from heap headroom, plus a **50,000-document per-index** safety rail. When a limit is reached, earlier queued work is retained and new work is rejected with drop counters. Queued age supports monitoring and drain ordering; it does not cause automatic expiry.
- **Overflow summaries:** Throttled panel lines — [Pressure and overflow](#pressure-and-overflow-lines).
- **Drain thread:** Daemon every 5s (or 30s in outage); batch size is **adaptive** ([Contributor Guide - Adaptive batch size](Contributor-Guide#adaptive-batch-size)); on success updates ExportStats.
- **Classic outage (unreachable):** When health probes see the destination as unreachable (not soft capacity pressure), docs still queue; log once then throttle probes; clear when reachable and the queue drains. Soft outage vs AUTH classification is under **Capacity pressure** above - AUTH pauses for automatic recovery; capacity gateway timeouts use shared pacing.

**Start flow:** On Start, upstream OpenSearch, Elasticsearch, and Amazon OpenSearch run a preflight connection test, create selected indexes explicitly before any documents are pushed, then use shared bulk HTTP paths for indexing. Existing indexes are accepted when their deployment-relevant shard, replica-allocation, refresh settings, and required mapping fields match the bundled definition; extra dynamic mapping fields are allowed. A confirmed mismatch prevents Database from starting without modifying or deleting the index. When a least-privilege principal receives HTTP 401/403 specifically on the optional `_settings` read, Log warns that compatibility was not verified and Start continues. Amazon OpenSearch IAM requests are SigV4-signed with `es` for hosted/domain endpoints and `aoss` for serverless/collection endpoints. This keeps mappings stable before export begins. OpenSearch Dashboards or Kibana Discover may still hit highlighting limits on very large body fields. If database preflight, index creation, or a completed compatibility validation fails, an already initialized Files destination can continue alone. The UI returns to **Stopped** when no usable destination remains.

**Body-field mapping parse errors:** The index may have been created under an older extension version. Recreating the affected index on the next **Start** applies the current bundled mappings. Body shape (`body.b64`, optional `body.decoded_b64`, `body.content_encoding.*`, and optional `body.text`): [Config Panel - Body Content-Encoding](Config-Panel#body-content-encoding-decompression).
