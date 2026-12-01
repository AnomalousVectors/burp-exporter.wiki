Deep detail that does **not** map 1:1 to a single Config, Log, or Stats control. Per-control detail: UI tooltips. Tab-specific technical depth: [Config Panel](Config-Panel), [Log Panel](Log-Panel), [Stats Panel](Stats-Panel).

## On this page

- **Data Integrity** - raw vs derived, OpenSearch write triage, agent HTTP layout, query cookbook; capacity / Failures accounting cross-links
- **[Video response bodies](#video-response-bodies)** - fixed omission policy, classification, and query fields
- **Live Proxy capture and History IDs** - server-facing evidence, source-specific IDs, read-only Notes, run boundaries, and troubleshooting
- **Parameter integrity messages** - DEBUG log catalog and wiki anchors (Log + Stats cross-surface)
- **Export efficiency** - cross-cutting outcomes; implementation in Contributor Guide
- **Troubleshooting** - symptom routing to Config, Log, Stats, OpenSearch wiki

**Panel technical detail:** [Config Panel](Config-Panel) | [Log Panel](Log-Panel) | [Stats Panel](Stats-Panel)

**Example placeholders:** URLs use `opensearch.url`. Index names use **`INDEX_BASE_NAME`** (default **`tool-burp`**).

## Related documentation

| Step | Where |
| ---- | ----- |
| First run | [Home - Quick Start](Home#quick-start) |
| Config, destinations, indexes, file re-import | [Config Panel](Config-Panel) |
| Log lines, retries, ingestion errors | [Log Panel](Log-Panel) |
| Counts, Overview / Traffic Spill, Database Capacity, stats_snapshot, memory | [Stats Panel](Stats-Panel) |
| Local OpenSearch + Dashboards | [OpenSearch wiki - Home](https://github.com/AnomalousVectors/opensearch/wiki) |
| Build and internals | [Contributor Guide](Contributor-Guide) |
| Cross-panel integrity and queries | This page |

**OpenSearch API:** [Bulk API](https://docs.opensearch.org/latest/api-reference/document-apis/bulk/) | [Java client bulk guide](https://github.com/opensearch-project/opensearch-java/blob/main/guides/bulk.md). Live traffic uses the standard Bulk API with materialized NDJSON batches, not the Streaming Bulk API.

## Data Integrity

This section helps answer the first question raised by an integrity log: **was raw data lost?** For Parameter Integrity entries, the normal answer is **no**: raw request/response evidence is preserved, and the exporter adjusted derived helper fields such as `request.parameters` to avoid indexing junk or misleading data. OpenSearch write/retry/drop entries are different; those can mean indexed documents are missing or delayed.

#### Overview

- Raw HTTP evidence is the primary fidelity guarantee. Files retain the full prepared document after capture policy and field selection. [Video response payloads](#video-response-bodies) are always omitted with an explicit reason. For included payloads, `body.b64` is the exact captured wire representation; `body.decoded_b64` is the deepest successfully decoded `Content-Encoding` representation when at least one layer was removed. Database export normally retains both available representations and WebSocket payload bytes, but may prefix-truncate large search fields under bulk-budget pressure; affected objects set `truncated=true`, `meta.search_truncated=true`, and length fields retain the original captured wire length.
- Derived fields such as `request.parameters`, `request.body.text`, `response.body.text`, `request.path.query`, `burp.repeater.*`, and exporter stats are convenience/search/analysis surfaces. They can be intentionally absent, capped, null, or best-effort without implying raw evidence was lost. Binary decoded data remains available in `decoded_b64` even when `text` is null.
- Most high-cardinality or odd BODY-parameter signals in testing and research traffic come from fuzzing, analytics, stats, tracking, generated fields, compressed bodies, or intentionally noisy endpoints. Treat them as derived-field hygiene unless the host/endpoint and helper field matter to the analysis objective.
- Exporter `stats_snapshot` data, LogPanel summaries, session stop Stats JSON, and `parameter_integrity_detail` documents are validation surfaces. LogPanel gives the bottom line and exact wiki anchor; OpenSearch drill-down is optional and useful only when the affected derived data may matter.

#### Raw Evidence vs Derived Fields

This distinction separates derived-field adjustments from raw evidence loss:

- **Wire evidence:** For included payloads, Files preserve full `body.b64` and the captured length. Database documents normally do too; when search-only pressure fitting activates, `body.b64` can contain a retained prefix while `body.length` stays the original wire length and `body.truncated=true` marks the difference. Unconditional video omission is a separate, explicitly marked policy applied to both destinations.
- **Decoded evidence:** `body.decoded_b64` preserves the deepest successful progressive decode, even if the remaining representation is binary or a later encoding layer fails. `body.content_encoding.applied`, `.remaining`, and `.complete` make partial decoding explicit. Up to eight layers are attempted with an 8 MiB expanded-output bound per layer.
- **Derived text:** `body.text` is searchable and useful for LLM/agent workflows, but it is conditional and derives from the deepest decoded bytes. A missing `body.text` usually means the representation is binary or the media type is not appropriate for text extraction; it does not mean the bytes were thrown away.
- **Derived parameters:** `request.parameters` is a search helper built from Montoya parameter APIs plus exporter safeguards. It may be capped, supplemented, or intentionally incomplete while raw body bytes remain complete. Supplemental form decoding preserves literal whitespace, decodes valid percent escapes once, and leaves malformed escapes literal. A component that cannot be decoded in the selected charset retains its encoded spelling rather than replacement characters. Use raw body evidence to resolve ambiguous or intentionally malformed form data.
- **Best-effort metadata:** Repeater tab/group fields and live callback timing depend on the public API/Swing surfaces. Native live Proxy HTTP callbacks supply their listener port; [live Proxy WebSockets](#websocket-listener-ports) associate it from matching upgrade metadata when available. HTTP callback observations do not supply History IDs, row edited flags or modification-stage arrays. Separate History-backed streaming observations retain their own row metadata without enriching or joining callback records. See [Live Proxy capture and History IDs](#live-proxy-capture-and-history-ids).
- **Export Stats:** exporter `stats_snapshot` and `parameter_integrity_detail` documents explain what happened during export; they are not application traffic evidence.

#### Logging

Parameter integrity and related Log panel messages: [Parameter integrity messages](#parameter-integrity-messages).

Burp-first triage questions:

1. Is the host/endpoint in scope?
2. Does the test depend on `request.parameters`, URL/query helpers, or another derived helper field?
3. If not, the entry is usually informational and no OpenSearch query is needed.
4. If it does, the Stats row and exact wiki anchor from the log line provide the next level of detail.
5. OpenSearch drill-down can add evidence when the expected derived data may affect a finding or validation set.

Severity policy: DEBUG for routine derived-field hygiene; WARN/ERROR when action may be needed. Full message catalog: [Parameter integrity messages](#parameter-integrity-messages).
##### OpenSearch write may be missing or delayed

These entries affect whether documents reached OpenSearch or whether exact-search helper fields are less complete.

###### permanent_drops

**Definition:** Database work was permanently rejected or discarded rather than retained for retry. Reasons include mapping or validation rejection, failure to fit the absolute document-size limit, an unavailable destination, and undrained work discarded during Stop. **Permanent Drop Reasons** distinguishes these cases.

**Impact:** The database may be missing affected documents or updates. Non-zero permanent drops are actionable; check the reason breakdown to understand why delivery ended. Files may still contain the document when that destination is enabled.

**Example:** retry coordinator logs include `[PERMANENT]`, and Stats rows show non-zero `Permanent Drops`.

**When to investigate:** investigate any non-zero permanent drop count.

**How to validate:** grep exporter logs for `[PERMANENT]`, check Stats `Permanent Drops` / `Permanent Drop Reasons`, and inspect sparse `event.data.stats.permanent_drop_reason_counts` in exporter `stats_snapshot` docs.

**Expected benign cases:** none for release-quality runs. Test runs that intentionally push malformed docs clean up the resulting data and document the reason.

###### retry_queue_growth

**Definition:** OpenSearch writes are queued for retry because a push failed or the destination is temporarily unavailable.

**Impact:** OpenSearch may be behind. Queued docs are not fully indexed until retry pressure drains. pending OpenSearch docs may lag behind file output and Stats exported counters.

**Example:** Stats rows `Queue Depth` and `Oldest Queued Age` grow while `Consecutive Failures` remains non-zero or last success is stale.

**When to investigate:** investigate if age grows continuously, one index stalls while others drain, or Stop does not flush the queue.

**How to validate:** use Stats `Queue Depth`, `Oldest Queued Age`, `Consecutive Failures`, and per-index retry/drop rows. Check OpenSearch connectivity and credentials.

**Expected benign cases:** short cluster outages, TLS handshake hiccups, temporary `429`/`502`/`503`/`504` / timeout-style capacity pressure (soft outage + shared cooldown), or Stop waiting for in-flight pushes. **Failures** can rise and later match **Recovered Failures** without document loss when the retry drain succeeds.

###### immense_term_rejected

**Definition:** Lucene rejects a `keyword` value longer than 32,766 UTF-8 bytes if the mapping does not guard it.

**Impact:** Raw `_source` can preserve the value, but exact keyword search/aggregation/sort may miss over-long values. current mappings set `ignore_above: 8191` on keyword fields so oversized values stay in `_source` and are skipped only from the keyword inverted index.

**Example:** OpenSearch returns `Document contains at least one immense term`.

**When this matters:** review if the error appears in logs or if exact-match queries miss very long values.

**How to validate if it matters:** search exporter logs for `immense term`; check whether the failed field is a very long keyword helper. After an extension upgrade, delete stale indexes and **Start** again if schema errors persist.

**Common benign causes:** very long headers, URLs, cookies, payload-derived strings, or evidence blobs that are best read from `_source` instead of keyword fields.

###### nested_document_limit_exceeded

**Definition:** OpenSearch's default nested-object limit is 10,000 nested children per document; huge parameter/header/cookie arrays can exceed it.

**Impact:** OpenSearch may be missing the affected document. This is a write-blocking integrity problem if it appears. the affected OpenSearch document is rejected unless the exporter caps/filtering prevented the oversized nested arrays first.

**Example:** OpenSearch returns `nested documents has exceeded`.

**When to investigate:** investigate any occurrence. Current caps and synthetic BODY filtering are designed to prevent this without raising the mapping limit.

**How to validate:** search logs for `nested documents has exceeded`, check permanent drops, and review Parameter Integrity caps/drops.

**Expected benign cases:** none in normal operation.

##### Count and reconciliation logs

Stop reconciliation lines (`[Stats] Session stop`, final stats push): [Stats Panel — Stop reconciliation](Stats-Panel#stop-reconciliation). Compare with OpenSearch validation below.

##### Viewing limitations

###### discover_large_body_highlighting_failures

**Definition:** Dashboards/Kibana Discover can fail to render large evidence bodies even though OpenSearch stored the document.

**Impact:** This is a viewer limitation, not an exporter write failure. writes, `_doc` fetches, non-highlight `_search`, reindex, snapshot/restore, and embedding pipelines that read `_source` are unaffected.

**Example:** `search_phase_execution_exception -> parse_exception -> stream_constraints_exception` with a 50,000,000-character string ceiling.

**When this matters:** review if analysts rely on Discover preview/highlighting for large bodies or findings with many nested evidence pairs.

**How to validate if it matters:** fetch by `_id` or run `_search` without highlighting. In Dashboards/Kibana, set `doc_table:highlight` to `false`; for backend parsing limits, raise `opensearch.json.max_string_length` (or Elasticsearch equivalent) and restart the backend.

**Common benign causes:** large request/response bodies, large findings evidence arrays, and wildcard highlighting on body fields.

#### Canonical HTTP document layout for agents

The Traffic index, Sitemap HTTP documents, Findings `requests_responses`, and Findings Collaborator HTTP sub-documents now share the same agent-oriented HTTP shape:

- `request.url` is an object: `raw`, `text`, `scheme`, `host`, `port`, `path`, `query`, and `fragment`. Use `request.url.raw` (or `requests_responses.request.url.raw` inside Findings) for exact URL filters. Use `request.url.text` for full-text URL search, including long or fuzzed query strings.
- `request.headers` and `response.headers` are ordered nested lists. Each row has `name`, `raw`, `value`, and `ordinal`. `name` is normalized for grouping; `raw` preserves the original header name casing Burp exposed. Duplicate headers stay as separate rows instead of dynamic fields.
- `request.cookies` is an ordered nested list parsed from Cookie headers: `name`, `value`, `raw`, and `ordinal`.
- `response.cookies` is an ordered nested list parsed from Set-Cookie headers when available, including `domain`, `path`, `expires`, `max_age`, `secure`, `http_only`, `same_site`, `partitioned`, `raw`, and `ordinal`. The `raw` Set-Cookie line remains the authoritative evidence when attributes are malformed or unusual. `expires` and `max_age` are typed helpers for date/range queries: recognized Expires forms may be normalized to ISO for indexing, while `max_age` remains the observed seconds string in `_source` and indexes as a long when parseable.
- `request.parameters` remains the parameter list for URL/BODY/JSON/XML-style parameters. COOKIE rows are intentionally excluded and live under `request.cookies`.
- `request.content_type` is a derived/declared content-type object, not a header entry. It includes raw header value, parsed media type, charset, Burp-declared value/enum, and exporter inference.
- `response.mime_type` is a MIME/content-type object with raw Content-Type, parsed media type, charset, Burp MIME, stated MIME, and body-inferred MIME.
- `response.header_attributes.date` is a typed helper for the standard response `Date` header. The raw header row remains in `response.headers`; common HTTP date strings are indexed as dates, while malformed dates are preserved in `_source` and skipped from the date index instead of rejecting the document.
- Removed dynamic HTTP header fields include `request.header.<name>` and `response.header.<name>`. Use nested header rows instead.

WebSocket traffic uses `websocket.message_type` for the type supplied by Burp and `websocket.inferred_message_type` for the exporter's payload-byte classification. Historic Proxy WebSocket rows expose `websocket.history_has_edited_payload`; live Proxy frames expose `websocket.change_stages` when both received and about-to-be-sent payloads were observed. `websocket.payload.b64` preserves the bytes available to the exporter, subject to search-only size fitting; live text payloads have the upstream limitation below and are not a universal original-wire-byte guarantee.

#### WebSocket listener ports

`burp.proxy.listener_port` identifies the **ingress Burp Proxy listener**, such as 8080 or 8081.

| WebSocket source | Listener-port availability |
| --- | --- |
| Live Proxy | Best-effort association with the observed HTTP upgrade handshake; unavailable or ambiguous matches remain `null`. |
| Proxy History | The listener port retained on that exact History row. |
| Burp-originated tools, including Repeater | No ingress Proxy listener; the field remains `null`. |

Live association compares the destination, exact path/query and WebSocket handshake key. Reusing matching handshake metadata across different listeners makes the association ambiguous. Missing, malformed or rewritten metadata can also prevent matching. Frames still export without a listener port; an empty value does not mean the frame was discarded. If a later conflicting handshake makes an association ambiguous, subsequent frames have an unknown port; previously exported records are not rewritten. Optional field selection can omit the field entirely.

The lookup retains at most **4,096** recent handshake entries for **five minutes after their last observation**, without polling Proxy History or inspecting frame payloads. Capacity or expiry can leave a new connection's listener unknown. **This is not a five-minute WebSocket capture limit:** an established connection keeps its associated port across Stop/Start and lookup expiry, unless a conflicting observation invalidates it. Handshakes observed since extension load can supply metadata even when they occurred before Start; messages exchanged while export is stopped are not exported. HTTP streaming-response recovery has its own separate five-minute observation window.

#### WebSocket text fidelity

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

Live capture remains available without a guessed encoding conversion that could damage correctly decoded text on a future Burp release. Export scope filters saved records; it does not guarantee protection from this host defect on a connection observed by a selected live source. When payload fidelity is important, compare the application's behavior with live WebSocket capture stopped. Stop detaches the exporter's message handlers without closing the connections, and restart can reattach for selected sources on still-open connections observed since extension load. Messages already in a callback at Stop may still complete. If Burp rejects detachment, export observation is disabled but forwarding callbacks can remain attached; check the [WebSocket capture warnings](Log-Panel#live-websocket-capture).

Explicit **Proxy History** export reads the byte payload retained by Burp rather than forwarding live text actions. It cannot reconstruct original bytes that were already altered before that retained observation, and it does not replace live Repeater/other-tool coverage. HTTP streaming-response recovery is separate; its adaptive polling and five-minute observation window do not apply to a WebSocket connection's lifetime.

#### Field Selection and Partial Export

- The Fields panel controls document `_source`, not the search database mapping. Unchecked optional leaves are stripped before database/file export; required fields remain.
- Partial-field exports remain valid sparse documents. Optional fields can be absent or null, especially large bodies, headers, cookies, Repeater metadata, and derived text fields.
- Disabling a field can reduce storage/bandwidth but can also remove inputs an agent expected. Check the active field selection before treating absent optional fields as evidence that Burp did not capture something.
- Re-imported file output uses the same field filter that OpenSearch export used during the original run.

#### Mapping and Field Guarantees

- Indexes are created on **Start** with **fixed, bundled mappings** (not user-editable). Mapping JSON under `src/main/resources/search/mappings/` is applied at index creation only.
- Document shape is built in Java. The mapping describes what OpenSearch can index; it does not decide which fields producers emit.
- The **Fields** panel controls document `_source` only. Unchecked optional leaves are stripped before export; the index schema is unchanged.
- Required metadata fields (`meta.schema_version`, `meta.extension_version`, `meta.indexed_at`) are always present on exported documents.
- Files preserve the complete prepared representation after capture policy and field selection. Database pressure fitting may shorten `body.b64`, `body.decoded_b64`, and `body.text` while preserving original wire length and setting `body.truncated=true` plus `meta.search_truncated=true`. Video omission applies before either destination and uses its own reason fields.
- **Upgrade / schema mismatch:** If indexes predate an extension upgrade, delete affected indexes and **Start** again so current bundled mappings apply (including `body.b64`, `body.decoded_b64`, `body.content_encoding.*`, and optional `body.text`).

#### Export size limits

These limits prevent one derived field or document from destabilizing the export. They do not all have the same integrity impact:

| Mechanism | Effect | Threshold | Integrity impact |
| --------- | ------ | --------- | ---------------- |
| Video response body policy | Omits classified video response payloads in both destinations; metadata and observed length remain available when selected. | All classified video responses, regardless of size; no override | `body.omitted=true` and `body.omission_reason=video_response_body_disabled` distinguish intentional omission from missing capture or search truncation. |
| URL / BODY parameter lists | Keeps the first 1,000 structured parameters. Raw URL and body evidence remain available unless the separate search-pressure fitter later activates. | 1,000 entries per source/type | Derived parameter enumeration can be incomplete. |
| Content-Encoding decompression | Stops safely at the first unsupported, malformed, or over-limit layer; wire `body.b64` and the deepest successful `body.decoded_b64` remain available. | 8 MiB per step; 8 layers | `body.content_encoding.remaining` explains unfinished work; `body.text` may be absent while binary decoded bytes remain. |
| Mapping `ignore_above` | Keeps the value in `_source` but omits the over-long keyword term from exact search, sorting, and aggregation. | 8,191 characters on guarded keyword fields | Exact `.raw` queries may miss the value; `_source` retains it. |
| Live database bulk budget | Derives a search-only fitted copy, prefix-truncating bodies/payloads and then other large fields/lists as needed. | Adaptive 512 KiB-5 MiB request ceiling | Indexed payload can be incomplete; `truncated=true`, original length, and `meta.search_truncated=true` make this queryable. Files retain the prepared representation unchanged. |
| Absolute maximum fit | Permanently rejects a search document only when the smallest supported fitted shape still exceeds 5 MiB. | 5 MiB | Database document is absent; rich ERROR and `max_fit_exceeded` reason identify it. Files copy remains unchanged. |
| Mapping/parse/validation rejection | Stops retrying deterministic poison work. | Destination rejection | Database document is absent; inspect Permanent Drop Reasons and ERROR detail. |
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

#### Video response bodies

**Video response payloads are always omitted.** There is no UI option or configuration override. This avoids copying, Base64-encoding, decoding, and serializing video payloads in the exporter while preserving application metadata. The policy applies to HTTP responses in live and historical Traffic, Sitemap, Findings request/response evidence, and Findings Collaborator HTTP evidence. It does not change requests, browser delivery, or Burp's own retention.

A declared `Content-Type: video/*` selects metadata-only export. If Content-Type is absent or blank, Burp's VIDEO classification can also select it. An explicit non-video Content-Type takes precedence over a video-like inferred classification. File extensions and a blanket binary-body test are not used: protobuf/gRPC, NDJSON, multipart feeds, ordinary binary downloads, and text media manifests are not omitted merely because they stream or contain binary data. Audio and images are not covered by this video-specific policy.

An omitted response has `body.omitted=true` and `body.omission_reason=video_response_body_disabled`. These reason fields are required when present and survive disabling optional fields. Selected request data, response status, headers, cookies, body offset, observed body length, timing, and source metadata remain available. Payload `b64`, `decoded_b64`, and text are absent or null; Collaborator raw-response bytes are also withheld so they do not bypass the policy. Missing or empty unrelated containers are not added just to hold omission fields.

This is a content policy, not a general size cap: a large non-video body can still be acquired and exported, and a public Burp response accessor may allocate a complete body before the exporter can classify it. The five-minute observation limit bounds how long a stream is watched, not how large one body can become. Import Config has no setting that enables video payloads; an unrecognized `capture` section is skipped with a warning and leaves this omission policy unchanged.

#### Malformed typed helpers

Some traffic-controlled fields are useful as typed OpenSearch helpers, but Burp traffic can still contain fuzzed or malformed values. These helpers use `ignore_malformed: true` where OpenSearch supports it, including `request.url.port`, `response.status.code`, `response.header_attributes.date`, `response.cookies.expires`, and `response.cookies.max_age`. Date helpers accept common HTTP/cookie date strings such as `Fri, 27 Feb 2026 04:49:21 GMT`, `Mon, 6 Apr 2026 14:59:38 GMT`, `Mon, 05-Oct-26 17:18:25 GMT`, `Sun, 13-Sep-2026 05:22:25 GMT`, `Fri, 05-Feb-2027 20:32:14 GMT+0000`, and `05 Feb 2028 20:32:01 Z`. Browser-style cookie dates such as `Fri Sep 18 2026 01:39:10 GMT+0000 (Coordinated Universal Time)` are normalized into the typed helper while the original Set-Cookie line stays in `response.cookies.raw`.

When OpenSearch cannot parse one of those helper values, it indexes the rest of the document, keeps the original value in `_source`, and records the skipped helper in `_ignored`. This preserves the exporter's evidence-transport role: raw rows such as `response.headers` and `response.cookies.raw` remain available, while typed helper queries simply exclude malformed values.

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



#### Document Identity, Dedupe, and Re-import

##### Document identity

- **`meta` in `_source`:** Every exported document includes `meta.schema_version`, `meta.extension_version`, and `meta.indexed_at`. Search-only fitting additionally sets `meta.search_truncated=true` when large fields are shortened for a database request.
- **Streaming observations:** `meta.capture.id` identifies one exact History row observed within a run. Its revisions share that capture ID as their database `_id`, so newer successful revisions replace the earlier database document. The capture ID does not identify an independently observed HTTP callback record, another retained row, or the same row in a later run.
- **Bulk action `_id`:** Ordinary prepared operations use their own client-generated UUID as `_id`. Streaming recovery uses the capture UUID instead, with `meta.capture.revision` as the action's external version. Each snapshot still has a separate internal operation ID for delivery and accounting. Database identity, revision, and operation identity survive retries, spill, and search fitting; they are assigned by the producer, not inferred from selected `_source` fields.
- **Bulk NDJSON files:** Each document is an action/source line pair. Ordinary actions use `{"index":{"_id":"..."}}`; a streaming revision uses an action such as `{"index":{"_id":"<capture-id>","version":3,"version_type":"external"}}`. Files append every successfully written pair, including earlier revisions. `_index` is omitted so the user selects the destination through `/{index}/_bulk`. JSONL contains only source lines, with no Bulk action metadata.

- **Database acknowledgment integrity:** If a Bulk response contains more item results than the exporter sent, the response cannot be reconciled safely (`bulk_response_item_count_mismatch`). The exporter treats every attempted operation as retryable instead of counting surplus successes or treating an ambiguous item as a permanent rejection. Retries preserve the original database ID and any streaming version guard, avoiding a new copy or rollback to stale streaming content. This does not rewrite Files output. The usual [bounded retry and Stop behavior](Log-Panel#export-retries-and-outage) still applies; check **Failures**, **Recovered Failures**, and **Permanent Drops** when assessing delivery. Log catalog: [Indexing failures](Log-Panel#indexing-failures).

##### Deduplication policy

| Mechanism | Scope | Purpose |
| --------- | ----- | ------- |
| **Ordinary prepared-operation `_id`** | One logical prepared operation across Database, Files, retry, spill, and fitted search copies | Repeated delivery updates the same destination document instead of creating another copy. Re-sending the same exported file reuses its IDs. |
| **Streaming capture `_id` and external revision** | One exact retained History row within one live Proxy run | Newer revisions replace the same database document. Equal/older deliveries cannot overwrite it; Files still append their snapshot pairs. |
| **New export run** | Cross-run | New preparation creates new operation/capture UUIDs. Append-mode Files output retains earlier pairs and adds the new run's pairs; destination `_count` can therefore grow across runs. |
| **Repeater Tabs `captureKey` / fingerprint** | Single export run | Suppresses duplicate startup tab captures when hooks or Swing walks observe the same tab again. |
| **Findings / Sitemap periodic seen keys** | Single export run | Thirty-second polls skip rows already exported this session; finding keys include issue detail so distinct issues are not collapsed. |
| **Proxy WebSocket live callbacks** | Single export run | Exports final frames observed while the Proxy source and export run are active. |
| **History-backed stream fingerprint** | One exact retained row within one live Proxy run | Skips unchanged observations. Changed snapshots have increasing revisions and separate internal operations, while sharing one database document ID. |

Files integrity and manual destination upload responsibilities: [Config Panel - Formats](Config-Panel#formats) and [Manual Bulk API upload](Config-Panel#manual-bulk-api-upload). Stats counter and `_count` interpretation: [Stats Panel - Export accounting](Stats-Panel#export-accounting-and-diff-validation).

## Live Proxy capture and History IDs

### Independent sources and identifiers

**Traffic → Proxy** exports live API-observable HTTP exchanges from native Proxy callbacks. Other live HTTP tools use general HTTP callbacks. Burp can forward traffic without retaining a Proxy History row; ordinary live export still proceeds from the callback pair without waiting for a History ID. A separate background observer reads new retained streaming rows because Burp may omit their response callbacks. It does not replay the pre-Start History backlog.

**Traffic → Proxy History** is a separate, explicitly selected startup snapshot. It reads each retained row's own ID directly. UI History numbers are available on this source and on History-backed stream observations, not on ordinary live callback documents.

A History display ID is not a unique export key: importing or merging Burp projects can leave multiple retained rows with the same displayed number. Explicit Proxy History export preserves each occurrence, even when the rows have identical contents. Prepared export identities keep those documents separate. Streaming discovery also considers request-received time, the run boundary, and listener context so a completed imported row does not hide a new stream with the same display ID. This adds no new wait before export.

| Identifier | Export use |
| ---------- | ---------- |
| General HTTP handler `messageId()` | Other live HTTP tools' `burp.message_id`, with `meta.capture.source=live_http_callback`. Used privately to pair that API's request/response callbacks within the active run. |
| Native Proxy handler `messageId()` | Live Proxy `burp.message_id`, with `meta.capture.source=live_proxy_callback`. Used privately to pair native Proxy callbacks; it is separate from general HTTP and History IDs. |
| `ProxyHttpRequestResponse.id()` | Explicit Proxy History snapshots and History-backed live stream observations: `burp.proxy.history_id` and source-specific `burp.message_id`; this is the Burp UI History number. |

Callback `burp.message_id` comes from the native Proxy or general HTTP API identified by `meta.capture.source`. History-backed sources place the UI History number in both `burp.proxy.history_id` and source-specific `burp.message_id`. Those ID namespaces are independent: the same numeric value under different APIs does not identify the same exchange, and a live callback ID does not locate a Proxy History UI row. Use `meta.capture.source` to distinguish the three live sources below, and `burp.reporting_tool=Proxy History` for the explicit startup snapshot.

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
| `meta.capture.revision` | Increasing snapshot number after queue admission, also used as the database action's strict external version. Retries preserve that version and snapshot's internal operation ID. |
| `meta.capture.observed_at` | Snapshot preparation time, not connection completion. |
| `meta.capture.window_ends_at` | Five-minute observation deadline measured from request receipt. |
| `meta.capture.response_state` | `observed_completion_unknown`, or `incomplete_declared_length` / `inconsistent_declared_length` when an unencoded, unframed response disagrees with its declared length. Length agreement is not completion proof. |
| `meta.capture.observation_state` | `observing`, or `stopped` if a bounded final Stop observation was available. Neither state proves the response is complete. |
| `meta.capture.grpc_status_state` | On History-backed `application/grpc*` responses, `observed` when the public response exposes a `grpc-status` header, otherwise `not_observed`. This describes availability, not RPC success. |

Capture fields are required when supplied by their producer; optional field selection does not strip them. Callback documents supply only the source label. In the database, filter `meta.capture.source=proxy_history_stream` to read each capture's latest successfully indexed snapshot. When analyzing Files or older exports with retained revisions, group by `meta.capture.id` and choose the largest `meta.capture.revision`. Do not sum snapshot body lengths or treat every revision as another request. A callback request-only or complete record can overlap these snapshots; there is no proven callback-to-History join or automatic cross-source deduplication.

Each revision is a full observation, not a delta. A newer revision replaces the previous database source as a whole; it does not merge fields or append only the new response bytes. OpenSearch, Elasticsearch, and Amazon OpenSearch use the same strict external-version policy: the destination accepts only a version greater than the one already stored. If an old retry arrives after a newer revision, or the same revision is resent after a lost acknowledgment, its version conflict leaves newer content intact. The exporter recognizes that exact owned conflict as already present or superseded, without another write, failure log, or stale retry loop. Other conflicts and delivery failures retain normal handling.

Files remain an append-only record of successfully written observations. NDJSON carries the same capture ID and external version in each action; preserve those fields when importing it. Replaying equal or older actions can yield expected item-level `409` version conflicts. JSONL has no action metadata, so any later database import needs its own ID/version handling. See [Config — manual Bulk upload](Config-Panel#manual-bulk-api-upload).

Separate History rows, identical concurrent streams, reconnects, and new runs have separate capture identities. Replacement does not consolidate independent callback documents or explicit Proxy History exports. Earlier indexed separate revisions for the same stream remain as independent database documents until deleted or reindexed; Start does not delete or consolidate them. Traffic capture fields remain non-toggleable metadata in **Index Fields**, with source tooltips explaining their origin; explicit Proxy History snapshots keep their own source contract even for SSE responses.

For gRPC, an HTTP 200 response and intact message bytes do not establish a successful RPC. Burp's original History response can omit trailing status that is available through an ordinary response callback. Recovery retains the available body and marks status availability; it does not guess a successful status or combine a callback's trailers with a History row through an unproven match. This field is not a general trailer-capture guarantee.

The observer does not fabricate a response when History has none. It waits for a retained original response before emitting a recovered sent-request/response pair. A held request can change before forwarding; its provisional contents are not exported as a recovered sent request.

Observation ends after **five minutes from request receipt**, or earlier on Stop/unload or row removal. Silence, stable bytes, `[DONE]`-style application events, matching Content-Length, and Burp's zero/epoch streaming timings do not establish transport completion. There is no guaranteed terminal snapshot at cutoff. An older `observing` snapshot whose deadline has passed remains the latest retained observation, not evidence that monitoring continues. Traffic itself is not cancelled at the deadline.

Resource limits also bound coverage: at most **256 pending/classified candidates**, with age-based polling and additional pacing for expensive reads. Competing streams, large bodies, and API cost can delay a read past its deadline even below the candidate cap. Capacity warnings and the [Stats counters](Stats-Panel#streaming-recovery) should be considered alongside destination failures; zero indexing failures alone does not establish that every stream was observed.

Recovery depends on Burp retaining accessible response bytes and supports SSE headers plus the custom streaming selections described in [Config](Config-Panel#streaming-live-proxy-responses). Pre-Start/imported History is excluded, and unfinished monitoring is not resumed in a later run. If a longer response is needed, an explicit Proxy History export after the exchange can capture what Burp then retains.

Header recognition uses the original response's declared `text/event-stream` media type, not Burp's inferred History MIME. A non-SSE response can be selected through supported custom project streaming rules read once at Start. At most 1,024 enabled rules are supported; invalid/unsupported custom settings fall back to SSE-header recognition rather than guessing a match. This fallback remains available even when Burp's automatic SSE-treatment option is off, so a complete ordinary callback record and an independent SSE observation may both exist. Recovery is limited to live Proxy HTTP; it does not imply streaming support for every Burp tool or every protocol.

New Traffic indexes include typed capture mappings. An older existing index may fail Start's required-mapping compatibility check. Preserve existing data and arrange an appropriate mapping/index migration; Start does not silently rewrite or delete it.

#### Polling and resource behavior

Two background responsibilities share one worker: **discovering new retained exchanges** and **refreshing known streaming responses**. Discovery checks row metadata with a five-second target while recent live Proxy requests keep discovery active. It does not export the old History backlog, but Burp's public History API still enumerates that list. Large projects can therefore make metadata-only discovery costly. Pre-Start baseline storage is capped at 250,000 row-context keys, combining the displayed History ID, request-received instant and listener port; a displayed ID alone is not unique. Reaching that limit during initialization disables recovery with a warning while ordinary callback capture continues.

Known candidates use this request-age schedule:

| Age since request receipt | Target response-read interval |
| ------------------------- | ----------------------------- |
| Under 30 seconds | 5 seconds |
| 30 seconds to under 2 minutes | 10 seconds |
| 2 minutes to under 3 minutes | 20 seconds |
| 3 minutes to under 5 minutes | 30 seconds |
| 5 minutes or later | No further observation of that exchange |

These are target minimum intervals. For a classified stream, the worker also uses the last observed wire-body size at a pacing rate of **256 KiB per second**: the next target interval is the larger of the age interval and `observed bytes / 256 KiB`, capped at five minutes. An 8 MiB body therefore has at least a 32-second target interval, unless its remaining observation window ends sooner. This slows repeated full-body acquisition; it is not a network throttle, a guaranteed aggregate byte rate, or a maximum body size.

The worker measures each completed Burp/read/document-preparation pass and schedules the next pass no earlier than ten times that duration from the previous pass's start. A 200 ms pass makes the next pass eligible no earlier than about two seconds after its start; a one-second pass makes it eligible no earlier than about ten seconds. Due exchanges that have gone longest without an attempted read are considered first. Regular passes stop starting additional reads once about 100 ms has elapsed, but the first public API call cannot be interrupted at that checkpoint. Enumeration, byte-aware pacing, competing candidates, and scheduler delays can all extend the wait.

Unchanged observations do not produce another normal snapshot. The worker still acquires current request/response content and metadata, but skips repeated request and response Base64 encoding, decompression, and body-text preparation when those inputs are unchanged. Each response body is acquired once per attempted observation and its captured length also drives byte-aware pacing. Same-length body edits, header changes, and changes to exported request or History metadata remain eligible for a new snapshot. Only comparison digests are retained between polls, not cached full request/response bodies. A quiet stream occupies a candidate slot until its deadline, removal, or Stop. Time spent intercepting a request or waiting for response headers counts toward the same five-minute window.

Each changed snapshot contains the **full currently selected request/response representation**, not just newly arrived bytes. For example, successful 100 KiB, 200 KiB, and 300 KiB body observations leave one latest 300 KiB body in the database, while Files retain all three snapshots. All three still need serialization and delivery, so replacement reduces retained searchable copies rather than bandwidth or indexing work. Database engines can also retain obsolete internal versions until normal background reclamation; physical index size need not shrink immediately. The exporter does not force a merge or change cluster retention settings.

The search-only pressure fitter can shorten the database copy and marks that separately; it does not shorten Files output. A partial observation and a search-truncated copy are different conditions. Latest-only storage does not extend the five-minute observation window, prove completion, or override the unconditional video-body omission policy.

The 256-candidate cap bounds tracking, not total response bytes or the size of one public API response copy. A large body can be expensive to acquire, hash, and serialize even when only one exchange is tracked. Narrow export scope where practical and review observation counters alongside destination delivery results.

Streaming preparation also shares estimated-memory admission with startup/periodic snapshots, recovery replay and background Repeater preparation. If that budget is busy, the observer postpones preparation rather than waiting for a slot on the History worker; `memory_deferred` appears in its aggregate DEBUG activity summary. The original five-minute deadline still applies. Once admitted to traffic delivery, the snapshot uses the separately bounded Traffic Queue/Spill. See [Snapshot Build-Ahead](Stats-Panel#database-capacity) for the admission envelope and why its estimates are not a hard process-memory ceiling. Eligible Files content is not shortened to fit that envelope.

Graceful **Stop** attempts a final refresh of tracked rows on the same worker within the existing **20-second shared shutdown budget**. The refresh receives at most **half the remaining time**, up to about ten seconds when Stop has just begun. It also leaves at least five seconds for delivery and cleanup, plus a separate one-second worker-teardown allowance. If six seconds or less remain, no new final pass is started. Time already spent stopping other work reduces the allowance; these are shares of the existing budget, not additional shutdown time.

The final pass bypasses the regular 100 ms work slice and ordinary polling delays, but cannot guarantee a fresh read for every row. A busy or non-cooperative API call can consume the allowance. The worker checks the final-read deadline before admitting an observation, and late reads cannot publish after closure or into another run. Already admitted snapshots still drain during the remaining shutdown time. An unchanged row can produce a final `stopped` observation so its last successful refresh is visible. Nonzero `final_unread` and a warning identify rows not successfully refreshed during this pass. Zero means that pass refreshed the tracked rows, not that all streams ended or every possible exchange was captured. Stop does not wait for stream completion or hold up proxy forwarding.

Observation pacing is separate from database backoff. OpenSearch cooldowns and retries protect delivery after queue admission; streaming pacing controls when evidence is read from Burp. Successful delivery cannot supply bytes that were never observed, and queue admission is not a delivery acknowledgement. See [Database Capacity](Stats-Panel#database-capacity).

### Notes are strictly read-only

The exporter never sets, appends, clears, restores, or temporarily uses traffic Notes. This includes automated Notes and Notes written by other extensions, not just human edits. Existing Notes text and whitespace are exported verbatim when selected and exposed by the source.

### Delivery, lifecycle, and validation

Native Proxy and general HTTP callbacks capture readable metadata, parameter provenance and owned body inputs. One bounded background preparation worker completes body representations, serialization and traffic-queue/spill admission; disk admission and destination sends do not run on these HTTP callbacks. Lightweight run admission is separate from request-only payload tracking, so an initially excluded request can still export if its final sent form becomes eligible. The final pair is checked against source and export scope before queue admission; `burp.is_in_scope` remains Burp's raw flag, not the custom export-scope decision. Callbacks perform no History lookup or intentional wait for forwarding, but reading/copying source views and collecting parameters still has callback cost. Export runs independently of whether History is disabled, delayed, deleted, or excluded.

Scope checks and document construction share one prepared request representation within each callback. The response stage still reads its own initiating sent request rather than reusing the earlier request-only snapshot. Burp-scope rejection and disabled-source checks avoid unnecessary body preparation; custom scope preserves URL reconstruction and query-limit behavior. This reduces repeated preparation without omitting selected request fields or changing response sources.

A request without a response follows the existing approximately 120-second request-only publication delay, checked every 30 seconds. That document uses the observed request callback view; without a response's initiating request, it cannot establish changes made by handlers that ran later. Publication releases the pending payload but normally retains a payload-free receipt, allowing a later server response to produce its full pair in the same run. A timeout is not proof that a response can never arrive. Normal paired responses are admitted once, including identical concurrent exchanges with distinct IDs within their source's callback namespace.

Native Proxy and other live HTTP tools share a **100,000-receipt limit**. Receipts retain pairing metadata, not HTTP request/response objects or bodies. They have no blanket expiry. Only a full receipt cache triggers reclamation: the oldest eligible receipt must be at least two minutes old, and request preparation or request-only queue handling must have finished before it can be reclaimed. A response arriving after reclamation is no longer eligible through that callback pair. If no receipt is eligible, the new request is rejected from callback capture before expensive body preparation; Burp traffic continues without waiting for capacity. An independently retained History-backed stream can still be observed through its own recovery path, but that is not a guarantee of recovery for rejected or reclaimed callback traffic.

The receipt limit is a count bound, separate from payload admission. Pending callback bodies, queued/in-flight preparation and prepared traffic delivery share an estimated live-byte budget. It adapts to JVM heap headroom within **8–256 MiB**, becomes more conservative during destination pressure, and admits work below a 95% hard watermark. Raw-body copying reserves capacity before requesting bytes; malformed-request fallback uses the same accounting. Future Base64/text representations and successful decompression expansion also require capacity. One preparation worker and a **100,000-task** queue rail bound concurrent preparation. These are exporter retention controls, not a bound on Burp's own API allocations, every temporary allocation, retries, streaming observation reads or total process memory.

If capacity is unavailable, the exporter rejects that capture rather than waiting for a slot or silently shortening its body. A later response can still be attempted while its request receipt remains eligible. Capacity and unexpected preparation failures appear in aggregate Log notices and the affected destination failure totals; spill admission failures additionally have their own drop reasons. [Live HTTP Capture Stats](Stats-Panel#live-http-capture) shows byte/preparation occupancy separately from receipts and destination delivery. The controls do not change the five-minute streaming recovery window or destination retry policy. Stop clears receipts, retains the run's receipt peak/pressure totals, and prevents late responses from entering another run; the next run resets those totals.

If request-only preparation or queue handling fails, aggregate error reporting makes the failure visible while later orphan checks continue. Eligibility for a subsequent response remains subject to the same run and receipt-capacity rules. A queue admission is still not proof of file/database delivery.

Stop closes new request admission and drains accepted destination work within its existing budget. Pending run-local state is discarded at Stop/unload, not replayed on a later Start. Final run-token admission prevents delayed document preparation from refilling a stopped/newer run's queue.

Queued traffic, retries, periodic snapshots and exported log events keep their originating run's ownership. Late completions cannot send old work to a new run's destinations or inflate its counters. A drained run need not wait out the full Stop budget; the 20-second maximum remains available for unfinished work.

Live-traffic disk overflow uses Traffic Spill: **768 MiB per Burp project across instances**, with a separate **1 GiB free-space reserve**. Protected storage and abandoned-instance filesystem cleanup never rewrite traffic Notes.

Spill recovery preserves an admitted document's full captured body and prepared delivery identity; it does not shorten large bodies to fit an internal JSON string limit. Existing search-side fitting remains separate and does not shorten Files output. A malformed spill record is discarded with an ERROR log and counted in Traffic Spill's **Dropped** total, even though it never reaches either destination writer.

Reconcile source Counts, queue/spill/retry state, streaming coverage, and final Stop summaries in [Stats](Stats-Panel) and [Log](Log-Panel). A successful connection test or queue admission is not proof of successful indexing. Spot-check the exported sent request and original server response. Explicit History snapshots and History-backed stream observations can be checked against their UI row IDs. An unavailable callback History ID is the intentional source contract, not a failed lookup.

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

Integrity-related LogPanel lines are intentionally concise: they give the outcome first, include an exact wiki anchor, and mention OpenSearch drill-down only when the affected endpoint or derived field matters.

Burp-first triage:

1. Is the host/endpoint in scope?
2. Does the test depend on `request.parameters`, URL/query helpers, or another derived helper field?
3. If no, stop; no OpenSearch query is needed.
4. If yes, check the Stats row and the exact wiki anchor from the log line.
5. Use OpenSearch drill-down only when the expected derived data may affect a finding or validation set.

Severity policy:

- DEBUG covers common derived-field hygiene, routine corrections, and optional drill-down pointers. Keep a single issue family at one LogPanel level so level filtering does not split the summary from its category details.
- WARN is reserved for unexpected live events or integrity failures that may deserve attention in the current Burp session.
- Strong investigation language is reserved for OpenSearch write integrity issues where indexed documents may be missing or delayed.

`parameter_integrity_detail` documents use `event.type=parameter_integrity_detail` with `event.level=DEBUG` and include `event.data.category`, `event.data.phase`, `event.data.doc_count`, `event.data.unique_url_count`, `event.data.sample_urls`, `event.data.impact`, and Lucene query hints. Categories with useful full URL review also include chunked `event.data.urls` lists (`chunk` / `chunk_count`). `supplemental_added` records representative sample URLs only because the full list is usually not useful for manual validation.

Lucene in OpenSearch Dashboards stays consistent with API query-string searches. The `_search` API can add detail when the Wiki or Stats answer is not enough and the derived field matters.

#### Derived-field limitations / review when relevant

These entries say the exporter preserved raw evidence while adjusting a derived helper field. They usually do not require action during a Burp workflow.

##### body_params_truncated

**Definition:** more than 1,000 BODY parameters; first 1,000 kept in `request.parameters`.
**Impact:** No raw loss; wire `body.b64`, decoded `body.decoded_b64` when present, and eligible `body.text` stay available.
**When it matters:** in-scope endpoints where parameter count or names after the cap matter.
**Validate:** `event.type:parameter_integrity_detail AND event.data.category:body_params_truncated` | Stats: BODY cap rows | Detail: `event.data.urls`

##### url_params_truncated

**Definition:** more than 1,000 URL parameters; path/query helpers rebuilt from retained set.
**Impact:** No body loss; URL/query helpers capped.
**When it matters:** signed URLs, gateway behavior, or query-completeness tests.
**Validate:** `event.type:parameter_integrity_detail AND event.data.category:url_params_truncated` | Stats: URL cap rows

##### misgate_binary

**Definition:** declared form/multipart but logical body sniffed binary; BODY enumeration skipped.
**Impact:** No raw loss; `request.parameters` BODY rows may be absent by design.
**When it matters:** in-scope hosts expected to contain real form fields.
**Validate:** `event.type:parameter_integrity_detail AND event.data.category:misgate_binary` | Stats: **Mis-gate Suspects**

##### wire_dropped

**Definition:** suspect Burp-derived BODY rows removed after wire vs logical comparison.
**Impact:** No raw loss; dropped entries removed from `request.parameters`.
**When it matters:** compressed forms where BODY parameter search helpers matter.
**Validate:** `event.type:parameter_integrity_detail AND event.data.category:wire_dropped` | Stats: **Wire BODY Dropped (entries)**

##### supplemental_rejected_non_form

**Definition:** logical bytes looked like JSON/protobuf/non-form; exporter refused fake form rows.
**Impact:** No raw loss; no synthetic BODY parameters.
**When it matters:** endpoints expected to be urlencoded forms after decompress.
**Validate:** `event.type:parameter_integrity_detail AND event.data.category:supplemental_rejected_non_form` | Stats: **Supplemental Rejected (non-form)**

##### unexpected_body_enumeration_gate

**Definition:** WARN — BODY enumeration skipped for declared form/multipart though inference was not binary.
**Impact:** The raw body remains available; this is unusual on application traffic.
**When it matters:** any occurrence on in-scope application traffic.
**Validate:** Log search `BODY enumeration skipped despite declared form`; compare wire `body.b64`, decoded `body.decoded_b64`, chain metadata, and `body.text`.

#### No raw data lost; derived field adjusted

These entries are usually informational.

##### compressed_wire_body_params

**Definition:** DEBUG rollup grouping wire replace/drop/supplement categories.
**Impact:** No raw loss. Drill into: `wire_replaced`, `wire_dropped`, `supplemental_added`, `supplemental_rejected_non_form`, `skip_path_rescued`.

##### wire_replaced

**Definition:** compressed wire; BODY rows replaced from parseable logical urlencoded bytes.
**Impact:** No raw loss; corrected `request.parameters`.
**Validate:** `event.type:parameter_integrity_detail AND event.data.category:wire_replaced` | Stats: **Wire BODY Replaced**

##### supplemental_added

**Definition:** BODY rows added from safe logical urlencoded bytes when Burp supplied none.
**Impact:** No raw loss; detail docs use sample URLs only.
**Validate:** `event.type:parameter_integrity_detail AND event.data.category:supplemental_added` | Stats: **Supplemental BODY Used**

##### skip_path_rescued

**Definition:** skip-path ran but parseable form fields recovered into `request.parameters`.
**Impact:** No raw loss.
**Validate:** `event.type:parameter_integrity_detail AND event.data.category:skip_path_rescued` | Stats: **Skip-path Rescued**

##### synthetic_body_parameter_drops

**Definition:** synthetic/nonsensical Burp BODY rows dropped before indexing.
**Impact:** No raw loss.
**Validate:** session stop Stats JSON / `stats_snapshot` synthesized-body counters.

## Export efficiency, stability, and observability

User-visible outcomes from export-efficiency work. Log signals: [Log Panel](Log-Panel). Metrics: [Stats Panel](Stats-Panel). `stats_snapshot` queries: [Stats Panel - Exporter stats_snapshot](Stats-Panel#exporter-stats_snapshot-in-opensearch).

- Queue-backed traffic export with bounded memory and explicit backpressure
- Ordinary live Proxy uses native Proxy callbacks; other live HTTP tools use general HTTP callbacks. Both use the traffic queue without callback-side History scanning or Notes mutation. Streaming recovery uses a separate bounded, cost-paced History observer, and destination delivery remains asynchronous.
- Prepare-once documents reused for OpenSearch, file, Traffic Spill, and retry paths
- If the live byte budget shrinks while a bulk waits for pacing, derived search copies are re-fitted and re-split before HTTP; original prepared documents and Files output stay unchanged.
- Soft Outage paces the destination; **Traffic Spill** absorbs live-traffic overflow until **Full** (then reject new live traffic — preserve earliest; not drop-oldest). Snapshot indexes do not disk-spill.
- Exporter-managed Traffic Spill is owner-restricted, instance-locked, and capped **per Burp project** at **768 MiB** across concurrent instances, with a separate **1 GiB** volume free-space reserve
- Run-scoped spill artifacts are disposable: Stop/unload clears current-run state and startup discards abandoned crash artifacts instead of replaying them
- Search-destination diagnostics redact known credentials and echoed secret values, cap response-body previews at 4 KiB, cap assembled response diagnostics at 8 KiB, and summarize exceptions without unbounded stack traces
- Adaptive batch sizing under cluster stress; shared soft outage + cooldown (5s → 15s → 30s → 60s) and shared AIMD bulk byte budget across OpenSearch / Amazon OpenSearch / Elasticsearch; bounded retry queues and outage mode
- Parallel snapshot export with shared chunk tuning, per-lane prepared-byte/throughput history for the next startup slice allowance, and periodic deduplication

Implementation detail (orchestration, traffic offload/batching, batch controller API): [Contributor Guide — Export orchestration](Contributor-Guide#export-orchestration) · [Traffic export path](Contributor-Guide#traffic-export-path) · [Adaptive batch size](Contributor-Guide#adaptive-batch-size).

## Troubleshooting

| Symptom | Look here |
| ------- | --------- |
| No cluster / connection refused | [OpenSearch Home](https://github.com/AnomalousVectors/opensearch/wiki); Config **Test Connection** tooltip |
| Base URL rejected before connection | Supply only an absolute HTTP(S) root endpoint: scheme, host, and optional port. Remove paths, query strings, fragments, and embedded credentials. [Config — Destinations](Config-Panel#destinations) |
| Database fails to start on existing index settings | When Log names a confirmed mismatch, the index uses shard, replica-allocation, or refresh settings that do not match the selected deployment. Start does not mutate or delete it; correct the settings or delete/recreate the index. An already initialized Files destination can continue alone. HTTP 401/403 on the optional `_settings` inspection now warns and continues unverified for least-privilege principals. [Config - Control actions](Config-Panel#control-actions) |
| Authorization disappears during a run | Database enters Authorization Recovery instead of stopping. Queued retries remain retained; automatic probes use increasing backoff. After access returns, selected index settings/mappings are revalidated and reproducible snapshots are replayed to Database only when the cluster changed or indexes were recreated. [Config - Credential lifetime](Config-Panel#credential-lifetime-and-mid-run-auth-failures); [Log - Export retries](Log-Panel#export-retries-and-outage) |
| Backlog done but database not caught up | [Log — Run health](Log-Panel#run-health); [Stats — Failures vs Recovered](Stats-Panel#file-counts-and-database-counts) |
| Live Proxy documents absent or delayed | Check run readiness, selected Proxy source, scope, Traffic Counts, pending orphans, queue/spill and destination failures/retries. Live export has no History-identity prerequisite. [Live Proxy capture](#live-proxy-capture-and-history-ids) |
| No `[SnapshotExport]` after **Start** | [Log — Run checklist](Log-Panel#run-checklist) |
| Amazon throughput gap / chart lull | [Log — Amazon signals](Log-Panel#amazon-opensearch-signals); [Stats — Database Capacity](Stats-Panel#database-capacity); [Stats FAQ](Stats-Panel#amazon-opensearch-search-destination-faq) |
| Soft outage / shared cooldown / "export stopped?" | [Stats FAQ](Stats-Panel#amazon-opensearch-search-destination-faq); capacity pressure uses pacing, while repeated AUTH pauses for automatic recovery without disabling Database |
| Remote Database: chart lull / Failures ahead of Recovered | [Config — Monitoring remote database exports](Config-Panel#monitoring-remote-database-exports); wait for backlog + recovery (often >> 5 minutes); [Stats — Database Capacity](Stats-Panel#database-capacity) |
| Soft Outage + Traffic Spill Ready/In use/Full | Soft Outage paces; Traffic Spill absorbs live overflow until Full (reject new). [Stats — Overview](Stats-Panel#overview), [Stats — Traffic Spill](Stats-Panel#traffic-spill), [Config — Monitoring](Config-Panel#monitoring-remote-database-exports) |
| Stop took too long / Permanent Drops on Stop | Graceful Stop ~20s wall-clock; undrained retries become Permanent Drops; second Stop is force-abort. [Config — Control actions](Config-Panel#control-actions) |
| **Failures** > **Recovered** after **Stop** | Review **Permanent Drops** and Stop logs. Undrained retry work is discarded at the run boundary; a later Start does not resume it. Use [Files alone](Config-Panel#file-only-fallback) for a separately importable fallback rather than Files+Database under pressure. |
| Credentials or destination values appear in diagnostics | Current destination paths redact known session credentials, sensitive headers/parameters, and common echoed-field patterns. Preserve the log and treat any remaining secret exposure as a bug. [Log — What to expect](Log-Panel#what-to-expect) |
| Temporary / session credentials mid-run | Prefer Amazon **IAM SigV4 - Profile**; [Config — Credential lifetime](Config-Panel#credential-lifetime-and-mid-run-auth-failures) |
| DEBUG `[ParameterIntegrity]` | Hover Stats row; [Parameter integrity messages](Reference#parameter-integrity-messages) |
| ERROR / `[PERMANENT]` | [Log — Indexing failures](Log-Panel#indexing-failures) |
| **Exported** vs `_count` mismatch | [Stats — Stop reconciliation](Stats-Panel#stop-reconciliation); [OpenSearch API](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch); remember cumulative `_count` and nested Lucene inflation ([Stats FAQ](Stats-Panel#amazon-opensearch-search-destination-faq)) |
| Discover empty | [OpenSearch Dashboards](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch-Dashboards) — pattern, time field, range |
| Discover Bad Request (large body) | [Dashboards — Known limits](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch-Dashboards) |
