---
title: "Synology Backup Task Stopped: Resolve the Full Offsite Destination"
description: "Troubleshoot a Synology offsite Hyper Backup task that stops because the destination is full. Check space, retention, and quotas, then verify with a small test backup."
seo_title: "Fix Synology Backup Task Stopped by Full Offsite Destination"
seo_description: "Troubleshoot a Synology offsite Hyper Backup task that stops because the destination is full. Check space, retention, and quotas, then verify with a small test backup."
keywords:
  - "synology backup task stopped"
date: 2026-11-30T11:09:18+08:00
publishDate: 2026-11-30T11:09:18+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

## Troubleshooting

Your offsite Hyper Backup task halts at the destination full step, and you need to confirm the real cause before changing retention or storage. Start by opening Hyper Backup, selecting the task, and reading the log entry that reports the destination is full. Note the exact timestamp and the reported free space; if the log shows zero bytes or a quota error, the vault has no writable capacity for this task. Next, connect to the remote vault and check its volume usage. If usage is above 95 percent, the destination is genuinely full. If usage is lower, inspect per-user or shared-folder quotas for the account Hyper Backup uses; a quota limit can stop writes even when the volume has space. Also review the task's retention settings. If version retention keeps many historical versions, the vault may fill faster than expected. A **synology backup task stopped** at this stage is usually a capacity or quota condition, not a network failure. To verify, create a small test backup from a different folder to the same vault. If it also fails with a full-destination message, capacity is confirmed. If it succeeds, the original task's data size or retention is the trigger. Before deleting anything, export the task configuration and record current retention rules so you can roll back. Then free space by removing old versions or expanding the vault, and rerun the task. If the cause remains unclear,

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

[Ask for help](/#consult).

Repeat the same check after a restart and confirm the result twice.
