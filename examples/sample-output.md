# Sample Audit Output & Decommission Plan

> Note: All identifiers, names, and URLs below are synthetic examples generated in dry-run mode (`DRY_RUN=true`, `SANDBOX_MODE=true`, `ALLOW_LIVE_ARCHIVE=false`).

## Execution Summary Payload

```json
{
  "runId": "audit-2026-12-01T08-00-00-000Z-sample01",
  "triggeredAt": "2026-12-01T08:00:00.000Z",
  "counts": {
    "totalWorkflowsScanned": 42,
    "totalFormsScanned": 18,
    "totalListsScanned": 25,
    "staleInactiveWorkflows": 3,
    "safeToDecommission": 1,
    "blockedByDependencies": 2,
    "skippedWorkflows": 39
  },
  "archiveExecution": {
    "executedLiveMutations": false,
    "reason": "Protected by DRY_RUN, SANDBOX_MODE, or ALLOW_LIVE_ARCHIVE safety gates",
    "simulatedActions": [
      {
        "workflowId": "100000101",
        "workflowName": "zzz_TEST_Old_Webinar_Followup",
        "safeToDecommission": true,
        "action": "WOULD_ARCHIVE_IN_LIVE_MODE",
        "dryRun": true,
        "sandboxMode": true,
        "allowLiveArchive": false
      },
      {
        "workflowId": "100000102",
        "workflowName": "zzz_TEST_Legacy_Form_Notification",
        "safeToDecommission": false,
        "action": "BLOCKED_PENDING_DEPENDENCY_CLEANUP",
        "dryRun": true,
        "sandboxMode": true,
        "allowLiveArchive": false
      },
      {
        "workflowId": "100000103",
        "workflowName": "zzz_TEST_External_CRM_Sync_Hook",
        "safeToDecommission": false,
        "action": "BLOCKED_PENDING_DEPENDENCY_CLEANUP",
        "dryRun": true,
        "sandboxMode": true,
        "allowLiveArchive": false
      }
    ]
  }
}