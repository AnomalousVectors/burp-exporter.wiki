The **Log** tab shows status, warnings, and errors for the current extension session.

The Burp **Extensions → Output** console stays quiet for routine export work; detailed lines go here. During an export run, selected log levels can also be forwarded through **Exporter** to **Files** and/or **Database**.

![Log tab overview](images/log-panel.png)

## Log panel UI

Filter by **level** (including **TRACE**) or **search** text. The toolbar provides **Copy**, **Pause autoscroll**, and **Clear**. Right-click to copy selected text, the current line, or all retained entries.

In narrow windows, toolbar groups wrap onto additional rows so all controls remain accessible.

There is no save-to-file command; use **Copy all** to preserve retained entries outside Burp.

The panel retains at most **5,000 events**. Consecutive identical events, including multiline events, compact into one entry with a repeat count. **Clear** removes the panel history, including pending display updates, without erasing exported logs.

Filters, search and Pause autoscroll affect this view, not capture or Exporter output. Choices remain in effect across tab changes and Stop/Start; **Import Config** can restore saved Log preferences. Long diagnostics use bounded, redacted previews without shortening captured traffic fields.

## Where logs go

| Destination | What goes there |
| ----------- | --------------- |
| **Burp console** | Extension initialization/unload messages and initialization failures only |
| **Log panel** (this tab) | Extension package log lines (DEBUG+ by default) |
| **Exporter output** (Files and/or Database) | Config snapshot on **Start**, log events, and stats snapshots according to the selected **Exporter** sub-options during the run; written to the enabled Files and/or Database destinations |

## What to expect

- Ordinary live HTTP export uses shared traffic delivery summaries rather than routine per-request or skip-reason lines. Streaming recovery coalesces routine DEBUG activity into interval summaries, including under concurrent streaming load.
- Indexing failures at **ERROR**.
- **DEBUG** HTTP diagnostics cover database connection tests, index setup, and transport failures. Known credentials are redacted. Response-body previews are limited to **4 KiB**, and the complete response diagnostic to **8 KiB**. These paths do not print complete arbitrary bodies or Java stack traces.
- The final **Test Connection result** is one log entry on one line. Config's multiline status and the separate readable request/response diagnostic blocks remain multiline.
- **Configuration changes applied to the running export** confirms a live Config change without restarting startup backlogs.
- **DEBUG** cleanup lines cover empty abandoned directories and zero-byte artifacts. **INFO** reports discarded artifact contents; **WARN** reports cleanup failures. Removing an empty directory does not mean traffic evidence was lost.
- During large snapshots, UI-responsiveness diagnostics may include EDT stack traces here (panel-only; not indexed to OpenSearch).
- After `[Export] Stopped.` or force-stop, logs for that run stop. Late transport completions cannot change its finished accounting.
- **Stop/Start** preserves visible session logs. **Clear** removes them. Extension reload or Burp restart begins a fresh session without restoring the old panel history.

## Run health

Log and [Stats Panel](Stats-Panel) together show whether a run is caught up:

| Signal | Where | Meaning |
| ------ | ----- | ------- |
| Backlog complete | `[StartupExport]` / `[SnapshotExport]` completion lines | Capture/enqueue finished for that source — not proof every document reached the database |
| Push failures | Stats **Failures** vs **Recovered Failures** | **Failures** counts documents on their first failed database push; **Recovered Failures** counts later retry acknowledgments, which can resolve work without another write |
| Retry activity | Minimum level **INFO** | **INFO** when a retry drain push starts or recovers; **WARN** when it fails |

**Remote / non-local Database destinations:** **WARN** and **ERROR** provide the clearest view of capacity pressure, soft outage, and shared cooldown. Runtime interpretation: [Config - Monitoring remote database exports](Config-Panel#monitoring-remote-database-exports). Line catalog: [Amazon OpenSearch signals](#amazon-opensearch-signals).


## Files integrity and Stop lines

A Files run logs whether each selected output was created or opened for append, including its baseline size. The normalized export directory is locked for the run so another exporter process cannot write there concurrently. Transient append failures can be retried only after a partial append is rolled back; File Counts / Copy expose Retry Attempts.

Graceful **Stop** closes live request intake, drains accepted traffic and retries, clears remaining run state, pushes final stats, validates files, and closes destination connections.

File validation checks identity and expected `baseline + appended` size. Deletion, replacement, truncation, or unexpected growth produces an error and **Integrity: Failed**. Healthy artifacts finish **Integrity: OK**.

Stop logs `file_counts` and `misc_stats` session summaries but does not call database `_refresh` or `_count`. A second Stop force-aborts remaining retry, final-stats, file-validation, and connection-close waits.

## Run checklist

On **Start**, major export paths log completion totals for a run checklist:

| When | Log shape (examples) | Meaning |
| ---- | -------------------- | ----------------- |
| Traffic startup backlog finishes | `[StartupExport] Traffic: startup backlog complete` | Aggregate startup traffic docs across Repeater Tabs, Proxy WebSocket history, and Proxy History, with per-source counts and file/OpenSearch failure totals |
| Adaptive startup slice completes | `[StartupExport] <source>: slice lane=... range=... count=... bytes=... elapsedMs=...` | A completed portion of a source's startup backlog. Slice sizes adapt to export conditions; this line is progress, not proof that the whole backlog was delivered. |
| Per traffic source completes | `[StartupExport] Repeater Tabs:` / `[SnapshotExport] Proxy WebSocket:` / `Proxy History:` | Per-source captured, file-written, and OpenSearch-exported counts |
| Findings / Sitemap / Proxy WS historic snapshots | `[SnapshotExport] Findings:` / `Sitemap:` / `Proxy WebSocket: snapshot complete` | Snapshot captured vs written vs exported; zero failures on a clean run |
| Sitemap scope/dedupe | `[SnapshotExport] Sitemap: backlog filters:` | How many site-map rows were seen, exported, skipped for scope, or skipped as duplicates within the run |

Findings startup summaries also reconcile **seen vs exported** issue counts, including severity-filter skips.

Use `[SnapshotExport]` and `[StartupExport]` completion lines for per-source totals. Repeater Tabs can report `capture complete` while `delivery_pending` is nonzero. The later aggregate Traffic line updates delivery totals for Repeater Tabs, Proxy WebSocket, and Proxy History.

## Periodic and live traffic lines

- **Findings** and **Sitemap** re-poll Burp's full in-memory lists on a 30 s interval while export runs.
- Quiet cycles log `[PeriodicExport] Findings:` or `[PeriodicExport] Sitemap:` with how many in-scope rows were checked and whether anything new was exported.
- When export **stops**, a sparse `[LiveTraffic] Traffic: attribution summary` line may list live traffic by Burp tool source, with OpenSearch and file sinks reported separately (for example `openSearch={Scanner=256}; file={Scanner=256}`).
- **Repeater Tabs startup** is a one-time snapshot, not live Repeater stream traffic — it does not appear in `[LiveTraffic]` on Stop (Scanner and other live tools do).
- **Sitemap requestResponses() unavailable** means Burp's source list could not be read. Polling continues; the warning appears once per run.
- **Exporter stats: push failed** can indicate a collection failure even with Files only. Repeated reasons are combined until the reason changes or a push succeeds.

## Live Proxy capture

Ordinary live Proxy uses native Proxy callbacks with no callback-side History lookup; other live HTTP tools use general HTTP callbacks. Streaming recovery separately reads new retained History rows on a cost-paced background worker. Notes stay strictly read-only in all paths.

Traffic's Proxy Counts, shared queue/spill/retry state, delivery failures, and Stop summaries show export progress. Callback observations omit History IDs; explicit **Proxy History** snapshots and independent History-backed stream observations retain their own real row IDs.

`[StreamingRecovery]` lines report observation coverage separately from destination delivery:

- **WARN** identifies tracking capacity, unreadable/unsupported streaming URL rules, unavailable stored responses, initialization/read failures, or a final observation that could not finish within Stop's budget. These warnings do not remove already delivered data; an initialization failure leaves ordinary live HTTP capture running without recovery.
- A **Stop summary** reports `tracking`, `snapshots`, `cutoff`, `capacity_checks`, `removed`, `failures`, `snapshot_wire_bytes`, and `final_unread`. Snapshot counts mean queue admission, not successful indexing or distinct requests. Capacity checks can count the same rejected row repeatedly. Wire bytes sum observed source-body lengths across admitted revisions, not serialized output size.
- **DEBUG Activity** summarizes each active 30-second window and flushes remaining counts at Stop. It includes `candidates`, snapshot `attempts`, `admitted`, `unchanged`, `memory_deferred`, and `per_item_events_suppressed`.

    These are interval counts—not cumulative totals or unique requests. `memory_deferred` means preparation waited for shared snapshot-memory capacity, not that a destination write failed. The stream remains eligible within its original five-minute window. Quiet windows and individual candidate/revision details produce no activity line.
- **Final refresh incomplete** means Stop could not refresh all tracked rows; `unread` is a count or `not_attempted`. Previously delivered observations remain, but response tails may be absent.
- **Final observation exceeded its Stop allowance** means the refresh used its shutdown allowance. Remaining time is reserved for delivery and cleanup.
- **Final observation failed** means the worker failed, rather than timing out. See [Polling and resource behavior](Reference#polling-and-resource-behavior) for the final-read policy.

Initialization, History-read, observation, and capacity warnings have **separate 30-second throttles**. `repeated_events` counts suppressed repetitions; Stop reports any outstanding totals.

**Tracking capacity pressure cleared** (INFO) means discovery completed a pass without rejecting candidates. Cumulative `capacity_checks` remains available. Streaming-setting warnings occur at Start; final Stop/coverage warnings are separate.

For a quieter panel, filter to INFO/WARN/ERROR. This does not disable capture or DEBUG summary generation. Selecting **Exporter → DEBUG** also sends eligible summaries to the export destinations; leave it off if that copy is not needed.

Streaming summaries contain counters, not bodies or chunks. The panel's **5,000-event** retention limit is separate from log-production throttles.

Changed stream snapshots replace their capture's database document and append to Files. Log entries, queued snapshots, successful writes, and stored documents measure different things; none alone counts unique browser requests. Replacements do not produce one log line per revision.

Five-minute cutoff is an observation limit, not a declaration of response completion. Review [Stats — Streaming Recovery](Stats-Panel#streaming-recovery) and [Reference — coverage](Reference#streaming-observations-and-coverage) when assessing whether response evidence is complete.

See [Reference — source contract](Reference#live-proxy-capture-and-history-ids).

## Live WebSocket capture

Live Proxy and selected other-tool WebSocket capture resume on still-open observed connections after **Start**. **Stop** and source deselection detach message handlers without closing the connections; messages exchanged while stopped are not replayed. See [Config — WebSocket export paths](Config-Panel#websocket-export-paths).

- `[WebSocketCapture] Message-handler attachment failed` is a panel **WARN**: that connection's live capture may be incomplete.
- `[WebSocketCapture] Message-handler detachment failed` is a panel **WARN**: export observation is disabled, but Burp may continue invoking the forwarding handler until the connection closes. The [known text-encoding limitation](Reference#websocket-text-fidelity) can therefore remain relevant even while export is stopped.
- Live WebSocket capture/preparation failures use the shared aggregate notices below. `websocket_comparison_unavailable` means received/sent comparison was unavailable; the final frame can still export with unknown `change_stages`. The known Burp text-encoding limitation remains separate.

## Pressure and overflow lines

Pressure notices report per-run totals: the first event immediately, changed totals about every 30 seconds, and remaining changes at Stop. They are separate from the panel's repeat-count compaction.

- `[Traffic] Live request receipt pressure` is a panel-only **WARN** for the live HTTP pairing limit. It reports `retained/limit`, `peak`, `reclaimed` and `rejected`. Reclaimed receipts no longer admit late responses; rejected requests were not captured. These are not destination write-failure counts. Burp traffic does not wait for receipt capacity. See [Stats — Live HTTP Capture](Stats-Panel#live-http-capture).
- **Request-only preparation or queue failures** produce an aggregate orphan-flush error. It counts failed handling attempts, not confirmed lost responses or successful delivery. Later orphan checks continue, and a response can still be captured while its receipt remains eligible.
- `[LiveTrafficPreparation]` covers live HTTP and WebSockets: **WARN** for `capture_capacity` / `preparation_capacity`, **ERROR** for unexpected `capture_failed` / `preparation_failed`. Affected captures are not exported; Burp traffic does not wait for capacity. Error details are bounded and redacted; comparison-only failures do not imply the final frame was lost.

- `[TrafficExportQueue]` and `[OpenSearchRetry]` **Overflow summary** lines group spill, queue-drop and retry-capacity events by reason, rather than warning for each document.
- When **Traffic Spill** is **Full**, Log warns that **new live traffic is rejected** so the earliest backlog is preserved (not drop-oldest-on-spill-reject).
- **Spill write/serialization failures:** `[TrafficSpill]` combines repeated failures at **ERROR**, including a safe exception type. Reasons `spill_failure_reject_new` and `spill_failure_reject_requeue` distinguish storage failures from full/low-disk rejection. The fixed **Drop Reasons** totals include rejected new documents, rejected requeues, and expired pruning; the first two include storage failures. The `traffic_drop_reasons` map in Stop's `misc_stats` JSON gives all detailed reason totals, including capture/preparation failures.
- **Spill read/parse failures:** `parse_failed` or `read_delete_failed` means queued records could not be recovered. Each discarded record increments **Traffic Spill → Dropped** and records `spill_parse_failed` or `spill_read_failed` in Stop's reason map. These losses are not included in the three fixed **Drop Reasons** totals. Following valid records can drain normally. Check spill drops even when destination failure counts are zero.
- **Snapshot chunk failure:** `[SnapshotExport] Chunk flush failed for <index>` marks that chunk as failed without aborting the whole snapshot run. At about **120 seconds**, a flush-slot watchdog warns about a slow request. It waits for the transport timeout/retry result instead of cancelling independently; **Stop** can still cancel run work.
- Startup sources make progress in bounded batches. A slow in-flight database request can delay the next source; the scheduling target does not cancel that request.

## Amazon OpenSearch signals

When the database destination is **Amazon OpenSearch**, these Log-panel lines are worth knowing during long runs:

| Signal | Meaning |
| ------ | ------- |
| `Waiting N ms for shared bulk rate-limit cooldown...` (**INFO**, waits ≥ 1 s) | Shared capacity cooldown — intentional pacing, not a hung worker. Escalates **5s → 15s → 30s → 60s** under repeated pressure (honors `Retry-After` up to 60s). |
| `Soft outage: entering from bulk pressure` / `Soft outage: capacity probe failed` | Soft capacity outage started; export stays enabled while pacing and draining retries. |
| `Soft outage cleared: destination reachable` | Soft outage ended after successful reachability / meaningful payload or retry-drain progress (not exporter log/stats singles alone). |
| `Authorization recovery paused after repeated 401/403 responses` | Database sends and snapshot production pause without stopping the run. Retry documents remain queued while automatic probes use increasing backoff. |
| `Authorization recovery probe starting` / `Authorization recovery completed` | Access is being checked, or pending delivery can resume after index revalidation. Already-delivered content is not replayed. |
| `Bulk capacity pressure:` / `Bulk item capacity pressure:` | HTTP `429`/`502`/`503`/`504`, transport timeout-style failures, or per-item `circuit_breaking` / throttled on HTTP `200`. |
| `Snapshot flush slot wait: ... waitedMs=...` (**INFO**, waits ≥ 1 s) | Snapshot senders blocked because in-flight flush slots are busy — usual cause of a multi-tens-of-seconds throughput chart gap. |
| `Snapshot flush slot watchdog: ... action=await_transport_outcome` (**WARN**, ~120 s) | A live request is unusually slow. The snapshot keeps waiting for the transport-owned timeout/retry result instead of cancelling independently and risking duplicate outcome accounting. |
| `[StartupExport] ... slice lane=... elapsedMs=...` (**DEBUG**) | A completed portion of a source's startup backlog; useful for checking progress during long exports. |
| `Bulk HTTP response received: ... elapsedMs=...` (**INFO** when ≥ 5 s) | Slow Amazon bulk that held a flush slot; correlate with requestId and chart gaps. |
| `Amazon bulk pressure applied: ...` | Adaptive byte budget / in-flight flush serialization after rate-limit pressure (Amazon starts near **1 MiB**, floor **512 KiB**, grows toward **5 MiB**). |
| `Amazon capacity symptom (client-observed): ...` | Throttled WARN after capacity HTTP status or transport failure (CloudWatch verify hint). |
| `Bulk HTTP transport failure ... timeoutClass=... requestId=... elapsedMs=...` (**WARN**) | Wire failure: connect, connection-request/lease, or response, plus cause chain. |
| recovery lines with `evidence=bulk_item_success` | Retry-drain recovery proof for previously failed items. |

A quiet Stats chart during remote export often means a flush-slot wait or cooldown—not an automatic stop. Capacity controls apply to all three database destinations:

- Mild pressure can show `scope=index`; HTTP `429`/`502`/`503`/`504` pressure uses `scope=cluster`.
- The retry queue continues draining while nonempty. Exporter log/stats writes alone do not clear Soft Outage.
- Stop limits cooldown waits to **2 seconds** within its roughly **20-second** budget. Undrained retries become **Permanent Drops**.
- Classic Amazon bulk timeouts are **15 seconds** to connect, **30 seconds** to obtain a pooled connection, and **2 minutes** for a response.

See [Database Capacity](Stats-Panel#database-capacity) for live gauges.

## Indexing failures

**ERROR** lines and `[PERMANENT]` drops mean OpenSearch rejected or dropped documents. Cross-panel validation and OpenSearch queries: [Reference — Data Integrity](Reference#data-integrity).

- Immense term / `ignore_above` — `immense_term_rejected`
- Nested document limit — `nested_document_limit_exceeded`
- Permanent drops — grep `[PERMANENT]`; `permanent_drops`
- **Maximum-fit rejection:** `Permanently rejected search document that cannot fit the absolute bulk ceiling` reports one **ERROR** per affected document. It includes the index/key, stable operation ID, full request URL with query, original and smallest fitted sizes, the **5 MiB** ceiling, and reason `max_fit_exceeded`. Files remain unchanged.
- **Search-prefix fitting:** `Prefix-truncated N document(s); latest live budget=... bytes` is an aggregate **INFO** notice. It reports the first new fitting event immediately, combines later counts over 30-second windows, and flushes remaining counts during cleanup. **Body Truncations** counts affected operations without counting retries twice. Files are unchanged; video-body omission is a separate policy.
- **Bulk response consistency:** `Bulk response outcome mismatch` (**WARN**) means the response's top-level `errors` flag disagrees with its item results. Item results still determine accounting. The line contains `requestId`, index, the reported flag, parsed failure count, and item count—not bodies or credentials.
- **Bulk item-count mismatch:** `bulk_response_item_count_mismatch` means the database returned more results than operations sent. Because the item identities are ambiguous, every attempted operation is treated as retryable. Retries retain their original IDs. See [Document identity](Reference#document-identity-dedupe-and-re-import).

Symptom routing: [Reference — Troubleshooting](Reference#troubleshooting).

DEBUG `[ParameterIntegrity]` lines usually mean raw evidence was preserved. **Hover** Stats **Parameter Integrity** rows. Log lines with `Wiki: Reference#…`: [Parameter integrity messages](Reference#parameter-integrity-messages).

### Ingestion error catalog

Distinguish database ingestion failures from viewer limitations. Lucene term limits, nested-document limits, and JSON string limits may appear in Log during ingestion or in Dashboards/Kibana during viewing. Search for the visible error message.

**OpenSearch Dashboards / Kibana:** Discover can fail on very large nested bodies (especially **findings** with many evidence pairs). Not an export failure — writes and `_doc` fetches still work. See [Dashboards — Known limits](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch-Dashboards).

## Export retries and outage

Retryable database failures use bounded queues for the current run. Recovery resumes pending writes; it does not retain a second copy of delivered content to refill a destination later. If destination data is lost, start a new export. Normal streaming revisions still update their existing capture document.

- **Live traffic:** A background worker sends bounded bulks; retryable failed items enter the shared per-index retry queues. Destination sends do not run on Burp's HTTP callback thread.
- **Single-document reporters (settings, exporter):** One initial attempt; retryable failures enter the per-index queue, subject to run and shutdown ownership.
- **Snapshot bulks (findings, sitemap, historical traffic):** Up to three initial attempts with backoff; partial failures queue retryable failed items only. Outage or active capacity cooldown can hand work to the retry queue earlier rather than stacking immediate attempts.
- **Retry fidelity and size classification:** Retry queues retain the original prepared content; database attempts use size-fitted copies without shortening Files output. A document that exceeds only the current adaptive budget remains retryable. One that cannot fit the absolute **5 MiB** ceiling becomes a `max_fit_exceeded` Permanent Drop.
- **Streaming revision acknowledgments:** an equal or older revision can return an item-level `409` because that revision or a newer one is already stored. Only an exact, exporter-owned ID/version conflict is accepted as already present: it adds no write, routine failure, or retry loop. It can resolve a queued failure without increasing **Exported**. `Traffic route retry acknowledgments` therefore counts resolved work, not necessarily new writes. Other or ambiguous conflicts retain normal failure handling.
- **Capacity pressure (soft outage):**
    - **Triggers** — HTTP `429`/`502`/`503`/`504`, timeout / failed-to-respond transport failures, and per-item `circuit_breaking` / throttled results (even on HTTP `200`) on prepared and chunked bulk paths. Classified as transient **CAPACITY**.
    - **Shared cooldown** — The next bulk send waits before sending, rather than holding an HTTP connection during backoff. Delays increase **5s → 15s → 30s → 60s**, honoring `Retry-After` up to 60s.
    - **Soft outage behaviour** - Database destination stays **enabled**; export paces and drains retries. Repeated AUTH (`401`/`403`) enters Authorization Recovery, retains queued work, and probes automatically instead of auto-disabling or force-stopping the run.
    - **Adaptive capacity (all search destinations)** — Bulk sizes and parallel sends decrease under pressure and grow after healthy delivery. Current budgets and limits are explained in [Stats — Database Capacity](Stats-Panel#database-capacity).
- **Bounded queue:** Retry admission uses shared and per-index byte budgets derived from heap headroom, plus a **50,000-document per-index** safety rail. When a limit is reached, earlier queued work is retained and new work is rejected with drop counters. Queued age supports monitoring and drain ordering; it does not cause automatic expiry.
- **Overflow summaries:** Throttled panel lines — [Pressure and overflow](#pressure-and-overflow-lines).
- **Background retries:** Batch sizes adapt to destination conditions. See [Stats — Database Capacity](Stats-Panel#database-capacity) for pacing and capacity signals.
- **Unreachable destination:** documents queue while reachability probes are throttled. The outage clears when the destination is reachable and the queue drains. This differs from capacity pressure, which slows delivery, and Authorization Recovery, which pauses for valid credentials.

**Startup failures:** Config reports connection, index-creation, and compatibility problems before Database export begins. An initialized Files destination can continue alone. See [Config — Control actions](Config-Panel#control-actions) for index compatibility and startup behavior.

**Body-field mapping parse errors:** The index may have been created under an older extension version. Recreating the affected index on the next **Start** applies the current bundled mappings. Body shape (`body.b64`, optional `body.decoded_b64`, `body.content_encoding.*`, and optional `body.text`): [Config Panel - Body Content-Encoding](Config-Panel#body-content-encoding-decompression).
