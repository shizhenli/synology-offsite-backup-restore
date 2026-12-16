---
title: "Synology Backup Integrity Check Failed: What to Do When the Index Is Damaged"
description: "When your Synology offsite Hyper Backup vault fails its integrity check with a damaged index or incomplete backup, follow these steps to diagnose and recover without losing your restore point."
seo_title: "Synology Backup Integrity Check Failed: Fix a Damaged Index"
seo_description: "When your Synology offsite Hyper Backup vault fails its integrity check with a damaged index or incomplete backup, follow these steps to diagnose and recover without losing your restore point."
keywords:
  - "synology backup integrity check failed"
date: 2026-12-16T09:10:10+08:00
publishDate: 2026-12-16T09:10:10+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You are running a Hyper Backup integrity check on your offsite vault, and it stops with a damaged index or incomplete backup message, leaving you unsure whether your data is safe.

## Check the Index and Backup Status

Open Hyper Backup, select the backup task, and choose Action > Check backup integrity. Note the exact error: a damaged index usually points to corrupted metadata files, while an incomplete backup means some data blocks were never written. In File Station, browse to the .SynologyWorkingDirectory folder in the vault and confirm the index files exist and are not zero bytes. If the index is missing or truncated, the backup cannot be mounted for restore.

## Run a Targeted Verification Test

Create a new temporary folder on the NAS and attempt a single-file restore from the affected backup version. If the restore fails at the index stage, the damage is confirmed. Next, run a second integrity check on a different version of the same task to see whether the corruption is isolated to one snapshot or spans the whole vault.

## Recover or Roll Back

If only the latest version is damaged, delete that version from the vault and keep the previous good one; Hyper Backup will create a fresh version on the next run. If the index itself is corrupted across versions, use Hyper Backup Explorer on a desktop to open the vault directly and copy out critical files before rebuilding the task. Do not delete the vault until you have verified a successful restore from another copy.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

If these steps do not resolve your **synology backup integrity check failed** state, [Ask for help](/#consult) before taking further destructive action.
