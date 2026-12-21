# Lab Notes: Engineering Log, Troubleshooting & Design Decisions

Personal hands-on notes from building and verifying the [Zero-Trust Multi-Cloud Backup & SAP HANA DR PoC](https://github.com/MdSalmanH/azure-zerotrust-backup-dr-poc). I built this lab out of curiosity to explore zero-trust networking, Customer-Managed Keys (CMK), passwordless cloud backups, and cross-region DR patterns end-to-end via **Azure CLI**—and documented the real snags, trade-offs, and ideas for taking it further.

**Repository Artifacts:**
* [`README.md`](https://github.com/MdSalmanH/azure-zerotrust-backup-dr-poc/blob/main/README.md) — Architecture diagram, key pillars, verified results, and AWS/GCP mapping
* [`audit_poc_end_to_end.sh`](https://github.com/MdSalmanH/azure-zerotrust-backup-dr-poc/blob/main/audit_poc_end_to_end.sh) — Read-only 8-layer Azure CLI audit script
* [`poc_audit_report.txt`](https://github.com/MdSalmanH/azure-zerotrust-backup-dr-poc/blob/main/poc_audit_report.txt) — Captured audit output (scrubbed)
* [`poc_infra_template.json`](https://github.com/MdSalmanH/azure-zerotrust-backup-dr-poc/blob/main/poc_infra_template.json) — Exported ARM template of `rg-cloud-poc-backup` (scrubbed)

---

## 1. CLI Operations Runbook: OS-Level vs. Azure Control Plane

Mapping traditional OS/database backup-agent monitoring habits directly to Azure CLI and guest-extension paths:

| Operational Check | Traditional Backup Agent / OS Habit | Azure CLI / Guest Equivalent | What It Shows |
| :--- | :--- | :--- | :--- |
| **Inspect running backup status** | Agent CLI status check (`<agent> status <JOB-ID>`) | `az backup job show -g rg-cloud-poc-backup -v rsv-cloud-poc-ci -n <JOB-ID> --query "properties.extendedInfo.tasksList" -o table` | Sub-task stages: `Take Snapshot`, `Transfer data to vault`, `Validate Backup` |
| **Tail Linux backup logs** | Trace log tail (`tail -f backup.log \| grep Backup`) | `/var/log/azure/Microsoft.Azure.RecoveryServices.VMSnapshotLinux/extension.log` (read via `az vm run-command invoke`) | OS-level filesystem freeze/thaw and snapshot plugin progress |
| **Inspect Windows backup logs** | OS backup plugin logs | `C:\WindowsAzure\Logs\Plugins\Microsoft.Azure.RecoveryServices.VMSnapshot\` | Windows VSS freeze/thaw and snapshot execution |
| **Check disk / data size** | `df -h /hana/data` (or `M_DISK_USAGE` in HANA SQL) | `az disk list -g rg-cloud-poc-backup -o table` and `properties.extendedInfo.propertyBag` on the backup job | Provisioned disk size vs. actual used/transferred backup size |

**Two-Stage Azure VM Backup Timing (Observed in This Lab):**
* **Stage 1 (`Take Snapshot`):** ~7m 43s for both `vm-cloud-poc-linux-01` and `vm-cloud-poc-win-01` — captures local Instant Restore snapshots.
* **Stage 2 (`Transfer data to vault` + `Validate Backup`):** Total initial full backup time was `26m 17s` for Linux and `41m 17s` for Windows. Subsequent daily runs typically transfer only changed blocks and finish noticeably faster.

---

## 2. Build & Troubleshooting Log

Real issues encountered while scripting and running this lab end-to-end, plus what fixed them:

| Issue / Output Encountered | Root Cause | Resolution /