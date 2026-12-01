# HubSpot Inactive Workflow Dependency Audit
- **Run ID:** `audit-2026-12-01T08-00-00-000Z-sample01`
- **Generated At:** 2026-12-01T08:00:00.000Z
- **Inactivity Threshold:** 90 days (cutoff before 2026-09-02T08:00:00.000Z)
- **Safety Gates:** `DRY_RUN=true`, `SANDBOX_MODE=true`, `ALLOW_LIVE_ARCHIVE=false`
- **Summary:** 3 stale inactive workflows found (1 safe to decommission, 2 blocked by dependencies)

## zzz_TEST_Old_Webinar_Followup (`100000101`)
- **Status:** PAUSED | **Age:** 145 days | **Risk:** LOW | **Safe to Decommission:** YES
- **Dependencies:** Forms (0), Lists (0), Webhooks (0)
  - [ ] Confirm workflow 'zzz_TEST_Old_Webinar_Followup' (100000101) has been inactive/paused for 145+ days
  - [x] No active/referenced forms detected
  - [x] No referenced contact lists detected
  - [x] No outbound webhook endpoints detected
  - [ ] Export workflow JSON/definition backup before archiving (runId: audit-2026-12-01T08-00-00-000Z-sample01)
  - [ ] Eligible for safe archival once backup is verified

## zzz_TEST_Legacy_Form_Notification (`100000102`)
- **Status:** DISABLED | **Age:** 190 days | **Risk:** MEDIUM | **Safe to Decommission:** NO
- **Dependencies:** Forms (1), Lists (1), Webhooks (0)
  - [ ] Confirm workflow 'zzz_TEST_Legacy_Form_Notification' (100000102) has been inactive/paused for 190+ days
  - [ ] Detach or update 1 dependent form(s): zzz_TEST_Contact_Intake (200000011)
  - [ ] Review or unlink 1 referenced list(s): zzz_TEST_Inbound_Leads (300000019)
  - [x] No outbound webhook endpoints detected
  - [ ] Export workflow JSON/definition backup before archiving (runId: audit-2026-12-01T08-00-00-000Z-sample01)
  - [ ] Hold archival until all upstream/downstream dependencies are resolved

## zzz_TEST_External_CRM_Sync_Hook (`100000103`)
- **Status:** PAUSED | **Age:** 210 days | **Risk:** HIGH | **Safe to Decommission:** NO
- **Dependencies:** Forms (0), Lists (0), Webhooks (1)
  - [ ] Confirm workflow 'zzz_TEST_External_CRM_Sync_Hook' (100000103) has been inactive/paused for 210+ days
  - [x] No active/referenced forms detected
  - [x] No referenced contact lists detected
  - [ ] Disable or rotate 1 outbound webhook target(s): [https://example.invalid/webhook/legacy-sync](https://example.invalid/webhook/legacy-sync)
  - [ ] Export workflow JSON/definition backup before archiving (runId: audit-2026-12-01T08-00-00-000Z-sample01)
  - [ ] Hold archival until all upstream/downstream dependencies are resolved