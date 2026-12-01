# Disclaimer & Liability Limitation

## Educational & Architectural Demonstration Notice

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-inactive-workflow-asset-dependency-cleaner`) are for educational and architectural demonstration purposes.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows. This includes, without limitation, lost leads, unexecuted or misdirected automation flows, corrupted or missing CRM records, broken form or webhook integrations, service interruptions, or financial losses.

## CRM Data, Lead Routing & Alerting Risks

CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.

Specifically when auditing or decommissioning workflows:
- Static or dynamic dependency scans may not detect every indirect integration, custom script, third-party middleware rule, or external consumer referencing a workflow ID, name, or webhook URL.
- Deactivating or archiving a workflow can affect downstream enrollment triggers, reporting views, webhook receivers, and operational handoffs.
- Always keep `DRY_RUN=true`, `SANDBOX_MODE=true`, and `ALLOW_LIVE_ARCHIVE=false` enabled during validation and test against non-production or synthetic test records (`zzz_TEST_`) before considering live execution.

## User Responsibility

You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.