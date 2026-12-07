---
title: "Synology Hyper Backup Index Corrupted: Diagnose a Failed Integrity Check"
description: "Troubleshoot a Synology Hyper Backup integrity check that reports a damaged index or incomplete backup. Step-by-step diagnosis for offsite vaults."
seo_title: "Synology Hyper Backup Index Corrupted: Diagnose a Failed Integrity Check"
seo_description: "Troubleshoot a Synology Hyper Backup integrity check that reports a damaged index or incomplete backup. Step-by-step diagnosis for offsite vaults."
keywords:
  - "synology hyper backup index corrupted"
date: 2026-12-07T09:10:04+08:00
publishDate: 2026-12-07T09:10:04+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

Your offsite Hyper Backup vault passes its scheduled run, but the integrity check now reports a damaged index or incomplete backup, and you need a controlled diagnosis before touching the restore.

## Confirm the exact failure and scope

Open Hyper Backup, select the task, and run Action > Integrity check again. Read the result line carefully: a damaged index points to the .idx files in the vault, while incomplete backup means the last version set is missing chunks. Note the version timestamp and whether the error names a specific shared folder. Then check Control Panel > Log Center for Hyper Backup entries around that timestamp; a disk I/O error or a dropped connection during the last run narrows the cause. If only one version is flagged, the earlier versions may still be intact.

## Inspect the vault without modifying it

Connect to the remote vault through File Station or the remote NAS and confirm the task folder exists with its .bkpi index and data directories. Do not delete or rename anything yet. Compare the free space on the destination; a full volume produces incomplete backup errors. If you see a **synology hyper backup index corrupted** message in the log, treat the index as suspect but keep the data folders untouched until you verify.

## Verification test

Create a new temporary restore task pointing at the same vault and choose an older version, then restore a single small file to a test share. If that restore succeeds, the data is readable and only the latest index is damaged. If it fails, stop and preserve the vault.

## Rollback and recovery note

Before any repair, export the task configuration and record the encryption key. If the test restore fails, do not run a new backup over the vault, as it may overwrite recoverable versions.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

[Ask for help](/#consult) before deleting index files so the correct version can be recovered.
