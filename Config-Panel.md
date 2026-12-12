Use **Config** to choose what to export, select destinations, and start or stop export.

**First run?** Follow [Home — Quick Start](Home#quick-start). Hover labels, authentication fields, and Index Fields controls for tooltips. This page follows the Config layout and adds detail where needed.

![Config tab overview](images/config-panel.png)

## After Quick Start

After setup, confirm that data is reaching its destination:

1. **Connect a cluster if needed.** The [OpenSearch wiki](https://github.com/AnomalousVectors/opensearch/wiki) covers a local setup. Skip this if you already have a reachable endpoint.
2. **Check Log and Stats.** Follow the [run checklist](Log-Panel#run-checklist), then compare [Stats](Stats-Panel) **Exported**, **Failures**, and **Recovered Failures**. For remote endpoints, see [Monitoring remote database exports](#monitoring-remote-database-exports).
3. **Inspect the indexed data.** See [Working with indexed data](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch) and [OpenSearch Dashboards](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch-Dashboards). Use `meta.indexed_at` as the time field; default index names begin with `tool-burp-`.



## Burp Suite Sources

Select sources in the top card. Use `+` to expand their options:

- **Settings** (Project / User sub-options)
- **Sitemap**
- **Issues** — Critical, High, Medium, Low, and Informational severities (Findings index).
- **Traffic** — Proxy, Proxy History, Repeater, Repeater Tabs, Scanner, Intruder, Extensions, Burp AI, and Sequencer.
- **Exporter** (log levels, Stats, Config)

**Video response payloads are not exported.** Both destinations retain selected request data, response metadata, observed body length, and an omission reason. This applies to Traffic, Sitemap, and Findings HTTP evidence, including streaming responses. There is no override. See [Video response bodies](Reference#video-response-bodies) for classification and field details.

### Community Edition limits

**Community Edition** disables sources that its Montoya API does not expose:

- **Issues / Findings** — Disabled (no findings index).
- **Traffic** — **Burp AI** and **Scanner** are disabled; other traffic tools stay available when **Traffic** is selected.



### Snapshot notes

- **Snapshots vs live** — Proxy History and Repeater Tabs run once at **Start**; Sitemap and Findings refresh on an interval while export runs; Proxy live WebSocket callbacks export frames observed during the run.
- `NULL` **and** `FALSE_POSITIVE` severities are not exported and do not appear in the UI.
- Snapshot backlog lines in the Log panel report `seen`, `exported`, and skip counts per source — handy when export scope is narrow.
- Large startup backlogs are processed in bounded slices so selected sources can make progress together. Use Log completion summaries and Stats to distinguish capture progress from successful delivery.

### Live Proxy HTTP capture

**Traffic → Proxy** captures live exchanges during the current run, independently of retained History. **Proxy History** remains a separate startup snapshot; enabling live Proxy does not replay the backlog.

The exported pair is the **sent request after Burp request processing** plus the **original server response**, before later client-bound response edits or automatic modifications. Live Proxy capture uses native Proxy callbacks; other live HTTP tools use general HTTP callbacks. Explicit History snapshots use `finalRequest()` and the documented received server response.

Live callback IDs are **not UI Proxy History numbers**. Native Proxy callbacks supply `burp.message_id` and `burp.proxy.listener_port`; other live tools supply their general HTTP callback IDs.

Callback documents lack History IDs, the History edited flag, modification-stage arrays, and first-byte timing. Their timestamps describe observed callback timing. Explicit **Proxy History** snapshots and streaming observations retain their own History row metadata; they do not add it to callback documents.

**Notes are strictly read-only.** Exported Notes retain the source text verbatim, including any marker-like text already present. Live capture does not depend on whether Burp records the exchange in History.

Documents use the ordinary traffic queue, Traffic Spill (**768 MiB per-project cap across instances**, plus a separate **1 GiB free-space reserve**), and destination retry paths.

See [Reference — source and field contract](Reference#live-proxy-capture-and-history-ids), [Stats — Traffic Spill](Stats-Panel#traffic-spill), and [Log — Live Proxy capture](Log-Panel#live-proxy-capture).

### Streaming live Proxy responses

Burp can deliver a streaming response to the browser without supplying the ordinary HTTP response callback. With **Traffic → Proxy** selected, a background observer therefore checks newly retained Proxy History rows for streaming responses. This is part of live Proxy capture, not an export of the existing History backlog. **Proxy History** can remain unchecked.

The observer exports the row's **final sent request and original server response** as currently available. Changed content produces a new revision:

- **Database** replaces the capture's earlier document with its latest successfully indexed revision. An older retry cannot overwrite newer content.
- **Files** appends each successfully written snapshot.

This behavior is automatic.

Filter `meta.capture.source` to distinguish `live_proxy_callback`, `live_http_callback`, and `proxy_history_stream`. A callback record and a streaming snapshot can describe the same exchange, but are not automatically joined. Separate History rows, reconnects, and later export runs have separate capture identities.

- **Observation window:** up to five minutes from request receipt, or until Stop/unload. Polling gradually slows from a five-second target to 10, 20, then 30 seconds. Quiet periods and heartbeats do not extend the deadline.
- **Resource limits:** one worker tracks at most 256 candidates. It prioritizes due exchanges that have gone longest without a read and slows down for large bodies or expensive Burp reads. Busy projects can have coverage gaps; check [Streaming Recovery](Stats-Panel#streaming-recovery) and capacity warnings.
- **Response completeness:** a quiet or unchanged body does not prove completion. Snapshots can contain only a prefix. The observation deadline stops export monitoring, not the connection or delivery to the browser. Bytes arriving afterward are not captured by this observer.
- **Burp retention:** streaming responses must remain accessible in History. If Burp does not retain a response, recovery cannot supply it. The independent live request path still applies; recovery does not invent a response or export a provisional held request as a sent request.
- **Streaming selection:** the observer recognizes the original response's `text/event-stream` header. At Start it also reads Burp's project streaming URL rules: normal URL prefixes and advanced protocol/host/port/file regular expressions are supported, but IP-range/CIDR rules are not. Unreadable or unsupported settings produce a warning; SSE-header recognition remains available. Stop and Start after changing custom rules.

The exporter does not change Burp's streaming settings, Notes, or routing. Observation adds background reads and serialization, without intentionally holding traffic for a History lookup. [Streaming Recovery](Stats-Panel#streaming-recovery) reports observation progress separately from delivery.

#### How streaming polling slows down

Discovery and response refreshes share one worker, with slower polling as requests age and additional pacing for expensive reads. This controls observation work, separately from database cooldowns and delivery retries. See [Reference — polling and resource behavior](Reference#polling-and-resource-behavior) for the full schedule, discovery costs, and deadline handling.

#### Snapshot size and capture scope

Each snapshot contains the **full selected request/response content**, not just new bytes. Database replacement reduces stored documents, but every revision still uses bandwidth and indexing work. Files grow with each appended snapshot.

Video response payloads are always omitted. The candidate limit does not cap body size. Older exports that stored revisions as separate documents remain unchanged until deleted or reindexed; Start does not consolidate them. See [Streaming observations](Reference#streaming-observations-and-coverage) for limits and byte costs.

This recovery path applies to **streaming live Proxy HTTP responses** only. It does not add streaming recovery to Repeater, Intruder, Scanner, or the other live HTTP tools. Existing WebSocket capture is a separate message-oriented path, not this History-body polling mechanism. Streaming recovery does not interpret application events, reconstruct media playback, or establish completion from an application-specific terminal message.

### Repeater Tabs

**Repeater Tabs** and **Repeater** are different Traffic sources:

| Source | Role |
| ------ | ---- |
| **Repeater Tabs** | One-time snapshot of open Repeater tabs at **Start** (historic tab contents). Off by default. |
| **Repeater** | Live traffic sent from Repeater while export runs. |

**Repeater Tabs is best-effort** because Montoya does not expose these tabs. On Start, the extension temporarily controls Burp's UI to visit the request tabs. It then attempts to restore the previous tool, selected tab, and collapsed or expanded groups.

The normal walk runs once. Missing captures may receive one retry **before the UI is restored**. More tabs mean a longer walk; avoid interacting with Burp until it finishes. The in-app notice explains this startup behavior.

Preparation and delivery continue in the background after capture. A definite preparation or queue-entry failure receives one further attempt without another UI walk. Log summarizes unresolved failures. Capture completion does not mean delivery is complete.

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

Missing tab/group labels mean Burp exposed unreadable or ambiguous metadata; they do not by themselves mean the traffic was not exported. The exporter leaves uncertain labels empty rather than assigning the currently focused tab to an unrelated exchange.

For troubleshooting, review DEBUG/TRACE Repeater capture lines and the Stats **Repeater Metadata Sources** row. Exporter `stats_snapshot` documents also summarize live metadata-source counts for post-run review.

### WebSocket export paths


| Path                          | Source selection                     | Delivery                                 |
| ----------------------------- | ------------------------------------ | ---------------------------------------- |
| **Proxy History WebSocket**   | Proxy History                        | One-shot bulk on **Start**               |
| **Proxy live WebSocket**      | Proxy                                | Proxy callback → traffic queue            |
| **Other tools live**          | Repeater, Intruder, etc. (not Proxy) | Live handler → traffic queue             |


Historic Proxy WebSocket rows are exported only when **Proxy History** is selected; selecting **Proxy** alone does not replay old WebSocket History. Live Proxy frames are exported only while **Proxy** is selected and the run is active. The non-Proxy live handler skips duplicate Proxy registrations. Scope-filtered frames are skipped silently.

Live Proxy WebSockets use matching upgrade-handshake metadata to obtain `burp.proxy.listener_port` on a best-effort basis. Missing or ambiguous matches leave the port empty without preventing frame export. Burp-originated tools such as Repeater have no ingress Proxy listener, so the field remains empty. See [Reference — WebSocket listener ports](Reference#websocket-listener-ports) for matching limits and connection lifetime.

Live WebSocket capture begins when destination setup is complete, without waiting for the History backlog. It detaches on Stop or source deselection.

A later Start can resume capture on still-open connections observed since the extension loaded. Connections already open at extension load are not discovered retroactively; reconnect them for live capture.

Live HTTP and WebSocket capture share bounded preparation capacity. If capacity is exhausted, affected captures are rejected and reported in Log/Stats rather than delaying traffic for a free slot. A missing received/sent comparison can leave `websocket.change_stages` unknown while the final frame still exports.

Messages exchanged while stopped are not replayed by live capture. Stop does not close WebSocket connections; a message already inside a Burp callback may still finish. A [detachment warning](Log-Panel#live-websocket-capture) means Burp may still invoke a forwarding handler even though export observation has stopped.

**Known Burp limitation:** live WebSocket text handling can alter non-ASCII payloads in both directions, affecting the application traffic as well as exported content. Compressed text messages can be affected even when their uncompressed content is ASCII. Binary messages use a separate byte-based path. Review [Reference — WebSocket text fidelity](Reference#websocket-text-fidelity) before capturing applications that depend on these payloads. Live Proxy and live Repeater/other-tool capture remain available; the exporter does not apply a speculative text-encoding repair.

## Export Scope

Choose **Burp Suite's**, **Custom**, or **All** scope in the second card. Custom scope accepts up to 100 host or regex rows, with a regex toggle and live validation for each row. Scope applies alongside source and destination selections from **Start** onward.

## Index Fields

**Index Base Name** plus per-index field trees (Settings, Sitemap, Findings, Traffic, Exporter). Hover the base-name field and every section/leaf for suffixes, date variables, tri-state groups, and field paths. Resolved names are fixed for the run from **Start** until **Stop** finishes. Default is `tool-burp` (blank also falls back to `tool-burp`), so traffic lands in `tool-burp-traffic`; examples below use `INDEX_BASE_NAME` as the placeholder for the run's resolved base.

### Body Content-Encoding decompression

Decompression applies to Traffic, Sitemap, and Findings HTTP bodies. Hover `body.b64`, `body.decoded_b64`, `body.content_encoding.*`, and `body.text` in **Index Fields** for field details.

- **Captured wire bytes**, when included by the body policy and field selection, stay in `body.b64`; `body.length` records the observed captured length. Use this representation for exact replay. Files are not shortened by database pressure fitting. Video response payloads are omitted in both destinations; [omission metadata](Reference#video-response-bodies) makes that explicit.
- **Deepest decoded bytes** land in `body.decoded_b64` after at least one declared `Content-Encoding` layer is removed. Successful outer-layer work is retained even if a later layer is unsupported, malformed, exceeds the expansion bound, or the result is still binary.
- **Encoding-chain evidence** records decode-order tokens in `body.content_encoding.applied` and unapplied tokens in `.remaining`; `.complete` is true only when every non-identity declared layer was removed. Up to **8 layers** are attempted, with an **8 MiB expanded-output cap per step**. Supported tokens: `gzip`, `x-gzip`, `deflate`, `br`, `zstd`, `compress`, and `x-compress`; `identity` is ignored.
- **Agent-readable text** lands in optional `body.text` only when the deepest decoded bytes are classified as textual (skipped for most `image/*`, `audio/*`, `video/*`, `font/*`, and `model/*`; `application/octet-stream` is considered only when `Content-Encoding` is present). Included binary payloads remain available in Base64 even when text is null.
- **Gzip detection without a header:** requests declared as form/multipart can be recognized as gzip when their wire bytes begin with `0x1f 0x8b`, even without `Content-Encoding`.
- **Supplemental parameters:** decompressed URL-encoded forms can supply `request.parameters` BODY rows when Burp returns none.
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

**Extensions traffic:** Traffic to the configured OpenSearch URL (same host/port) is excluded.

**Orphaned requests (traffic):** Eligible requests from selected live HTTP tools with no response after approximately **120s** export as request-only documents (`response.status.code == 0`, `response.status.description == "No response"`). Pending requests are checked every **30s**, so this is not an exact export deadline.

A request-only document does not normally prevent a later full request/response export in the same run. A small receipt retains pairing metadata, not the payload.

Live Proxy and other live HTTP tools share a **100,000-receipt limit**. Under capacity pressure, an old receipt can be reclaimed after at least two minutes and completed request-only handling. If none is eligible, new callback captures are rejected without delaying Burp traffic. This is separate from the five-minute streaming window. See [Live HTTP Capture](Stats-Panel#live-http-capture) for pressure totals and [late-response limits](Reference#delivery-lifecycle-and-validation).

Schema source for contributors: [search/mappings](https://github.com/AnomalousVectors/burp-exporter/tree/master/src/main/resources/search/mappings).

## Destinations

No cluster yet? [OpenSearch wiki — Home](https://github.com/AnomalousVectors/opensearch/wiki) (Docker, password, TLS). For **Trust pinned certificate**, import the certificate presented by the API server: the example stack's `opensearch.pem`, not its `root-ca.pem` CA certificate. See [TLS certificates](https://github.com/AnomalousVectors/opensearch/wiki#tls-certificates). A pin must match the server's leaf certificate exactly; replace the imported pin when that certificate changes.

Available destinations are **Files**, **Database** (**Amazon OpenSearch**, **Elasticsearch**, or **OpenSearch**, in that UI order), or both. One database destination is active at a time. Path, format, disk-limit, auth, and TLS labels provide additional detail on hover.

Destination settings and **Index Base Name** stay fixed from **Start** until **Stop** finishes. Their controls, **Import Config**, and **Test Connection** are grayed out during that time. Stop before changing destinations, file output, credentials, or TLS settings. Sources, scope, and exported fields remain editable.

**Test Connection** checks the selected database URL, credentials and TLS settings. Changing those settings replaces an earlier result with a retest prompt; unrelated source/file changes and Start preserve it. Amazon OpenSearch may request a Deployment type when the endpoint cannot be auto-detected. A successful test confirms connectivity and authentication, not completed export delivery.

**Files** — On-disk export under a chosen root. **Start** preflights the path. Format choice, append behaviour, and re-import rules: [Formats](#formats).

**Database** — Use an absolute HTTP or HTTPS root URL: scheme, host, and optional port `1-65535`. A trailing `/` is removed. Paths, queries, fragments, and embedded credentials are rejected. For example, `https://opensearch.url:9200` is valid; `https://host.example/prefix` and `https://user:pass@host.example` are not.

[Authentication options](#auth-type-filtering-by-endpoint) depend on the endpoint. Secrets remain in session memory and must be supplied again after reload/restart. **Import Config** / **Export Config** preserve non-secret choices.

Use the database's final root URL directly. Test Connection and database exports do not follow HTTP redirects, including redirects on the same host, so credentials and exported content are not forwarded to a different URL. A redirect is reported as an HTTP `3xx` failure; update **Base URL** to the final endpoint before retrying.

### Monitoring remote database exports

For a remote database—such as Amazon OpenSearch, Elastic Cloud, or a remote self-hosted cluster—monitor these signals:

1. **Log** — watch **WARN** and **ERROR** (capacity pressure, soft outage, auth rejection, permanent drops). Level filters and search help under load.
2. **Stats histograms** — throughput charts often lull or go quiet during shared cooldowns, flush-slot waits, or soft outage. That is intentional pacing, not a hung export. Correlate long gaps with Misc Stats **Peak Cooldown Wait (ms)** and **Peak Flush Slot Wait (ms)** under [Database Run Peaks](Stats-Panel#database-run-peaks).
3. **Failures** vs **Recovered Failures** - the main catch-up signal. **Failures** can climb while the destination is under pressure; **Recovered Failures** rises as the retry drain succeeds.

The exporter reduces bulk sizes and slows delivery when a destination is under pressure. While Config shows Running, it remains active and continues trying to recover. This applies to all three database destinations.

Adaptive bulk sizes and parallel sends respond to destination pressure. See [Stats — Database Capacity](Stats-Panel#database-capacity) for budgets and current limits.

**Soft Outage** slows database delivery. If live traffic arrives faster than it can drain, **Traffic Spill** holds the overflow. When spill is **Full**, new live traffic is rejected to preserve the earliest backlog. Findings, Sitemap, and Settings snapshots do not use disk spill.

For cooldowns, pressure messages, and retry behavior, see [Log — Export retries and outage](Log-Panel#export-retries-and-outage). [Control actions](#control-actions) explains graceful and forced Stop.

Wait until:

- Startup/snapshot backlog lines in the Log show complete for the selected sources, **and**
- **Failures** has caught up with **Recovered Failures** (outstanding near zero aside from known Permanent Drops / Retry Drops).

On large remote runs this is often **much longer than five minutes**. A short quiet stretch - or Failures ahead of Recovered for a few minutes - commonly reflects the backlog and retry drain catching up.

Auth failures (`401`/`403`) are different: repeated failures pause Database in **Authorization Recovery** and retain queued work while automatic probes look for valid credentials. This can clear when a credential source refreshes. To replace manually entered credentials, **Stop**, update them, and **Start** again ([Credential lifetime](#credential-lifetime-and-mid-run-auth-failures)). Capacity detail: [Stats - Overview](Stats-Panel#overview), [Stats - Database Capacity](Stats-Panel#database-capacity), [Stats - Traffic Spill](Stats-Panel#traffic-spill), [Log - Run health](Log-Panel#run-health), [Amazon OpenSearch signals](Log-Panel#amazon-opensearch-signals).

#### File-only fallback

If database delivery remains incomplete, a separate **Files-only NDJSON** export provides an importable copy without adding load to the pressured destination. Upload it when the cluster has capacity, choosing suitable request sizes. JSONL is not a Bulk API format. See [Formats](#formats) and [Manual Bulk API upload](#manual-bulk-api-upload).

#### Amazon OpenSearch on AWS EC2

Tested on **t3.small.search**. Under capacity pressure the exporter paces via soft outage (above) rather than overwhelming the cluster. If retries still leave a gap, use [File-only fallback](#file-only-fallback).

### Formats

Each run uses one file format:

- **NDJSON** (`.ndjson`) - Bulk API-compatible output. Each document is two lines: an `index` action carrying a client-generated `_id`, then the document body. Streaming recovery revisions share their capture's `_id` and include `version` / `version_type: external` action metadata so an import can preserve latest-only replacement. Ordinary documents retain their own operation IDs. A later export run creates new identities and appends new pairs. See [Reference — document identity](Reference#document-identity-dedupe-and-re-import).
- **JSONL** (`.jsonl`) - local analysis output: one JSON object per line with no bulk action metadata. It is not directly accepted by the Bulk API.

Each selected index has one append-only file; files do not rotate. Export files are separate from managed spill storage.

During export, the output directory is locked and each file's identity and expected size are checked. External deletion, replacement, truncation, or growth stops Files rather than risking an inconsistent artifact. Database can continue when enabled. **Stop before archiving or handing files to another process.**

**File limits:** the combined cap is in **GiB** and accepts decimals representing at least one byte. The volume-used threshold is a whole percentage from **1 to 100**. Invalid edits show inline feedback and keep the last valid limit. Limits cannot be changed during a run. Reaching a file limit stops Files; Database can continue when enabled.

### Manual Bulk API upload

The exporter produces line-valid Bulk NDJSON with stable action IDs and validates the final files. You control the later upload: batching, authentication, retries, index lifecycle, and destination capacity.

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

For Amazon OpenSearch Serverless, index setup adapts the bundled `5s` refresh interval to the service minimum of `10s`. Other deployments retain the bundled value.

OpenSearch, Amazon OpenSearch, and Elasticsearch each show only the credential fields relevant to the selected auth type. **Test Connection** appears on the selected database row only.

### Credential and TLS field layout

- Credentials sit under **Auth type**; **TLS mode** stacks below (HTTPS only, after the URL field loses focus).
- Sensitive fields (password, API key, bearer token, client-key passphrase) include an inline eye toggle and stay session-only.
- Credential values are opaque: leading/trailing whitespace and punctuation are preserved exactly rather than normalized. Empty required values still mean "not configured."
- Pinned server certificates and client certificate/private-key files are limited to **10 MiB per file**. Imported bytes stay in session memory; temporary parsing files are removed.
- **Certificate authentication:** Cert Path accepts a single client certificate or a PEM chain, with the client certificate first followed by its intermediates. Key Path must contain the matching private key.
- Pin imports run in the background. The latest selection wins within each destination; a failed import keeps the previously accepted pin. Pending results cannot apply after unload or configuration replacement. Importing a pin does not change authentication or TLS mode.
- Default Amazon auth is **IAM SigV4 — Profile** (dropdown order: Profile, Static, Basic, None).

The database clients own their transports, connection pools, destination authentication, and TLS/mTLS settings; they do not inherit Burp's upstream proxy or TLS configuration. AWS Profile authentication can also contact AWS credential services or use profile-defined credential sources. Static SigV4 signing itself does not transmit the exported payload to a credential service.

### Credential lifetime and mid-run auth failures

- **IAM SigV4 — Profile** reuses the SDK credential provider during a run while profile files/settings remain unchanged. The SDK refreshes temporary credentials when the profile supports it. SSO, assume-role, and `credential_process` profiles can therefore renew without a pasted token, provided their underlying authentication succeeds. Profile-file changes can refresh credentials during the run; selecting a different profile requires **Stop** and **Start**.
- **IAM SigV4 - Static** with a session token does **not** renew. Profile, or Static keys with Session Token blank, are better suited to multi-day or unattended Amazon runs.
- **Bearer tokens** (OpenSearch / Elasticsearch) can expire during a run. API keys, when available, or Basic authentication generally suit longer runs.
- Renewal depends on the SDK profile. Pasted Static credentials and Bearer tokens are not automatically refreshed.
- To replace a client certificate/key, **Stop** export, update the files, then **Start** again—even when their paths are unchanged.
- When a Static session token or Bearer token field is non-empty, the Config UI shows an inline elevated-risk warning; Test Connection / Start emit a non-blocking WARN (export is not aborted).
- Expired credentials can cause failed pushes and a growing backlog. If the live traffic queue fills, protected spill files can hold overflow; this mechanism is not specific to authentication failures.
- API key TTL and certificate expiry are not specially warned. Credentials that outlast the expected run reduce the chance of an authorization pause.
- Repeated HTTP 401/403 failures pause Database in **Authorization Recovery**. Pending work remains subject to queue limits while automatic probes check for restored access; Files can continue when enabled.
- When access returns, selected indexes are revalidated and pending writes resume. Already-delivered content is not restored if the destination lost it; start a new export to repopulate that data. Normal streaming revisions still replace their earlier database content.
- If the Amazon endpoint does not identify Hosted (`.es.`) or Serverless (`.aoss.`), Test Connection displays a **Deployment type** selector. It flashes red once, then keeps a subtle red border.



### TLS trust modes

OpenSearch, Amazon OpenSearch, and Elasticsearch share the same destination-scoped TLS mode model (HTTPS endpoints only):


| Mode                         | Behaviour                                                                |
| ---------------------------- | ------------------------------------------------------------------------ |
| **Verify**                   | JVM/system trust store plus hostname verification                                                   |
| **Trust pinned certificate** | Imported server certificate plus hostname verification                                              |
| **Trust all certificates**   | Disables server-certificate and hostname verification (lab testing only) |


For Elasticsearch Test Connection, these trust modes apply across Basic, API key, bearer token, certificate, and None authentication. Certificate authentication also presents the configured client certificate/key, including RSA PKCS#1 PEM keys from common local test tooling.

## Config Control

Bottom card: **Import** / **Export** configuration, **Start** / **Stop**, status text, and the run indicator. Hover **Start** and **Stop** for graceful shutdown, force-stop on a second click, and spill behaviour.

### Changes during a run

Source, scope and field selections can change without stopping the export or restarting its startup backlogs. Config keeps its scroll position and confirms **Configuration changes applied** in the running status and Log. Deselecting a traffic source clears its unsent queued/spilled traffic and pending Database retries; reselecting it does not restore those records. A later Start runs the selected startup snapshots again; it is not a continuation of the previous run.

Destination settings and Index Base Name require a completed **Stop** before editing; see [Destinations](#destinations).

The Exporter Stats interval accepts positive whole seconds. Invalid live numeric edits retain their last valid values; Start rejects invalid selected controls, and Export Config requires all numeric entries to be valid.

### Configuration import and export

Import usually skips unrecognized keys and applies the rest. Skips appear in yellow Control status and Log `[Config]` messages; clean imports are confirmed in both. The rules below distinguish skipped items from errors that reject the import.

#### Export omission rules

- **`dataSources`** — Omitted when every source available in the current Burp edition is selected. Otherwise, exports selected sources in stable order: `settings`, `sitemap`, `findings`, `traffic`, `exporter`. On import, a missing key selects all edition-available sources; `[]` selects none.
- **`dataSourceOptions`** — Omitted when all branches match defaults: all Settings options, edition-available traffic tools with Repeater Tabs off, all severities, all Exporter options, and the default Stats interval. Only changed branches are exported as inclusion arrays. A missing branch restores its defaults; `traffic: []` selects no traffic tools.
- **`exportFields`** — Omitted when all optional fields are selected. Otherwise, only changed indexes are exported as inclusion arrays. An unlisted index keeps all optional fields; `[]` disables its optional fields. There are no exclusion lists.



#### Import hard failures

Import is bounded to **10 MiB** of valid UTF-8, **64** JSON nesting levels, **65,536 characters** per JSON string, and **100 custom-scope entries**. A limit violation rejects the complete import without applying partial state; the UI uses the same custom-scope count limit.

Import stops and the Config status shows an error when any of these apply:


| Condition                             | Example                                                                                  |
| ------------------------------------- | ---------------------------------------------------------------------------------------- |
| Invalid JSON                          | Truncated file, wrong root type                                                          |
| Flat sink keys at wrong nesting level | `sinks.filesEnabled`, `sinks.fileLimits.*`, `sinks.openSearchTlsMode` at the wrong level |
| Wrong JSON types                      | `sinks.files` as a string                                                                |
| Invalid database authentication or TLS mode | Unknown or wrongly typed `auth.type` / `tlsMode` for any of the three destinations |
| Invalid pinned certificate | Malformed Base64 or invalid X.509 certificate data in a destination's `pinnedTlsCertificate` configuration |
| Invalid numeric setting | Sub-byte/non-positive file cap, fractional or out-of-range disk percentage, or non-positive/fractional Stats interval |
| Incompatible auth field mix           | `Basic` with `apiKeyId`, `None` with `certPath`, etc.                                    |


Error messages name the expected nested shape (`sinks.files`, `sinks.database`, `sinks.database.openSearch.*`, `sinks.files.limits.*`).

A rejected import leaves the current configuration unchanged. Omitted/null numeric and TLS settings use their defaults; supported authentication modes and recognized TLS aliases remain accepted.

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

**Export Config** — Saves non-secret settings to JSON in the background. Replacing an existing file requires confirmation; an interrupted preparation leaves the previous file intact.

**Import Config** — Available while stopped. Applies non-secret settings from a JSON file and lists skipped unknown keys in the status bar and Log panel.

**Configuration lifetime** — Stop keeps Config choices for another Start in the same loaded session. Reloading the extension or restarting Burp restores defaults. Use **Export Config** to preserve non-secret choices; secrets and imported certificate/key bytes are never included.

**Start** — Validates index names and destinations, creates selected indexes, runs startup snapshots, and enables live export.

For an existing index, Start checks shard, replica-allocation, and refresh settings plus required mapping fields. Extra dynamic fields are allowed. A confirmed mismatch prevents **Database** from starting without modifying or deleting the index. Correct the settings or recreate the index before retrying.

If Files initialized successfully, it can continue alone; otherwise, Start returns to **Stopped**. HTTP 401/403 on an existing index's settings or mapping read leaves that check unverified and produces a warning. A denied settings read still proceeds to the mapping check.

**Stop** — First click closes new live capture and starts a **graceful stop**, with up to about **20 seconds** for accepted work and retries, final stats, file validation and cleanup. A drained run can stop sooner. Status shows progress; unfinished retry work becomes **Permanent Drops** in the Stop summary. Pending work is discarded rather than carried into a later Start. Stats/Copy retain session counters; Stop does not read database totals back.

Streaming recovery attempts one final refresh of tracked rows during graceful Stop, using at most **half the remaining time** within the existing 20-second shutdown budget. It reserves time for delivery and cleanup, shortening or skipping the refresh when little time remains. Earlier snapshots still drain; a warning and `final_unread` report rows not successfully refreshed. Stop does not wait for every stream to finish or delay traffic forwarding. See [Reference — polling and resource behavior](Reference#polling-and-resource-behavior) for the allowance and its limits.

Delayed work from a stopped run cannot enter a later run's queues, destinations or counters. Repeater tab metadata and captures follow the same boundary.

If cleanup cannot finish during extension unload, Log reports a timeout warning. A blocked Burp API call may take longer to finish.

Click **Stop** again during shutdown to **force stop**. Remaining retry draining, final stats, file validation, and connection-close waits are skipped. Pools have about one second to reclaim resources, Log emits a shorter summary, and status shows **Force-stopped**.
