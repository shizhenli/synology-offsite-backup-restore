---
title: "Synology Hyper Backup Index Corrupted: Fix a Failing Integrity Check"
description: "Troubleshoot a Synology Hyper Backup integrity check that reports a damaged index or incomplete backup. Step-by-step checks, verification, and recovery."
seo_title: "Synology Hyper Backup Index Corrupted: Fix Integrity Check"
seo_description: "Troubleshoot a Synology Hyper Backup integrity check that reports a damaged index or incomplete backup. Step-by-step checks, verification, and recovery."
keywords:
  - "synology hyper backup index corrupted"
date: 2026-12-17T11:09:30+08:00
publishDate: 2026-12-17T11:09:30+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

Your offsite Hyper Backup vault passes routine runs, but the integrity check now stops with a damaged index or incomplete backup message. This points to a **synology hyper backup index corrupted** condition, where the vault's metadata no longer matches the stored data. Before deleting anything, confirm the scope.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

## Check the Vault and Index Files

Open Hyper Backup, select the offsite task, and run Action > Check backup integrity again. Note the exact error and the reported timestamp. Then connect to the remote vault (rsync, C2, or S3) and inspect the task folder. A healthy vault contains the .SynoWorking directory with index and database files. Look for zero-byte files, recent modification times that do not match the last backup, or missing .idx files. If the index files are absent or truncated, the vault cannot be validated.

## Interpret the Result

If the check fails immediately with an index error, the metadata is damaged. If it fails later with an incomplete backup warning, data blocks are missing. Either way, do not run a new backup over the vault until you preserve a copy of the existing folder.

## Verification Test

Create a new temporary backup task to a different remote folder using the same source. Run its integrity check. If it passes, the source and connection are healthy, and the fault is isolated to the original vault. If it also fails, investigate the remote storage or network first.

## Rollback and Recovery

If the original vault is damaged, restore the most recent known-good version from a secondary copy or snapshot before retrying. Keep the damaged folder until a successful restore is confirmed. For guided diagnosis, [Ask for help](/#consult).
