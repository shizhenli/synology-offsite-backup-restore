---
title: "Synology Backup Integrity Check Fails: Repair a Damaged Index Before Restore"
description: "Troubleshoot a Synology offsite Hyper Backup vault when the integrity check reports a damaged index or incomplete backup, with exact checks and a recovery path."
seo_title: "Synology Backup Integrity Check Fails: Fix Damaged Index"
seo_description: "Troubleshoot a Synology offsite Hyper Backup vault when the integrity check reports a damaged index or incomplete backup, with exact checks and a recovery path."
keywords:
  - "synology backup integrity check"
date: 2026-11-28T22:22:13+08:00
publishDate: 2026-11-28T22:22:13+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

## Understand the failure before you act

You run an offsite Hyper Backup vault and the integrity check stops with a damaged index or incomplete backup message, so you cannot trust the restore yet. Treat this as a diagnostic result for the checked task/version, not a verdict on every version in the vault.

## Run the task-level integrity check

1. In Hyper Backup, open the backup task for the offsite vault and use the task's **integrity check** action. Backup Explorer is a restore/browse view; opening it or restoring one file is not the same as running the task's integrity check.
2. Confirm the vault path and repository name in the task match the remote folder exactly. A renamed or moved vault folder can produce index errors that look like corruption.
3. Check free space on the remote NAS. If the vault volume is full, the last backup set may be incomplete; compare the last successful task log timestamp with the reported failure.
4. Verify which version the check actually examined. If only older versions fail, record the exact version; the damage may be historical rather than active.
5. Review the remote volume health in Storage Manager. A degraded volume or bad sector can corrupt the index file even when the backup task itself succeeded.

## Interpret the results

If the task check passes on the latest version but fails on an older one, keep the passing version and exclude the damaged version from restore planning. If the check fails on every version with the same index error, the repository index is damaged. If it reports an incomplete backup, the last transfer was interrupted; the previous version may be intact. Do not infer that the whole repository is unusable from a single failed version.

## Verification test

Restore a small folder from the latest version to a temporary shared folder and compare filenames, sizes, and hashes with the source. A clean restore proves only the tested path and version; it does not prove every version or the entire vault. Record the task name, version timestamp, tested folder, and restore result.

## Recovery note

Before repairing, export the Hyper Backup configuration and preserve the vault index and logs. If the documented repair action fails, recreate the vault and seed a new full backup rather than overwriting the only copy. Keep the original vault read-only until the new backup has been verified. For a controlled **synology backup integrity check** on a damaged repository, include the task log and version timestamp in your request.

Official references: [Hyper Backup task integrity check](https://kb.synology.com/en-in/DSM/tutorial/What_is_backup_integrity_check_for_Hyper_Backup_tasks) and [creating a Hyper Backup task](https://kb.synology.com/en-uk/DSM/help/HyperBackup/data_backup_create).

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

[Ask for help](/#consult) before deleting any version.
