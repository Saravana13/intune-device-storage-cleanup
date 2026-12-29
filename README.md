# Intune Device Storage Cleanup Automation

Production-grade PowerShell + Microsoft Graph API automation that identifies low-storage Windows endpoints across Microsoft Intune and automatically enrolls them into a targeted Entra ID remediation group for disk cleanup.

## Problem Solved
Endpoints running low on disk space silently fail Windows quality/feature updates, experience degraded paging performance, and generate high-volume L1/L2 service desk tickets. Manually auditing storage across thousands of Intune devices does not scale. This script automates daily discovery, generates an auditable CSV report, and safely stages affected devices for automated Intune Remediation.

## Required Microsoft Graph Permissions (Application — Least Privilege)

| Mode | Graph Permission | Purpose |
| :--- | :--- | :--- |
| **Audit Only** | `DeviceManagementManagedDevices.Read.All` | Read managed device storage telemetry (`freeStorageSpaceInBytes`, `totalStorageSpaceInBytes`). |
| **Remediation** | `Device.Read.All` | Resolve Entra ID Device Object IDs from `azureADDeviceId`. |
| **Remediation** | `GroupMember.ReadWrite.All` | Check existing membership and add flagged devices to the cleanup group. |

> **Security Note:** No interactive logins or client secrets are used. Authenticate via **Azure Managed Identity** (recommended for Azure Automation) or **Certificate-based App Registration**.

## Architecture Flow

1. **Authenticate:** Connects non-interactively to Microsoft Graph using Managed Identity or a local X.509 certificate thumbprint.
2. **Paginated Inventory:** Queries `/v1.0/deviceManagement/managedDevices` filtered to `Windows` using `$select` to reduce payload overhead, following `@odata.nextLink` across all pages.
3. **Throttling Resilience:** Wraps all Graph calls in an HTTP `429` / `503` / `504` retry handler that honors `Retry-After` headers with exponential backoff.
4. **Threshold Evaluation:** Flags devices below `MinFreePercent` (default `15%`) or `MinFreeGB` (default `15 GB`), ignoring devices with unreported (`0` byte) storage.
5. **Safe Remediation Assignment:** Checks existing group membership to prevent duplicate `POST` errors, respects `-WhatIf`, and adds newly flagged devices to the target Entra ID remediation group.
6. **Audit Output:** Exports a sorted CSV report and timestamped UTC execution log.

## Sample Output

**Console / Log:**
```text
[2026-12-24T08:15:01Z] [INFO] Starting Intune Device Storage Cleanup Audit (Mode: Certificate | Threshold: <15% or <15GB)
[2026-12-24T08:15:03Z] [SUCCESS] Authenticated to Microsoft Graph successfully.
[2026-12-24T08:15:09Z] [INFO] Retrieved 1420 records across 3 page(s).
[2026-12-24T08:15:10Z] [INFO] Identified 12 Windows device(s) below storage threshold.
[2026-12-24T08:15:14Z] [SUCCESS] Added CORP-LT-0419 (8.42 GB / 3.5% free) to cleanup group.
[2026-12-24T08:15:16Z] [SUCCESS] Exported audit report to .\Output\LowStorageDevices_20261224_081501.csv
