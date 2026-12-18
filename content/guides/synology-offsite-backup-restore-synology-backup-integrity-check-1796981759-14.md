---
title: "Synology Backup Integrity Check Fails: Isolate a Damaged Index on the Offsite Vault"
description: "A failed integrity check on your offsite Hyper Backup vault usually points to a damaged index or an incomplete backup. Learn how to isolate the cause and verify recovery."
seo_title: "Fixing a Failed Integrity Check on an Offsite Hyper Backup Vault"
seo_description: "A failed integrity check on your offsite Hyper Backup vault usually points to a damaged index or an incomplete backup. Learn how to isolate the cause and verify recovery."
keywords:
  - "synology backup integrity check"
date: 2026-12-18T11:09:31+08:00
publishDate: 2026-12-18T11:09:31+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

## Understand what the failure is telling you

You run a **synology backup integrity check** on your offsite Hyper Backup vault, and it stops with a damaged index or incomplete backup message before you can complete a controlled diagnosis. Treat that message as a pointer, not a verdict: it means the vault's metadata and data blocks disagree, or the last backup task did not finish cleanly.

## Check the vault and the last task

First, open Hyper Backup on the source NAS and review the most recent task log for that vault. Look for an interrupted run, a disconnected remote, or a warning that the backup was incomplete. An incomplete backup often leaves the index ahead of the data, which triggers the integrity failure. Next, confirm the remote vault is reachable and has free space; a full or read-only destination can truncate the final index write.

## Run a verification test

Create a small test share with a few known files, back it up to the same vault, then run the integrity check again. If the test passes, the fault is confined to the older backup set rather than the vault connection. If it fails again, the vault itself is suspect and should be recreated before trusting any restore.

## Recover safely

Do not delete the existing vault until you have restored your critical files from the last known good version to a separate volume. Keep that restored copy until a fresh backup and integrity check both pass. If the index is damaged but data blocks are intact, a new backup task to a clean vault is usually faster than repairing metadata in place.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

If these steps do not isolate the fault, [Ask for help](/#consult) before removing the vault.
