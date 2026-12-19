---
title: "Synology Restore Single File Missing from Offsite Backup: Fix the Gap"
description: "Fix a Synology offsite restore that completes but leaves files missing. Step-by-step diagnosis for Hyper Backup vault restores, including verification and rollback."
seo_title: "Synology Restore Single File Missing: Offsite Backup Fix"
seo_description: "Fix a Synology offsite restore that completes but leaves files missing. Step-by-step diagnosis for Hyper Backup vault restores, including verification and rollback."
keywords:
  - "synology restore single file"
date: 2026-12-19T09:10:15+08:00
publishDate: 2026-12-19T09:10:15+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You restored a folder from your offsite Hyper Backup vault, but the job finished and specific files that you know exist in the backup are absent from the target share. This article addresses that exact gap: a completed restore that silently omits files.

## Check the restore scope and filters

First, confirm what you asked Hyper Backup to restore. In the restore wizard, verify that the selected folder includes the missing files and that no file-type or date filters were applied. If you used a selective restore, the missing files may simply not have been in scope. Re-run the restore with the full folder selected and compare the file count before and after. If the count matches the backup index, the original restore was scoped too narrowly.

## Inspect the backup index for the missing files

Open Hyper Backup and browse the offsite vault version directly. Navigate to the folder and confirm the missing files appear in the index. If they are absent there, the backup itself never captured them, and the restore is behaving correctly. If they are present in the index but not on the target, the transfer or target write is the issue. Check the restore log for skipped-file entries and note the exact error code.

## Verification test

Perform a **synology restore single file** from the vault to a temporary folder. If that single file restores successfully, the vault and index are healthy, and the problem is in the folder-level restore scope or target permissions. If it fails, the index entry is damaged and you should restore from an earlier version.

## Rollback and recovery

Before retrying, snapshot the target share so you can roll back. If the single-file test fails, choose a previous backup version and restore the folder again. Keep the original target intact until the new restore verifies.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

If these checks do not close the gap, [Ask for help](/#consult) with your restore log and index comparison.
