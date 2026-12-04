---
title: "Synology Offsite Restore Missing Files: Diagnose the Gap Before Re-Running"
description: "Troubleshoot a Synology offsite Hyper Backup restore that completes but leaves expected files absent. Step-by-step checks, verification test, and rollback note."
seo_title: "Fix Synology Offsite Restore Missing Files (Single File Recovery)"
seo_description: "Troubleshoot a Synology offsite Hyper Backup restore that completes but leaves expected files absent. Step-by-step checks, verification test, and rollback note."
keywords:
  - "synology restore single file"
date: 2026-12-04T09:09:55+08:00
publishDate: 2026-12-04T09:09:55+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You ran an offsite restore from your Hyper Backup vault, it finished without error, but files you know exist in the backup are missing from the target.

## Confirm What the Backup Actually Contains

Before changing anything, open Hyper Backup on the source NAS, select the vault, and use Backup Explorer to browse the exact version you restored. Navigate to the folder that should contain the missing file. If the file is absent there too, the backup itself never captured it—likely due to a filter, an excluded folder, or a share added after the last run. If it is present in Backup Explorer, the gap is in the restore step, not the backup.

## Check Restore Scope and Filters

Re-open the restore wizard and review the selection summary. Confirm you chose the correct version and that no folder-level checkbox was left unticked. Check whether the original backup task used file filters or excluded extensions; those exclusions carry into restore. Also verify the target share had enough free space—a full volume can silently skip larger files.

## Run a Verification Test

Restore just one known file to a temporary folder using **synology restore single file** from Backup Explorer. If it appears, the vault and index are healthy and the earlier restore selection was incomplete. If it does not appear, the index for that version is likely stale; run a backup integrity check before retrying.

## Rollback Note

If you already overwrote the target share, do not delete the restored data. Rename the folder, restore the full version again to a clean share, then compare. Keep the original until the expected files are confirmed.

If the file is missing from Backup Explorer itself, the backup task needs correction before any restore can succeed.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

[Ask for help](/#consult) to review the task configuration and vault index.
