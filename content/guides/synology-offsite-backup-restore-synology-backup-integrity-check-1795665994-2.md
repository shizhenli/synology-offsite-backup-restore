---
title: "When the Offsite Vault Integrity Check Reports a Damaged Index"
description: "Troubleshoot a failed Synology backup integrity check on an offsite Hyper Backup vault: confirm the damage, test a restore, and recover safely."
seo_title: "Synology Backup Integrity Check: Fix a Damaged Index or Incomplete Backup"
seo_description: "Troubleshoot a failed Synology backup integrity check on an offsite Hyper Backup vault: confirm the damage, test a restore, and recover safely."
keywords:
  - "synology backup integrity check"
date: 2026-12-10T09:06:51+08:00
publishDate: 2026-12-10T09:06:51+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You are running a Hyper Backup integrity check against your offsite vault, and it stops with a damaged index or incomplete backup message before you can tell whether the data is actually unusable.

## Confirm What the Check Is Reporting

Open Hyper Backup, select the offsite task, and run the integrity check again from the task menu. Read the log entry, not just the popup. A damaged index means the vault's database cannot map files to versions; an incomplete backup means the last version did not finish. Note the version timestamp in the log. If the failure always names the same version, the problem is isolated to that run, not the whole vault.

## Rule Out the Local Side

Check storage on the NAS holding the vault: Control Panel > Storage Manager. A volume above 90 percent or with bad-sector warnings can corrupt index writes. Confirm the remote share is mounted and writable, then compare the vault folder size against the last successful run in Hyper Backup's log. A sudden drop suggests deleted or truncated index files.

## Verification Test

Use Hyper Backup Explorer to open the vault read-only and browse to the failed version. If files list and open, the data blocks are intact and only the index needs rebuilding. If the version is missing entirely, treat that run as incomplete.

## Recovery and Rollback

Do not delete the vault. First try restoring a single small file from the previous good version to a temporary share. If that succeeds, recreate the task pointing at a new vault folder and seed it from the local copy, keeping the old vault untouched until the new check passes. A failed **synology backup integrity check** is a warning, not proof of data loss.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

If the index cannot be rebuilt, [ask for help](/#consult) before removing any vault data.
