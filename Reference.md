Use this reference to understand exported fields, data-integrity limits, and troubleshooting. For individual controls, start with tooltips or the [Config](Config-Panel), [Log](Log-Panel), and [Stats](Stats-Panel) pages.

## On this page

- [Data Integrity](#data-integrity) — raw and derived fields, mappings, size limits, and document identity
- [Live Proxy capture and History IDs](#live-proxy-capture-and-history-ids) — source contracts, streaming coverage, and lifecycle
- [Parameter integrity messages](#parameter-integrity-messages) — log categories and validation queries
- [Export efficiency, stability, and observability](#export-efficiency-stability-and-observability) — resource and delivery references
- [Troubleshooting](#troubleshooting) — symptoms and next steps

**Example placeholders:** URLs use `opensearch.url`. Index names use **`INDEX_BASE_NAME`** (default **`tool-burp`**).

## Related documentation

| Step | Where |
| ---- | ----- |
| First run | [Home - Quick Start](Home#quick-start) |
| Config, destinations, indexes, file re-import | [Config Panel](Config-Panel) |
| Log lines, retries, ingestion errors | [Log Panel](Log-Panel) |
| Counts, Overview / Traffic Spill, Database Capacity, stats_snapshot, memory | [Stats Panel](Stats-Panel) |
| Local OpenSearch + Dashboards | [OpenSearch wiki - Home](https://github.com/AnomalousVectors/opensearch/wiki) |
| Contributing and local setup | [Contributor Guide](Contributor-Guide) |
| Cross-panel integrity and queries | This page |

**OpenSearch API:** [Bulk API](https://docs.opensearch.org/latest/api-reference/document-apis/bulk/). Live traffic uses the standard Bulk API, not the Streaming Bulk API.

## Data Integrity

**Was raw data lost?** Parameter Integrity messages usually describe adjustments to derived helpers such as `request.parameters`, not lost request/response bytes. Database write failures, retries, and drops are different: documents may be delayed or missing.

### Overview

**Files** retains the prepared document after capture policy and field selection. **Database** can also shorten large fields to fit its byte budget. Both omit video response payloads.

Derived helpers—including `request.parameters`, `request.body.text`, `response.body.text`, `request.path.query`, and `burp.repeater.*`—can be missing, capped, null, or best-effort without implying raw evidence was lost.

### Raw Evidence vs Derived Fields

This distinction separates derived-field adjustments from raw evidence loss:

- **Wire evidence:** included payloads retain full `body.b64` and captured length in Files. Database normally does too, but size fitting can keep only a prefix. Then `body.length` remains the original length and `body.truncated=true` marks the shortened content. Video omission is a separate policy for both destinations.
- **Decoded evidence:** `body.decoded_b64` preserves the deepest successful progressive decode, even if the remaining representation is binary or a later encoding layer fails. `body.content_encoding.applied`, `.remaining`, and `.complete` make partial decoding explicit. Up to eight layers are attempted with an 8 MiB expanded-output bound per layer.
- **Derived text:** `body.text` is searchable and useful for LLM/agent workflows, but it is conditional and derives from the deepest decoded bytes. A missing `body.text` usually means the representation is binary or the media type is not appropriate for text extraction; it does not mean the bytes were thrown away.
- **Derived parameters:** `request.parameters` may be capped, supplemented, or incomplete even when the raw body is complete. Supplemental form decoding preserves whitespace, decodes valid percent escapes once, and leaves malformed escapes literal. A component that cannot be decoded in its charset keeps its encoded spelling. Use raw bytes to resolve ambiguous or deliberately malformed forms.
- **Best-effort metadata:** Repeater tab/group fields and live callback timing depend on the public API/Swing surfaces. Native live Proxy HTTP callbacks supply their listener port; [live Proxy WebSockets](#websocket-listener-ports) associate it from matching upgrade metadata when available. HTTP callback observations do not supply History IDs, row edited flags or modification-stage arrays. Separate History-backed streaming observations retain their own row metadata without enriching or joining callback records. See [Live Proxy capture and History IDs](#live-proxy-capture-and-history-ids).
- **Export Stats:** exporter `stats_snapshot` and `parameter_integrity_detail` documents explain what happened during export; they are not application traffic evidence.

### Logging

Parameter integrity and related Log panel messages: [Parameter integrity messages](#parameter-integrity-messages).

Start with the [Parameter integrity triage checklist](#parameter-integrity-messages) when a message concerns a derived helper field. Database write failures require the separate checks below.

#### OpenSearch write may be missing or delayed

These entries affect whether documents reached OpenSearch or whether exact-search helper fields are less complete.

##### permanent_drops

**Definition:** Database work was permanently rejected or discarded rather than retained for retry. Reasons include mapping or validation rejection, failure to fit the absolute document-size limit, an unavailable destination, and undrained work discarded during Stop. **Permanent Drop Reasons** distinguishes these cases.

**Impact:** The database may be missing affected documents or updates. Non-zero permanent drops are actionable; check the reason breakdown to understand why delivery ended. Files may still contain the document when that destination is enabled.

**Example:** retry coordinator logs include `[PERMANENT]`, and Stats rows show non-zero `Permanent Drops`.

**When to investigate:** investigate any non-zero permanent drop count.

**How to validate:** grep exporter logs for `[PERMANENT]`, check Stats `Permanent Drops` / `Permanent Drop Reasons`, and inspect sparse `event.data.stats.permanent_drop_reason_counts` in exporter `stats_snapshot` docs.



##### retry_queue_growth

**Definition:** OpenSearch writes are queued for retry because a push failed or the destination is temporarily unavailable.

**Impact:** Database delivery is delayed. Queued documents are not yet indexed, even if other documents have reached Files or increased Stats totals.

**Example:** Stats rows `Queue Depth` and `Oldest Queued Age` grow while `Consecutive Failures` remains non-zero or last success is stale.

**When to investigate:** investigate if age grows continuously, one index stalls while others drain, or Stop does not flush the queue.

**How to validate:** use Stats `Queue Depth`, `Oldest Queued Age`, `Consecutive Failures`, and per-index retry/drop rows. Check OpenSearch connectivity and credentials.

**Expected benign cases:** short cluster outages, TLS handshake hiccups, temporary `429`/`502`/`503`/`504` / timeout-style capacity pressure (soft outage + shared cooldown), or Stop waiting for in-flight pushes. **Failures** can rise and later match **Recovered Failures** without document loss when the retry drain succeeds.

##### immense_term_rejected

**Definition:** Lucene rejects a `keyword` value longer than 32,766 UTF-8 bytes if the mapping does not guard it.

**Impact:** Current mappings use `ignore_above: 8191` to keep oversized values in `_source` while excluding them from exact keyword search, sorting, and aggregation.

**Example:** OpenSearch returns `Document contains at least one immense term`.

**When this matters:** review if the error appears in logs or if exact-match queries miss very long values.

**How to validate if it matters:** search exporter logs for `immense term`; check whether the failed field is a very long keyword helper. After an extension upgrade, delete stale indexes and **Start** again if schema errors persist.

**Common benign causes:** very long headers, URLs, cookies, payload-derived strings, or evidence blobs that are best read from `_source` instead of keyword fields.

##### nested_document_limit_exceeded

**Definition:** OpenSearch's default nested-object limit is 10,000 nested children per document; huge parameter/header/cookie arrays can exceed it.

**Impact:** The affected document is rejected. This is an indexing failure, not just an incomplete search helper.

**Example:** OpenSearch returns `nested documents has exceeded`.

**When to investigate:** investigate any occurrence. Current caps and synthetic BODY filtering are designed to prevent this without raising the mapping limit.

**How to validate:** search logs for `nested documents has exceeded`, check permanent drops, and review Parameter Integrity caps/drops.

**Expected benign cases:** none in normal operation.

#### Count and reconciliation logs

Stop reconciliation lines (`[Stats] Session stop`, final stats push): [Stats Panel — Stop reconciliation](Stats-Panel#stop-reconciliation). Compare with OpenSearch validation below.

#### Viewing limitations

##### discover_large_body_highlighting_failures

**Definition:** Dashboards/Kibana Discover can fail to render large evidence bodies even though OpenSearch stored the document.

**Impact:** This is a viewer limitation, not an export failure. Writes, `_doc` fetches, `_search` without highlighting, reindexing, snapshot/restore, and pipelines reading `_source` are unaffected.

**Example:** `search_phase_execution_exception -> parse_exception -> stream_constraints_exception` with a 50,000,000-character string ceiling.

**When this matters:** review if analysts rely on Discover preview/highlighting for large bodies or findings with many nested evidence pairs.

**How to validate if it matters:** fetch by `_id` or run `_search` without highlighting. In Dashboards/Kibana, set `doc_table:highlight` to `false`; for backend parsing limits, raise `opensearch.json.max_string_length` (or Elasticsearch equivalent) and restart the backend.

**Common benign causes:** large request/response bodies, large findings evidence arrays, and wildcard highlighting on body fields.

### Canonical HTTP document layout for agents

Traffic, Sitemap HTTP documents, Findings `requests_responses`, and Findings Collaborator HTTP evidence share the same HTTP structure:

- `request.url` is an object: `raw`, `text`, `scheme`, `host`, `port`, `path`, `query`, and `fragment`. Use `request.url.raw` (or `requests_responses.request.url.raw` inside Findings) for exact URL filters. Use `request.url.text` for full-text URL search, including long or fuzzed query strings.
- `request.headers` and `response.headers` are ordered nested lists. Each row has `name`, `raw`, `value`, and `ordinal`. `name` is normalized for grouping; `raw` preserves the original header name casing Burp exposed. Duplicate headers stay as separate rows instead of dynamic fields.
- `request.cookies` is an ordered nested list parsed from Cookie headers: `name`, `value`, `raw`, and `ordinal`.
- `response.cookies` is an ordered nested list from Set-Cookie headers, with attributes including `domain`, `path`, `expires`, `max_age`, `secure`, `http_only`, `same_site`, `partitioned`, `raw`, and `ordinal`.

    Use `raw` as authoritative evidence for unusual or malformed attributes. For date/range queries, recognized `expires` values can be normalized to ISO. `max_age` stays a seconds string in `_source` and indexes as a long when parseable.
- `request.parameters` remains the parameter list for URL/BODY/JSON/XML-style parameters. COOKIE rows are intentionally excluded and live under `request.cookies`.
- `request.content_type` is a derived/declared content-type object, not a header entry. It includes raw header value, parsed media type, charset, Burp-declared value/enum, and exporter inference.
- `response.mime_type` is a MIME/content-type object with raw Content-Type, parsed media type, charset, Burp MIME, stated MIME, and body-inferred MIME.
- `response.header_attributes.date` is a typed helper for the standard response `Date` header. The raw header row remains in `response.headers`; common HTTP date strings are indexed as dates, while malformed dates are preserved in `_source` and skipped from the date index instead of rejecting the document.
- Removed dynamic HTTP header fields include `request.header.<name>` and `response.header.<name>`. Use nested header rows instead.

WebSocket type fields distinguish Burp's `websocket.message_type` from the exporter's byte-based `websocket.inferred_message_type`.

Historic Proxy rows expose `websocket.history_has_edited_payload`. Live Proxy frames expose `websocket.change_stages` when both received and about-to-be-sent payloads were observed; comparison pressure can leave it unknown without preventing final-frame export.

`websocket.payload.b64` contains the bytes available to the exporter, subject to search-only fitting. Because of the [live text limitation](#websocket-text-fidelity), it is not a universal original-wire-byte guarantee.

### WebSocket listener ports

`burp.proxy.listener_port` identifies the **ingress Burp Proxy listener**, such as 8080 or 8081.

| WebSocket source | Listener-port availability |
| --- | --- |
| Live Proxy | Best-effort association with the observed HTTP upgrade handshake; unavailable or ambiguous matches remain `null`. |
| Proxy History | The listener port retained on that exact History row. |
| Burp-originated tools, including Repeater | No ingress Proxy listener; the field remains `null`. |

Live association matches the destination, exact path/query, and WebSocket handshake key. Missing, malformed, or rewritten metadata can prevent a match. Matching handshakes observed on different listeners make the port ambiguous.

Frames still export without a port. A later conflict makes subsequent frames' ports unknown, but does not rewrite earlier records. Field selection can also omit the port entirely.

The lookup holds at most **4,096** recent handshakes for **five minutes after their last observation**. Capacity or expiry can leave a new connection's port unknown. It does not poll History or inspect frame payloads.

**This is not a five-minute WebSocket capture limit.** An established connection keeps its associated port across Stop/Start and lookup expiry unless a conflict invalidates it. Handshakes observed since extension load can supply metadata even before Start; messages exchanged while stopped are not exported. HTTP streaming recovery has a separate five-minute window.

### WebSocket text fidelity

Burp's live WebSocket text-message API has a [known encoding defect reported to PortSwigger](https://github.com/PortSwigger/burp-extensions-montoya-api/issues/113). Returning an observed text message without intentionally editing it can still change the bytes forwarded to the server or browser. This affects live Proxy capture and the general live message API used for Repeater and other tools. It is not limited to how an exported document is displayed.

| Payload | Effect observed on Burp 2026.11.3 |
| --- | --- |
| Uncompressed ASCII text, including JSON Unicode escapes | Preserved in the tested exchanges |
| Literal accented characters, international text or emoji in text messages | Can be re-encoded incorrectly |
| A valid UTF-8 character split across text fragments | Can be altered even though the complete message is valid UTF-8 |
| Malformed bytes sent as text | Cannot be assumed to survive unchanged |
| Negotiated `permessage-deflate` text | Compressed data can be altered, including messages whose uncompressed content is ASCII; this can break delivery |
| Binary messages | Preserved by the separate byte-based path in the tested compressed and uncompressed exchanges |

JSON can carry an international character literally or as ASCII `\uXXXX` escapes. The actual bytes and message type determine exposure, not the application's displayed text. Burp normally strips `Sec-WebSocket-Extensions` from incoming Proxy requests, preventing compression negotiation. If that setting is disabled and compression is negotiated, the compressed-text limitation becomes relevant. See [Burp Proxy settings](https://portswigger.net/burp/documentation/desktop/settings/tools/proxy).

Live capture remains available without a guessed encoding conversion that could damage text after a future Burp fix. **Export scope does not protect application traffic from this defect** on a connection observed by a selected live source.

When fidelity matters, compare application behavior with live WebSocket capture stopped. Stop detaches message handlers without closing connections; a later Start can reattach to still-open connections observed since extension load. An in-progress callback can finish after Stop. If detachment fails, forwarding callbacks can remain attached; check [WebSocket warnings](Log-Panel#live-websocket-capture).

Explicit **Proxy History** export reads the byte payload retained by Burp rather than forwarding live text actions. It cannot reconstruct original bytes that were already altered before that retained observation, and it does not replace live Repeater/other-tool coverage. HTTP streaming-response recovery is separate; its adaptive polling and five-minute observation window do not apply to a WebSocket connection's lifetime.

### Field Selection and Partial Export

- The Fields panel controls document `_source`, not the search database mapping. Unchecked optional leaves are stripped before database/file export; required fields remain.
- Partial-field exports remain valid sparse documents. Optional fields can be absent or null, especially large bodies, headers, cookies, Repeater metadata, and derived text fields.
- Disabling a field can reduce storage/bandwidth but can also remove inputs an agent expected. Check the active field selection before treating absent optional fields as evidence that Burp did not capture something.
- Re-imported file output uses the same field filter that OpenSearch export used during the original run.

### Mapping and Field Guarantees

- Indexes are created on **Start** with **fixed, bundled mappings** (not user-editable). Mapping JSON under `src/main/resources/search/mappings/` is applied at index creation only.
- Required metadata fields (`meta.schema_version`, `meta.extension_version`, `meta.indexed_at`) are always present on exported documents.
- Files preserve the complete prepared representation after capture policy and field selection. Database pressure fitting may shorten `body.b64`, `body.decoded_b64`, and `body.text` while preserving original wire length and setting `body.truncated=true` plus `meta.search_truncated=true`. Video omission applies before either destination and uses its own reason fields.
- **Upgrade / schema mismatch:** If indexes predate an extension upgrade, delete affected indexes and **Start** again so current bundled mappings apply (including `body.b64`, `body.decoded_b64`, `body.content_encoding.*`, and optional `body.text`).

### Export size limits

These limits prevent one derived field or document from destabilizing the export. They do not all have the same integrity impact:

| Mechanism | Effect | Threshold | Integrity impact |
| --------- | ------ | --------- | ---------------- |
| Video response body policy | Omits classified video response payloads in both destinations; metadata and observed length remain available when selected. | All classified video responses, regardless of size; no override | `body.omitted=true` and `body.omission_reason=video_response_body_disabled` distinguish intentional omission from missing capture or search truncation. |
| URL / BODY parameter lists | Keeps the first 1,000 structured parameters. Raw URL and body evidence remain available unless the separate search-pressure fitter later activates. | 1,000 entries per source/type | Derived parameter enumeration can be incomplete. |
| Content-Encoding decompression | Stops safely at the first unsupported, malformed, or over-limit layer; wire `body.b64` and the deepest successful `body.decoded_b64` remain available. | 8 MiB per step; 8 layers | `body.content_encoding.remaining` explains unfinished work; `body.text` may be absent while binary decoded bytes remain. |
| Mapping `ignore_above` | Keeps the value in `_source` but omits the over-long keyword term from exact search, sorting, and aggregation. | 8,191 characters on guarded keyword fields | Exact `.raw` queries may miss the value; `_source` retains it. |
| Live database bulk budget | Derives a search-only fitted copy, prefix-truncating bodies/payloads and then other large fields/lists as needed. | Adaptive 512 KiB-5 MiB request ceiling | Indexed payload can be incomplete; `truncated=true`, original length, and `meta.search_truncated=true` make this queryable. Files retain the prepared representation unchanged. |
| Absolute maximum fit | Permanently rejects a search document only when the smallest supported fitted shape still exceeds 5 MiB. | 5 MiB | Database document is absent; rich ERROR and `max_fit_exceeded` reason identify it. Files copy remains unchanged. |
| Mapping/parse/validation rejection | Stops retrying documents rejected as invalid. | Destination rejection | Database document is absent; inspect Permanent Drop Reasons and ERROR detail. |
| Traffic queue/spill/retry admission | Rejects new work when bounded memory/disk rails are exhausted. | Live runtime budgets | Document may never be exported; Stats and overflow summaries record the loss. |
| File/disk guard | Stops or refuses file writes before configured/volume limits are exceeded. | Configured file cap plus free-space rules | File path stops; database export may continue when still enabled. |

Useful database queries:

```text
meta.search_truncated:true
response.body.truncated:true
response.body.truncated:true AND response.body.length:>1048576
response.body.omitted:true
```

For Findings evidence, apply the same checks under `requests_responses.request.body` or `requests_responses.response.body`. Length is the original captured size, not the retained prefix size.

### Video response bodies

**Video response payloads are always omitted**, with no UI or configuration override. This avoids exporter copying, Base64 conversion, decoding, and serialization of video payloads while retaining metadata.

The policy covers live/historical Traffic, Sitemap, Findings request/response evidence, and Findings Collaborator HTTP evidence. It does not change requests, browser delivery, or Burp's retention.

Classification follows the response header:

- `Content-Type: video/*` selects metadata-only export.
- With an absent or blank Content-Type, Burp's VIDEO classification can select it.
- An explicit non-video Content-Type takes precedence over a video-like inference.

Neither file extensions nor binary content alone triggers omission. Protobuf/gRPC, NDJSON, multipart feeds, binary downloads, and text media manifests are not omitted merely because they stream or contain binary data. Audio and images are outside this video policy.

Omitted responses carry `body.omitted=true` and `body.omission_reason=video_response_body_disabled`, even when optional fields are disabled. Selected request data, status, headers, cookies, body offset/length, timing, and source metadata remain available.

Payload `b64`, `decoded_b64`, and text are absent or null. Collaborator raw-response bytes are withheld too, so they cannot bypass the policy. Empty unrelated containers are not added just to hold omission fields.

**Video omission is not a general size cap.** Large non-video bodies can still be exported, and Burp can allocate a complete response body before the exporter classifies it. The five-minute streaming window limits observation time, not body size.

Import Config cannot enable video payloads. An unrecognized `capture` section is skipped with a warning and leaves the policy unchanged.

### Malformed typed helpers

Typed helpers use `ignore_malformed: true` where supported so fuzzed values do not reject an otherwise valid document. Examples include `request.url.port`, `response.status.code`, `response.header_attributes.date`, `response.cookies.expires`, and `response.cookies.max_age`.

Date helpers accept common HTTP/cookie forms, including:

- `Fri, 27 Feb 2026 04:49:21 GMT` and `Mon, 6 Apr 2026 14:59:38 GMT`;
- `Mon, 05-Oct-26 17:18:25 GMT` and `Sun, 13-Sep-2026 05:22:25 GMT`;
- `Fri, 05-Feb-2027 20:32:14 GMT+0000` and `05 Feb 2028 20:32:01 Z`.

Browser-style dates such as `Fri Sep 18 2026 01:39:10 GMT+0000 (Coordinated Universal Time)` are normalized for the typed helper. The original Set-Cookie line stays in `response.cookies.raw`.

If OpenSearch cannot parse a helper, it indexes the rest of the document, preserves the value in `_source`, and lists the skipped field in `_ignored`. Raw `response.headers` and `response.cookies.raw` remain available; typed queries exclude the malformed value.

The `_ignored` metadata field helps show whether malformed helper values affected a query. OpenSearch 3.6 supports `exists` and exact `term` queries on `_ignored`, but not `terms` aggregations on that metadata field.

```json
{
  "query": {
    "term": {
      "_ignored": "response.cookies.expires"
    }
  }
}
```

For a broad check that any helper was ignored, use:

```json
{
  "query": {
    "exists": {
      "field": "_ignored"
    }
  }
}
```



### Document Identity, Dedupe, and Re-import

#### Document identity

- **`meta` in `_source`:** Every exported document includes `meta.schema_version`, `meta.extension_version`, and `meta.indexed_at`. Search-only fitting additionally sets `meta.search_truncated=true` when large fields are shortened for a database request.
- **Streaming observations:** `meta.capture.id` identifies one exact History row observed within a run. Its revisions share that capture ID as their database `_id`, so newer successful revisions replace the earlier database document. The capture ID does not identify an independently observed HTTP callback record, another retained row, or the same row in a later run.
- **Bulk action `_id`:** Ordinary prepared operations use their own client-generated UUID as `_id`. Streaming recovery uses the capture UUID instead, with `meta.capture.revision` as the action's external version. Database IDs and streaming versions survive retries, spill, and search fitting, independently of optional field selection.
- **Bulk NDJSON files:** Each document is an action/source line pair. Ordinary actions use `{"index":{"_id":"..."}}`; a streaming revision uses an action such as `{"index":{"_id":"<capture-id>","version":3,"version_type":"external"}}`. Files append every successfully written pair, including earlier revisions. `_index` is omitted so the user selects the destination through `/{index}/_bulk`. JSONL contains only source lines, with no Bulk action metadata.

- **Database acknowledgment integrity:** `bulk_response_item_count_mismatch` means the response contains more results than operations sent. No item can be matched confidently, so every attempted operation becomes retryable. Original IDs and streaming version guards prevent new copies or stale overwrites; Files are unchanged. Normal [retry and Stop limits](Log-Panel#export-retries-and-outage) still apply. Check **Failures**, **Recovered Failures**, **Permanent Drops**, and the [indexing log](Log-Panel#indexing-failures).

#### Deduplication policy

| Mechanism | Scope | Purpose |
| --------- | ----- | ------- |
| **Ordinary prepared-operation `_id`** | One logical prepared operation across Database, Files, retry, spill, and fitted search copies | Repeated delivery updates the same destination document instead of creating another copy. Re-sending the same exported file reuses its IDs. |
| **Streaming capture `_id` and external revision** | One exact retained History row within one live Proxy run | Newer revisions replace the same database document. Equal/older deliveries cannot overwrite it; Files still append their snapshot pairs. |
| **New export run** | Cross-run | New preparation creates new operation/capture UUIDs. Append-mode Files output retains earlier pairs and adds the new run's pairs; destination `_count` can therefore grow across runs. |
| **Repeater Tabs `captureKey` / fingerprint** | Single export run | Suppresses duplicate startup tab captures when hooks or Swing walks observe the same tab again. |
| **Findings / Sitemap periodic seen keys** | Single export run | Thirty-second polls skip rows already exported this session; finding keys include issue detail so distinct issues are not collapsed. |
| **Proxy WebSocket live callbacks** | Single export run | Exports final frames observed while the Proxy source and export run are active. |
| **History-backed stream fingerprint** | One exact retained row within one live Proxy run | Skips unchanged observations. Changed snapshots have increasing revisions while sharing one database document ID. |

Files integrity and manual destination upload responsibilities: [Config Panel - Formats](Config-Panel#formats) and [Manual Bulk API upload](Config-Panel#manual-bulk-api-upload). Stats counter and `_count` interpretation: [Stats Panel - Export accounting](Stats-Panel#export-accounting-and-diff-validation).

## Live Proxy capture and History IDs

### Independent sources and identifiers

**Traffic → Proxy** exports live API-observable HTTP exchanges from native Proxy callbacks. Other live HTTP tools use general HTTP callbacks. Burp can forward traffic without retaining a Proxy History row; ordinary live export still proceeds from the callback pair without waiting for a History ID. A separate background observer reads new retained streaming rows because Burp may omit their response callbacks. It does not replay the pre-Start History backlog.

**Traffic → Proxy History** is a separate, explicitly selected startup snapshot. It reads each retained row's own ID directly. UI History numbers are available on this source and on History-backed stream observations, not on ordinary live callback documents.

**History display IDs are not unique keys.** Imported or merged projects can contain several rows with the same number. Proxy History export preserves every occurrence, including identical rows, under separate export identities.

Streaming discovery also considers request-received time, run boundary, and listener context, so an imported completed row does not hide a new stream with the same number. This adds no export wait.

| Identifier | Export use |
| ---------- | ---------- |
| General HTTP handler `messageId()` | Other live HTTP tools' `burp.message_id`, with `meta.capture.source=live_http_callback`. Used privately to pair that API's request/response callbacks within the active run. |
| Native Proxy handler `messageId()` | Live Proxy `burp.message_id`, with `meta.capture.source=live_proxy_callback`. Used privately to pair native Proxy callbacks; it is separate from general HTTP and History IDs. |
| `ProxyHttpRequestResponse.id()` | Explicit Proxy History snapshots and History-backed live stream observations: `burp.proxy.history_id` and source-specific `burp.message_id`; this is the Burp UI History number. |

These ID namespaces are independent: the same number in two APIs does not identify the same exchange, and a callback ID cannot locate a History UI row. Use `meta.capture.source` for live sources and `burp.reporting_tool=Proxy History` for the explicit startup snapshot. History-backed records place their UI number in both `burp.proxy.history_id` and source-specific `burp.message_id`.

### Payload and field contract

The selected evidence is **one server-facing pair**, not three original/edited/auto-modified copies:

| Export path | Request source | Response source |
| ----------- | -------------- | --------------- |
| Live Proxy | Native `InterceptedResponse.initiatingRequest()`: the request sent toward the server after Burp request processing | Native `InterceptedResponse` in `handleResponseReceived`: the received server response before later client-bound edits/automatic modifications |
| Other live HTTP tools | General `HttpResponseReceived.initiatingRequest()`: the request sent toward the server | General `HttpResponseReceived`: the received server response |
| Explicit Proxy History | `ProxyHttpRequestResponse.finalRequest()` | `response()`, documented as the received server response; the original-server-response contract, not the client-bound edited variant |
| History-backed live stream observation | The exact retained row's `finalRequest()` | A fresh `originalResponse()` view of that same row; available bytes may still be partial |

These are Burp's HTTP API representations, not TCP/TLS packet captures. Protocol serialization and framing can differ from literal packets. "Original response" describes the server-to-Burp side; it does not imply exporting the original, pre-edit request.

| Field | Live HTTP, including Proxy | Explicit Proxy History |
| ----- | -------------------------- | ---------------------- |
| `burp.reporting_tool` | Callback tool name, with request-side fallback; unknown remains unavailable | `Proxy History` |
| `burp.message_id` | Native Proxy callback ID for Proxy; general HTTP callback ID for other tools | History row ID |
| `burp.proxy.history_id` | `null` / unavailable | Row `id()` |
| `burp.proxy.listener_port` | Native Proxy request callback's `listenerInterface()` port for Proxy; unavailable for other live HTTP tools | Row `listenerPort()` |
| `burp.proxy.history_is_edited` | `null` / unavailable | Row `edited()`, not an assertion about which side changed |
| `burp.proxy.request_change_stages`, `response_change_stages` | `null`: the selected callback pair does not supply those stage comparisons | `null`: retained API pair does not supply those stage comparisons |
| `burp.notes`, `burp.highlight` | Read-only response annotations; request fallback only if no response annotations object is exposed | Read-only row annotations |
| `burp.is_in_scope` | Raw Burp scope flag on the initiating sent request | Burp scope lookup for the final request URL |
| `burp.timing.req_sent`, `end`, `req_sent_to_res_end` | Source callback timestamps and their difference, not precise socket timing | Valid row timing data; unavailable/sentinel data stays unavailable |
| `burp.timing.req_sent_to_res_start` | `null`: callbacks do not expose first-byte timing | Valid row first-byte duration |

Field selection can omit optional fields entirely. Unavailable values are not guessed zeros, false flags, or empty stage arrays. Existing shared field names remain usable by History and WebSocket producers. Live Proxy WebSocket `burp.proxy.listener_port` association is covered under [WebSocket listener ports](#websocket-listener-ports).

History-backed live stream observations use the History column's row metadata, except `burp.reporting_tool` is **Proxy** and `burp.is_in_scope` is read from the final request. They retain their own History ID and listener port. No matching ID or port is copied into the independent callback observation.

### Streaming observations and coverage

For streaming live Proxy traffic, the exporter reads fresh History views on one background worker. Each changed snapshot goes through the ordinary traffic queue to the selected Files and/or Database destinations. Database retains the latest successfully indexed snapshot per exact capture; Files append each successfully written snapshot. These are full observations of the retained row, not patches to a previously exported callback document.

| Field | Meaning |
| ----- | ------- |
| `meta.capture.source` | `live_proxy_callback` for native live Proxy; `live_http_callback` for other live HTTP tools; `proxy_history_stream` for independent History-backed stream observations. Explicit Proxy History snapshots do not use these labels. |
| `meta.capture.id` | UUID for one exact History row observed in the current run; shared by its stream snapshots and used as their database `_id`. |
| `meta.capture.revision` | Increasing snapshot number after queue admission, also used as the database action's strict external version. Retries preserve that version. |
| `meta.capture.observed_at` | Snapshot preparation time, not connection completion. |
| `meta.capture.window_ends_at` | Five-minute observation deadline measured from request receipt. |
| `meta.capture.response_state` | `observed_completion_unknown`, or `incomplete_declared_length` / `inconsistent_declared_length` when an unencoded, unframed response disagrees with its declared length. Length agreement is not completion proof. |
| `meta.capture.observation_state` | `observing`, or `stopped` if a bounded final Stop observation was available. Neither state proves the response is complete. |
| `meta.capture.grpc_status_state` | On History-backed `application/grpc*` responses, `observed` when the public response exposes a `grpc-status` header, otherwise `not_observed`. This describes availability, not RPC success. |

Capture metadata is required when the source supplies it; optional field selection does not remove it. Callback documents supply only the source label.

- **Database:** filter `meta.capture.source=proxy_history_stream` for each capture's latest indexed snapshot.
- **Files or older exports:** group by `meta.capture.id` and choose the largest `meta.capture.revision`.

Do not sum revision body lengths or count each revision as a new request. A callback record can overlap the snapshots; there is no proven callback-to-History join or automatic cross-source deduplication.

**A revision replaces the whole database document**, rather than merging fields or appending new bytes. All three database destinations use strict external versions: only a greater version can replace the stored one.

An old retry or resent revision can return a version conflict. An exact exporter-owned conflict is acknowledged as already present or superseded, without another write, failure log, or retry loop. Other conflicts and delivery failures use normal handling.

Files remain an append-only record of successfully written observations. NDJSON carries the same capture ID and external version in each action; preserve those fields when importing it. Replaying equal or older actions can yield expected item-level `409` version conflicts. JSONL has no action metadata, so any later database import needs its own ID/version handling. See [Config — manual Bulk upload](Config-Panel#manual-bulk-api-upload).

Separate History rows, identical concurrent streams, reconnects, and new runs keep separate identities. Replacement does not consolidate callback records, explicit History exports, or older exports that stored revisions separately. Start never deletes or consolidates those documents.

Capture metadata is not toggleable in **Index Fields**. Explicit Proxy History snapshots keep their own source contract, including for SSE responses.

**HTTP 200 does not prove gRPC success.** Burp's original History response can lack trailing status available through a normal callback. Recovery retains the body and marks `grpc-status` availability; it does not guess RPC success or join callback trailers to an unproven History match. This is not a general trailer-capture guarantee.

The observer does not fabricate a response when History has none. It waits for a retained original response before emitting a recovered sent-request/response pair. A held request can change before forwarding; its provisional contents are not exported as a recovered sent request.

Observation ends **five minutes after request receipt**, or sooner on Stop/unload or row removal. Silence, unchanged bytes, `[DONE]`, matching Content-Length, and zero/epoch Burp timings do not prove completion.

No terminal snapshot is guaranteed. An old `observing` record remains the latest observation after its deadline, not proof of continued monitoring. The deadline does not cancel application traffic.

Resource limits also bound coverage: at most **256 pending/classified candidates**, with age-based polling and additional pacing for expensive reads. Competing streams, large bodies, and API cost can delay a read past its deadline even below the candidate cap. Capacity warnings and the [Stats counters](Stats-Panel#streaming-recovery) should be considered alongside destination failures; zero indexing failures alone does not establish that every stream was observed.

Recovery depends on Burp retaining accessible response bytes and supports SSE headers plus the custom streaming selections described in [Config](Config-Panel#streaming-live-proxy-responses). Pre-Start/imported History is excluded, and unfinished monitoring is not resumed in a later run. If a longer response is needed, an explicit Proxy History export after the exchange can capture what Burp then retains.

Selection uses the original response's declared `text/event-stream`, not History's inferred MIME. Non-SSE responses can match supported custom project rules read at Start, up to **1,024 enabled rules**.

Invalid or unsupported settings fall back to SSE-header recognition. That fallback works even when Burp's automatic SSE-treatment option is off, so a normal callback record and an SSE snapshot can coexist. Recovery applies only to live Proxy HTTP.

New Traffic indexes include typed capture mappings. An older existing index may fail Start's required-mapping compatibility check. Preserve existing data and arrange an appropriate mapping/index migration; Start does not silently rewrite or delete it.

#### Polling and resource behavior

One worker discovers new retained exchanges and refreshes known streams. Discovery targets every five seconds while recent live Proxy requests keep it active. Although old History is not exported, Burp's API enumerates that list; large projects can therefore make discovery expensive.

The pre-Start baseline holds at most **250,000** row-context keys: History ID, request-received instant, and listener port. Reaching that limit at initialization disables recovery with a warning, while ordinary callback capture continues.

Known candidates use this request-age schedule:

| Age since request receipt | Target response-read interval |
| ------------------------- | ----------------------------- |
| Under 30 seconds | 5 seconds |
| 30 seconds to under 2 minutes | 10 seconds |
| 2 minutes to under 3 minutes | 20 seconds |
| 3 minutes to under 5 minutes | 30 seconds |
| 5 minutes or later | No further observation of that exchange |

These are target minimum intervals, not guarantees. Large bodies slow polling further: the target is the larger of the age interval and `observed bytes / 256 KiB`, capped at five minutes. An **8 MiB** body therefore has at least a **32-second** target, unless its observation window ends first.

The **256 KiB-per-second** pacing rate controls repeated body reads, not network throughput, aggregate export rate, or maximum body size.

Polling slows further after expensive Burp reads or document preparation. Competing candidates, History enumeration, and scheduler delays can extend the wait beyond the target intervals.

Unchanged content produces no normal snapshot. It still has to be read from Burp, but repeated Base64 conversion, decompression, and text extraction are skipped. Each body is acquired once per attempt; its length also affects pacing.

Same-length body edits, header changes, and exported metadata changes can produce a new revision. Between polls, only comparison digests are retained—not full bodies. A quiet stream keeps its slot until deadline, removal, or Stop. Interception time and waiting for headers count toward the same five-minute window.

Each revision contains the **full selected request/response**, not a delta. For example, delivered body snapshots of **100 KiB**, **200 KiB**, and **300 KiB** leave one latest **300 KiB** body in Database, but all three snapshots in Files.

Every revision still needs serialization and delivery. Replacement reduces searchable copies, not bandwidth or indexing work. Physical database size may fall only after normal background reclamation; the exporter does not force merges or change retention.

The search-only pressure fitter can shorten the database copy and marks that separately; it does not shorten Files output. A partial observation and a search-truncated copy are different conditions. Latest-only storage does not extend the five-minute observation window, prove completion, or override the unconditional video-body omission policy.

The 256-candidate cap bounds tracking, not total response bytes or the size of one public API response copy. A large body can be expensive to acquire, hash, and serialize even when only one exchange is tracked. Narrow export scope where practical and review observation counters alongside destination delivery results.

Streaming preparation shares a memory budget with startup/periodic snapshots and background Repeater preparation. A busy budget postpones preparation (`memory_deferred`) without extending the five-minute deadline.

Accepted snapshots then enter the separately bounded Traffic Queue/Spill. These estimates do not cap total JVM memory, and Files content is not shortened to fit them. See [Snapshot Build-Ahead](Stats-Panel#database-capacity).

Graceful **Stop** attempts a final refresh of tracked rows within the existing **20-second shared shutdown budget**, reserving time for delivery and cleanup. Time already spent stopping other work reduces the opportunity for a final refresh; it does not add to the shutdown budget.

The final pass skips normal polling delays, but a slow Burp API call can prevent every row from being refreshed. Already queued snapshots can still drain. An unchanged row can produce a final `stopped` observation.

Nonzero `final_unread` and a warning identify rows not refreshed. Zero does not prove that streams ended or every exchange was captured. Stop neither waits for stream completion nor delays proxy forwarding.

Observation pacing is separate from database backoff. OpenSearch cooldowns and retries protect delivery after queue admission; streaming pacing controls when evidence is read from Burp. Successful delivery cannot supply bytes that were never observed, and queue admission is not a delivery acknowledgement. See [Database Capacity](Stats-Panel#database-capacity).

### Notes are strictly read-only

The exporter never sets, appends, clears, restores, or temporarily uses traffic Notes. This includes automated Notes and Notes written by other extensions, not just human edits. Existing Notes text and whitespace are exported verbatim when selected and exposed by the source.

### Delivery, lifecycle, and validation

Live HTTP callbacks capture metadata, parameter provenance, and body inputs. A bounded background worker builds body representations, serializes documents, and submits them to Traffic Queue/Spill. Disk writes and destination sends do not run on these callbacks.

A request initially excluded from export can become eligible in its final sent form. The final pair is checked against source and export scope before queueing; `burp.is_in_scope` remains Burp's scope flag, not the custom export decision.

Callbacks do not search History or intentionally wait to forward traffic, but source reads/copies and parameter collection still cost processing time. Live export works even when History is disabled, delayed, deleted, or excluded.

Scope checks use the original readable request URL, independently of the 1,000-row parameter cap. The response stage reads its initiating sent request afresh so later request changes remain visible. If Burp cannot supply the URL, best-effort reconstruction may use a capped query; raw evidence remains subject to the selected fields and capture/size policies.

After approximately **120 seconds** without a response, a request can be exported alone; checks run every **30 seconds**. This uses the observed request callback view, so it cannot establish changes made by later handlers.

Publication releases the payload but normally keeps a small pairing receipt, allowing a later full response pair in the same run. Normal pairs are accepted once, including identical concurrent exchanges with distinct IDs in the same callback namespace.

Live Proxy and other live HTTP tools share **100,000 receipts**, containing pairing metadata rather than request/response objects or bodies. They do not expire solely by age.

When full, the oldest eligible receipt can be reclaimed after at least two minutes and completed request preparation/request-only queue handling. Responses arriving afterward cannot use that pair. If none is eligible, a new callback capture is rejected before costly body preparation; Burp traffic does not wait.

Independent History-backed streaming recovery can still observe a retained response, but is not a guaranteed fallback for rejected or reclaimed captures.

The HTTP receipt count is separate from payload admission. Live HTTP and WebSockets share an estimated **8–256 MiB** byte budget, adjusted to heap headroom and destination pressure, with one preparation worker. It covers captured payloads, queued/in-flight preparation and prepared traffic delivery, not total process memory or Burp's own allocations. No traffic callback waits for a free capacity slot.

If capacity is unavailable, the affected capture is rejected and reported in aggregate Log notices and destination failure totals; spill failures also have drop reasons. A later HTTP response can still be attempted while its receipt remains eligible. For WebSockets, losing only the received-stage comparison leaves final-frame capture eligible. [Live HTTP Capture Stats](Stats-Panel#live-http-capture) separates shared byte/preparation occupancy from HTTP receipts. Stop clears pending capture state and preserves the run's counters for review; the next Start resets them.

If request-only preparation or queue handling fails, aggregate error reporting makes the failure visible while later orphan checks continue. Eligibility for a subsequent response remains subject to the same run and receipt-capacity rules. A queue admission is still not proof of file/database delivery.

Stop closes new request intake and drains accepted work within its budget. Pending run state is discarded at Stop/unload, not replayed at the next Start. Delayed preparation cannot refill a stopped or newer run's queue.

Traffic, retries, periodic snapshots, and exported logs stay tied to their originating run. Late completions cannot reach a new run's destinations or increase its counters. A drained run can stop sooner than the **20-second** budget.

Live-traffic disk overflow uses Traffic Spill: **768 MiB per Burp project across instances**, with a separate **1 GiB free-space reserve**. Protected storage and abandoned-instance filesystem cleanup never rewrite traffic Notes.

Spill preserves the captured body and delivery identity without shortening bodies for an internal JSON string limit. Database size fitting remains separate and does not shorten Files. Malformed spill records are discarded with an ERROR and counted in **Traffic Spill → Dropped**, before reaching either destination.

To validate delivery, combine source counts, queue/spill/retry state, streaming coverage, and Stop summaries in [Stats](Stats-Panel) and [Log](Log-Panel). A connection test or queue entry is not proof of successful indexing.

Spot-check the sent request and original server response. History snapshots and streaming observations can be matched to their UI row IDs. Callback documents intentionally lack History IDs.

## Parameter integrity messages

In-app **Stats** Parameter Integrity tooltips and DEBUG `[ParameterIntegrity]` log lines point at anchors on this page (Log lines show `Wiki: Reference#…`).

| Category anchor | Typical Stats row |
| --------------- | ----------------- |
| [misgate_binary](Reference#misgate_binary) | Mis-gate Suspects |
| [skip_path_rescued](Reference#skip_path_rescued) | Skip-path Rescued |
| [wire_replaced](Reference#wire_replaced) | Wire BODY Replaced |
| [supplemental_added](Reference#supplemental_added) | Supplemental BODY Used |
| [supplemental_rejected_non_form](Reference#supplemental_rejected_non_form) | Supplemental Rejected (non-form) |
| [wire_dropped](Reference#wire_dropped) | Wire BODY Dropped (entries) |
| [body_params_truncated](Reference#body_params_truncated) | BODY cap (pairs with Wire BODY Dropped) |
| [compressed_wire_body_params](Reference#compressed_wire_body_params) | Rollup for wire replace / drop / supplement family |

Integrity messages state the outcome and include an exact wiki anchor. Database queries are optional when the affected endpoint or helper field does not matter to the test.

Burp-first triage:

1. Is the host/endpoint in scope?
2. Does the test depend on `request.parameters`, URL/query helpers, or another derived helper field?
3. If no, stop; no OpenSearch query is needed.
4. If yes, check the Stats row and the exact wiki anchor from the log line.
5. Use OpenSearch drill-down only when the expected derived data may affect a finding or validation set.

Severity policy:

- DEBUG covers common derived-field hygiene, routine corrections, and optional drill-down pointers.
- WARN is reserved for unexpected live events or integrity failures that may deserve attention in the current Burp session.

`parameter_integrity_detail` documents use `event.type=parameter_integrity_detail` with `event.level=DEBUG` and include `event.data.category`, `event.data.phase`, `event.data.doc_count`, `event.data.unique_url_count`, `event.data.sample_urls`, `event.data.impact`, and Lucene query hints. Categories with useful full URL review also include chunked `event.data.urls` lists (`chunk` / `chunk_count`). `supplemental_added` records representative sample URLs only because the full list is usually not useful for manual validation.

Details can combine reports. `event.data.report_count` counts reports; `doc_count` totals affected documents. `unique_url_count` counts distinct URLs within one category/phase/originating-thread group—not the whole run. `event.thread` identifies that thread. Full URL lists are included for categories that support them.

Lucene in OpenSearch Dashboards stays consistent with API query-string searches. The `_search` API can add detail when the Wiki or Stats answer is not enough and the derived field matters.

### Derived-field limitations / review when relevant

These entries say the exporter preserved raw evidence while adjusting a derived helper field. They usually do not require action during a Burp workflow.

#### body_params_truncated

**Definition:** more than 1,000 BODY parameters; first 1,000 kept in `request.parameters`.

**Impact:** No raw loss; wire `body.b64`, decoded `body.decoded_b64` when present, and eligible `body.text` stay available.

**When it matters:** in-scope endpoints where parameter count or names after the cap matter.

**Validate:** `event.type:parameter_integrity_detail AND event.data.category:body_params_truncated` | Stats: BODY cap rows | Detail: `event.data.urls`

#### url_params_truncated

**Definition:** more than 1,000 URL parameters; structured parameters and derived path/query helpers are capped.

**Impact:** The readable original `request.url.raw` / `.text` and scope checks retain the full URL when Burp exposes it. The cap does not shorten raw body evidence. Best-effort URL reconstruction can use the capped query when the original URL is unavailable; separate database pressure fitting can also shorten large fields.

**When it matters:** signed URLs, gateway behavior, or query-completeness tests.

**Validate:** `event.type:parameter_integrity_detail AND event.data.category:url_params_truncated` | Stats: URL cap rows

#### misgate_binary

**Definition:** The request declares form/multipart data, but body inspection indicates binary content. BODY parameter enumeration is skipped.

**Impact:** No raw loss; `request.parameters` BODY rows may be absent by design.

**When it matters:** in-scope hosts expected to contain real form fields.

**Validate:** `event.type:parameter_integrity_detail AND event.data.category:misgate_binary` | Stats: **Mis-gate Suspects**

#### wire_dropped

**Definition:** suspect Burp-derived BODY rows removed after wire vs logical comparison.

**Impact:** No raw loss; dropped entries removed from `request.parameters`.

**When it matters:** compressed forms where BODY parameter search helpers matter.

**Validate:** `event.type:parameter_integrity_detail AND event.data.category:wire_dropped` | Stats: **Wire BODY Dropped (entries)**

#### supplemental_rejected_non_form

**Definition:** The body content appears to be JSON, protobuf, or other non-form data, so no form parameters are invented.

**Impact:** No raw loss; no synthetic BODY parameters.

**When it matters:** Endpoints expected to contain URL-encoded forms after decompression.

**Validate:** `event.type:parameter_integrity_detail AND event.data.category:supplemental_rejected_non_form` | Stats: **Supplemental Rejected (non-form)**

#### unexpected_body_enumeration_gate

**Definition:** WARN — BODY enumeration skipped for declared form/multipart though inference was not binary.

**Impact:** The raw body remains available; this is unusual on application traffic.

**When it matters:** any occurrence on in-scope application traffic.

**Validate:** Log search `BODY enumeration skipped despite declared form`; compare wire `body.b64`, decoded `body.decoded_b64`, chain metadata, and `body.text`.

### No raw data lost; derived field adjusted

These entries are usually informational.

#### compressed_wire_body_params

**Definition:** DEBUG rollup grouping wire replace/drop/supplement categories.

**Impact:** No raw loss. Drill into: `wire_replaced`, `wire_dropped`, `supplemental_added`, `supplemental_rejected_non_form`, `skip_path_rescued`.

#### wire_replaced

**Definition:** BODY parameters from the compressed wire representation were replaced with parameters decoded from the URL-encoded form.

**Impact:** No raw loss; corrected `request.parameters`.

**Validate:** `event.type:parameter_integrity_detail AND event.data.category:wire_replaced` | Stats: **Wire BODY Replaced**

#### supplemental_added

**Definition:** BODY rows added from safe logical urlencoded bytes when Burp supplied none.

**Impact:** No raw loss; detail docs use sample URLs only.

**Validate:** `event.type:parameter_integrity_detail AND event.data.category:supplemental_added` | Stats: **Supplemental BODY Used**

#### skip_path_rescued

**Definition:** Although normal BODY enumeration was skipped, readable form fields were recovered into `request.parameters`.

**Impact:** No raw loss.

**Validate:** `event.type:parameter_integrity_detail AND event.data.category:skip_path_rescued` | Stats: **Skip-path Rescued**

#### synthetic_body_parameter_drops

**Definition:** synthetic/nonsensical Burp BODY rows dropped before indexing.

**Impact:** No raw loss.

**Validate:** session stop Stats JSON / `stats_snapshot` synthesized-body counters.

## Export efficiency, stability, and observability

| Question | Reference |
| -------- | --------- |
| How does export affect Burp's memory and disk? | [Stats — Traffic and memory](Stats-Panel#traffic-and-memory), including managed temporary storage and cleanup. |
| What happens when the destination slows down? | [Stats — Database Capacity](Stats-Panel#database-capacity) and [Log — Export retries and outage](Log-Panel#export-retries-and-outage). |
| What work occurs during live capture? | [Delivery, lifecycle, and validation](#delivery-lifecycle-and-validation); streaming observations have separate [polling and resource limits](#polling-and-resource-behavior). |
| What do diagnostics retain or redact? | [Log — What to expect](Log-Panel#what-to-expect). |
| How can exported metrics be queried later? | [Stats — Exporter stats_snapshot](Stats-Panel#exporter-stats_snapshot-in-opensearch). |

## Troubleshooting

| Symptom | Look here |
| ------- | --------- |
| No cluster / connection refused | [OpenSearch Home](https://github.com/AnomalousVectors/opensearch/wiki); Config **Test Connection** tooltip |
| Base URL rejected before connection | Supply only an absolute HTTP(S) root endpoint: scheme, host, and optional port. Remove paths, query strings, fragments, and embedded credentials. [Config — Destinations](Config-Panel#destinations) |
| Database fails to start on existing index settings | Check the mismatch in Log. Correct the settings or recreate the index; Start does not modify/delete it. Files can continue alone if initialized. A `401`/`403` on optional `_settings` inspection warns and continues unverified. [Control actions](Config-Panel#control-actions) |
| Authorization disappears during a run | Database pauses and probes automatically while Files can continue. After index revalidation, pending writes resume; already-delivered data is not restored automatically. Start a new export to repopulate lost destination data. [Config — Credential lifetime](Config-Panel#credential-lifetime-and-mid-run-auth-failures) |
| `Database response exceeded ... reply budget` | The database service returned an oversized reply; it is not a limit on captured application responses. Review the endpoint and server response. Partial bulk acknowledgments are not counted as successful delivery. |
| Backlog done but database not caught up | [Log — Run health](Log-Panel#run-health); [Stats — Failures vs Recovered](Stats-Panel#file-counts-and-database-counts) |
| Live Proxy documents absent or delayed | Check run readiness, Proxy selection, scope, Traffic Counts, Pending Orphans, and queues/spill/retries. Live capture does not require a History ID. [Live Proxy capture](#live-proxy-capture-and-history-ids) |
| No `[SnapshotExport]` after **Start** | [Log — Run checklist](Log-Panel#run-checklist) |
| Amazon throughput gap / chart lull | [Log — Amazon signals](Log-Panel#amazon-opensearch-signals); [Stats — Database Capacity](Stats-Panel#database-capacity); [Stats FAQ](Stats-Panel#amazon-opensearch-search-destination-faq) |
| Soft outage / shared cooldown / "export stopped?" | [Stats FAQ](Stats-Panel#amazon-opensearch-search-destination-faq); capacity pressure uses pacing, while repeated AUTH pauses for automatic recovery without disabling Database |
| Remote Database: chart lull / Failures ahead of Recovered | Wait for both backlog processing and retry recovery; large runs can take much longer than five minutes. [Monitoring](Config-Panel#monitoring-remote-database-exports); [Database Capacity](Stats-Panel#database-capacity) |
| Soft Outage + Traffic Spill Ready/In use/Full | Soft Outage paces; Traffic Spill absorbs live overflow until Full (reject new). [Stats — Overview](Stats-Panel#overview), [Stats — Traffic Spill](Stats-Panel#traffic-spill), [Config — Monitoring](Config-Panel#monitoring-remote-database-exports) |
| Stop took too long / Permanent Drops on Stop | Graceful Stop ~20s wall-clock; undrained retries become Permanent Drops; second Stop is force-abort. [Config — Control actions](Config-Panel#control-actions) |
| **Failures** > **Recovered** after **Stop** | Review **Permanent Drops** and Stop logs. Undrained retry work is discarded at the run boundary; a later Start does not resume it. Use [Files alone](Config-Panel#file-only-fallback) for a separately importable fallback rather than Files+Database under pressure. |
| Credentials or destination values appear in diagnostics | Known credentials, sensitive headers/parameters, and common echoed values are redacted. Preserve any remaining secret exposure securely and report it as a bug. [Log — What to expect](Log-Panel#what-to-expect) |
| Temporary / session credentials mid-run | Prefer Amazon **IAM SigV4 - Profile**; [Config — Credential lifetime](Config-Panel#credential-lifetime-and-mid-run-auth-failures) |
| DEBUG `[ParameterIntegrity]` | Hover Stats row; [Parameter integrity messages](Reference#parameter-integrity-messages) |
| ERROR / `[PERMANENT]` | [Log — Indexing failures](Log-Panel#indexing-failures) |
| **Exported** vs `_count` mismatch | [Stats — Stop reconciliation](Stats-Panel#stop-reconciliation); [OpenSearch API](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch); remember cumulative `_count` and nested Lucene inflation ([Stats FAQ](Stats-Panel#amazon-opensearch-search-destination-faq)) |
| Discover empty | [OpenSearch Dashboards](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch-Dashboards) — pattern, time field, range |
| Discover Bad Request (large body) | [Dashboards — Known limits](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch-Dashboards) |
