---
title: "Synology Hyper Backup Index Corrupted: Diagnose the Damaged Index"
description: "Troubleshoot a Synology Hyper Backup integrity check that reports a damaged index. Learn specific checks, result interpretation, and a verification test to confirm the backup state."
seo_title: "Synology Hyper Backup Index Corrupted: Diagnose the Damaged Index"
seo_description: "Troubleshoot a Synology Hyper Backup integrity check that reports a damaged index. Learn specific checks, result interpretation, and a verification test to confirm the backup state."
keywords:
  - "synology hyper backup index corrupted"
date: 2026-12-02T09:09:37+08:00
publishDate: 2026-12-02T09:09:37+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You're running an integrity check on your offsite Hyper Backup vault, and it stops with a damaged index or incomplete backup message. That's a common **synology hyper backup index corrupted** symptom, and it usually means the backup's metadata can't be fully read, not necessarily that your data is lost.

## First, confirm the exact error
Open Hyper Backup, select the task, and run Backup Integrity Check again. Note the exact wording: "index corrupted," "incomplete backup," or a specific file count mismatch. If the message names a file or folder, write it down. A generic "damaged index" without a path often points to the local index database, while a named path suggests a missing chunk in the vault.

## Check the vault and logs
On the destination NAS, open the shared folder that holds the vault. Confirm the folder is mounted and not read-only. In Hyper Backup, review the Log Center entries for the task around the failure time. Look for I/O errors, permission denied, or network timeouts. If the log shows repeated retries, the index may be incomplete rather than corrupted.

## Run a verification test
Create a small test restore from the same version to a temporary folder. If the test restore succeeds, the index damage may be limited to metadata for older versions. If it fails at the same point, treat the backup as incomplete and avoid overwriting the live data.

## Recovery note
Do not delete the existing vault until you have a second backup. If the test restore fails, keep the vault intact and start a new backup task to a different destination. For controlled diagnosis,

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

[Ask for help](/#consult).
