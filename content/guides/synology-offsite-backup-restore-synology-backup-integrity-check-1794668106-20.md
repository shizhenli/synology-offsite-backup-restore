---
title: "Synology Backup Integrity Check Fails: Run the Task Check and a Version Test Restore"
description: "Troubleshoot a Synology offsite Hyper Backup vault by separating the task-level integrity check from a test restore of a specific version."
seo_title: "Synology Backup Integrity Check Fails: Task Check and Version Test"
seo_description: "Troubleshoot a Synology offsite Hyper Backup vault by separating the task-level integrity check from a test restore of a specific version."
keywords:
  - "synology backup integrity check"
date: 2026-11-28T22:22:13+08:00
lastmod: 2026-11-29T21:35:48+08:00
publishDate: 2026-11-28T22:22:13+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

## Understand the failure before you act

You run an offsite Hyper Backup vault and a check reports a damaged index or incomplete backup, so you cannot trust the restore yet. Separate two questions: does the **task/repository** pass its integrity check, and can a **specific version** be test-restored? One result does not answer the other.

## Run the task-level integrity check

1. In Hyper Backup, open the backup task for the offsite vault and use the task's **integrity check** action. Backup Explorer is a restore/browse view; opening it or restoring one file is not the same as running the task's integrity check.
2. Confirm the vault path and repository name in the task match the remote folder exactly. A renamed or moved vault folder can produce index-like errors that are configuration mismatches.
3. Check free space on the remote NAS. If the vault volume is full, the last backup set may be incomplete; compare the last successful task log timestamp with the reported failure.
4. Record the task log, the checked version timestamp, and the remote volume health from Storage Manager. A degraded volume or bad sector can affect the repository even when the task itself reports success.

Do not use a single pass/fail result to declare the index, a version, or the whole repository damaged. The task check and a version-level restore test answer different questions.

## Run a version-specific test restore

Choose the exact version you intend to rely on, then restore a small folder from **that version** to a temporary shared folder. Compare filenames, sizes, and hashes with the source. Record the task name, version timestamp, tested folder, and restore result.

A clean restore proves only the tested folder and version; it does not prove every version or the entire vault. If that version fails, repeat the test with one other known version to see whether the failure follows the version or the repository. Do not delete either version based on one test.

## Recovery note

Before any repair or recreation, export the Hyper Backup configuration and preserve the task logs, vault index, and the tested version metadata. If the documented repair action fails, recreate the vault and seed a new full backup rather than overwriting the only copy. Keep the original vault read-only until the new backup has been verified. For a controlled **synology backup integrity check**, include the task log and the exact test-restore version in your request.

Official references: [Hyper Backup task integrity check](https://kb.synology.com/en-in/DSM/tutorial/What_is_backup_integrity_check_for_Hyper_Backup_tasks) and [creating a Hyper Backup task](https://kb.synology.com/en-uk/DSM/help/HyperBackup/data_backup_create).

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

[Ask for help](/#consult) before deleting any version.
