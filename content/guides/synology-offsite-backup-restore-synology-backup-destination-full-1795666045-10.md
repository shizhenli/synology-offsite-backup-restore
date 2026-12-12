---
title: "Synology Backup Destination Full: Diagnose and Clear the Offsite Vault"
description: "Troubleshoot a Synology offsite Hyper Backup task that stops because the destination is full. Check quotas, retention, and free space, then verify with a controlled test."
seo_title: "Synology Backup Destination Full: Diagnose and Clear the Offsite Vault"
seo_description: "Troubleshoot a Synology offsite Hyper Backup task that stops because the destination is full. Check quotas, retention, and free space, then verify with a controlled test."
keywords:
  - "synology backup destination full"
date: 2026-12-12T11:13:37+08:00
publishDate: 2026-12-12T11:13:37+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

## Troubleshooting

Your offsite Hyper Backup task stops at the "backup destination is full" step, and you want to clear that condition before changing retention or adding space. Start by confirming the destination really is out of room. On the remote NAS, open Control Panel > Shared Folder and check the vault share's quota and the volume's free space. If the share shows 0 bytes free or the volume is above 95 percent, the task is correctly refusing to write. Next, in Hyper Backup on the source NAS, open the task's Version List. If the list is much larger than your retention policy allows, old versions are not being pruned. Check the task's rotation settings and confirm they match your intended schedule. Then look for orphaned temporary files: connect to the remote vault over SSH or File Station and inspect for .tmp or partial backup directories left by an interrupted run. Remove only files clearly marked as incomplete, never a completed version. A useful verification test is to create a small test share on the source, add it to a temporary backup task pointed at the same vault, and run it once. If that task also reports the destination full, the space issue is confirmed at the vault level. If it succeeds, the original task's version chain is the likely cause. Before deleting any versions, export the task configuration and record the encryption key. If space is still insufficient after pruning, expand the volume or move the vault to a larger one, then re-run the original task. For a guided review of your vault layout, [ask for help](/#consult). Resolving a **synology backup destination full** condition starts with proving where the space went, then pruning safely and re-testing the task.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")
