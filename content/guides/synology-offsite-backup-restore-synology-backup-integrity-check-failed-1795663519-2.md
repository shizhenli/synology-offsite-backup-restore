---
title: "Synology Offsite Vault Integrity Check Fails: Is the Index or the Backup Incomplete?"
description: "Troubleshoot a Synology offsite Hyper Backup vault when the integrity check reports a damaged index or incomplete backup. Step-by-step checks, result interpretation, and recovery."
seo_title: "Synology Backup Integrity Check Failed: Diagnose Damaged Index or Incomplete Backup"
seo_description: "Troubleshoot a Synology offsite Hyper Backup vault when the integrity check reports a damaged index or incomplete backup. Step-by-step checks, result interpretation, and recovery."
keywords:
  - "synology backup integrity check failed"
date: 2026-11-29T11:07:42+08:00
publishDate: 2026-11-29T11:07:42+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You are running a Hyper Backup integrity check on an offsite vault, and it stops with a damaged index or incomplete backup message, leaving you unsure whether the data is safe.

## Confirm the exact failure message

Open Hyper Backup, select the offsite task, and choose Action > Check backup integrity. Read the log under Log Center. A message like "backup index is damaged" points to the .idx files, while "backup incomplete" means the last version did not finish writing. Note the version timestamp and the first error line; that tells you whether the issue is metadata or missing data blocks.

## Inspect the vault and task state

On the remote NAS, open the shared folder that holds the vault. Confirm the .bkpi index file and the version folders exist and are not zero bytes. On the source NAS, check Control Panel > Task Scheduler for a failed or interrupted backup job. If the last run was interrupted by a network drop or power loss, the incomplete flag is expected. Do not delete anything yet.

## Run a controlled verification test

Create a new test folder with a few small files, run a fresh backup to the same vault, then run the integrity check on that new version only. If the new version passes, the vault is writable and the fault is isolated to the older version. If it also fails, the remote volume or connection is suspect.

## Recovery and rollback

If only the newest version is incomplete, restore from the previous good version and let the next backup create a clean version. If the index is damaged across versions, use Hyper Backup Vault to repair the index, or re-link the task to the vault and re-run the check. Keep the old version until the restore test succeeds.

When the check still reports **synology backup integrity check failed** after these steps, preserve logs and

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

[Ask for help](/#consult).
