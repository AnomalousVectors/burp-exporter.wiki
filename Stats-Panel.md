The **Stats** tab shows counts and throughput — live export metrics, per-index tables, charts, and **Misc Stats**.

**Hover** column headers and Misc Stats rows for tooltips. This page covers layout and run-level interpretation.

![Stats tab overview](images/stats-panel.png)

## Dashboard layout

Top to bottom:

1. **Throughput charts** — File docs/sec, File KiB/sec, database docs/sec, database KiB/sec, plus **JVM Heap** (Used and Committed). One chart-style toggle in the legend applies to all five.
2. **Metric cards** — **File Counts**, **Database Counts** (when a database destination is configured), and **Misc Stats**. **Copy** above the cards exports all three sections as plain text.

Per-source traffic subrows break down live volume by Burp tool where applicable.

When stopped, Stats refreshes at one-fifth its active rate. **Start** restores full refresh. Chart style (**Smooth**, **Simple**, or **Accessible**) persists across tab changes and Stop/Start; **Import Config** can restore it.

The heap chart covers the entire Burp JVM, so nonzero memory use while export is stopped is normal.

**Smooth** softens the chart lines for readability. It changes presentation only, not the underlying samples or counters.

All chart styles scale the Y axis to the highest value in the visible window, keeping earlier peaks in view after traffic slows. Tick spacing favors readable 5-based increments where practical, while keeping small rates legible.

Charts, legends and metric text follow Burp's appearance changes without clearing chart history.

## File Counts and Database Counts

| Card | When visible | What it shows |
| ---- | ------------ | ------------- |
| **File Counts** | File destination enabled | Per-index counts and session file totals |
| **Database Counts** | Database destination configured | Per-index counts for database pushes |

Database Counts follows the delivery timeline from left to right: **Index**, **Exported**, **Failures**, **Queued**, **Recovered Failures**, **Retry Drops**, **Permanent Drops**, **Last Bulk (ms)**, **Last Error**. Traffic source subrows and the Total row use the same order.

File Counts follows local artifact delivery: **Index**, **Written**, **Failures**, **Retry Attempts**, **Baseline**, **Appended**, **Final Size**, **Integrity**, **Last Append (ms)**, **Last Error**. **Baseline** is the run-start size, **Appended** is this run's committed output, and **Final Size** / **Integrity** become authoritative after Stop validation. **Last Append** measures append completion, not an explicit disk flush.

**Integrity** shows `-` for an unselected file, **Pending** before validation, and **OK** or **Failed** after validation.

**Run caught up?** Check Log `[StartupExport]` / `[SnapshotExport]` completion lines for backlog progress, then compare **Failures** and **Recovered Failures** for delivery recovery. Neither signal alone proves that all data arrived. See [Run health](Log-Panel#run-health).

**Remote / non-local destinations:** Histogram lulls and **Failures** ahead of **Recovered Failures** are normal while soft outage / cooldown runs — watch [Database Capacity](#database-capacity) gauges. Wait / catch-up guidance: [Config - Monitoring remote database exports](Config-Panel#monitoring-remote-database-exports).

**Failures and recovery:** use index totals as the authoritative counts.

- **Failures** counts documents on their first failed database push. Later success does not subtract from it, and retry attempts do not inflate it.
- **Recovered Failures** counts failed operations subsequently acknowledged through the retry queue. An already-applied or superseded streaming revision can resolve a failure without adding another **Exported** write.
- **Outstanding** is roughly `Failures - Recovered Failures - Permanent Drops - Retry Drops`.
- **Retry Attempts** in Misc Stats counts retry sends. Log uses **INFO** for retry starts and recovery, and **WARN** for failed retries.

Traffic subrows show attributed failures/recoveries when available. A dash under Recovered Failures means recovery was only attributable to the index, or was ambiguous while session totals already balanced. Hover column headers for details.

**Unrecovered failures:** keep the current run active while retries catch up. Graceful Stop makes a bounded final drain, then reports undelivered work as **Permanent Drops** and discards it. A later Start does not resume that work.

If database pressure persists, a separate **Files-only NDJSON** run provides an importable fallback without adding destination load. See [File-only fallback](Config-Panel#file-only-fallback).

**Run boundary:** Stop preserves that run's final counters and peaks in the panel for review. A subsequent Start resets run-scoped tables, counters, peaks, queues, and request-pairing state before new work is counted. This does not clear the Log panel; Log retention is controlled separately from its own **Clear** action.

## Misc Stats groups

**Hover each row.** Parameter Integrity drill-down: [Reference — Parameter integrity messages](Reference#parameter-integrity-messages). `stats_snapshot` in OpenSearch: [Exporter stats_snapshot in OpenSearch](#exporter-stats_snapshot-in-opensearch) below.

Groups appear when relevant to the selected destinations:

- **Files** sections/rows only when the Files destination is selected.
- **Database** sections/rows only when the Database destination is selected.
- **Both** when both destinations are selected.
- **Traffic Spill** metrics (Overview **Traffic Spill Status** and the **Traffic Spill** detail group) show when live traffic export is relevant to the active sink(s).
- **Live HTTP Capture** and **Streaming Recovery** each have their own detail group when traffic export is relevant to Files and/or Database; they are not part of Overview.

Export pacing is automatic for all database destinations. A larger cluster can improve throughput; backoff, retries, and spill help preserve progress when capacity is constrained.

### Overview

First Misc Stats section. Row order:

| Row | Meaning | Color |
| --- | ------- | ----- |
| **Export Running** | Whether export is currently running. | **Yes** green / **No** red |
| **Soft Outage** | `Yes` while database pressure slows delivery. Database stays enabled. Clears after meaningful bulk/retry progress, not exporter log/stats writes alone; non-final exporter pushes can also pause. Repeated `401`/`403` uses separate Authorization Recovery. | **Yes** yellow and bold / **No** default font |
| **Authorization Failures** | `No` during normal operation; automatic authorization recovery shows the pause duration, retained backlog, and next probe. | Active pause yellow and bold / **No** default font |
| **Traffic Spill Status** | Live-traffic overflow valve: **Ready** (empty), **In use** (holds backlog), **Full** (cannot accept more; new live traffic rejected so earliest backlog is kept). Complements Soft Outage across all search destinations. | **Ready** / **In use** default font; **Full** red |
| **Database Exported Size** | Total bytes successfully exported to the search database this run (shown when Database is enabled). | Default font |
| **Files Exported Size** | Total bytes successfully written to the files destination this run (shown when Files is enabled). | Default font |

### Streaming Recovery

**Streaming Recovery** follows **Traffic Spill**, separately from Overview, and contains one **Status** row. It describes the observer—not whether connections ended or delivery completed. **Stopped** retains the last observer summary for review.

The same `Streaming Recovery` / `Status` appears in **Copy** and Stop's `misc_stats` summary when traffic export is relevant to either destination. `Not running` is the initial status. This group is not included in Exporter `stats_snapshot` documents.

| Counter | Meaning |
| ------- | ------- |
| `tracking=N/256` | Last active candidate count, including requests awaiting response/classification. After Stop this is a historical count, not retained active work. |
| `snapshots` | Immutable observations admitted to the traffic queue. Check File/Database Counts for actual destination success. |
| `cutoff` | Tracked candidates retired at their five-minute deadline, not confirmed completed responses. A candidate may expire before a usable response is read. |
| `capacity_checks` | Rejected candidate observations while tracking is full. Repeated checks of one row can increment this more than once; it is not a unique lost-request count. |
| `removed` | Tracked rows no longer returned by History. |
| `failures` | Observer initialization/read/preparation errors, separate from file/database write failures. |
| `snapshot_wire_bytes` | Sum of observed source response-body lengths across admitted stream revisions. Repeated full snapshots count again; omitted video bodies also contribute their observed length. This is not distinct traffic volume, serialized bytes, memory usage, or destination storage size. |
| `final_unread` | Tracked rows not refreshed during Stop's final pass, or `not_attempted`. Nonzero can mean missing response tails. Zero does not prove completion, full discovery, or successful delivery. This is a final-pass result, not a live backlog count. |

Streaming snapshots count under **Traffic → Proxy**, even with **Proxy History** unchecked:

- **Database** keeps the latest successfully indexed revision per `meta.capture.id`. **Exported** counts successful creates and replacements, not stored records.
- **Files** appends snapshots; **Written** counts successful appends. The largest `meta.capture.revision` for a capture is its latest observation.
- Two streams with five delivered revisions each can therefore mean ten writes per destination but only two database records. Independent callback records can also coexist.

Zero write failures does not prove complete coverage: retention, resource limits, Stop, or the five-minute deadline can prevent later observations. See [Streaming coverage](Reference#streaming-observations-and-coverage).

### Live HTTP Capture

This group appears when traffic export is relevant to Files and/or Database. Request receipts describe HTTP pairing only; **Live Bytes** and **Preparation Queued / Active** cover shared live HTTP and WebSocket preparation. These are capture-resource measures, not successful delivery totals or streaming-polling counters.

| Row | Meaning |
| --- | ------- |
| **Request Receipts / Limit** | Current payload-free request receipts against the shared **100,000-entry** limit for native Proxy and other live HTTP tools. A receipt lets a later response remain eligible in the same run, including after a request-only document was published. |
| **Peak Request Receipts** | Highest simultaneous receipt count in this run. |
| **Reclaimed Request Receipts** | Old pairing records removed under capacity pressure, after at least two minutes and completed request-only handling. A later response cannot be captured through that pair. Reclamation is lost eligibility—not proof that a response later arrived or a database/file write failed. |
| **Request Receipt Rejections** | New request admissions refused when the limit was full and no eligible receipt could be reclaimed. Rejection happens before request-body preparation; the exporter does not wait for capacity or hold traffic until a slot is available. |
| **Live Bytes / Limit (est.)** | Estimated reserved bytes for pending payloads, queued/active preparation, and prepared delivery. Includes room for later body representations, not total heap usage. A finishing worker from an older run can briefly retain its own reservation. |
| **Preparation Queued / Active** | Captures waiting for body preparation/delivery admission and the currently active preparation task. One worker runs at a time for an active run; this is separate from the downstream Traffic Queue. |

Receipts do not expire solely by age. As normal responses arrive, their pairing records are consumed. With many missing responses, **occupancy—not request rate—determines reclamation or rejection**.

Receipt count and live-byte limits are separate controls; neither caps total heap usage. Capture rejection and unexpected preparation failures also appear in destination failure totals and aggregate [Log notices](Log-Panel#pressure-and-overflow-lines).

Stop clears retained receipts while preserving the run's peak and pressure totals for review. A new run resets those totals. **Copy** output and Stop's `misc_stats` summary include the same group; periodic Exporter `stats_snapshot` documents do not include it. Request-only payloads awaiting response or timeout remain a separate **Pending Orphans** measure.

Pressure produces aggregate [Log notices](Log-Panel#pressure-and-overflow-lines), not one warning per request. Review these counters alongside file/database delivery results; zero write failures does not mean every request was admitted for capture.

### Database Session

**Database Session** summarizes delivery and recovery. **Count Basis** confirms that Stats, **Copy**, and Stop summaries use session counters; Stop does not query database `_count`. Authorization Recovery appears separately under Overview's **Authorization Failures**.

**Permanent Drops** is the total. **Permanent Drop Reasons** breaks it down as `reason=count`:

| Reason key | Meaning |
| ---------- | ------- |
| `max_fit_exceeded` | A search document remained larger than the absolute **5 MiB** bulk ceiling after deterministic structural fitting. |
| `mapping_or_validation_rejected` | A non-retryable mapping, parse, or validation rejection. |
| `stop_discard` | Bounded Stop/shutdown handling could not finish the document. |
| `destination_unavailable` | The configured database destination was unavailable or disabled before retry ownership could continue. |
| `other` | A permanent lifecycle path not covered by the stable categories above. |

The reason summary also appears in **Copy** and Stop's `misc_stats` JSON.

**Body Truncations** counts database operations with prefix-shortened fields; **Body Truncations by Index** identifies their indexes. Retries and repeated fitting do not count the same operation twice. Different streaming revisions count separately, although they replace one stored document. Files are never shortened by search fitting.

### Database Capacity

When a search database destination is active, Misc Stats includes a **Database Capacity** group (also in **Copy** clipboard text):

| Row | Meaning |
| --- | ------- |
| **Bulk Byte Budget** | Current adaptive bulk ceiling. Each database destination starts near **1 MiB**, falls toward **512 KiB** under hard pressure, and can grow toward **5 MiB** after healthy bulks. After Stop, shows the last active value. |
| **Snapshot Flush Cap** | Maximum parallel snapshot sends: **1**, **2**, or **3**. Drops under hard pressure and recovers with healthy delivery. After Stop, shows the last active value. |
| **Snapshot Build-Ahead** | Estimated memory reserved while building and delivering startup/periodic, Repeater, and streaming snapshots. Admission uses **64 MiB / 1,024 units**; reconciled estimates can exceed this, so it is not a hard heap cap. Stream snapshots then enter Traffic Queue/Spill. |
| **Cooldown Remaining** | Time left on the shared capacity cooldown before the next bulk send (`-` when idle). |
| **Pressure Streak** | Consecutive capacity events since the last successful bulk; drives cooldown escalation **5s → 15s → 30s → 60s**. |
| **Soft Outage Entries** | How many times soft outage was entered this run (false → true). Resets on **Start**. |
| **Capacity Events** | How many times the shared cooldown was extended this run. Resets on **Start**. |

Capacity pressure includes HTTP `429`/`502`/`503`/`504`, timeout / failed-to-respond transport failures, and per-item `circuit_breaking` / throttled results even on HTTP `200`. Mild per-item capacity is **per-index** (`scope=index`); hard gateway statuses remain **cluster-wide** (`scope=cluster`). Log cues: [Amazon OpenSearch signals](Log-Panel#amazon-opensearch-signals). Soft Outage Yes/No lives under [Overview](#overview).

### Traffic Spill

Spill holds **live traffic** that cannot fit the in-memory queue, then refills that queue for delivery. Soft Outage can cause spill by slowing delivery. Snapshot indexes do **not** spill to disk.

| Row | Meaning |
| --- | ------- |
| **Queue** | Spill-file backlog when the in-memory traffic queue is full (`N docs (X.X MiB)`). |
| **Oldest Age (s)** | Age of the oldest spilled document. |
| **Enqueued / Dequeued / Dropped** | Spill lifetime counters. Dropped includes documents rejected by spill admission and malformed spill records discarded during drain. |
| **Drop Reasons** | Three session totals, in order: new document rejected / requeue rejected / expired prune. Rejection includes capacity, low-disk and storage failures; the Stop reason map provides the detailed keys. |

**Full** means new live traffic is rejected to preserve the earliest backlog; older spill records are not evicted to make room. See Overview's **Traffic Spill Status**.

Unreadable or malformed spill records count as **Dropped**, with `parse_failed` / `read_delete_failed` in Log and `spill_parse_failed` / `spill_read_failed` in Stop's reason map. They are not included in the three fixed **Drop Reasons** totals.

Valid records after them can still drain. Check spill drops even when file/database failure counts are zero: discarded records never reach those writers. See [Pressure and overflow logs](Log-Panel#pressure-and-overflow-lines).

### Database Run Peaks

Peak depths/waits observed during the current export run (reset on **Start**):

| Row | Meaning |
| --- | ------- |
| **Peak Traffic Queue** | Highest in-memory traffic queue depth. |
| **Peak Traffic Spill** | Highest Traffic Spill file backlog. |
| **Peak Retry Queue** | Highest retry-queue depth. |
| **Peak Snapshot Chunk Target** | Highest snapshot chunk target. |
| **Peak Snapshot Flush (ms)** | Longest completed single snapshot chunk flush wall time. This is not the cumulative flush time for an entire reporter backlog. |
| **Peak Snapshot Build-Ahead** | Highest estimated snapshot reservation this run. It can exceed the admission envelope; compare it with current reservations and JVM heap, not a hard 64 MiB limit. Finishing older-run work keeps its charge until released. |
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

## Traffic and memory

Live HTTP and WebSocket payload preparation and delivery run in the background after capture. Capacity exhaustion rejects affected captures without waiting on Burp's traffic callbacks; check Log and failure/drop counters. HTTP streaming recovery has its own background observer and coverage limits. Video responses remain metadata-only in both destinations, separately from database **Body Truncations**.

### Resource phases and memory

| Phase | Typical behaviour |
| ----- | ----------------- |
| **Idle** (loaded, export stopped) | Stats dashboard refresh slows from approximately **3s** to **15s**. JVM memory can still fluctuate while export is stopped. |
| **Active export, moderate load** | A few hundred MiB above baseline, dominated by Burp snapshot reads and configured queue depth. |
| **Active export, heavy load** | Live HTTP and WebSockets share preparation limits; snapshots use separate build-ahead admission. Queues, retries, spill and bulk limits bound different work, not total JVM memory. Source API reads and temporary encoding/serialization allocations can exceed those estimates. |
| **After Stop** | Queues drain; connection pools close asynchronously. Committed JVM heap may remain elevated until the next GC cycle (OpenJDK behaviour). |
| **After unload** | Pools, schedulers, and session credentials are released; state resets for repeat-unload safety. |

### Managed temporary storage

- **Managed temp root:** Automatic, non-user-chosen exporter disk writes use one root named `{java.io.tmpdir}/burp-exporter`. Sensitive artifacts live below `instances/<instance-id>/projects/<project-id>/...`, not in shared flat spill directories.
- **Instance ownership:** each extension instance locks its private storage tree. Files/directories must be owner-restricted and must not be symlinks. Startup removes only abandoned, unlocked trees; it does not traverse a live instance's tree as abandoned data.
- **Spill path:** Current-run traffic overflow uses the active instance/project `spill` directory. Stop/unload discards it, and abandoned crash artifacts are discarded during a later safe startup; spill is never replayed into a new export run.
- **Managed disk cap:** Traffic Spill shares a **768 MiB** allowance per Burp project across concurrent extension instances. It is not a separate allowance for each instance, and is independent of the volume free-space rule below.
- **Low-disk rule:** every exporter file write must leave at least **1 GiB free** on the target volume. A write that would breach this reserve is refused, logged, and reported in the UI.
- **Sink-specific low-disk behavior:** If disk/file sink is the only active sink, low disk stops export and the control status reads `Stopped due to low disk space`. If OpenSearch remains enabled, local disk writes stop while OpenSearch export can continue; status identifies that only local disk writes stopped.
- **Current write surfaces covered by the guard:** traffic spill, transactional config export, JSON file creation, and exporter-managed temporary files. The Log panel has no save-to-file action.

### In-process memory guards

These guards help interpret the corresponding Misc Stats rows. Hover each row for control-specific detail.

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
| Snapshot pacing | EDT monitor lines in Log on tick budget miss |

### Memory observability surfaces

Misc Stats (**Overview**, **Database** / **Database Capacity**, **Traffic**, **Traffic Spill**, **Retry**, **Database Run Peaks**, JVM rollups) is the live surface. **Copy** exports File Counts + Database Counts + Misc Stats as plain text for bug reports. Dashboard is intentionally quiet when export is stopped.

### Heap-vs-RSS reconciliation

**Committed heap is not the same as live data.** The JVM may keep memory committed after allocations fall, then release it later. Compare **Heap Used / Max** and direct/mapped buffer pools with process RSS in Task Manager, Activity Monitor, or `top`/`htop`/`ps`.

If Burp's RSS grows while export is stopped, inspect these measures before assuming an exporter leak. Stats intentionally refreshes less often while stopped.

Misc Stats OpenSearch subgroups (Session, Traffic, Traffic Spill, Retry) help distinguish retained export work from a memory leak.

Retry behaviour and Log signals: [Log Panel — Export retries and outage](Log-Panel#export-retries-and-outage).

## Stop reconciliation

Graceful **Stop** attempts one final `stats_snapshot` when **Exporter → Stats** is selected and a destination remains enabled, within the remaining shutdown budget. It then validates Files artifacts and logs `[Stats] Session stop` JSON for `file_counts` (Files only) and `misc_stats`.

Stop does not emit `search_counts` or query database `_refresh` / `_count`.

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
| Permanent Drops after a second **Stop** | A second click force-aborts remaining shutdown work. Undelivered retries are discarded and counted as Permanent Drops. |

Under sustained gateway pressure, quiet charts and growing spill can be expected. Findings can also wait behind other snapshot sources; they do not use disk spill. More instance capacity or Serverless capacity units (OCUs) can improve throughput. For a separate importable export, see [File-only fallback](Config-Panel#file-only-fallback).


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

- Database IDs remain stable across retries and file re-import; each new export run creates new identities. See [Reference — Document identity](Reference#document-identity-dedupe-and-re-import) for the ID and streaming-version rules.
- Equal or older owned streaming revisions are acknowledged as already present or superseded. They do not add an **Exported** write, exported-byte credit, or new failure. If such an acknowledgment resolves previously queued work, **Recovered Failures** can increase without another **Exported** write; the original failure count remains.

- Even on a fresh destination index, stream replacements can make session **Exported** exceed `_count`. On reused indexes, earlier runs, manual imports, and other writers also affect logical totals. File snapshots and database records need not have matching counts.

**To validate delivery**, use Stats for successful writes and failures/recovery, then `_count` and a sample `_search` for stored data. For streams, inspect the capture ID, latest revision, and response content rather than expecting writes to equal stored records.

Counters reset on Start. In `stats_snapshot`, `indexes.<key>.exported` and `count` carry the same successful-write value.


## Exporter stats_snapshot in OpenSearch
With **Exporter** selected, periodic `stats_snapshot` documents go to `INDEX_BASE_NAME-exporter`. They include JVM usage, queues/spill, bulk activity, run peaks, and Sitemap filter totals for post-run analysis.

### Snapshot layout

Except for `event.summary`, these groups are under `event.data`. Sparse maps omit zero counters; file attribution is omitted when file export is off.

| Group | Contents |
| ----- | -------- |
| `jvm` | Heap, non-heap, thread and GC fields. |
| `export` | `running`, `batch_size` (shared batch size; Proxy History uses separate chunk sizing), `throughput_docs_per_sec_60`, optional `start_to_first_traffic_ms`, `bulk_target_batch_last`, and `bulk_attempted_docs_last`. |
| `indexes` | Per-index `count`, `bytes`, and optional `failures` for `traffic`, `exporter`, `settings`, `sitemap`, and `findings`. |
| `traffic` | `queue_size`, `queue_bytes_estimate`, `active_drain_batches`, `queue_drops`, `spill` (including abandoned `startup_discarded_count` / `startup_discarded_bytes`), optional `tool_source_fallback_hits`, and optional `last_live_bulk_duration_ms` (live drain only, not Proxy History snapshot time). |
| `traffic.attribution` | Sparse `opensearch` / `file` maps with `source` and `tool_type`; `source_failures` / `tool_type_failures` appear when traffic failures are nonzero. |
| `stats` | Nonzero counters, including sparse `permanent_drop_reason_counts` and `repeater_live_metadata_sources`. |
| `proxy_history_last_run` | After a backlog snapshot: `attempted`, `success`, `duration_ms`, `docs_per_sec`, `final_chunk_target`, optional `chunks`, `avg_chunk_docs`, `avg_chunk_bytes`, `build_wall_ms`, `build_cpu_ms`, `flush_ms`, and `build_workers`. |
| `event.summary` | `stats_snapshot`; this field sits outside `event.data`. |

### `stats_snapshot` field paths and example queries

Filter to stats documents with:

```json
{ "term": { "event.type": "stats_snapshot" } }
```

| Field path | Notes |
| ---------- | ----- |
| `event.data.indexes.traffic.count` | Successful traffic writes, including replacements |
| `event.data.indexes.traffic.bytes` | Bytes credited to successful traffic writes |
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
