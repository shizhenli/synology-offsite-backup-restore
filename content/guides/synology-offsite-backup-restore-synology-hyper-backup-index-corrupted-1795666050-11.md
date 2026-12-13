---
title: "Synology Hyper Backup Index Corrupted: What to Do When the Integrity Check Fails"
description: "Troubleshoot a Synology Hyper Backup integrity check that reports a damaged index or incomplete backup on an offsite vault. Step-by-step diagnosis and recovery."
seo_title: "Fix Synology Hyper Backup Index Corrupted Integrity Check"
seo_description: "Troubleshoot a Synology Hyper Backup integrity check that reports a damaged index or incomplete backup on an offsite vault. Step-by-step diagnosis and recovery."
keywords:
  - "synology hyper backup index corrupted"
date: 2026-12-13T09:10:05+08:00
publishDate: 2026-12-13T09:10:05+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You're running an integrity check on your offsite Hyper Backup vault and it fails with a damaged index or incomplete backup message, leaving you unsure whether your data is safe.

## First, confirm the exact failure point

Open Hyper Backup, select the backup task, and choose Action > Check backup integrity. Note the exact error text and the timestamp. A damaged index usually appears as "Index file is corrupted" or "Backup integrity check failed." An incomplete backup often shows a missing or truncated .index file in the vault's @img folder. If the check stops at a specific file, record that filename; it tells you whether the problem is isolated or systemic.

## Inspect the vault without modifying it

Connect to the remote vault via File Station or SSH. Navigate to the backup destination and look for the .SynoIndex and @img directories. Compare the index file size against a previous known-good version if available. A zero-byte or unusually small index file confirms corruption. Do not delete anything yet; you need the current state for rollback.

## Run a targeted verification test

Create a new temporary backup task pointing to the same remote vault, but do not enable integrity check. Attempt a small restore of a single file from the latest version. If the restore succeeds, the data blocks are intact and only the index is damaged. If the restore fails, the backup itself is incomplete and you must rely on an earlier version.

## Recovery and rollback

If only the index is corrupted, use Hyper Backup's Action > Re-index backup to rebuild it from the data blocks. If that option is unavailable or fails, restore from the previous backup version. For a confirmed **synology hyper backup index corrupted** state where re-indexing does not resolve the error, preserve the vault as-is and seek guided recovery before deleting any files.

## When to escalate

If the integrity check still fails after re-indexing and a single-file restore also fails, the backup chain is compromised.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

[Ask for help](/#consult) to diagnose the vault safely and avoid overwriting recoverable data.
