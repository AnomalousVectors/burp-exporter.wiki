The **Stats** tab shows counts and throughput — live export metrics, per-index tables, charts, and **Misc Stats**.

**Hover** column headers and Misc Stats rows for tooltips. This page covers layout and run-level interpretation.

![Stats tab overview](images/stats-panel.png)

## Dashboard layout

Top to bottom:

1. **Throughput charts** — File docs/sec, File KiB/sec, database docs/sec, database KiB/sec, plus **JVM Heap** (Used and Committed). One chart-style toggle in the legend applies to all five.
2. **Metric cards** — **File Counts**, **Database Counts** (when a database destination is configured), and **Misc Stats**. **Copy** above the cards exports all three sections as plain text.

Per-source traffic subrows break down live volume by Burp tool where applicable.

While export is **stopped**, the dashboard refreshes on a reduced cadence (one-fifth the active rate); full refresh resumes on **Start**. Chart style (**Smooth**, **Simple**, **Accessible**) persists across runs. The heap chart is JVM-wide — a non-zero baseline when stopped is normal.

**Smooth** uses denser spline interpolation, rounded joins, and extra Y-axis headroom so short throughput spikes remain fluid without clipping. It changes presentation only; it does not invent extra samples or alter the underlying counters.

Throughput Y axes account for the highest value throughout the visible time window, not only the latest sample. Earlier visible peaks therefore remain within the chart after traffic slows. Tick spacing scales with the range, favoring readable 5-based increments where practical while keeping small rates legible. This applies to Smooth, Simple, and Accessible views.

## File Counts and Database Counts

| Card | When visible | What it shows |
| ---- | ------------ | ------------- |
| **File Counts** | File destination enabled | Per-index counts and session file totals |
| **Database Counts** | Database destination configured | Per-index counts for database pushes |

Database Counts follows the delivery timeline from left to right: **Index**, **Exported**, **Failures**, **Queued**, **Recovered Failures**, **Retry Drops**, **Permanent Drops**, **Last Bulk (ms)**, **Last Error**. Traffic source subrows and the Total row use the same order.

File Counts follows local artifact delivery: **Index**, **Written**, **Failures**, **Retry Attempts**, **Baseline**, **Appended**, **Final Size**, **Integrity**, **Last Append (ms)**, **Last Error**. **Baseline** is the run-start size, **Appended** is this run's committed output, and **Final Size** / **Integrity** become authoritative after Stop validation. **Last Append** measures append completion, not an explicit disk flush.

**Integrity** shows `-` for an unselected file, **Pending** before validation, and **OK** or **Failed** after validation.

**Run caught up?** Compare Log `[StartupExport]` / `[SnapshotExport]` completion lines (backlog done) with **Failures** vs **Recovered Failures** here (database caught up when they match, if retry recovery succeeds). See [Log Panel — Run health](Log-Panel#run-health).

**Remote / non-local destinations:** Histogram lulls and **Failures** ahead of **Recovered Failures** are normal while soft outage / cooldown runs — watch [Database Capacity](#database-capacity) gauges. Wait / catch-up guidance: [Config - Monitoring remote database exports](Config-Panel#monitoring-remote-database-exports).

**Failures** vs **Recovered Failures** - index totals are authoritative. **Failures** is a plain first-failure count of documents that reported a failed search push; it does not decrement on later success and is not a multi-round attempt counter (retry-drain re-pushes do not inflate it). **Recovered Failures** is later success via the retry drain (assumed while export is running). **Outstanding** is roughly `Failures - Recovered Failures - Permanent Drops - Retry Drops`. Queued, Recovered Failures, Retry Drops, and Permanent Drops then show the recovery path in chronological order; Misc Stats **Retry Attempts** counts drain re-pushes. Log emits DEBUG on each drain push and INFO when a drain push fails or recovers (recoveries may include `evidence=bulk_item_success`). Every Database Counts and File Counts column header has a tooltip. Traffic source subrows show route Failures and Recovered Failures when attributed; a dash on Recovered Failures means recoveries were index-only or ambiguous when session totals already balance.

**Unrecovered failures after pressure clears:** Keep the current run active while retry recovery catches up. Graceful Stop makes one bounded final drain; work still undrained at the deadline is reported as **Permanent Drops** and discarded rather than silently retained for a later Start. If the outstanding gap remains - especially on **Amazon OpenSearch** under sustained capacity pressure - a separate **Files-only NDJSON** run provides an importable fallback without adding more work to the pressured Database destination. Details: [Config - File-only fallback](Config-Panel#file-only-fallback).

**Run boundary:** Stop preserves that run's final counters and peaks in the panel for review. A subsequent Start resets run-scoped tables, counters, peaks, queues, and request-pairing state before new work is counted. This does not clear the Log panel; Log retention is controlled separately from its own **Clear** action.

## Misc Stats groups

**Hover each row.** Parameter Integrity drill-down: [Reference — Parameter integrity messages](Reference#parameter-integrity-messages). `stats_snapshot` in OpenSearch: [Exporter stats_snapshot in OpenSearch](#exporter-stats_snapshot-in-opensearch) below.

Destination-gated visibility (current-run relevance):

- **Files** sections/rows only when the Files destination is selected.
- **Database** sections/rows only when the Database destination is selected.
- **Both** when both destinations are selected.
- **Traffic Spill** metrics (Overview **Traffic Spill Status** and the **Traffic Spill** detail group) show when live traffic export is relevant to the active sink(s).
- **Live HTTP Capture** and **Streaming Recovery** each have their own detail group when traffic export is relevant to Files and/or Database; they are not part of Overview.

There is no pace control in the UI. Shared AIMD capacity control applies to all search destinations. Larger destination capacity can improve throughput, while client backoff, spill, retry, and resume are designed to preserve progress on constrained deployments.

### Overview

First Misc Stats section (product label **Overview**; older docs said **Global**). Row order:

| Row | Meaning | Color |
| --- | ------- | ----- |
| **Export Running** | Whether export is currently running. | **Yes** green / **No** red |
| **Soft Outage** | `Yes` while gateway/timeout/`429`-class pressure is pacing export via the shared cooldown and retry drain. The database destination stays **enabled**. Repeated auth `401`/`403` uses the separate **Authorization Recovery** state. Clears after meaningful payload / retry-drain progress - **not** from exporter log/stats singles alone. Soft Outage / hard cooldown can pause non-final exporter pushes. | **Yes** yellow and bold / **No** default font |
| **Authorization Failures** | `No` during normal operation; automatic authorization recovery shows the pause duration, retained backlog, and next probe. | Active pause yellow and bold / **No** default font |
| **Traffic Spill Status** | Live-traffic overflow valve: **Ready** (empty), **In use** (holds backlog), **Full** (cannot accept more; new live traffic rejected so earliest backlog is kept). Complements Soft Outage across all search destinations. | **Ready** / **In use** default font; **Full** red |
| **Database Exported Size** | Total bytes successfully exported to the search database this run (shown when Database is enabled). | Default font |
| **Files Exported Size** | Total bytes successfully written to the files destination this run (shown when Files is enabled). | Default font |

### Streaming Recovery

The **Streaming Recovery** detail group contains a **Status** row. In the panel and **Copy** output it follows **Traffic Spill**, separately from Overview. It describes the background observer, not the connection or destination's completion state. **Stopped** preserves the last observer summary for review; it does not mean every response was complete.

Stats **Copy** and Stop's `misc_stats` summary use a separate `Streaming Recovery` section with a `Status` value. The group appears when traffic export is relevant to either destination. `Not running` is the initial observer status; a stopped summary describes the finished observer and is not itself a new workload. Streaming Recovery is not included in Exporter-index `stats_snapshot` documents.

| Counter | Meaning |
| ------- | ------- |
| `tracking=N/256` | Last active candidate count, including requests awaiting response/classification. After Stop this is a historical count, not retained active work. |
| `snapshots` | Immutable observations admitted to the traffic queue. Check File/Database Counts for actual destination success. |
| `cutoff` | Tracked candidates retired at their five-minute deadline, not confirmed completed responses. A candidate may expire before a usable response is read. |
| `capacity_checks` | Rejected candidate observations while tracking is full. Repeated checks of one row can increment this more than once; it is not a unique lost-request count. |
| `removed` | Tracked rows no longer returned by History. |
| `failures` | Observer initialization/read/preparation errors, separate from file/database write failures. |
| `snapshot_wire_bytes` | Sum of observed source response-body lengths across admitted stream revisions. Repeated full snapshots count again; omitted video bodies also contribute their observed length. This is not distinct traffic volume, serialized bytes, memory usage, or destination storage size. |
| `final_unread` | At Stop, tracked rows not successfully refreshed in the bounded final pass, or `not_attempted` when it did not begin. Nonzero can mean response tails are absent. Zero is not proof of stream completion, full discovery, or successful destination delivery. The value is a final-pass result, not an active polling backlog gauge. |

Streaming snapshots appear under **Traffic → Proxy**, including when **Proxy History** is unchecked. Database keeps the latest successfully indexed revision per `meta.capture.id`, while Files append snapshots. **Exported** counts successful creates and replacements, not stored records; **Written** counts successful file appends. For example, two streams with five successfully delivered revisions each can show ten writes per destination but only two database records. An independent live callback record can coexist with a recovered stream. For Files, the largest `meta.capture.revision` per capture is the latest observation. Zero write failures does not guarantee complete streaming coverage when retention, resource limits, Stop, or the five-minute cutoff prevented later observations. See [Reference](Reference#streaming-observations-and-coverage).

### Live HTTP Capture

This separate Misc Stats group appears when traffic export is relevant to Files and/or Database. It describes callback capture, request/response pairing and preparation occupancy, not successful destination delivery or streaming polling.

| Row | Meaning |
| --- | ------- |
| **Request Receipts / Limit** | Current payload-free request receipts against the shared **100,000-entry** limit for native Proxy and other live HTTP tools. A receipt lets a later response remain eligible in the same run, including after a request-only document was published. |
| **Peak Request Receipts** | Highest simultaneous receipt count in this run. |
| **Reclaimed Request Receipts** | Old receipts removed only when capacity was needed, after at least two minutes and completed request-only handling. Responses arriving after reclamation cannot be admitted through that callback pair. Reclamation is lost eligibility, not proof that a response subsequently arrived or that a destination write failed. |
| **Request Receipt Rejections** | New request admissions refused when the limit was full and no eligible receipt could be reclaimed. Rejection happens before request-body preparation; the exporter does not wait for capacity or hold traffic until a slot is available. |
| **Live Bytes / Limit (est.)** | Estimated bytes reserved across pending callback payloads, queued/in-flight preparation and prepared traffic delivery, against the current adaptive live budget. This is not measured total heap use. Reservations include headroom for future body representations and may remain briefly while an older run's worker finishes releasing its own allocation. |
| **Preparation Queued / Active** | Captures waiting for body preparation/delivery admission and the currently active preparation task. One worker runs at a time for an active run; this is separate from the downstream Traffic Queue. |

Retained receipts have no blanket age expiry. A healthy high-rate scan can continuously consume its receipts as responses arrive without entering a special rate-based mode. Under sustained missing-response traffic, occupancy pressure rather than requests per second determines reclamation or rejection. The receipt count and live-byte budget are separate controls; neither is a bound on the extension's total heap usage. Capture rejection and unexpected preparation failures are reported in the affected destination failure totals and aggregate [Log notices](Log-Panel#pressure-and-overflow-lines), not just the receipt-rejection counter.

Stop clears retained receipts while preserving the run's peak and pressure totals for review. A new run resets those totals. **Copy** output and Stop's `misc_stats` summary include the same group; periodic Exporter `stats_snapshot` documents do not include it. Request-only payloads awaiting response or timeout remain a separate **Pending Orphans** measure.

Pressure produces aggregate [Log notices](Log-Panel#pressure-and-overflow-lines), not one warning per request. Review these counters alongside file/database delivery results; zero write failures does not mean every request was admitted for capture.

### Database Session

When a database destination is active, **Database Session** summarizes run-level delivery and recovery. Automatic authorization recovery appears in Overview's **Authorization Failures** row, separately from these session counters. **Count Basis** states that the live card, Database Counts table, **Copy** output, and Stop summaries use in-process session counters; Stop does not read database `_count` values back. **Permanent Drops** remains the authoritative total; **Permanent Drop Reasons** provides its stable reason breakdown as `reason=count` values:

| Reason key | Meaning |
| ---------- | ------- |
| `max_fit_exceeded` | A search document remained larger than the absolute **5 MiB** bulk ceiling after deterministic structural fitting. |
| `mapping_or_validation_rejected` | A non-retryable mapping, parse, or validation rejection. |
| `stop_discard` | Bounded Stop/shutdown handling could not finish the document. |
| `destination_unavailable` | The configured database destination was unavailable or disabled before retry ownership could continue. |
| `other` | A permanent lifecycle path not covered by the stable categories above. |

The same reason summary appears in **Copy** output and the Stop `misc_stats` JSON. File documents are never shortened by search fitting. **Body Truncations** counts prepared database operations whose large fields were prefix-fitted, while **Body Truncations by Index** identifies the affected logical indexes. Stable operation IDs prevent retries or repeated fitting of the same operation from inflating these totals. Different stream revisions are separate operations, even though they replace the same stored database document.

### Database Capacity

When a search database destination is active, Misc Stats includes a **Database Capacity** group (also in **Copy** clipboard text):

| Row | Meaning |
| --- | ------- |
| **Bulk Byte Budget** | Adaptive bulk payload ceiling shared by all search destinations. During export this is the live value; after **Stop** it retains the last active value from that run instead of displaying the controller's reset default. OpenSearch, Amazon OpenSearch, and Elasticsearch each start near **1 MiB**. Hard pressure can reduce the budget toward **512 KiB**; healthy completed bulks let it grow toward **5 MiB**. |
| **Snapshot Flush Cap** | How many snapshot bulk flushes may run in parallel - **1**, **2**, or **3** depending on shared AIMD health (drops under hard capacity pressure, restores when healthy). During export this is the live value; after **Stop** it retains the last active value from that run. |
| **Snapshot Build-Ahead** | Shared estimated memory reservation across snapshot construction and delivery, against a **64 MiB / 1,024-unit** admission envelope. Includes startup/periodic snapshots, recovery replay, background Repeater preparation and streaming preparation. Direct batches retain reservations through delivery; streaming transfers accepted work to the separately bounded Traffic Queue/Spill. One oversized item can reserve the envelope alone, and reconciled estimates can temporarily exceed it. This is not a hard heap limit or a measurement of Burp-owned objects and all JVM allocations. |
| **Cooldown Remaining** | Time left on the shared capacity cooldown before the next bulk send (`-` when idle). |
| **Pressure Streak** | Consecutive capacity events since the last successful bulk; drives cooldown escalation **5s → 15s → 30s → 60s**. |
| **Soft Outage Entries** | How many times soft outage was entered this run (false → true). Resets on **Start**. |
| **Capacity Events** | How many times the shared cooldown was extended this run. Resets on **Start**. |

Capacity pressure includes HTTP `429`/`502`/`503`/`504`, timeout / failed-to-respond transport failures, and per-item `circuit_breaking` / throttled results even on HTTP `200`. Mild per-item capacity is **per-index** (`scope=index`); hard gateway statuses remain **cluster-wide** (`scope=cluster`). Log cues: [Amazon OpenSearch signals](Log-Panel#amazon-opensearch-signals). Soft Outage Yes/No lives under [Overview](#overview).

### Traffic Spill

Live traffic only (mem queue → spill files → refill → bulk/file drain). Soft Outage does not call spill APIs; it causes spill by slowing drain. Snapshot indexes do **not** spill to disk.

| Row | Meaning |
| --- | ------- |
| **Queue** | Spill-file backlog when the in-memory traffic queue is full (`N docs (X.X MiB)`). |
| **Oldest Age (s)** | Age of the oldest spilled document. |
| **Enqueued / Dequeued / Dropped** | Spill lifetime counters. Dropped includes documents rejected by spill admission and malformed spill records discarded during drain. |
| **Drop Reasons** | Three session totals, in order: new document rejected / requeue rejected / expired prune. Rejection includes capacity, low-disk and storage failures; the Stop reason map provides the detailed keys. |

When status is **Full**, new live traffic is rejected (preserve earliest). That is not drop-oldest-on-spill-reject. Detail complements Overview **Traffic Spill Status**.

If a spill record cannot be parsed or recovered after a read/delete failure, its document is counted as dropped. Aggregate `[TrafficSpill]` error summaries identify `parse_failed` or `read_delete_failed`; Stop's reason map records `spill_parse_failed` or `spill_read_failed`. These discards are included in **Dropped**, but not in the three fixed admission/requeue/retention totals in **Drop Reasons**. Following valid records can continue draining. Check this total and [Log](Log-Panel#pressure-and-overflow-lines) as well as destination failures: a document discarded before delivery never reaches the file or database writer.

### Database Run Peaks

Peak depths/waits observed during the current export run (reset on **Start**):

| Row | Meaning |
| --- | ------- |
| **Peak Traffic Queue** | Highest in-memory traffic queue depth. |
| **Peak Traffic Spill** | Highest Traffic Spill file backlog (product label; older docs said Peak Spill). |
| **Peak Retry Queue** | Highest retry-queue depth. |
| **Peak Snapshot Chunk Target** | Highest snapshot chunk target. |
| **Peak Snapshot Flush (ms)** | Longest completed single snapshot chunk flush wall time. This is not the cumulative flush time for an entire reporter backlog. |
| **Peak Snapshot Build-Ahead** | Highest estimated snapshot reservation across construction and delivery this run. Reconciled estimates can exceed the admission envelope. Review alongside the live reservation and JVM heap chart, not as proof of a hard 64 MiB heap bound. A new run retains any charge still owned by finishing work from an older run until that work releases it. |
| **Peak Cooldown Wait (ms)** | Longest shared capacity cooldown wait. Histogram gaps often match this or flush-slot waits. |
| **Peak Flush Slot Wait (ms)** | Longest wait for a snapshot flush slot. At ~120 s the watchdog warns, but the snapshot continues waiting for the transport timeout/retry outcome; **Stop** still cancels active run work. |

### Parameter Integrity wiki links

In-app Misc Stats tooltips cite Data Integrity guidance without clickable URLs. Match each row here:

| Misc Stats row | Wiki detail |
| -------------- | ----------- |
| **Mis-gate Suspects** | [misgate_binary](Reference#misgate_binary) |
| **Skipped BODY Enumeration** | [Data Integrity overview](Reference#data-integrity) |
| **Wire BODY Replaced** | [wire_replaced](Reference#wire_replaced), [compressed_wire_body_params](Reference#compressed_wire_body_params) |
| **Skip-path Rescued** | [skip_path_rescued](Reference#skip_path_rescued) |
| **Supplemental BODY Used** | [supplemental_added](Reference#supplemental_added) |
| **Supplemental Rejected (non-form)** | [supplemental_rejected_non_form](Reference#supplemental_rejected_non_form) |
| **Wire BODY Dropped (entries)** | [wire_dropped](Reference#wire_dropped), [body_params_truncated](Reference#body_params_truncated) |

## Resource phases and memory

| Phase | Typical behaviour |
| ----- | ----------------- |
| **Idle** (loaded, export stopped) | Stats dashboard refresh slows from approximately **3s** to **15s**. JVM memory can still fluctuate while export is stopped. |
| **Active export, moderate load** | A few hundred MiB above baseline, dominated by Burp snapshot reads and configured queue depth. |
| **Active export, heavy load** | Callback payload retention and preparation share the estimated live-byte budget; traffic/retry queues, a fixed 64 MiB / 1,024-permit snapshot build-ahead envelope, one heavy snapshot engine run, the bulk cap and in-flight limits bound their respective work. These controls are not a hard total-heap bound: source API calls, codecs and serialization can allocate temporary data, and streaming observations have separate pacing. |
| **After Stop** | Queues drain; connection pools close asynchronously. Committed JVM heap may remain elevated until the next GC cycle (OpenJDK behaviour). |
| **After unload** | Pools, schedulers, and session credentials are released; state resets for repeat-unload safety. |

**Reachable heap is not committed heap.** The JVM can retain committed heap after allocations fall, and may later decommit it; committed heap is not the same as live retained data. Misc Stats surfaces **Heap Used / Max** and off-heap buffer pools so process RSS (Task Manager, Activity Monitor, or `top`/`htop`/`ps`) can be reconciled without guessing. If Burp's RSS climbs while export is stopped, check Misc Stats first — those rows are quiet by design while idle.

Misc Stats OpenSearch subgroups (Session, Traffic, Traffic Spill, Retry) help distinguish retained export work from a memory leak.

## Stop reconciliation

During graceful **Stop**, the exporter attempts one final `stats_snapshot` write when **Exporter → Stats** is selected and at least one Files or Database destination remains enabled, subject to the remaining Stop budget. It then validates selected Files artifacts and logs compact `[Stats] Session stop` JSON for `file_counts` (when Files is selected) and `misc_stats`. There is no Stop `search_counts` entry and no database `_refresh` / `_count` readback.

- **File completion** - `file_counts` carries the same Written, Failures, Retry Attempts, Baseline, Appended, Final Size, Integrity, Last Append, and Last Error values shown in File Counts / Copy.
- **Database completion** - Database Counts and Copy retain session counters. Destination-side totals remain queryable through that product's APIs after Stop.
- **Final stats push** - one last `stats_snapshot` to the enabled Files and/or Database destinations when applicable (`[Stats] Final exporter stats push: success.` or WARN on failure).

Compare session counters and `stats_snapshot` when troubleshooting delivery. Destination `_count` is available separately when a user needs destination-side validation; nested Lucene documents can inflate `_cat/indices` counts, while `_count` reports logical totals.

## Amazon OpenSearch search-destination FAQ

Oddities seen on Amazon Hosted, Amazon Serverless, and stressed search destinations:

| Observation | What it usually means |
| ----------- | --------------------- |
| Quiet throughput charts, then a spike | **Serverless** cold start or first bulk after idle; not necessarily a hung export. |
| Chart lull while export stays green | **Soft outage** / shared cooldown / flush-slot wait — export is still enabled and pacing. Check [Overview](#overview) Soft Outage, [Database Capacity](#database-capacity), and **Peak Cooldown Wait** / **Peak Flush Slot Wait** under [Database Run Peaks](#database-run-peaks). |
| "Export stopped itself" but Config still Running | Soft outage or long cooldown — not an AUTH auto-disable. Repeated AUTH `401`/`403` pauses Database for automatic Authorization Recovery; capacity pressure paces it through Soft Outage. |
| `_cat/indices?v` returns `403` on AOSS | Platform limitation for some cat APIs; use allowed index APIs / Dashboards instead of treating it as Burp auth failure. |
| Destination `_count` differs from session **Exported** | Stats reports successful writes, not stored-record totals, and does not read `_count` at Stop. Stream replacements can make **Exported** exceed `_count` even in a fresh index; earlier runs, manual imports, and other writers can also affect the comparison. Use `_count` for logical totals; nested mappings inflate Lucene/`_cat` counts. |
| CloudWatch `write-rejected=0` but Burp soft-outage | Client still saw gateway/timeout/item throttle; write-rejected is not the only capacity signal. |
| **Failures** == **Recovered Failures** after a noisy run | Drain recovered; outstanding is zero even if both counters are large. |
| Traffic sub-rows show `-` on Recovered | Recoveries were index-level / ambiguous while session totals already balance. |
| Purple / exporter series on charts | Exporter `stats_snapshot` traffic — expected when **Exporter** is selected, not proxy HTTP volume. |
| Permanent Drops after a second **Stop** | The first Stop may already have drained and closed the run; the second summary can repeat prior totals rather than identify new drops. |

Under Hosted/gateway collapse, flat histograms plus Soft Outage and Traffic Spill **Ready** / **In use** / **Full** are expected. A findings stall reflects cross-index fairness (snapshot sources do not use disk spill), rather than a missing findings overflow path. Additional instance capacity or OCUs can improve throughput; client backoff, queueing, and resume provide the resilience path on constrained destinations. File-only catch-up: [Config - File-only fallback](Config-Panel#file-only-fallback).


## Export accounting and diff validation
### Document identity and dedupe

`meta` fields, database `_id` assignment, Bulk NDJSON shape, and in-run dedupe mechanisms: [Reference - Document Identity, Dedupe, and Re-import](Reference#document-identity-dedupe-and-re-import).

### Stats counters

Counters in StatsPanel, snapshot completion logs, and exporter `stats_snapshot` documents follow these semantics:

| Counter | Meaning |
| ------- | ------- |
| **Exported** (Database) | Successful writes this run (`created + updated` from Bulk item `result`), including streaming replacements; not a distinct stored-document count. Noops and failures are excluded. |
| **Written** (file) | Documents committed this run; Bulk NDJSON uses an action/document line pair per document |

**Re-export expectations:**

- Ordinary prepared operations use their own client-generated UUID as Bulk action `_id`. Streaming recovery revisions share their capture UUID as `_id` and use increasing strict external versions. Both forms preserve their identity across retry, search fitting, spill, and Files NDJSON serialization.
- Equal or older owned streaming revisions are acknowledged as already present or superseded. They do not add an **Exported** write, exported-byte credit, or new failure. If such an acknowledgment resolves previously queued work, **Recovered Failures** can increase without another **Exported** write; the original failure count remains.
- Re-sending NDJSON reuses its action IDs. Ordinary actions update their existing documents; guarded streaming actions replace only older versions and can return expected equal/older version conflicts. A later export run creates new identities, and append-mode Files output keeps the new pairs after earlier content.
- Even on a fresh destination index, stream replacements can make session **Exported** exceed `_count`. On reused indexes, earlier runs, manual imports, and other writers also affect logical totals. File snapshots and database records need not have matching counts.

**Delivery review:** **Exported** and failure/recovery counters show delivery work; `_count` and a spot `_search` show stored records. For streaming recovery, check the capture ID, latest revision, and response content rather than expecting `_count` to equal the number of writes. Counters reset on each Start (`resetForRun`). Exporter `stats_snapshot` uses `indexes.<key>.exported` and `count` (same successful-write value).


## Exporter stats_snapshot in OpenSearch
When **Exporter** is selected, periodic `stats_snapshot` documents land in `INDEX_BASE_NAME-exporter`. Exporter `stats_snapshot` documents also carry spill depth, snapshot flush executor pressure, live bulk shape, run peaks, and sitemap filter summaries for post-run analysis.

- **stats_snapshot `event.data` layout (nested):** **`jvm`** - heap/non-heap/thread/GC fields. **`export`** - `running`, `batch_size` (shared `BatchSizeController` only; proxy history uses separate chunk sizing), `throughput_docs_per_sec_60`, optional `start_to_first_traffic_ms`, optional `bulk_target_batch_last`, optional `bulk_attempted_docs_last`. **`indexes`** - per key (`traffic`, `exporter`, `settings`, `sitemap`, `findings`) - `{ count, bytes, failures (optional) }`. **`traffic`** - `queue_size`, `queue_bytes_estimate`, `active_drain_batches`, `queue_drops`, `spill` (including abandoned `startup_discarded_count` / `startup_discarded_bytes`), optional `tool_source_fallback_hits`, optional `last_live_bulk_duration_ms` (most recent live-drain bulk only; not proxy-history snapshot wall time), optional **`attribution`** (`opensearch` / `file` with sparse `source` and `tool_type`; `source_failures` / `tool_type_failures` only when traffic failures &gt; 0; `file` omitted when file export off). **`stats`** - non-zero counters only, including sparse `permanent_drop_reason_counts` when permanent drops occur and sparse `repeater_live_metadata_sources`. **`proxy_history_last_run`** - after backlog snapshot (`attempted`, `success`, `duration_ms`, `docs_per_sec`, `final_chunk_target`, optional `chunks`, `avg_chunk_docs`, `avg_chunk_bytes`, optional `build_wall_ms`, `build_cpu_ms`, `flush_ms`, `build_workers`). **`event.summary`** - `stats_snapshot`. Sparse maps omit zero counters; file attribution is omitted when file export is off.

### `stats_snapshot` field paths and example queries

Filter to stats documents with:

```json
{ "term": { "event.type": "stats_snapshot" } }
```

| Field path | Notes |
| ---------- | ----- |
| `event.data.indexes.traffic.count` | Traffic docs indexed |
| `event.data.indexes.traffic.bytes` | Traffic bytes indexed |
| `event.data.indexes.traffic.failures` | Traffic push failures |
| `event.data.indexes.*.bytes` | Per-index bytes; sum in viz for session total |
| `event.data.indexes.*.body_truncations` | Sparse per-index search-fitting total; omitted when zero |
| `event.data.jvm.heap_used_bytes` | JVM heap used |
| `event.data.export.running` | Export running flag |
| `event.data.export.batch_size` | Shared batch size |
| `event.data.export.throughput_docs_per_sec_60` | 60 s throughput |
| `event.data.traffic.queue_size` | Live traffic queue depth |
| `event.data.traffic.spill.startup_discarded_count` | Abandoned spill documents discarded during safe managed-storage initialization; never replayed |
| `event.data.traffic.attribution.opensearch.source.proxy_history_snapshot` | Proxy history snapshot attribution |
| `event.data.traffic.attribution.opensearch.tool_type.REPEATER_TABS` | Repeater Tabs tool attribution |
| `event.data.stats.docs_with_skipped_body_enumeration_total` | Body enumeration skips |
| `event.data.stats.permanent_drop_reason_counts.max_fit_exceeded` | Search documents that could not fit the absolute bulk ceiling |
| `event.data.stats.snapshot_build_ahead.current_reserved_bytes` | Current estimated snapshot reservation across construction and delivery |
| `event.data.stats.snapshot_build_ahead.peak_reserved_bytes` | Peak estimated snapshot reservation this run |
| `event.data.proxy_history_last_run.success` | Last proxy history snapshot success |

**Traffic indexed over time (line chart):**

```json
{
  "size": 0,
  "query": { "term": { "event.type": "stats_snapshot" } },
  "aggs": {
    "over_time": {
      "date_histogram": { "field": "meta.indexed_at", "fixed_interval": "30s" },
      "aggs": {
        "traffic_docs": { "max": { "field": "event.data.indexes.traffic.count" } }
      }
    }
  }
}
```

**Latest snapshot table (Discover columns):** `meta.indexed_at`, `event.data.export.running`, `event.data.indexes.traffic.count`, `event.data.indexes.sitemap.count`, `event.data.indexes.findings.count`, `event.data.indexes.exporter.count`, `event.data.jvm.heap_used_bytes`, `event.data.export.throughput_docs_per_sec_60`.

**Proxy history backlog (when present):** `event.data.proxy_history_last_run.attempted`, `event.data.proxy_history_last_run.duration_ms`.

**Log events** (separate from stats): `event.type: log`. Stats snapshots use `event.type: stats_snapshot` only.



## Traffic and memory
- **Behaviour:** Ordinary live Proxy inputs are captured on native Proxy callbacks; other live HTTP tools use general HTTP callbacks, without History lookup or Notes mutation. Their body representations and queue/spill admission run on a bounded preparation worker. Independent streaming observations are built on a single cost-paced background History worker. Both paths use the bounded traffic queue; database sends run off the callback thread (see [Contributor Guide - Traffic export path](Contributor-Guide#traffic-export-path)). The traffic path drains the queue into time- and byte-bounded NDJSON batches for the standard Bulk API (not the Streaming Bulk API). Each bulk body is materialized before signing and sending; this is batch chunking, not HTTP chunked transfer, and it avoids assembling a full `BulkRequest` object. Batching, time-based flush, and a 5 MiB cap per bulk request bound delivery work separately from stream observation limits. Video responses are always metadata-only in both destinations; that policy is separate from database Body Truncations.
- **Managed temp root:** Automatic, non-user-chosen exporter disk writes use one root named `{java.io.tmpdir}/burp-exporter`. Sensitive artifacts live below `instances/<instance-id>/projects/<project-id>/...`, not in shared flat spill directories.
- **Instance ownership:** Every loaded extension instance holds an operating-system lock on its instance tree. Directories and files must be real, non-symlink, owned by the running principal, and restricted to that owner. Startup cleans only abandoned unlocked instance trees; a live instance's tree is never traversed as abandoned data.
- **Spill path:** Current-run traffic overflow uses the active instance/project `spill` directory. Stop/unload discards it, and abandoned crash artifacts are discarded during a later safe startup; spill is never replayed into a new export run.
- **Managed disk cap:** Exporter-managed usage is capped **per Burp project across concurrent extension instances**: **768 MiB** for Traffic Spill. Cross-process quota reservations prevent two Burp instances from each consuming the full project allowance. This cap is separate from the destination volume free-space check described below.
- **Low-disk rule:** Before any exporter file write, preserve a **1 GiB free-space reserve** on the target volume. When the write would breach that reserve, refuse the write, log an error, and update the UI status instead of continuing to consume disk until the volume is nearly full.
- **Sink-specific low-disk behavior:** If disk/file sink is the only active sink, low disk stops export and the control status reads `Stopped due to low disk space`. If OpenSearch remains enabled, local disk writes stop while OpenSearch export can continue; status identifies that only local disk writes stopped.
- **Current write surfaces covered by the guard:** traffic spill, transactional config export, JSON file creation, and exporter-managed temporary files. The Log panel has no save-to-file action. New file-writing paths use the same guard so low-disk behavior remains consistent.

### In-process memory guards

Canonical list for contributors; users use Misc Stats rows (hover for detail). Implementation detail: [Contributor Guide](Contributor-Guide).

| Guard | Misc Stats signal |
| ----- | ----------------- |
| Bounded traffic queue + batched NDJSON bulk | Traffic queue size/bytes, queue drops |
| Single cost-paced streaming observer, 256 candidates and five-minute deadlines | Streaming Recovery; longer waits and missed observations are possible under load |
| Adaptive batch size + 5 MiB payload cap | Current batch size, throughput |
| Byte-/headroom-bounded retry queues + 50,000-document per-index safety rail; no age-based expiry | Retry queue depth/bytes, drop reasons |
| Per-project spill cap + 1 GiB free-space reserve | Spill queue docs/MiB and spill drop reasons |
| Parameter-enumeration short-circuit | `docs_with_skipped_body_enumeration` in `stats_snapshot` |
| Idle dashboard refresh throttling (export stopped) | Dashboard refresh slows; see [Resource phases](#resource-phases-and-memory) |
| OpenSearch pool close on Stop/unload | Bulk in-flight returns to zero after Stop |
| Off-thread snapshots and HTTP enqueue | No OpenSearch calls on Burp HTTP thread |
| Snapshot pacing (`SnapshotPacing`) | EDT monitor lines in Log on tick budget miss |

### Memory observability surfaces

Misc Stats (**Overview**, **Database** / **Database Capacity**, **Traffic**, **Traffic Spill**, **Retry**, **Database Run Peaks**, JVM rollups) is the live surface. **Copy** exports File Counts + Database Counts + Misc Stats as plain text for bug reports. Dashboard is intentionally quiet when export is stopped.

### Heap-vs-RSS reconciliation

Committed JVM heap rarely returns to the OS after allocation — compare Misc Stats **Heap Used / Max** and direct/mapped buffer pools to Burp RSS in Task Manager, Activity Monitor, or `top`/`htop`/`ps`. Connection pools close on Stop/unload and rebuild lazily on next Start. The exporter does not call `System.gc()`.

Retry behaviour and Log signals: [Log Panel — Export retries and outage](Log-Panel#export-retries-and-outage).
