---
title: "Synology Restore Single File: When the Restore Completes but Files Are Missing"
description: "Diagnose why a Synology offsite restore completes but expected files are absent. Check version selection, filters, and verify with a single file restore."
seo_title: "Synology Restore Single File Missing: Offsite Restore Troubleshooting"
seo_description: "Diagnose why a Synology offsite restore completes but expected files are absent. Check version selection, filters, and verify with a single file restore."
keywords:
  - "synology restore single file"
date: 2026-12-10T11:05:44+08:00
publishDate: 2026-12-10T11:05:44+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You are restoring from an offsite Hyper Backup vault, the restore reports success, but files you know exist in the backup are missing from the target.

## Confirm the restore version and scope

Open Hyper Backup, select the vault, and click Restore. Before running anything, note the version timestamp shown. A restore only recovers data as it existed at that version. If the missing files were added after that timestamp, they are not in scope. Check the backup schedule and retention settings to see which versions are available. If the needed files predate the selected version, choose an older one.

## Check restore filters and destination

In the restore wizard, review the file filter step. Ensure no include or exclude patterns are limiting the restore. Also confirm the destination folder: restoring to a new shared folder avoids overwriting and makes missing files easier to spot. If you restored to the original location, compare the target folder with the backup contents using File Station.

## Verify with a single file restore

Run a targeted **synology restore single file** test: in Hyper Backup, choose Restore, select the vault and version, then pick one specific missing file rather than the whole folder. If that single file restores correctly, the backup contains it and the issue is scope or filters. If it fails, the backup index may be incomplete; run a backup integrity check on the vault.

## Rollback and recovery note

If the restore overwrote existing data, do not delete anything yet. Restore the previous version to a new folder and compare before replacing. Keep the original backup vault untouched until you confirm the expected files are present.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

If these checks do not explain the gap, [ask for help](/#consult) with the version timestamp and filter settings.
