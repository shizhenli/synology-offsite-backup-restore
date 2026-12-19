---
title: "Synology Backup Integrity Check Failed: Isolating a Damaged Index on an Offsite Vault"
description: "Step-by-step diagnosis when a Synology Hyper Backup integrity check fails with a damaged index or incomplete backup on an offsite vault, including verification and recovery."
seo_title: "Synology Backup Integrity Check Failed: Damaged Index Diagnosis"
seo_description: "Step-by-step diagnosis when a Synology Hyper Backup integrity check fails with a damaged index or incomplete backup on an offsite vault, including verification and recovery."
keywords:
  - "synology backup integrity check failed"
date: 2026-12-19T11:09:29+08:00
publishDate: 2026-12-19T11:09:29+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You are running a Hyper Backup integrity check against an offsite vault, and it stops with a damaged index or incomplete backup message before you can confirm whether the data itself is intact.

## Confirm what the check actually reported

Open Hyper Backup, select the backup task, and choose Action > Check backup integrity. Read the result line by line. A damaged index message means the task database or index files are inconsistent; an incomplete backup message means the last version did not finish writing. Note the exact version timestamp shown. If the check aborts immediately, the index is the first suspect; if it runs for a while then fails, suspect an incomplete version.

## Inspect the vault and local task state

On the destination NAS, open the shared folder that holds the vault and confirm the .hbk folder and its index files are present and not zero bytes. On the source NAS, open Control Panel > Task Scheduler and check the last run result for the backup task. Then open Hyper Backup > Log and look for interrupted uploads, network drops, or space warnings around the failing version timestamp. A single truncated upload commonly produces both symptoms.

## Run a verification test

Create a small test restore from the version immediately before the failing timestamp to a temporary shared folder. If that restore completes and files open, the earlier versions are usable and only the latest index is damaged. If the test restore also fails, treat the whole task as suspect and do not delete older versions.

## Recovery note

If the latest version is incomplete, delete only that version from the version list, then rerun the integrity check. Keep the previous good version until a fresh backup completes. If the index remains damaged after that, the task must be recreated; retain the vault until the new task verifies. This is the controlled path when a **synology backup integrity check failed** and you need to preserve recoverable data.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

If the check still fails after these steps, [Ask for help](/#consult) before removing any vault data.
