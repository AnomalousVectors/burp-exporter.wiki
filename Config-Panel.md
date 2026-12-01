The **Config** tab selects what to export, where it goes, and starts or stops the run.

**First run?** Follow [Home — Quick Start](Home#quick-start). **Hover** labels, auth fields, and Index Fields trees for control detail. Sections below mirror the Burp UI when tooltips are not enough.

![Config tab overview](images/config-panel.png)

## After Quick Start

Config-tab steps Home does not cover:

1. **Cluster** — Local stack: [OpenSearch wiki — Home](https://github.com/AnomalousVectors/opensearch/wiki). Skip when a reachable endpoint already exists.
2. **Confirm in Log and Stats** — [Log Panel — Run checklist](Log-Panel#run-checklist); [Stats Panel](Stats-Panel) **Exported** counts and **Failures** vs **Recovered Failures**. For non-local Database endpoints, also follow [Monitoring remote database exports](#monitoring-remote-database-exports).
3. **Validate in OpenSearch** — [OpenSearch — Working with indexed data](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch); [OpenSearch Dashboards](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch-Dashboards) (`meta.indexed_at`; default `tool-burp-`*).



## Burp Suite Sources

Top Config card. Checkboxes (with `+` expanders where sub-options exist):

- **Settings** (Project / User sub-options)
- **Sitemap**
- **Issues** (severity sub-options; Findings index)
- **Traffic** (tool-source expanders: Proxy, Proxy History, Repeater, Repeater Tabs, and others)
- **Exporter** (log levels, Stats, Config)

**Video response payloads are not exported.** Requests, response metadata, and observed body length remain available, with an explicit omission reason in both Files and Database. This fixed policy applies to Traffic, Sitemap, and Findings HTTP evidence, not just streaming recovery; there is no checkbox or configuration override. See [Reference — video response bodies](Reference#video-response-bodies) for classification, omission fields, and size limits.

### Community Edition limits

On **Burp Suite Community Edition**, Config disables sources and traffic tools that the Burp Montoya API does not expose for that edition. Those UI limits follow the API surface rather than a separate exporter policy.

- **Issues / Findings** — Disabled (no findings index).
- **Traffic** — **Burp AI** and **Scanner** are disabled; other traffic tools stay available when **Traffic** is selected.



### Snapshot notes

- **Snapshots vs live** — Proxy History and Repeater Tabs run once at **Start**; Sitemap and Findings refresh on an interval while export runs; Proxy live WebSocket callbacks export frames observed during the run.
- `NULL` **and** `FALSE_POSITIVE` severities are not exported and do not appear in the UI.
- Snapshot backlog lines in the Log panel report `seen`, `exported`, and skip counts per source — handy when export scope is narrow.
- Findings, Sitemap, Proxy History, and historic Proxy WebSocket work share one ordered startup coordinator. Each source starts with a 50-item slice, targets about 15 seconds per completed slice, and adapts within 1-250 items from its own prepared-byte and throughput history. A completed slice that severely overruns the target can shrink the next allowance immediately; the current slice is never interrupted. Each source then yields to the next lane. Only one heavy snapshot engine run executes at a time, which bounds prepared-document memory while allowing every source to make progress.

### Live Proxy HTTP capture

**Traffic → Proxy** captures live exchanges during the current run, independently of retained History. **Proxy History** remains a separate startup snapshot; enabling live Proxy does not replay the backlog.

The exported pair is the **sent request after Burp request processing** plus the **original server response**, before later client-bound response edits or automatic modifications. Live Proxy capture uses native Proxy callbacks; other live HTTP tools use general HTTP callbacks. Explicit History snapshots use `finalRequest()` and the documented received server response.

For ordinary live Proxy HTTP observations, `burp.message_id` is the native Proxy callback ID, **not** the UI Proxy History number. Other live HTTP tools use their general HTTP callback IDs. Live Proxy HTTP reads `burp.proxy.listener_port` directly from its native callback. On callback documents, `burp.proxy.history_id`, the History edited flag, modification-stage arrays, and first-byte timing remain unavailable. Callback timestamps provide observed live timing. Explicit **Proxy History** exports retain their real row IDs and available row metadata. The separate streaming observations below also retain their own History row metadata; they do not add it to a callback document.

**Notes are strictly read-only.** Exported Notes retain the source text verbatim, including any marker-like text already present. Live capture does not depend on whether Burp records the exchange in History.

Documents use the ordinary traffic queue, Traffic Spill (**768 MiB per-project cap across instances**, plus a separate **1 GiB free-space reserve**), and destination retry paths.

See [Reference — source and field contract](Reference#live-proxy-capture-and-history-ids), [Stats — Traffic Spill](Stats-Panel#traffic-spill), and [Log — Live Proxy capture](Log-Panel#live-proxy-capture).

### Streaming live Proxy responses

Burp can deliver a streaming response to the browser without supplying the ordinary HTTP response callback. With **Traffic → Proxy** selected, a background observer therefore checks newly retained Proxy History rows for streaming responses. This is part of live Proxy capture, not an export of the existing History backlog. **Proxy History** can remain unchecked.

The observer exports the row's **final sent request and original server response** as currently available. Changed content produces increasing snapshot revisions. **Database keeps the latest successfully indexed revision of each stream capture**, replacing its earlier revision; **Files append every admitted snapshot that is successfully written**. A delayed retry cannot replace newer database content with an older revision. This behavior is automatic and does not add a configuration option.

Use `meta.capture.source` to filter the three live sources: `live_proxy_callback` for native Proxy capture, `live_http_callback` for other live HTTP tools, and `proxy_history_stream` for History-backed streaming observations. A Proxy callback record, including a request-only timeout, can describe the same exchange as a streaming snapshot; these sources remain independent rather than being joined by a guessed match. Separate retained rows, reconnects, and later export runs keep their own capture identities.

- **Observation window:** up to five minutes from request receipt, or until Stop/unload. Polling gradually slows from a five-second target to 10, 20, then 30 seconds. Quiet periods and heartbeats do not extend the deadline.
- **Resource limits:** one background worker tracks at most 256 candidates, favors the least recently read due exchanges, and slows further for large bodies or expensive Burp reads. Busy projects can have gaps in streaming coverage; review [Streaming Recovery](Stats-Panel#streaming-recovery) and capacity warnings.
- **Response completeness:** a quiet or unchanged body does not prove completion. Snapshots can contain only a prefix. The observation deadline stops export monitoring, not the connection or delivery to the browser. Bytes arriving afterward are not captured by this observer.
- **Burp retention:** streaming responses must remain accessible in History. If Burp does not retain a response, recovery cannot supply it. The independent live request path still applies; recovery does not invent a response or export a provisional held request as a sent request.
- **Streaming selection:** the observer recognizes `text/event-stream` from the original response header and reads the current Burp project streaming URL rules once at Start. Normal URL prefixes and advanced protocol/host/port/file regular expressions are supported. IP-range/CIDR rules are not supported. Unreadable or unsupported custom settings produce a warning and leave SSE-header recognition available. After changing custom rules, Stop and Start to refresh the selection.

The exporter does not change Burp's streaming settings, Notes, or traffic routing. The worker adds background API/serialization work but does not intentionally hold forwarding callbacks for History lookup. Use [Streaming Recovery](Stats-Panel#streaming-recovery) to distinguish observation progress from destination delivery.

#### How streaming polling slows down

Discovery and response refreshes share one worker, with slower polling as requests age and additional pacing for expensive reads. This controls observation work, separately from database cooldowns and delivery retries. See [Reference — polling and resource behavior](Reference#polling-and-resource-behavior) for the full schedule, discovery costs, and deadline handling.

#### Snapshot size and capture scope

Snapshots contain the **full currently selected request/response content**, not just new bytes. Database replacement avoids retaining a separate searchable document for each revision, but repeated writes still use bandwidth and indexing work; Files continue to grow with appended snapshots. Video response payloads are always omitted. The candidate cap does not bound body size. Earlier indexed separate revisions for the same stream remain as independent documents until deleted or reindexed; Start does not consolidate them. See [Reference — streaming observations](Reference#streaming-observations-and-coverage) for snapshot selection, byte costs, and capture limits.

This recovery path applies to **streaming live Proxy HTTP responses** only. It does not add streaming recovery to Repeater, Intruder, Scanner, or the other live HTTP tools. Existing WebSocket capture is a separate message-oriented path, not this History-body polling mechanism. Streaming recovery does not interpret application events, reconstruct media playback, or establish completion from an application-specific terminal message.

### Repeater Tabs

**Repeater Tabs** and **Repeater** are different Traffic sources:

| Source | Role |
| ------ | ---- |
| **Repeater Tabs** | One-time snapshot of open Repeater tabs at **Start** (historic tab contents). Off by default. |
| **Repeater** | Live traffic sent from Repeater while export runs. |

Burp does not expose Repeater tabs through the Montoya API, so Repeater Tabs capture is **best-effort**. On Start, the extension temporarily controls Burp's UI to walk request tabs and capture their contents, then restores the prior tool, selected tab, and collapsed or expanded groups on a best-effort basis. Walk duration grows with tab count; Burp UI interaction during the walk can be unreliable until it finishes. The in-app Repeater Tabs notice covers the same startup expectation. Walk and retry mechanics: [Contributor Guide — Implementation map](Contributor-Guide#implementation-map).

Document preparation and destination delivery continue in the background after tab capture; their remaining work does not require the UI walk to remain active. They share snapshot memory admission with other snapshot sources, so capture completion and delivery completion can occur at different times.

Exported pairs go to the traffic index with `tool=Repeater Tabs`. Exportable slots are top-level standalone tabs and child tabs inside Repeater groups; group containers and editor sub-tabs (Pretty, Raw, Hex, Render, Hackvertor, and similar) are not exported as Repeater tabs.

**Dedupe and metadata**

- Per-run **fingerprint** — SHA-256 over request bytes, response bytes, and Burp annotations — prevents exporting the same tab twice across a walk retry and editor rebinds.
- **Startup slot keys** — when Burp exposes a logical tab slot during the walk, two *visible* tabs with identical traffic can still export separately instead of collapsing into one document.
- **Tab / group labels** — best-effort `burp.repeater.tab_name` and `burp.repeater.tab_group` when readable headers exist; `null` is preferred over a guessed mismatch (common with identical concurrent Repeater tabs).
- **Export scope** — applied before queue admission; out-of-scope captures are skipped silently. A later **Start** with a wider export scope can include them.

**Log signals**

- `[StartupExport] Repeater Tabs:` — session open, per-pass capture counts, and capture/delivery summary. A nonzero `delivery_pending` count means tab discovery finished while destination delivery is still settling; the aggregate Traffic startup completion line refreshes those counters.
- DEBUG pass lines report containers, selection changes, capture counts, and unobserved slots. Container counts are traversal structure, not exported-tab counts. After an unsuccessful retry, one WARN reports remaining unobserved slots; available captures still export.
- TRACE `[RepeaterTabs]` — per-tab capture decisions when tab metadata is missing or ambiguous.
- Repeater Tabs startup captures do not appear in the `[LiveTraffic]` Stop summary (live tools only).

### Repeater metadata troubleshooting

Repeater TRACE fields:

- `startupSession` ties one Repeater Tabs startup walk together across scheduling, per-tab observations, and pass summaries, separating one Start cycle from another in long logs.
- `metadataSource` identifies which signal supplied tab/group labels:
    - Repeater Tabs: `startup_slot` means a logical startup tab slot was available, so identical traffic in two visible tabs can still export twice; `startup_fingerprint` means dedupe/capture used only the request+response+annotation fingerprint.
    - Live Repeater: `request_identity`, `request_hash`, and `exchange_hash` are tracker-based signals; `ui_fallback` means the tracker had no confident match and the current UI selection was consulted; `request_stage_reuse` means response-stage export reused earlier confident request-stage metadata; `ambiguous_null` means Burp exposed multiple plausible recent matches and the exporter left tab/group fields empty instead of guessing.
- The Stats **Repeater Metadata Sources** row and exporter `stats_snapshot` documents summarize live `metadataSource` counts in aggregate when a run cannot be reproduced but the TRACE vocabulary still shows which path dominated.
- `captureKey` / `fingerprint` — slot vs fingerprint dedupe for Repeater Tabs (above). TRACE may also show `capturePath` (`request_editor`, `response_editor`, `context_menu`).
- Startup summary lines may include `alreadyCapturedSlotHighlights`, a coalesced roll-up for repeated duplicate-slot observations that would otherwise spam the same TRACE line. The detailed per-observation TRACE still emits for the first few repeats per slot/path.
- Concurrent live gaps are expected when Burp exposes neither a stable request object identity nor a unique request/exchange byte pattern. Swing inspection is only a best-effort current-selection view, so the exporter prefers `ambiguous_null` over reusing whichever tab happened to be focused later.

### WebSocket export paths


| Path                          | Source selection                     | Delivery                                 |
| ----------------------------- | ------------------------------------ | ---------------------------------------- |
| **Proxy History WebSocket**   | Proxy History                        | One-shot bulk on **Start**               |
| **Proxy live WebSocket**      | Proxy                                | Proxy callback → traffic queue            |
| **Other tools live**          | Repeater, Intruder, etc. (not Proxy) | Live handler → traffic queue             |


Historic Proxy WebSocket rows are exported only when **Proxy History** is selected; selecting **Proxy** alone does not replay old WebSocket History. Live Proxy frames are exported only while **Proxy** is selected and the run is active. The non-Proxy live handler skips duplicate Proxy registrations. Scope-filtered frames are skipped silently.

Live Proxy WebSockets use matching upgrade-handshake metadata to obtain `burp.proxy.listener_port` on a best-effort basis. Missing or ambiguous matches leave the port empty without preventing frame export. Burp-originated tools such as Repeater have no ingress Proxy listener, so the field remains empty. See [Reference — WebSocket listener ports](Reference#websocket-listener-ports) for matching limits and connection lifetime.

Live message capture attaches once Start finishes destination setup and the run is ready; it does not wait for the History backlog to finish exporting. Capture detaches when export stops or the corresponding source is deselected. Restarting export can resume capture on still-open connections observed since the extension loaded; a reconnect is not required for those connections. Connections already open when the extension loads are not discovered retroactively; reconnect them for live capture.

Messages exchanged while stopped are not replayed by live capture. Stop does not close WebSocket connections; a message already inside a Burp callback may still finish. A [detachment warning](Log-Panel#live-websocket-capture) means Burp may still invoke a forwarding handler even though export observation has stopped.

**Known Burp limitation:** live WebSocket text handling can alter non-ASCII payloads in both directions, affecting the application traffic as well as exported content. Compressed text messages can be affected even when their uncompressed content is ASCII. Binary messages use a separate byte-based path. Review [Reference — WebSocket text fidelity](Reference#websocket-text-fidelity) before capturing applications that depend on these payloads. Live Proxy and live Repeater/other-tool capture remain available; the exporter does not apply a speculative text-encoding repair.

## Export Scope

Second card: **Burp Suite's**, **Custom** (up to 100 host or regex rows), or **All**. The custom grid supports plain strings and regex (toggle per row, live validation). Scope applies together with the selected sources and destinations from **Start** onward.

## Index Fields

**Index Base Name** plus per-index field trees (Settings, Sitemap, Findings, Traffic, Exporter). Hover the base-name field and every section/leaf for suffixes, date variables, tri-state groups, and field paths. Resolved names are fixed for the run from **Start** until **Stop**. Default is `tool-burp` (blank also falls back to `tool-burp`), so traffic lands in `tool-burp-traffic`; examples below use `INDEX_BASE_NAME` as the placeholder for the run's resolved base.

### Body Content-Encoding decompression

**User-facing feature** on traffic, sitemap, and findings HTTP shapes. Hover **Fields** tooltips on `body.b64`, `body.decoded_b64`, `body.content_encoding.*`, and `body.text` for control detail.

- **Captured wire bytes**, when included by the body policy and field selection, stay in `body.b64`; `body.length` records the observed captured length. Use this representation for exact replay. Files are not shortened by database pressure fitting. Video response payloads are omitted in both destinations; [omission metadata](Reference#video-response-bodies) makes that explicit.
- **Deepest decoded bytes** land in `body.decoded_b64` after at least one declared `Content-Encoding` layer is removed. Successful outer-layer work is retained even if a later layer is unsupported, malformed, exceeds the expansion bound, or the result is still binary.
- **Encoding-chain evidence** records decode-order tokens in `body.content_encoding.applied` and unapplied tokens in `.remaining`; `.complete` is true only when every non-identity declared layer was removed. Up to **8 layers** are attempted, with an **8 MiB expanded-output cap per step**. Supported tokens: `gzip`, `x-gzip`, `deflate`, `br`, `zstd`, `compress`, and `x-compress`; `identity` is ignored.
- **Agent-readable text** lands in optional `body.text` only when the deepest decoded bytes are classified as textual (skipped for most `image/*`, `audio/*`, `video/*`, `font/*`, and `model/*`; `application/octet-stream` is considered only when `Content-Encoding` is present). Included binary payloads remain available in Base64 even when text is null.
- **Request-only gzip magic sniff** when no `Content-Encoding` but declared form/multipart and wire starts with `0x1f 0x8b`.
- **Supplements** `request.parameters` BODY rows from decompressed urlencoded forms when Burp returns none.
- **Parameter integrity** — Burp-provided parameter strings are preserved as returned. For form parameters derived by the exporter, whitespace and the declared supported charset are respected; malformed escapes remain literal, and an undecodable component retains its encoded spelling without discarding other parameters. These searchable fields do not replace the captured body bytes.
- **Database pressure fitting** can prefix-truncate body/payload and other large fields only when a prepared search document exceeds the current bulk byte budget. The indexed document sets `meta.search_truncated=true` and affected objects set `truncated=true`; body/payload length fields retain the original captured length. Files keep the full original document.

### Indexes and population

Indexes are created on **Start** with **fixed, bundled mappings** (not user-editable). The **Fields** panel controls which fields appear in exported documents (`_source`); it does not change the index schema.


| Index                        | When populated                                                                                           | Notes                                                                                                 |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **INDEX_BASE_NAME-exporter** | On **Start**; stats every 30s (configurable); log events when selected levels match                      | Selected config snapshots, `stats_snapshot`, and log events. Requires **Exporter** and an enabled destination; supports **Files** and/or **Database**. |
| **INDEX_BASE_NAME-traffic**  | Live tool traffic; startup snapshots (Proxy History, Repeater Tabs); Proxy WebSocket History + live callbacks | Only selected traffic tools. Scope applied before queue. `tool` field identifies source.              |
| **INDEX_BASE_NAME-settings** | On **Start**; re-export on change (30s check)                                                            | Project/User sub-options. Requires **Settings** source.                                               |
| **INDEX_BASE_NAME-sitemap**  | On **Start**; 30s poll for new in-scope rows                                                             | Per-run dedupe by entry fingerprint. Requires **Sitemap** source.                                     |
| **INDEX_BASE_NAME-findings** | On **Start**; 30s poll for new in-scope issues                                                           | Severity sub-options; `FALSE_POSITIVE` / `NULL` never export. Disabled on Community Edition (see [Community Edition limits](#community-edition-limits)).                    |


**Upgrade / schema mismatch:** If indexes were created under an older extension version, delete affected indexes and **Start** again so **Start** recreates them with current mappings (including `body.b64`, `body.decoded_b64`, `body.content_encoding.*`, and optional `body.text`).

**Source sub-options (Config panel)**

- **Settings:** Project, User.
- **Traffic:** Proxy, Proxy History, Repeater, Repeater Tabs, Scanner, Intruder, Extensions, Burp AI, Sequencer. Scope (`All`, Burp Suite, Custom) applies before queue. Proxy History = one-shot on **Start**; Repeater Tabs = best-effort startup snapshot; live tools stream during the run. **Extensions** excludes traffic to the configured OpenSearch URL (same host/port).
- **Issues:** Critical, High, Medium, Low, Informational.
- **Exporter:** log levels, **Stats**, **Config** (`Stats` interval defaults to 30s).

**Orphaned requests (traffic):** Eligible requests from selected live HTTP tools with no response after approximately **120s** export as request-only documents (`response.status.code == 0`, `response.status.description == "No response"`). Pending requests are checked every **30s**, so this is not an exact export deadline.

Request-only publication does not normally end late-response capture. The extension retains a small, payload-free receipt so a later response can still export its full pair in the same run. Receipts share a **100,000-entry limit** across live Proxy and the other live HTTP tools. Only capacity pressure can reclaim an old receipt, after at least two minutes and after its request-only handling finishes. If none can be reclaimed, new callback capture is rejected without waiting for capacity. This does not pause Burp traffic or change the five-minute streaming observation window. Review [Stats — Live HTTP Capture](Stats-Panel#live-http-capture) for occupancy and pressure totals, and [Reference — late responses](Reference#delivery-lifecycle-and-validation) for the limits.

Schema source for contributors: [search/mappings](https://github.com/AnomalousVectors/burp-exporter/tree/master/src/main/resources/search/mappings).

## Destinations

No cluster yet? [OpenSearch wiki — Home](https://github.com/AnomalousVectors/opensearch/wiki) (Docker, password, TLS). For **Trust pinned certificate**, import the certificate presented by the API server: the example stack's `opensearch.pem`, not its `root-ca.pem` CA certificate. See [TLS certificates](https://github.com/AnomalousVectors/opensearch/wiki#tls-certificates). A pin must match the server's leaf certificate exactly; replace the imported pin when that certificate changes.

Available destinations are **Files**, **Database** (**Amazon OpenSearch**, **Elasticsearch**, or **OpenSearch**, in that UI order), or both. One database destination is active at a time. Path, format, disk-limit, auth, and TLS labels provide additional detail on hover.

**Test Connection** sits under the Database block (visible when a database destination is selected). It probes the current URL and in-memory credentials; Amazon OpenSearch may prompt for Deployment type when the endpoint cannot be auto-detected.

**Files** — On-disk export under a chosen root. **Start** preflights the path. Format choice, append behaviour, and re-import rules: [Formats](#formats).

**Database** — One search destination at a time. The **Base URL** is an absolute HTTP or HTTPS root endpoint only (scheme, host, optional port `1-65535`); a trailing `/` is removed. Paths, query strings, fragments, and embedded credentials are rejected — for example `https://opensearch.url:9200` is valid, while `https://host.example/prefix` or `https://user:pass@host.example` is not. Auth modes depend on endpoint type ([Auth type filtering](#auth-type-filtering-by-endpoint)). Secrets stay in session memory only; re-enter after restart. Non-secrets survive **Import Config** / **Export Config**.

Use the database's final root URL directly. Test Connection and database exports do not follow HTTP redirects, including redirects on the same host, so credentials and exported content are not forwarded to a different URL. A redirect is reported as an HTTP `3xx` failure; update **Base URL** to the final endpoint before retrying.

### Monitoring remote database exports

When **Database** targets a **non-local** endpoint (Amazon OpenSearch, a remote OpenSearch/Elasticsearch cluster, Elastic Cloud, and similar — anything that is not a local lab stack beside Burp), monitor the run actively:

1. **Log** — watch **WARN** and **ERROR** (capacity pressure, soft outage, auth rejection, permanent drops). Level filters and search help under load.
2. **Stats histograms** — throughput charts often lull or go quiet during shared cooldowns, flush-slot waits, or soft outage. That is intentional pacing, not a hung export. Correlate long gaps with Misc Stats **Peak Cooldown Wait (ms)** and **Peak Flush Slot Wait (ms)** under [Database Run Peaks](Stats-Panel#database-run-peaks).
3. **Failures** vs **Recovered Failures** - the main catch-up signal. **Failures** can climb while the destination is under pressure; **Recovered Failures** rises as the retry drain succeeds.

Resource limits on the destination are handled as gracefully as possible: shared backoff/cooldown, smaller bulks, soft outage, and retry queues — instead of hammering a struggling cluster. Shared AIMD capacity control applies across OpenSearch, Amazon OpenSearch, and Elasticsearch. The endpoint may take a while to accept traffic again. While Config still shows Running, the exporter remains active and continues pacing toward recovery.

Every adaptive search destination starts conservatively near a **1 MiB** bulk budget with one snapshot flush in flight. Healthy completed bulks can grow toward **5 MiB** and up to three in-flight snapshot flushes; hard `429`/`502`/`503`/`504` or transport pressure immediately floors the budget near **512 KiB** and serializes flushes until healthy progress is re-established.

Under prolonged gateway pressure, **Soft Outage** can coincide with a rising **Traffic Spill** status when live traffic outpaces the slowed drain. Soft Outage paces the destination; Traffic Spill absorbs that live-traffic overflow until it is **Full**. When Traffic Spill is **Full**, new live traffic is no longer accepted so the earliest backlog stays contiguous (not drop-oldest). Snapshot indexes (findings/sitemap/settings) do not use disk spill.

Capacity scope cues in the Log:

- Mild per-item capacity pressure is **per-index** (`scope=index`).
- Hard gateway statuses (`429` / `502` / `503` / `504`) remain **cluster-wide** (`scope=cluster`).

During Stop drain, shared cooldown waits are capped at **2 seconds** so shutdown can finish. Graceful **Stop** aims for about a **20 second** wall-clock budget; any retries still undrained at the deadline become **Permanent Drops** in the Stop summary (not silent loss). A second **Stop** click remains a force-abort.

Exporter log/stats single-document pushes do **not** clear Soft Outage or shared AIMD alone. Soft Outage / hard cooldown can pause non-final exporter pushes so tiny exporter successes do not reopen a still-sick destination.

Wait until:

- Startup/snapshot backlog lines in the Log show complete for the selected sources, **and**
- **Failures** has caught up with **Recovered Failures** (outstanding near zero aside from known Permanent Drops / Retry Drops).

On large remote runs this is often **much longer than five minutes**. A short quiet stretch - or Failures ahead of Recovered for a few minutes - commonly reflects the backlog and retry drain catching up.

Auth failures (`401`/`403`) are different: repeated failures pause Database in **Authorization Recovery** and retain queued work while automatic probes look for valid credentials. This can clear when a credential source refreshes; otherwise, restore the affected credentials ([Credential lifetime](#credential-lifetime-and-mid-run-auth-failures)). Capacity detail: [Stats - Overview](Stats-Panel#overview), [Stats - Database Capacity](Stats-Panel#database-capacity), [Stats - Traffic Spill](Stats-Panel#traffic-spill), [Log - Run health](Log-Panel#run-health), [Amazon OpenSearch signals](Log-Panel#amazon-opensearch-signals).

#### File-only fallback

After a few **Stop** / **Start** recovery cycles, a remaining gap between **Failures** and **Recovered Failures** can be handled with a Files-only **NDJSON** run (JSONL is not a Bulk API format). This path avoids adding export load to a pressured Database destination and leaves upload timing and request sizing for a period when the cluster has headroom ([Formats](#formats), [Manual Bulk API upload](#manual-bulk-api-upload)).

#### Amazon OpenSearch on AWS EC2

Tested on **t3.small.search**. Under capacity pressure the exporter paces via soft outage (above) rather than overwhelming the cluster. If retries still leave a gap, use [File-only fallback](#file-only-fallback).

### Formats

Each run uses one file format:

- **NDJSON** (`.ndjson`) - Bulk API-compatible output. Each document is two lines: an `index` action carrying a client-generated `_id`, then the document body. Streaming recovery revisions share their capture's `_id` and include `version` / `version_type: external` action metadata so an import can preserve latest-only replacement. Ordinary documents retain their own operation IDs. A later export run creates new identities and appends new pairs. See [Reference — document identity](Reference#document-identity-dedupe-and-re-import).
- **JSONL** (`.jsonl`) - local analysis output: one JSON object per line with no bulk action metadata. It is not directly accepted by the Bulk API.

The exporter writes one append-only file per selected logical index, does not rotate files, and leaves user-selected export roots separate from its managed spill directory. Stopping before archiving or handing files to another process leaves a complete, stable artifact. During a run, the exporter locks the normalized output directory and verifies each selected file's identity and expected size. External deletion, replacement, truncation, or growth fails Files closed; a configured Database destination may continue.

### Manual Bulk API upload

After a successful Files export, upload and destination administration are outside the Burp extension. The extension guarantees line-valid Bulk NDJSON, stable action IDs within the exported file, and final artifact integrity; the user chooses request batching, authentication, retries, index lifecycle, and capacity settings appropriate for the target service.

For a successful upload:

- `.ndjson` files go to their matching `/{index}/_bulk` endpoint; `.jsonl` has no Bulk action metadata, and the NDJSON action line intentionally omits `_index`.
- A destination index with compatible mappings preserves Burp Exporter field shapes without relying on dynamic auto-creation.
- Splitting or batching retains complete action/document pairs and the final newline.
- Preserve streaming actions' `_id`, `version`, and `version_type`. Replaying an equal or older revision can return an item-level HTTP `409` version conflict because the destination already holds that revision or a newer one; inspect individual results rather than treating every conflict as a lost document. This is different from an authentication, mapping, or other ingestion error.
- The Bulk API response-level `errors` field and item errors report ingestion problems; `_count` and a spot `_search` provide destination-side validation.
- Large files can be divided into smaller requests to fit service or proxy limits. Vendor examples often use small files, and managed services publish separate production batching and request-size guidance.

Destination-specific references:

- [OpenSearch Bulk API](https://docs.opensearch.org/latest/api-reference/document-apis/bulk/) - NDJSON shape, final newline, `Content-Type`, `--data-binary`, item errors, and request options.
- [Amazon OpenSearch Service: Upload data for indexing](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/gsgupload-data.html) - introductory file upload with fine-grained Basic authentication; explicitly scoped to small test data.
- [Amazon OpenSearch Service: Indexing data](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/indexing.html) - production ingestion and signed-request guidance.
- [Amazon OpenSearch Service Lens: Evaluate bulk request size](https://docs.aws.amazon.com/wellarchitected/latest/amazon-opensearch-service-lens/aosperf06-bp02.html) - managed-service starting guidance of roughly 3-5 MiB per bulk request.
- [Elasticsearch Bulk API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-bulk) - Elasticsearch NDJSON requirements and curl file submission.

Authentication also belongs to the destination workflow: OpenSearch and Elasticsearch use the method accepted by that cluster; Amazon Hosted may use fine-grained Basic or IAM SigV4, while Amazon Serverless uses IAM SigV4. See [Signing HTTP requests to Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/request-signing.html).

### Database destination UI and auth

In-app **Auth type** dropdown tooltips list vendor documentation as plain text (not clickable in Burp). Clickable equivalents:

#### OpenSearch auth references


| Auth type        | Documentation                                                                                                                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **API key**      | [OpenSearch API keys](https://docs.opensearch.org/latest/security/access-control/api-keys/)                                                                                                                |
| **Bearer token** | [JWT authentication](https://docs.opensearch.org/latest/security/authentication-backends/jwt/), [Authentication tokens](https://docs.opensearch.org/latest/security/access-control/authentication-tokens/) |
| **Certificate**  | [Client certificate authentication](https://docs.opensearch.org/latest/security/authentication-backends/client-auth/)                                                                                      |
| **Basic**        | [Basic authentication](https://docs.opensearch.org/latest/security/authentication-backends/basic-authc/)                                                                                                   |




#### Amazon OpenSearch auth references


| Auth type               | Documentation                                                                                                                                                                                                                                             |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **IAM SigV4 — Profile** | [Signing HTTP requests to Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/managedomains-signing-service-requests.html)                                                                                    |
| **IAM SigV4 — Static**  | Same signing doc as Profile                                                                                                                                                                                                                               |
| **Basic**               | [Fine-grained access control](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html), [OpenSearch Dashboards on Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/dashboards.html) |
| **None**                | Unsigned data-plane requests; deployment context below                                                                                                                                                                                                    |


##### When Amazon OpenSearch `None` is appropriate

`None` sends no authentication header. It is a specialized option for a Hosted domain whose data plane intentionally accepts unsigned requests because access is enforced outside OpenSearch—for example, a VPC-only or tightly IP-restricted deployment using network trust, or an upstream reverse proxy that accepts the connection and injects/signs the credentials used toward Amazon OpenSearch.

`None` does **not** configure a forward proxy, provide custom proxy headers or cookies, or bypass IAM/fine-grained access control. A reverse proxy that expects Basic, bearer, API-key, or client-certificate authentication is represented by the corresponding auth type. Amazon OpenSearch Serverless accepts IAM SigV4, and AWS service configuration API calls remain signed even when the selected data-plane auth type is `None`.



#### Elasticsearch auth references


| Auth type        | Documentation                                                                                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **API key**      | [Elasticsearch API keys](https://www.elastic.co/docs/deploy-manage/api-keys/elasticsearch-api-keys)                                                         |
| **Bearer token** | [Token-based authentication services](https://www.elastic.co/docs/deploy-manage/users-roles/cluster-or-deployment-auth/token-based-authentication-services) |
| **Certificate**  | [PKI realm](https://www.elastic.co/guide/en/elasticsearch/reference/current/pki-realm.html)                                                                 |
| **Basic**        | [HTTP/REST client security](https://www.elastic.co/docs/deploy-manage/security/httprest-clients-security)                                                   |




### Auth type filtering by endpoint

- **Amazon OpenSearch Serverless** (`.aoss.`) — IAM SigV4 Profile/Static only (no Basic/None).
- **Elastic Cloud Serverless** — API key / Bearer only.
- **Hosted Amazon OpenSearch** (`.es.`), self-hosted OpenSearch, upstream OpenSearch, and hosted Elasticsearch — full auth set per destination (including **Basic** where the cluster supports it).

For Amazon OpenSearch Serverless, index setup adapts the bundled `5s` refresh interval to the service minimum of `10s`. Other deployments retain the bundled value. Start also reads one Serverless index inventory before creating selected indexes, which avoids expected not-found probes for indexes that are not present yet.

OpenSearch, Amazon OpenSearch, and Elasticsearch each show only the credential fields relevant to the selected auth type. **Test Connection** appears on the selected database row only.

### Credential and TLS field layout

- Credentials sit under **Auth type**; **TLS mode** stacks below (HTTPS only, after the URL field loses focus).
- Sensitive fields (password, API key, bearer token, client-key passphrase) include an inline eye toggle and stay session-only.
- Credential values are opaque: leading/trailing whitespace and punctuation are preserved exactly rather than normalized. Empty required values still mean "not configured."
- Imported pinned certificates and client certificate/private-key files are limited to **10 MiB per file**, which is comfortably above normal certificate and key sizes while bounding accidental or hostile input. Imported bytes stay in session memory and temporary parse artifacts are removed.
- Pinned server certificates are read and validated in the background so the Config panel remains responsive. Within each destination, the latest pin selection takes precedence; a failed import leaves its previously accepted pin in place. Unloading the extension or replacing the configuration prevents an older, still-running pin import from applying afterward. Importing a pin does not select a different authentication or TLS mode.
- Default Amazon auth is **IAM SigV4 — Profile** (dropdown order: Profile, Static, Basic, None).

The database clients own their transports, connection pools, destination authentication, and TLS/mTLS settings; they do not inherit Burp's upstream proxy or TLS configuration. AWS Profile authentication can also contact AWS credential services or use profile-defined credential sources. Static SigV4 signing itself does not transmit the exported payload to a credential service.

### Credential lifetime and mid-run auth failures

- **IAM SigV4 — Profile** uses an SDK credential provider reused within the active export run while the selected profile files and settings remain unchanged. Each signed request obtains credentials from that provider; cached temporary credentials are refreshed by the SDK when supported. SSO, assume-role, or `credential_process` profiles can renew without pasting a new session token when their underlying authentication and refresh succeed. Changing profile files/settings or starting a new run replaces the provider.
- **IAM SigV4 - Static** with a session token does **not** renew. Profile, or Static keys with Session Token blank, are better suited to multi-day or unattended Amazon runs.
- **Bearer tokens** (OpenSearch / Elasticsearch) are the same short-lived paste class. API key, when available, or Basic generally suits longer runs.
- Burp does **not** implement STS AssumeRole auto-refresh.
- When a Static session token or Bearer token field is non-empty, the Config UI shows an inline elevated-risk warning; Test Connection / Start emit a non-blocking WARN (export is not aborted).
- Field tooltips note that expired credentials can cause push failures, retry/outage handling, and — when the live traffic in-memory queue is full — protected per-instance spill files under the managed temporary-storage root (spill is the general backlog overflow path, not unique to auth expiry).
- API key TTL and certificate expiry are not specially warned. Credentials that outlast the expected run reduce the chance of an authorization pause.
- Mid-run HTTP 401/403 bulk failures log an authentication-rejected hint. After repeated failures, Database enters **Authorization Recovery** instead of disabling the destination or stopping the run. Database sends and snapshot production pause, queued retry documents remain retained, and automatic probes retry with increasing backoff. Files continue normally when enabled.
- After authorization returns, the exporter revalidates selected index settings and mappings. If the cluster UUID changed or selected indexes had to be recreated, it replays reproducible Settings, Findings, Sitemap, Proxy History, and historic Proxy WebSocket snapshots to Database only; Files are not duplicated. Live traffic and retained retries then resume.
- If an Amazon endpoint does not clearly indicate hosted (`.es.`) or serverless (`.aoss.`), Test Connection posts a status message and reveals a **Deployment type** selector that flashes red once before settling to a subtle red border.



### TLS trust modes

OpenSearch, Amazon OpenSearch, and Elasticsearch share the same destination-scoped TLS mode model (HTTPS endpoints only):


| Mode                         | Behaviour                                                                |
| ---------------------------- | ------------------------------------------------------------------------ |
| **Verify**                   | JVM/system trust store plus hostname verification                                                   |
| **Trust pinned certificate** | Imported server certificate plus hostname verification                                              |
| **Trust all certificates**   | Disables server-certificate and hostname verification (lab testing only) |


For Elasticsearch Test Connection, these trust modes apply across Basic, API key, bearer token, certificate, and None authentication. Certificate authentication also presents the configured client certificate/key, including RSA PKCS#1 PEM keys from common local test tooling.

## Config Control

Bottom card: **Import** / **Export** configuration, **Start** / **Stop**, status text, and the run indicator. Hover **Start** and **Stop** for graceful shutdown, force-stop on a second click, spill behaviour, and mid-run destination disable.

### Configuration import and export

Hand-edited JSON may contain unrecognized keys. Import **warns and continues** for most unknowns (yellow Control status + Log `[Config]` skips). Clean imports confirm in status and Log. Tables below are the full rules.

#### Export omission rules

- `**dataSources`:** omit when every source for the current Burp edition is selected; when only some are selected, write an inclusion array in stable order (`settings`, `sitemap`, `findings`, `traffic`, `exporter`). Missing `dataSources` on import means all sources for that edition; `[]` means none selected.
- `**dataSourceOptions`:** omit when every branch matches defaults (all settings sub-options, edition traffic-tool defaults with Repeater Tabs off, all severities, all exporter sub-options, default stats interval). When only one branch differs, export only that branch's inclusion array. Missing branch keys on import mean that branch's defaults; present `traffic: []` means no traffic tools.
- `**exportFields`:** omit when every index has all toggleable fields on; when any index differs, write only those indexes (inclusion arrays). Indexes not listed mean all optional fields on for that index. Empty `[]` for one index disables optional fields for that index only. Exclusion lists are not used.



#### Import hard failures

Import is bounded to **10 MiB** of valid UTF-8, **64** JSON nesting levels, **65,536 characters** per JSON string, and **100 custom-scope entries**. A limit violation rejects the complete import without applying partial state; the UI uses the same custom-scope count limit.

Import stops and the Config status shows an error when any of these apply:


| Condition                             | Example                                                                                  |
| ------------------------------------- | ---------------------------------------------------------------------------------------- |
| Invalid JSON                          | Truncated file, wrong root type                                                          |
| Flat sink keys at wrong nesting level | `sinks.filesEnabled`, `sinks.fileLimits.*`, `sinks.openSearchTlsMode` at the wrong level |
| Wrong JSON types                      | `sinks.files` as a string                                                                |
| Invalid OpenSearch `auth.type`        | Unknown type string                                                                      |
| Incompatible auth field mix           | `Basic` with `apiKeyId`, `None` with `certPath`, etc.                                    |


Error messages name the expected nested shape (`sinks.files`, `sinks.database`, `sinks.database.openSearch.*`, `sinks.files.limits.*`).

#### Import warn-and-continue

Import applies recognized settings and lists skipped items when any of these apply:


| Kind                         | Example                                                                      |
| ---------------------------- | ---------------------------------------------------------------------------- |
| Unknown object key           | Top-level `unknownTopLevel`, `sinks.unknownSinkFlag`, unknown `ui.log` child |
| Unknown list value           | `dataSources`: `unknown_source`; `dataSourceOptions.traffic`: `unknown_tool` |
| Unknown export field         | `exportFields.traffic`: `request.body.removed`                               |
| Unknown export index         | `exportFields.unknown_index`                                                 |
| Unsupported file format      | `sinks.files.formats`: `xml` (only `jsonl`, `bulkNdjson`)                    |
| Unrecognized scope shorthand | `scope`: `["custom_only"]` (falls through to custom handling when possible)  |
| Edition stripped             | Community: `findings` source, `scanner` / `burp_ai` traffic tools            |




### Control actions

**Export Config** — Writes current non-secret settings to a JSON file on an owned background worker. Existing files require explicit replacement confirmation. The write is transactional: content is prepared in a uniquely named sibling temporary file and then atomically replaces the destination when supported, so an interrupted preparation does not truncate the prior file. Only the newest control action may update the Config status, and extension unload cancels outstanding callbacks.

**Import Config** — Applies non-secret settings from a JSON file and lists skipped unknown keys in the status bar and Log panel.

**Configuration lifetime** — Stop leaves the current Config choices in place so the same loaded extension session can be started again deliberately. Unloading/reloading the extension or restarting Burp returns the UI to defaults; **Export Config** preserves non-secret choices for later reload. Secrets and imported certificate/key bytes are never included in that file.

**Start** - Validates index naming and destinations, creates indexes, runs startup snapshots for selected sources, and starts live reporters for the run. If a selected index already exists, Start compares its live shard, replica-allocation, refresh settings, and required mapping fields with the bundled index definition. Extra dynamically discovered mapping fields are allowed. A confirmed incompatible index prevents **Database** from starting without changing or deleting data. If **Files** initialized successfully, export continues with Files alone; otherwise Start returns to **Stopped**. Database export can start after the settings are aligned or the index is recreated. If a least-privilege database principal can use the index but receives HTTP 401/403 specifically when reading `_settings`, Log warns and Start continues without the optional settings/mapping compatibility check.

**Stop** — First click starts a **graceful stop**: new live request intake closes immediately (indicator **Stopping**; status shows queued traffic, spill, and retries), while the current run token remains valid long enough for already accepted destination work to drain. Shutdown aims for about a **20 second** wall-clock budget: finish the in-flight traffic bulk, stop periodic reporters, drain accepted traffic, clear remaining queue/spill state, drain retries when the database is enabled (Stop-path cooldown waits capped at **2 seconds**), push final exporter stats, validate selected file artifacts, log file-count and Misc Stats session summaries, discard pending run-scoped request and spill state, close destination connection pools, and return to **Stopped**. Stop does **not** call database `_refresh` or `_count`; database totals remain available in the destination and the UI/Copy surfaces use session counters. Retries still undrained at the deadline become **Permanent Drops** in the Stop summary (not silent loss). Unresolved live-traffic state is not carried into a later Start. Cancelled pushes log at TRACE and do not add to failure counters.

Streaming recovery attempts one final refresh of tracked rows during graceful Stop, using at most **half the remaining time** within the existing 20-second shutdown budget. It reserves time for delivery and cleanup, shortening or skipping the refresh when little time remains. Earlier snapshots still drain; a warning and `final_unread` report rows not successfully refreshed. Stop does not wait for every stream to finish or delay traffic forwarding. See [Reference — polling and resource behavior](Reference#polling-and-resource-behavior) for the allowance and its limits.

The 20-second allowance is a maximum for outstanding work, not a minimum wait: an idle, drained run can stop promptly. Work accepted by one run remains tied to that run's destinations and accounting; a delayed completion is not reassigned to a later Start.

Extension unload first requests cooperative cancellation of an active Stop owner and makes a bounded ownership handoff. Closed-panel callbacks cannot update the removed UI. A timeout warning means cleanup could not finish within that ownership budget; it is not a promise of immediate termination for a blocked API call.

Click **Stop** again while shutdown is still running for a **force stop**: remaining remote work is skipped (retry drain, final stats, file validation, connection close), Log emits a shorter summary, pools reclaim with a ~1 s cap, and status shows **Force-stopped**.
