---
title: "When the Offsite Integrity Check Reports a Damaged Index"
description: "Troubleshoot a Synology offsite Hyper Backup integrity check that fails with a damaged index or incomplete backup. Step-by-step diagnosis and recovery."
seo_title: "Synology Backup Integrity Check Failed: Damaged Index Fix"
seo_description: "Troubleshoot a Synology offsite Hyper Backup integrity check that fails with a damaged index or incomplete backup. Step-by-step diagnosis and recovery."
keywords:
  - "synology backup integrity check failed"
date: 2026-12-04T11:09:46+08:00
publishDate: 2026-12-04T11:09:46+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You are running an offsite Hyper Backup integrity check on your Synology NAS, and it stops with a damaged index or incomplete backup message before you can confirm what is actually wrong.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

## Confirm the failure scope

Open Hyper Backup, select the offsite task, and run the integrity check again while watching the log. A damaged index usually names the `.idx` file or the repository folder; an incomplete backup points to a missing or truncated `.bkpi` segment. Note the exact path and timestamp. If the log only says the check failed, enable detailed logging and rerun once. Interpret a path under the task's `@Repository` folder as index damage, while a missing segment means the transfer was interrupted.

## Check the vault and local cache

On the remote vault, verify free space and that the shared folder is mounted read-write. On the NAS, open Control Panel > Shared Folder and confirm the local Hyper Backup database has no errors. Then run a second check after clearing the task cache: stop the task, rename the `.SynologyWorkingDirectory` folder, and restart the task. If the check now passes, the cache was stale; if it fails at the same path, the remote index is genuinely corrupt.

## Verification test

Create a small test share, back it up to the same vault, and run an integrity check on that new task. A passing test task proves the vault and connection are healthy and isolates the fault to the original repository.

## Recovery note

Before deleting anything, copy the damaged repository folder to another volume. If the index is corrupt, use Hyper Backup's repair option; if that fails, restore the last known-good version to a spare share and re-seed the offsite task. A **synology backup integrity check failed** result after repair means the repository must be rebuilt from a verified local backup. For a controlled diagnosis, [ask for help](/#consult).
