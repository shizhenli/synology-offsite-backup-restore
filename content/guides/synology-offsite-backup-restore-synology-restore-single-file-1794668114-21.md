---
title: "Synology Restore Single File Missing After Offsite Restore: Check the Version and Scope"
description: "Troubleshoot a Synology offsite restore that completes but omits files. Check version scope, filters, and target paths, then verify with a single-file restore test."
seo_title: "Synology Restore Single File Missing After Offsite Restore: Check the Version and Scope"
seo_description: "Troubleshoot a Synology offsite restore that completes but omits files. Check version scope, filters, and target paths, then verify with a single-file restore test."
keywords:
  - "synology restore single file"
date: 2026-11-29T09:07:39+08:00
publishDate: 2026-11-29T09:07:39+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You restored from your offsite Hyper Backup vault, the task finished successfully, but expected files are missing from the target.

## Confirm the version and scope you restored

Open Hyper Backup, select the offsite vault, and click Restore. In the version list, note the exact timestamp and whether it is marked as a full or incremental version. Restore the same version again but choose a different target folder, such as a temporary shared folder, rather than overwriting the original. If the files appear there, the backup contains them and the earlier restore was scoped incorrectly. If they do not appear, continue below.

## Check filters and folder selection

In the restore wizard, expand the folder tree and confirm the parent folder containing the missing files is checked. A common cause is restoring only a subfolder while the files sit in a sibling path. Also review any file filter or extension exclusion applied to the backup task; excluded patterns are not stored in the vault and cannot be restored. Compare the restored folder count against the backup task's source selection.

## Verify with a single-file restore

Use the file-level browse view to locate one missing file inside the vault. Perform a **synology restore single file** to a test folder. If that file restores, the vault is intact and the issue is selection scope. If it is absent from the browse view, the backup itself never captured it, so check the task log for skipped files.

## Recovery note

Do not delete the original target until the test restore succeeds. Keep the temporary folder as a rollback copy, then re-run the full restore with the corrected scope. If the file is absent from the vault browse view, treat the backup as incomplete and preserve existing versions before changing the task. For a guided review, [ask for help](/#consult).

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")
