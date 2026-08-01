The **Config** tab selects what to export, where it goes, and starts or stops the run.

**First run?** Follow [Home — Quick Start](Home#quick-start). **Hover** labels, auth fields, and Index Fields trees for control detail. Sections below mirror the Burp UI when you need more than tooltips.

![Config tab overview](images/config-panel.png)

## After Quick Start

Config-tab steps Home does not cover:

1. **Cluster** — Local stack: [OpenSearch wiki — Home](https://github.com/AnomalousVectors/opensearch/wiki). Skip if you already have a reachable endpoint.
2. **Confirm in Log and Stats** — [Log Panel — Run checklist](Log-Panel#run-checklist-startup-and-snapshot-lines); [Stats Panel](Stats-Panel) **Exported** counts and **Failures** vs **Recovered Failures**. For non-local Database endpoints, also follow [Monitoring remote database exports](#monitoring-remote-database-exports).
3. **Validate in OpenSearch** — [OpenSearch — Working with indexed data](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch); [OpenSearch Dashboards](https://github.com/AnomalousVectors/opensearch/wiki/OpenSearch-Dashboards) (`meta.indexed_at`; default `tool-burp-`*).



## Burp Suite Sources

Top Config card. Checkboxes (with `+` expanders where sub-options exist):

- **Settings** (Project / User sub-options)
- **Sitemap**
- **Issues** (severity sub-options; Findings index)
- **Traffic** (tool-source expanders: Proxy, Proxy History, Repeater, Repeater Tabs, and others)
- **Exporter** (log levels, Stats, Config)



### Edition limits

- **Issues/Findings** — Pro/Enterprise. On Community Edition the option is disabled (no findings index).
- **Traffic on Community Edition** — **Burp AI** and **Scanner** are disabled; other traffic tools stay available when **Traffic** is selected.
- **Snapshots vs live** — Proxy History and Repeater Tabs run once at **Start**; Sitemap and Findings refresh on an interval while export runs; Proxy live WebSocket polls during the run.



### Snapshot notes

- `NULL` **and** `FALSE_POSITIVE` severities are not exported and do not appear in the UI.
- Snapshot backlog lines in the Log panel report `seen`, `exported`, and skip counts per source — handy when export scope is narrow.
- Findings, Sitemap, Proxy History, and historic Proxy WebSocket work share one ordered startup coordinator. Each source starts with a 50-item slice, targets about 15 seconds per completed slice, and adapts within 1-250 items from its own prepared-byte and throughput history. A completed slice that severely overruns the target can shrink the next allowance immediately; the current slice is never interrupted. Each source then yields to the next lane. Only one heavy snapshot engine run executes at a time, which bounds prepared-document memory while allowing every source to make progress.



### Repeater Tabs (best-effort startup snapshot)

**Repeater Tabs** is not the same as **Repeater**. It captures a **one-time snapshot** of the Repeater tabs you have open when you press **Start** — not live traffic. For sends you make after export is running, enable **Repeater** under Traffic as well.

Burp's Montoya API does not expose a first-class Repeater tabs list, so this path is **best-effort** by design. The exporter combines three capture mechanisms:

1. **Editor hooks** — extension request/response editor providers observe Repeater editor bindings as Burp attaches traffic to tabs.
2. **Context-menu fallback** — a Repeater-only context-menu path for manual capture when hooks alone miss a tab.
3. **Startup Swing tab walk** — on **Start**, two delayed passes (about 350 ms and 1.6 s later) walk Burp's Repeater UI on the EDT: select the Repeater tool, incrementally visit nested tab panes so each tab's editors bind, then **restore your prior tool and tab selections**. We do not intentionally switch Pretty / Raw / Hex / Render views.

Captured pairs are cached for the extension session, de-duplicated per run, and exported to the **traffic** index with `tool=Repeater Tabs` when that source is selected.

**Dedupe and metadata**

- Per-run **fingerprint** — SHA-256 over request bytes, response bytes, and Burp annotations — prevents exporting the same tab twice across walk passes and editor rebinds.
- **Startup slot keys** — when Burp exposes a logical tab slot during the walk, two *visible* tabs with identical traffic can still export separately instead of collapsing into one document.
- **Tab / group labels** — best-effort `burp.repeater.tab_name` and `burp.repeater.tab_group` when readable headers exist; `null` **is preferred over a guessed mismatch** (common with identical concurrent Repeater tabs).
- **Export scope** — applied before a tab is queued; out-of-scope captures are skipped silently and can be exported later if you widen scope on a subsequent **Start**.

**What to expect in the Log panel**

- `[StartupExport] Repeater Tabs:` — startup walk scheduled and session opened.
- `[SnapshotExport] Repeater Tabs:` — per-pass capture / export counts when the walk completes.
- TRACE `[RepeaterTabs]` lines — per-tab capture decisions (useful when tab metadata is missing or ambiguous).

Repeater Tabs startup captures do **not** appear in the `[LiveTraffic]` summary on **Stop** — that line is for live tool traffic only.

### Repeater metadata troubleshooting

Explain Repeater trace fields this way:

- `startupSession` ties one Repeater Tabs startup walk together across its scheduling, per-tab observations, and pass summaries. It helps separate one Start cycle from another in long logs.
- `metadataSource` explains which signal won:
— Repeater Tabs: `startup_slot` means a logical startup tab slot was available, so identical traffic in two visible tabs can still export twice; `startup_fingerprint` means dedupe/capture used only the request+response+annotation fingerprint.
— Live Repeater: `request_identity`, `request_hash`, and `exchange_hash` are tracker-based signals; `ui_fallback` means the tracker had no confident match and the current UI selection was consulted; `request_stage_reuse` means response-stage export reused earlier confident request-stage metadata; `ambiguous_null` means Burp exposed multiple plausible recent matches and the exporter intentionally left tab/group fields empty instead of guessing.
- The Stats panel "Repeater Metadata Sources" row and exporter `stats_snapshot` docs summarize those live `metadataSource` counts in aggregate. They are useful when a user run is too sensitive to reproduce but the trace vocabulary still shows which correlation path dominated.
- `captureKey` / `fingerprint` — see [Repeater Tabs](#repeater-tabs-best-effort-startup-snapshot) (slot vs fingerprint dedupe). TRACE may also show `capturePath` (`request_editor`, `response_editor`, `context_menu`).
- Startup summary lines may also include `alreadyCapturedSlotHighlights`. That is the coalesced roll-up for repeated duplicate-slot observations when a large Repeater set would otherwise spam the same trace line over and over. The detailed per-observation trace is still emitted for the first few repeats per slot/path.
- Concurrent live gaps are expected when Burp exposes neither a stable request object identity nor a unique request/exchange byte pattern. In that case, Swing inspection is only a best-effort current-selection view, so the exporter intentionally prefers `ambiguous_null` over reusing whichever tab happened to be focused later.
- Trace logs identify the signal that supplied tab/group labels, whether the exporter reused earlier confident metadata, and whether null metadata reflects an ambiguous live request.



### WebSocket export paths (at a glance)


| Path                          | Source selection                     | Delivery                                 |
| ----------------------------- | ------------------------------------ | ---------------------------------------- |
| **Proxy History WebSocket**   | Proxy History                        | One-shot bulk on **Start**               |
| **Proxy live WebSocket poll** | Proxy                                | Short-interval diff poll → traffic queue |
| **Other tools live**          | Repeater, Intruder, etc. (not Proxy) | Live handler → traffic queue             |


Proxy live traffic is covered by the poll; the live handler skips duplicate Proxy registrations. Scope-filtered frames are skipped silently.

## Export Scope

Second card: **Burp Suite's**, **Custom** (up to 100 host or regex rows), or **All**. The custom grid supports plain strings and regex (toggle per row, live validation). Scope applies together with your source and destination picks from **Start** onward.

## Index Fields

**Index Base Name** plus per-index field trees (Settings, Sitemap, Findings, Traffic, Exporter). Hover the base-name field and every section/leaf for suffixes, date variables, tri-state groups, and field paths. Resolved names are fixed for the run from **Start** until **Stop**. Default is `tool-burp` (blank also falls back to `tool-burp`), so traffic lands in `tool-burp-traffic`; examples below use `INDEX_BASE_NAME` as the placeholder for your run's resolved base.

### Body Content-Encoding decompression (LLM-oriented export)

**User-facing feature** on traffic, sitemap, and findings HTTP shapes. Hover **Fields** tooltips on `body.b64` and `body.text` for control detail.

- **Captured wire bytes** normally stay in `body.b64`; `body.length` always records the original captured length. Files retain the full body even when database pressure fitting later shortens the search copy.
- **Agent-readable text** lands in optional `body.text` when insight rules allow (skipped for most `image/*`, `audio/*`, `video/*`, `font/*`, `model/*`; `application/octet-stream` only when `Content-Encoding` is present).
- **Decompress** when `Content-Encoding` warrants it (stacked values applied innermost-first; **8 MiB** cap per step). Tokens: `gzip`, `x-gzip`, `deflate`, `br`, `zstd`, `compress`, `x-compress`, `identity`.
- **Request-only gzip magic sniff** when no `Content-Encoding` but declared form/multipart and wire starts with `0x1f 0x8b`.
- **Supplements** `request.parameters` BODY rows from decompressed urlencoded forms when Burp returns none.
- **Database pressure fitting** can prefix-truncate body/payload and other large fields only when a prepared search document exceeds the current bulk byte budget. The indexed document sets `meta.search_truncated=true` and affected objects set `truncated=true`; body/payload length fields retain the original captured length. Files keep the full original document.

### Indexes and population

Indexes are created on **Start** with **fixed, bundled mappings** (not user-editable). The **Fields** panel controls which fields appear in exported documents (`_source`); it does not change the index schema.


| Index                        | When populated                                                                                           | Notes                                                                                                 |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **INDEX_BASE_NAME-exporter** | On **Start**; stats every 30s (configurable); log events when selected levels match                      | Config snapshots, `stats_snapshot`, forwarded log lines. Requires **Exporter** source + database URL. |
| **INDEX_BASE_NAME-traffic**  | Live tool traffic; startup snapshots (Proxy History, Repeater Tabs); Proxy WebSocket history + live poll | Only selected traffic tools. Scope applied before queue. `tool` field identifies source.              |
| **INDEX_BASE_NAME-settings** | On **Start**; re-export on change (30s check)                                                            | Project/User sub-options. Requires **Settings** source.                                               |
| **INDEX_BASE_NAME-sitemap**  | On **Start**; 30s poll for new in-scope rows                                                             | Per-run dedupe by entry fingerprint. Requires **Sitemap** source.                                     |
| **INDEX_BASE_NAME-findings** | On **Start**; 30s poll for new in-scope issues                                                           | Severity sub-options; `FALSE_POSITIVE` / `NULL` never export. Pro/Enterprise only.                    |


**Upgrade / schema mismatch:** If indexes were created under an older extension version, delete affected indexes and **Start** again so **Start** recreates them with current mappings (for example two-layer `body.b64` + optional `body.text`).

**Source sub-options (Config panel)**

- **Settings:** Project, User.
- **Traffic:** Proxy, Proxy History, Repeater, Repeater Tabs, Scanner, Intruder, Extensions, Burp AI, Sequencer. Scope (`All`, Burp Suite, Custom) applies before queue. Proxy History = one-shot on **Start**; Repeater Tabs = best-effort startup snapshot; live tools stream during the run. **Extensions** excludes traffic to the configured OpenSearch URL (same host/port).
- **Issues:** Critical, High, Medium, Low, Informational.
- **Exporter:** log levels, **Stats**, **Config** (`Stats` interval defaults to 30s).

**Orphaned requests (traffic):** Proxy/Repeater requests with no response within **120s** export as request-only documents (`response.status == 0`, `response.reason_phrase == "Timeout"`).

Schema source for contributors: [opensearch/mappings](https://github.com/AnomalousVectors/burp-exporter/tree/master/src/main/resources/opensearch/mappings).

## Destinations

No cluster yet? [OpenSearch wiki — Home](https://github.com/AnomalousVectors/opensearch/wiki) (Docker, password, TLS). **Trust pinned certificate** uses stack `root-ca.pem`: [TLS certificates](https://github.com/AnomalousVectors/opensearch/wiki#tls-certificates).

Enable **Files** and/or **Database** (OpenSearch, Amazon OpenSearch, or Elasticsearch). Only one database destination is active at a time. Hover path, format, disk limits, auth, and TLS fields for detail.

**Test Connection** sits under the Database block (visible when a database destination is selected). It probes the current URL and in-memory credentials; Amazon OpenSearch may prompt for Deployment type when the endpoint cannot be auto-detected.

**Files** — On-disk export under a chosen root. **Start** preflights the path. Format choice, append behaviour, and re-import rules: [Formats](#formats).

**Database** — One search destination at a time. Auth modes depend on endpoint type ([Auth type filtering](#auth-type-filtering-by-endpoint)). Secrets stay in session memory only; re-enter after restart. Non-secrets survive **Import Config** / **Export Config**.

### Monitoring remote database exports

When **Database** targets a **non-local** endpoint (Amazon OpenSearch, a remote OpenSearch/Elasticsearch cluster, Elastic Cloud, and similar — anything that is not a local lab stack beside Burp), monitor the run actively:

1. **Log** — watch **WARN** and **ERROR** (capacity pressure, soft outage, auth rejection, permanent drops). Level filters and search help under load.
2. **Stats histograms** — throughput charts often lull or go quiet during shared cooldowns, flush-slot waits, or soft outage. That is intentional pacing, not a hung export. Correlate long gaps with Misc Stats **Peak Cooldown Wait (ms)** and **Peak Flush Slot Wait (ms)** under [Database Run Peaks](Stats-Panel#database-run-peaks).
3. **Failures** vs **Recovered Failures** - the main catch-up signal. **Failures** can climb while the destination is under pressure; **Recovered Failures** rises as the retry drain succeeds.

Resource limits on the destination are handled as gracefully as possible: shared backoff/cooldown, smaller bulks, soft outage, and retry queues — instead of hammering a struggling cluster. Shared AIMD capacity control applies across OpenSearch, Amazon OpenSearch, and Elasticsearch. The endpoint may take a while to accept traffic again. **No action is required** on your part while Config still shows Running and the exporter is pacing.

Every adaptive search destination starts conservatively near a **1 MiB** bulk budget with one snapshot flush in flight. Healthy completed bulks can grow toward **5 MiB** and up to three in-flight snapshot flushes; hard `429`/`502`/`503`/`504` or transport pressure immediately floors the budget near **512 KiB** and serializes flushes until healthy progress is re-established.

Under prolonged gateway pressure, **Soft Outage** plus a rising **Traffic Spill** status is expected for all search destinations. Soft Outage paces the destination; Traffic Spill absorbs live-traffic overflow until it is **Full**. When Traffic Spill is **Full**, new live traffic is no longer accepted so the earliest backlog stays contiguous (not drop-oldest). Snapshot indexes (findings/sitemap/settings) do not use disk spill.

Capacity scope cues in the Log:

- Mild per-item capacity pressure is **per-index** (`scope=index`).
- Hard gateway statuses (`429` / `502` / `503` / `504`) remain **cluster-wide** (`scope=cluster`).

During Stop drain, shared cooldown waits are capped at **2 seconds** so shutdown can finish. Graceful **Stop** aims for about a **20 second** wall-clock budget; any retries still undrained at the deadline become **Permanent Drops** in the Stop summary (not silent loss). A second **Stop** click remains a force-abort.

Exporter log/stats single-document pushes do **not** clear Soft Outage or shared AIMD alone. Soft Outage / hard cooldown can pause non-final exporter pushes so tiny exporter successes do not reopen a still-sick destination.

Wait until:

- Startup/snapshot backlog lines in the Log show complete for the sources you care about, **and**
- **Failures** has caught up with **Recovered Failures** (outstanding near zero aside from Permanent Drops / Retry Drops you already understand).

On large remote runs this is often **much longer than five minutes**. A short quiet stretch - or Failures ahead of Recovered for a few minutes - commonly reflects the backlog and retry drain catching up.

Auth failures (`401`/`403`) are different: those can disable the database destination and need credential fixes ([Credential lifetime](#credential-lifetime-and-mid-run-auth-failures)). Capacity detail: [Stats — Overview](Stats-Panel#overview), [Stats — Database Capacity](Stats-Panel#database-capacity), [Stats — Traffic Spill](Stats-Panel#traffic-spill), [Log — Run health](Log-Panel#run-health), [Amazon OpenSearch signals](Log-Panel#amazon-opensearch-signals).

#### File-only fallback

After a few **Stop** / **Start** retries, if **Failures** still will not close with **Recovered Failures** (especially on Amazon or other remote clusters under sustained pressure), disable **Database**, enable **Files** with **NDJSON** only (not JSONL), and export again. Do **not** dual-enable Files and Database while Database is under pressure. Re-import when the cluster has headroom ([Formats](#formats), [Bulk re-import](#bulk-re-import)).

#### Amazon OpenSearch on AWS EC2

Tested on **t3.small.search**. Under capacity pressure the exporter paces via soft outage (above) rather than overwhelming the cluster. If retries still leave a gap, use [File-only fallback](#file-only-fallback).

### Formats

Choose one format per run:

- **NDJSON** (`.ndjson`) — **only** format that imports directly into OpenSearch via `_bulk`. Each document is two lines: bulk action `{"index":{}}` (no `_id`) then the document body.
- **JSONL** (`.jsonl`) — local analysis only (one JSON object per line, no bulk metadata). Not `_bulk`-ready; re-export with **NDJSON** or convert first. Not a single `.json` file.

Also: one file per logical index; append-only (**Stop** before archive/re-import); no rollover when the file cap hits; Traffic files only when **Traffic** is selected; user export roots are separate from the managed spill temp root.

### Bulk re-import

Stream each `.ndjson` file as the HTTP body of `POST /{index}/_bulk` with `Content-Type: application/x-ndjson` (`curl --data-binary @file.ndjson`). The target index comes from the URL, not the action line. Bulk request bodies end with a newline. Very large files can be sent as multiple `_bulk` requests when a cluster or proxy has a smaller request limit.

**Rules:** use `.ndjson` (not `.jsonl`); match each file basename to its index; re-import is **not** idempotent. Before import, confirm action/document line pairs and `meta.schema_version` / `meta.extension_version` / `meta.indexed_at` on spot-checked bodies.

**Catch-up workflow:** enable **Files** + **NDJSON**, leave **Database** off under pressure, **Start** / **Stop** when settled, then `_bulk` from a host that can reach the cluster. Validate with bulk `"errors": false`, `_count`, and a spot `_search` (examples below).

### Re-import authentication

Match re-import auth to **Database** in Config:

| Config destination / auth | Re-import method |
| ------------------------- | ---------------- |
| Self-hosted or upstream **OpenSearch** with **Basic** | Basic curl or PowerShell below |
| **Amazon OpenSearch hosted** (`.es.`) with **Basic** (FGAC) | Same Basic examples — use your `.es.amazonaws.com` URL and FGAC credentials |
| **Amazon OpenSearch** with **IAM SigV4** (Profile or Static) | SigV4 examples below (**required** for Serverless) |
| **Amazon OpenSearch Serverless** (`.aoss.`) | IAM SigV4 only |

### curl import examples (Basic auth)

Use when Config uses **Basic** (self-hosted / upstream OpenSearch, or hosted Amazon FGAC). Substitute URL and credentials.

```bash
curl --fail --show-error --silent \
  -u admin:admin \
  -H 'Content-Type: application/x-ndjson' \
  --data-binary @INDEX_BASE_NAME-traffic.ndjson \
  'https://opensearch.url:9200/INDEX_BASE_NAME-traffic/_bulk'
```

Prefer **Trust pinned certificate** in Config for self-signed clusters; use `--insecure` only in throwaway environments. Repeat per index basename (`-exporter`, `-settings`, `-sitemap`, `-findings`, `-traffic`).

### Amazon OpenSearch (IAM SigV4 re-import)

For **IAM SigV4 — Profile** / **Static**, or **Serverless** (`.aoss.`). Hosted `.es.` with **Basic** uses the Basic examples above.

```bash
curl --fail --show-error --silent \
  --request POST \
  --aws-sigv4 "aws:amz:us-east-1:es" \
  --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
  -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
  -H "Content-Type: application/x-ndjson" \
  --data-binary @INDEX_BASE_NAME-traffic.ndjson \
  "https://search-my-domain.us-east-1.es.amazonaws.com/INDEX_BASE_NAME-traffic/_bulk"
```

Or [awscurl](https://github.com/okigan/awscurl) with your AWS profile. Docs: [Signing HTTP requests to Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/request-signing.html), [OpenSearch Bulk API](https://docs.opensearch.org/latest/api-reference/document-apis/bulk/).

### PowerShell import examples (Basic auth)

```powershell
$basic = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("admin:admin"))
Invoke-RestMethod -Method Post `
  -Uri "https://opensearch.url:9200/INDEX_BASE_NAME-traffic/_bulk" `
  -Headers @{ Authorization = "Basic $basic" } `
  -ContentType "application/x-ndjson" `
  -InFile "C:\path\to\INDEX_BASE_NAME-traffic.ndjson" `
  -SkipCertificateCheck
```

```bash
curl --silent -u admin:admin 'https://opensearch.url:9200/INDEX_BASE_NAME-traffic/_count'
```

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

`None` does **not** configure a forward proxy, provide custom proxy headers or cookies, or bypass IAM/fine-grained access control. If the reverse proxy expects Basic, bearer, API-key, or client-certificate authentication from Burp Exporter, select that matching auth type instead. Amazon OpenSearch Serverless always requires IAM SigV4, and AWS service configuration API calls remain signed even when the selected data-plane auth type is `None`.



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

OpenSearch, Amazon OpenSearch, and Elasticsearch each show only the credential fields relevant to the selected auth type. **Test Connection** appears on the selected database row only.

### Credential and TLS field layout

- Credentials sit under **Auth type**; **TLS mode** stacks below (HTTPS only, after the URL field loses focus).
- Sensitive fields (password, API key, bearer token, client-key passphrase) include an inline eye toggle and stay session-only.
- Default Amazon auth is **IAM SigV4 — Profile** (dropdown order: Profile, Static, Basic, None).

### Credential lifetime and mid-run auth failures

- **IAM SigV4 — Profile** re-resolves credentials on every signed request. Temporary credentials renew when the AWS profile is SSO, assume-role, or `credential_process` and the SDK refresh succeeds. AWS shared-config / SSO / role chains can refresh without pasting a new session token.
- **IAM SigV4 — Static** with a session token does **not** renew. Prefer Profile (or Static keys with Session Token blank) for multi-day or unattended Amazon runs.
- **Bearer tokens** (OpenSearch / Elasticsearch) are the same short-lived paste class. Prefer API key (when available) or Basic instead of Bearer for long runs.
- Burp does **not** implement STS AssumeRole auto-refresh.
- When a Static session token or Bearer token field is non-empty, the Config UI shows an inline elevated-risk warning; Test Connection / Start emit a non-blocking WARN (export is not aborted).
- Field tooltips note that expired credentials can cause push failures, retry/outage handling, and — when the live traffic in-memory queue is full — spill files under `{java.io.tmpdir}/burp-exporter/spill` (spill is the general backlog overflow path, not unique to auth expiry).
- API key TTL and certificate expiry are not specially warned; use credentials that outlast a typical engagement (days to a few weeks).
- Mid-run HTTP 401/403 bulk failures log an authentication-rejected hint. After repeated failures, Database enters **Authorization Recovery** instead of disabling the destination or stopping the run. Database sends and snapshot production pause, queued retry documents remain retained, and automatic probes retry with increasing backoff. Files continue normally when enabled.
- After authorization returns, the exporter revalidates selected index settings and mappings. If the cluster UUID changed or selected indexes had to be recreated, it replays reproducible Settings, Findings, Sitemap, Proxy History, and historic Proxy WebSocket snapshots to Database only; Files are not duplicated. Live traffic and retained retries then resume.
- If an Amazon endpoint does not clearly indicate hosted (`.es.`) or serverless (`.aoss.`), Test Connection posts a status message and reveals a **Deployment type** selector that flashes red once before settling to a subtle red border.



### TLS trust modes

OpenSearch, Amazon OpenSearch, and Elasticsearch share the same destination-scoped TLS mode model (HTTPS endpoints only):


| Mode                         | Behaviour                                                                |
| ---------------------------- | ------------------------------------------------------------------------ |
| **Verify**                   | JVM/system trust store                                                   |
| **Trust pinned certificate** | Imported server certificate                                              |
| **Trust all certificates**   | Disables server-certificate and hostname verification (lab testing only) |


For Elasticsearch Test Connection, these trust modes apply across Basic, API key, bearer token, certificate, and None authentication. Certificate authentication also presents the configured client certificate/key, including RSA PKCS#1 PEM keys from common local test tooling.

## Config Control

Bottom card: **Import** / **Export** configuration, **Start** / **Stop**, status text, and the run indicator. Hover **Start** and **Stop** for graceful shutdown, force-stop on a second click, spill behaviour, and mid-run destination disable.

### Configuration import and export (JSON)

Hand-edited JSON may contain unrecognized keys. Import **warns and continues** for most unknowns (yellow Control status + Log `[Config]` skips). Clean imports confirm in status and Log. Tables below are the full rules.

#### Export omission rules

- `**dataSources`:** omit when every source for the current Burp edition is selected; when only some are selected, write an inclusion array in stable order (`settings`, `sitemap`, `findings`, `traffic`, `exporter`). Missing `dataSources` on import means all sources for that edition; `[]` means none selected.
- `**dataSourceOptions`:** omit when every branch matches defaults (all settings sub-options, all traffic tools for the edition, all severities, all exporter sub-options, default stats interval). When only one branch differs, export only that branch's inclusion array. Missing branch keys on import mean that branch's defaults; present `traffic: []` means no traffic tools.
- `**exportFields`:** omit when every index has all toggleable fields on; when any index differs, write only those indexes (inclusion arrays). Indexes not listed mean all optional fields on for that index. Empty `[]` for one index disables optional fields for that index only. Exclusion lists are not used.



#### Import hard failures (aborted)

Import stops and the Config status shows an error when any of these apply:


| Condition                             | Example                                                                                  |
| ------------------------------------- | ---------------------------------------------------------------------------------------- |
| Invalid JSON                          | Truncated file, wrong root type                                                          |
| Flat sink keys at wrong nesting level | `sinks.filesEnabled`, `sinks.fileLimits.*`, `sinks.openSearchTlsMode` at the wrong level |
| Wrong JSON types                      | `sinks.files` as a string                                                                |
| Invalid OpenSearch `auth.type`        | Unknown type string                                                                      |
| Incompatible auth field mix           | `Basic` with `apiKeyId`, `None` with `certPath`, etc.                                    |


Error messages name the expected nested shape (`sinks.files`, `sinks.database`, `sinks.database.openSearch.*`, `sinks.files.limits.*`).

#### Import warn-and-continue (succeeds, lists skips)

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

**Export Config** — Writes current non-secret settings to a JSON file.

**Import Config** — Applies non-secret settings from a JSON file and lists skipped unknown keys in the status bar and Log panel.

**Start** - Validates index naming and destinations, creates indexes, runs startup snapshots for selected sources, and starts live reporters for the run. If a selected index already exists, Start compares its live shard, replica-allocation, refresh settings, and required mapping fields with the bundled index definition. Extra dynamically discovered mapping fields are allowed. A confirmed incompatible index fails Start without changing or deleting data; correct it or delete/recreate the index, then Start again. If a least-privilege database principal can use the index but receives HTTP 401/403 specifically when reading `_settings`, Log warns and Start continues without the optional settings/mapping compatibility check.

**Stop** — First click starts a **graceful stop**: export stops accepting new work immediately (indicator **Stopping**; status shows queued traffic, spill, and retries). Shutdown aims for about a **20 second** wall-clock budget: finish the in-flight traffic bulk, stop periodic reporters, clear queued traffic and spill, drain retries when the database is enabled (Stop-path cooldown waits capped at **2 seconds**), push final exporter stats, log a session stop summary (with OpenSearch counts when the database is still active), then close connection pools and return to **Stopped**. Retries still undrained at the deadline become **Permanent Drops** in the Stop summary (not silent loss). Cancelled pushes log at TRACE and do not add to failure counters.

Click **Stop** again while shutdown is still running for a **force stop**: remaining remote work is skipped (retry drain, final stats, final counts), you get a shorter Log summary, pools reclaim with a ~1 s cap, and status shows **Force-stopped**.

