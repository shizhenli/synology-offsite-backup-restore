---
title: "Synology Backup Integrity Check: When the Index Is Damaged and the Backup Is Incomplete"
description: "Troubleshoot a Synology offsite Hyper Backup vault when the integrity check reports a damaged index or incomplete backup. Follow controlled checks, verify the result, and recover safely."
seo_title: "Synology Backup Integrity Check Fails: Fix a Damaged Index or Incomplete Backup"
seo_description: "Troubleshoot a Synology offsite Hyper Backup vault when the integrity check reports a damaged index or incomplete backup. Follow controlled checks, verify the result, and recover safely."
keywords:
  - "synology backup integrity check"
date: 2026-12-14T11:09:34+08:00
publishDate: 2026-12-14T11:09:34+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You run a Synology offsite Hyper Backup vault, and the integrity check stops with a damaged index or incomplete backup message before you can diagnose it. Here is a controlled way to isolate the cause.

## First Checks and What They Mean

Open Hyper Backup, select the offsite task, and note the exact error text. Then confirm the vault is reachable: in File Station, browse the remote folder and open a small file. If the folder opens but the check still fails, the connection is fine and the problem is in the backup data or index.

Next, compare the task's last successful backup time with the check failure time. A failure that appears only after an interrupted run points to an incomplete backup, not a damaged index. If the failure appears on every run, even after a clean completion, treat it as index damage.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

Run a manual **synology backup integrity check** from the task's Action menu and watch whether it fails at the same percentage each time. A repeatable stop point suggests a specific damaged segment; a random stop point suggests the remote volume or connection.

## Verification Test

Create a new temporary Hyper Backup task to a different folder on the same offsite destination and run a small backup with integrity check enabled. If that check passes, the original vault's index is the likely fault. If it also fails, the destination volume or network path needs attention.

## Recovery Note

Do not delete the existing vault. First, restore one known file from an earlier version to confirm usable data exists. If the temporary task passes, recreate the task to a new folder and keep the old vault until the new one completes a verified check. If you need help interpreting the result, [Ask for help](/#consult).
