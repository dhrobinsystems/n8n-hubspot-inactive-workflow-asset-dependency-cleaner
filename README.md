# n8n HubSpot Inactive Workflow Asset Dependency Cleaner

Audits paused or deactivated HubSpot workflows older than 90 days, maps any active forms, lists, or webhooks still pointing to them, and produces a safe decommission checklist.

```text
[Weekly Audit Schedule / Manual Audit Webhook]
                    |
                    v
      [Normalize Config and Safety Gates]
                    |
                    v
     [Fetch Workflows, Forms and Lists]
        (Paginated + Retry / Backoff)
                    |
                    v
    [Audit Dependencies and Build Checklist]
      (Forms, Lists, Outbound Webhooks)
                    |
                    v
            [Live Archive Gate]
         /                       \
   (All Live Flags True)    (Dry-Run / Sandbox)
         /                           \
        v                             v
[Archive Safe Workflows]   [Dry-Run Guard Output]
         \                           /
          \                         /
           v                       v
           [Publish Audit Report]
```

```mermaid
flowchart LR
    A["Weekly Audit Schedule"] --> C["Normalize Config and Safety Gates"]
    B["Manual Audit Webhook"] --> C
    C --> D["Fetch Workflows, Forms and Lists"]
    D --> E["Audit Dependencies and Build Checklist"]
    E --> F["Live Archive Gate"]
    F -->|"Live Flags Enabled"| G["Archive Safe Workflows"]
    F -->|"Dry-Run or Sandbox"| H["Dry-Run Guard Output"]
    G --> I["Publish Audit Report"]
    H --> I
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Decommissioning stale HubSpot workflows by hand frequently breaks silent lead capture, list enrollments, or external webhook consumers. This workflow separates read-only dependency discovery from mutation gates and generates a structured checklist before any archival action occurs.

| Engineering Concern | Problem in Ad-Hoc Cleanup | How This Workflow Solves It |
| --- | --- | --- |
| **Reliability** | Partial pagination or transient network drops skip stale workflows or fail mid-audit. | Cursor- and offset-based pagination with `AbortController` timeouts and bounded retry loops across HubSpot reads. |
| **Idempotency** | Re-running an audit or cleanup job can produce duplicate side effects or inconsistent states. | Generates a unique `runId`, computes deterministic dependency counts, and evaluates live mutation eligibility explicitly per run. |
| **Safety Gates** | Archiving an inactive workflow while forms, lists, or webhooks reference it can silently drop leads or automation events. | Enforces `DRY_RUN=true`, `SANDBOX_MODE=true`, and `ALLOW_LIVE_ARCHIVE=false` by default and marks dependent workflows as non-safe (`safeToDecommission: false`). |
| **Observability** | Silent automation runs leave RevOps teams without an audit trail of what was inspected or skipped. | Emits structured counts, per-workflow dependency arrays, a Markdown checklist report, and optional Slack or webhook report delivery. |
| **Schema & Data Integrity** | Mixed timestamp formats (`ISO` strings vs. Unix epoch seconds/milliseconds) or invalid regex filters cause runtime errors. | Normalizes timestamps via a dedicated parser, clamps numeric thresholds, and validates `EXCLUDE_NAME_REGEX` at startup before API calls. |
| **Failure Modes** | HubSpot rate limits (`429`) or `5xx` spikes can abort batch jobs unnecessarily. | Applies exponential backoff with jitter and honors `Retry-After` headers when present. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow

```text
+-------------------------------------------------------------------+
| 1. TRIGGERS                                                       |
|    - Weekly Audit Schedule (Cron: 0 8 * * 1)                      |
|    - Manual Audit Webhook (POST /webhook/hubspot-inactive-wf-audit) |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 2. CONFIG & SAFETY NORMALIZATION                                  |
|    - Normalize Config and Safety Gates                            |
|    - Resolves DRY_RUN, SANDBOX_MODE, ALLOW_LIVE_ARCHIVE, cutoff   |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 3. DATA EXTRACTION (READ-ONLY)                                    |
|    - Fetch Workflows, Forms and Lists                             |
|    - Paginates flows, forms, and contact lists with retry/backoff |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 4. DEPENDENCY MATCHING & CHECKLIST GENERATION                     |
|    - Audit Dependencies and Build Checklist                       |
|    - Filters paused/disabled workflows older than threshold       |
|    - Scans forms, lists, and webhook URLs; builds checklist       |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 5. MUTATION GATE & SAFE EXECUTION                                 |
|    - Live Archive Gate (IF node)                                  |
|    - True branch: Archive Safe Workflows (Guarded)                |
|    - False branch: Dry-Run Guard and Checklist Output             |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 6. REPORTING & OBSERVABILITY                                      |
|    - Publish Audit Report                                         |
|    - Optional Slack summary & external JSON/Markdown report push  |
+-------------------------------------------------------------------+
```

### Mermaid Flow

```mermaid
flowchart TD
    T1["Weekly Audit Schedule"] --> N1["Normalize Config and Safety Gates"]
    T2["Manual Audit Webhook"] --> N1
    N1 --> N2["Fetch Workflows, Forms and Lists"]
    N2 --> N3["Audit Dependencies and Build Checklist"]
    N3 --> N4["Live Archive Gate"]
    N4 -->|"canMutateLive equals true"| N5["Archive Safe Workflows"]
    N4 -->|"canMutateLive equals false"| N6["Dry-Run Guard and Checklist Output"]
    N5 --> N7["Publish Audit Report"]
    N6 --> N7
```

### Stage-by-Stage Breakdown

1. **Triggers (`Weekly Audit Schedule`, `Manual Audit Webhook`)**
   - Supports scheduled weekly governance runs (`0 8 * * 1`) and on-demand HTTP `POST` triggers (`hubspot-inactive-workflow-audit`) for targeted audits or CI/CD checks.
2. **Config & Safety Normalization (`Normalize Config and Safety Gates`)**
   - Reads environment variables and optional webhook body overrides, normalizes booleans and integer ranges, calculates the inactivity cutoff timestamp (`nowMs - inactiveDaysThreshold * 86400000`), compiles optional name regex filters, and computes `canMutateLive` (`!dryRun && !sandboxMode && allowLiveArchive`).
3. **Data Extraction (`Fetch Workflows, Forms and Lists`)**
   - Queries HubSpot endpoints (`/automation/v4/flows`, `/marketing/v3/forms`, and `/contacts/v1/lists`) using bearer authentication from `HUBSPOT_PRIVATE_APP_TOKEN`, respecting pagination cursors/offsets and `MAX_WORKFLOWS_TO_SCAN`.
4. **Validation, Matching & Checklist Synthesis (`Audit Dependencies and Build Checklist`)**
   - Identifies workflows that are paused, disabled, inactive, or draft and whose last update timestamp falls on or before the inactivity cutoff.
   - Cross-references each candidate workflow ID and workflow name against fetched forms and lists, extracts webhook/automation URLs from workflow definitions, assigns a risk level (`LOW`, `MEDIUM`, `HIGH`), and constructs an actionable decommission checklist.
5. **Safety Gate, Retries & Guarded Archival (`Live Archive Gate`, `Archive Safe Workflows (Guarded)`, `Dry-Run Guard and Checklist Output`)**
   - Routes execution through `Live Archive Gate`. Only when `DRY_RUN=false`, `SANDBOX_MODE=false`, and `ALLOW_LIVE_ARCHIVE=true` are all active does `Archive Safe Workflows (Guarded)` issue `PATCH` requests to workflows with zero detected dependencies (`safeToDecommission: true`). Otherwise, `Dry-Run Guard and Checklist Output` records simulated actions without mutating HubSpot.
6. **Reporting & State Output (`Publish Audit Report`)**
   - Consolidates audit counts, candidate details, execution status, and the rendered Markdown checklist report, and optionally dispatches summary text to `SLACK_WEBHOOK_URL` and structured JSON to `REPORT_WEBHOOK_URL`.

## Prerequisites & Required Scopes / Credentials

### n8n & Runtime Requirements

- Self-hosted or cloud **n8n** instance with Code node (`typeVersion: 2`), Schedule Trigger (`typeVersion: 1.2`), Webhook (`typeVersion: 2`), and IF (`typeVersion: 2`) nodes enabled.
- Outbound HTTPS network access from the n8n runtime to `https://api.hubapi.com` and any configured Slack or report webhook endpoints.
- Environment variables injected into the n8n worker process (or configured in your deployment manifest).

### HubSpot Private App Scopes

Configure a HubSpot Private App in a **sandbox or test portal first** with the following minimum scopes:

| Scope | Access Type | Purpose in Workflow |
| --- | --- | --- |
| `automation` | Read (and Write only if enabling live archival) | Lists automation workflows (`/automation/v4/flows`) and updates archival state in guarded live mode. |
| `forms` | Read | Lists HubSpot forms (`/marketing/v3/forms`) to detect form references tied to inactive workflows. |
| `crm.lists.read` (or contacts list read access) | Read | Lists contact lists (`/contacts/v1/lists`) to detect list references tied to inactive workflows. |

### Pre-Run Checklist

- [ ] Confirm `DRY_RUN=true` and `SANDBOX_MODE=true` for initial validation runs.
- [ ] Point `HUBSPOT_PRIVATE_APP_TOKEN` at a non-production or sandbox portal token first.
- [ ] Verify `INACTIVE_DAYS_THRESHOLD` (default `90`) matches your RevOps governance policy.
- [ ] Confirm `SLACK_WEBHOOK_URL` and `REPORT_WEBHOOK_URL` point to non-production or test channels during dry runs.

## Quick Start & Staged Go-Live Steps

### Stage 1: Safe Dry-Run on Sandbox / Test Data

1. Copy `.env.example` to `.env` and set safe defaults:
   ```bash
   cp .env.example .env
   ```
   Ensure `DRY_RUN=true`, `SANDBOX_MODE=true`, and `ALLOW_LIVE_ARCHIVE=false` are set.
2. Import `workflow.json` into your n8n instance via **Workflows -> Import from File**.
3. Trigger the workflow manually via the **Manual Audit Webhook** URL with a synthetic test payload:
   ```bash
   curl -X POST "https://your-n8n-instance.example/webhook/hubspot-inactive-workflow-audit" \
     -H "Content-Type: application/json" \
     -d '{
       "dryRun": true,
       "sandboxMode": true,
       "inactiveDaysThreshold": 90,
       "namePrefixFilter": "zzz_TEST_"
     }'
   ```
4. Inspect the execution output and verify `archiveExecution.executedLiveMutations` is `false` and `markdownReport` lists dependencies and checklist items.

### Stage 2: Read-Only Production Audit

1. Update `HUBSPOT_PRIVATE_APP_TOKEN` in your environment to a read-scoped production private app token.
2. Keep `DRY_RUN=true`, `SANDBOX_MODE=true`, and `ALLOW_LIVE_ARCHIVE=false`.
3. Run a full audit without `namePrefixFilter` and review every workflow marked `HIGH` or `MEDIUM` risk with form, list, or webhook owners before planning any archival changes.

### Stage 3: Guarded Live Archival (Optional)

1. Back up target workflows and unlink all dependent forms, lists, and webhooks first.
2. Explicitly set `DRY_RUN=false`, `SANDBOX_MODE=false`, and `ALLOW_LIVE_ARCHIVE=true` in your environment.
3. Run a targeted test with `namePrefixFilter` set to a synthetic test prefix such as `zzz_TEST_` and confirm `Archive Safe Workflows (Guarded)` only modifies workflows where `safeToDecommission` is `true`.

## Configuration / Environment Variables & Parameters

### Environment Variables

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `HUBSPOT_PRIVATE_APP_TOKEN` | string | `""` | Bearer token for HubSpot Private App API calls. Required for HubSpot data retrieval. |
| `DRY_RUN` | boolean | `true` | Prevents live HubSpot mutations when `true`. |
| `SANDBOX_MODE` | boolean | `true` | Marks execution in sandbox/safe mode and blocks live mutations when `true`. |
| `ALLOW_LIVE_ARCHIVE` | boolean | `false` | Explicit opt-in flag required alongside `DRY_RUN=false` and `SANDBOX_MODE=false` to archive safe workflows. |
| `INACTIVE_DAYS_THRESHOLD` | integer | `90` | Minimum number of days since last update for a paused/disabled workflow to be flagged (`1` to `3650`). |
| `HUBSPOT_PAGE_SIZE` | integer | `100` | Page size per API request (`1` to `200`). |
| `MAX_WORKFLOWS_TO_SCAN` | integer | `500` | Upper cap on workflows scanned per run (`1` to `5000`). |
| `REQUEST_TIMEOUT_MS` | integer | `15000` | Per-request timeout in milliseconds (`1000` to `120000`). |
| `MAX_RETRIES` | integer | `4` | Maximum retry attempts on `429`, `5xx`, or transient network errors (`0` to `10`). |
| `RETRY_BASE_DELAY_MS` | integer | `1000` | Base backoff delay in milliseconds before exponential retry (`100` to `30000`). |
| `NAME_PREFIX_FILTER` | string | `""` | Optional case-insensitive workflow name prefix filter (useful for `zzz_TEST_` runs). |
| `EXCLUDE_NAME_REGEX` | string | `""` | Optional regular expression to exclude matching workflow names from the audit. |
| `SLACK_WEBHOOK_URL` | string | `""` | Optional incoming webhook URL for concise audit summary notifications. |
| `REPORT_WEBHOOK_URL` | string | `""` | Optional HTTP endpoint receiving the full JSON audit payload and Markdown report. |

### Webhook Trigger Body Overrides

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dryRun` | boolean | `env.DRY_RUN` | Overrides `DRY_RUN` for a single webhook invocation. |
| `sandboxMode` | boolean | `env.SANDBOX_MODE` | Overrides `SANDBOX_MODE` for a single webhook invocation. |
| `allowLiveArchive` | boolean | `env.ALLOW_LIVE_ARCHIVE` | Overrides `ALLOW_LIVE_ARCHIVE` for a single webhook invocation. |
| `inactiveDaysThreshold` | integer | `env.INACTIVE_DAYS_THRESHOLD` | Overrides inactivity threshold days for the run. |
| `namePrefixFilter` | string | `env.NAME_PREFIX_FILTER` | Overrides workflow name prefix filter for the run. |
| `excludeNameRegex` | string | `env.EXCLUDE_NAME_REGEX` | Overrides workflow exclusion regex for the run. |
| `reportWebhookUrl` | string | `env.REPORT_WEBHOOK_URL` | Overrides report destination URL for the run. |
| `slackWebhookUrl` | string | `env.SLACK_WEBHOOK_URL` | Overrides Slack webhook URL for the run. |

## Data / Payload / Field / Assertion Reference

### Candidate Workflow Audit Object

Each item in `candidates` produced by `Audit Dependencies and Build Checklist` follows this structure:

```json
{
  "runId": "audit-2026-12-01T08-00-00-000Z-a1b2c3",
  "workflowId": "100000001",
  "workflowName": "zzz_TEST_Legacy_Lead_Router",
  "status": "PAUSED",
  "lastUpdatedIso": "2026-06-15T12:00:00.000Z",
  "ageDays": 169,
  "safeToDecommission": false,
  "riskLevel": "HIGH",
  "dependencyCounts": {
    "forms": 1,
    "lists": 1,
    "webhooks": 1,
    "total": 3
  },
  "dependencies": {
    "forms": [
      {
        "assetType": "form",
        "assetId": "200000001",
        "assetName": "zzz_TEST_Demo_Request_Form",
        "archived": false
      }
    ],
    "lists": [
      {
        "assetType": "list",
        "assetId": "300000001",
        "assetName": "zzz_TEST_Stale_MQL_List",
        "listType": "STATIC"
      }
    ],
    "webhooks": [
      "https://example.invalid/webhook/legacy-routing"
    ]
  },
  "decommissionChecklist": [
    "[ ] Confirm workflow 'zzz_TEST_Legacy_Lead_Router' (100000001) has been inactive/paused for 169+ days",
    "[ ] Detach or update 1 dependent form(s): zzz_TEST_Demo_Request_Form (200000001)",
    "[ ] Review or unlink 1 referenced list(s): zzz_TEST_Stale_MQL_List (300000001)",
    "[ ] Disable or rotate 1 outbound webhook target(s): https://example.invalid/webhook/legacy-routing",
    "[ ] Export workflow JSON/definition backup before archiving (runId: audit-2026-12-01T08-00-00-000Z-a1b2c3)",
    "[ ] Hold archival until all upstream/downstream dependencies are resolved"
  ],
  "executionMode": {
    "dryRun": true,
    "sandboxMode": true,
    "allowLiveArchive": false,
    "canMutateLive": false
  }
}
```

### Risk & Safety Classification Rules

| Condition | `safeToDecommission` | `riskLevel` | Expected Action |
| --- | --- | --- | --- |
| Inactive >= threshold and `totalDependencies === 0` | `true` | `LOW` | Eligible for backup and archival once verified. |
| Inactive >= threshold and `webhooks.length > 0` | `false` | `HIGH` | Block archival; disable/rotate external webhook endpoints and confirm downstream receivers. |
| Inactive >= threshold and (`forms.length > 0` or `lists.length > 0`) with `webhooks.length === 0` | `false` | `MEDIUM` | Block archival; detach forms or review/unlink lists before decommissioning. |

## Error Handling, Rate Limits & Edge Cases

- **HTTP `429` (Rate Limit) and `5xx` (Server Errors):** `Fetch Workflows, Forms and Lists` retries failed requests up to `MAX_RETRIES`. If a `Retry-After` header is present, it waits up to the header duration (capped at 30 seconds); otherwise it applies exponential backoff (`retryBaseDelayMs * 2^attempt`) plus random jitter.
- **Request Timeouts:** Each HubSpot API request uses an `AbortController` bounded by `REQUEST_TIMEOUT_MS` so hung connections do not stall workflow executions indefinitely.
- **Invalid Regex in `EXCLUDE_NAME_REGEX`:** `Normalize Config and Safety Gates` validates the pattern early and throws a clear configuration error before making external API calls.
- **Missing or Unparseable Timestamps:** Workflows without a valid update/creation timestamp yield `olderThanThreshold = false` rather than accidentally assuming staleness.
- **Empty or Malformed Collections:** If HubSpot returns zero workflows, forms, or lists, or omits `paging.next.after`, pagination stops cleanly and returns zero candidates without throwing.
- **Partial Live Archive Failures:** In guarded live mode (`canMutateLive === true`), each candidate is processed independently and records its HTTP status and response snippet so one failed `PATCH` does not obscure the outcome of other safe workflows.
- **Rollback & Recovery:** Because `DRY_RUN=true`, `SANDBOX_MODE=true`, and `ALLOW_LIVE_ARCHIVE=false` are enabled by default, no CRM state changes occur unless all three safety gates explicitly permit live archival. Always export workflow JSON definitions prior to any live `PATCH` archival run.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| HubSpot API returns `401` or `403` | Missing, expired, or under-scoped `HUBSPOT_PRIVATE_APP_TOKEN`. | Verify the token in your environment and ensure `automation`, `forms`, and list read scopes are granted on the Private App. |
| `canMutateLive` is `false` during a planned cleanup | One or more of `DRY_RUN`, `SANDBOX_MODE`, or `ALLOW_LIVE_ARCHIVE` is still in safe default mode. | Set `DRY_RUN=false`, `SANDBOX_MODE=false`, and `ALLOW_LIVE_ARCHIVE=true` only after verifying dependencies and backups. |
| `Invalid EXCLUDE_NAME_REGEX pattern` error at start | Malformed regular expression string in `EXCLUDE_NAME_REGEX`. | Escape special characters or test the regex pattern before passing it in `.env` or the webhook payload. |
| Expected inactive workflows do not appear in `candidates` | Workflow is still active, updated more recently than `INACTIVE_DAYS_THRESHOLD`, or filtered out by `NAME_PREFIX_FILTER` / `EXCLUDE_NAME_REGEX`. | Check workflow `isEnabled`/status, lower `INACTIVE_DAYS_THRESHOLD` for testing, or clear prefix/regex filters. |
| Slack or external report webhook does not receive output | `SLACK_WEBHOOK_URL` or `REPORT_WEBHOOK_URL` is empty or unreachable. | Confirm the URL is set in `.env` or the trigger body and reachable from the n8n runtime. |

## Repository Layout

```text
n8n-hubspot-inactive-workflow-asset-dependency-cleaner/
├── workflow.json
├── README.md
├── DISCLAIMER.md
├── LICENSE
├── CHANGELOG.md
├── .env.example
├── .gitignore
└── examples/
    └── sample-output.md
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-inactive-workflow-asset-dependency-cleaner`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
