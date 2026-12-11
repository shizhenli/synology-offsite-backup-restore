---
title: "Synology Remote Backup Encryption: Why the Key or Password Is Rejected and How to Verify the Vault"
description: "Troubleshoot a Synology offsite Hyper Backup vault that opens but rejects the encryption key or password. Step-by-step checks, verification, and recovery."
seo_title: "Synology Remote Backup Encryption: Why the Key or Password Is Rejected and How to Verify the Vault"
seo_description: "Troubleshoot a Synology offsite Hyper Backup vault that opens but rejects the encryption key or password. Step-by-step checks, verification, and recovery."
keywords:
  - "synology remote backup encryption"
date: 2026-12-11T09:10:08+08:00
publishDate: 2026-12-11T09:10:08+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

You are restoring from an offsite Hyper Backup vault, the vault opens, but the encryption key or password is rejected, so the restore cannot proceed.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

## Confirm the credential source

First, verify you are using the exact key or password that was set when the backup task was created. Open Hyper Backup on the source NAS, select the task, and check the encryption settings. The key is case-sensitive and may include spaces or symbols that are easy to mistype. If you exported the key to a file, open that file directly rather than retyping it. A common cause is using the DSM account password instead of the backup encryption key.

## Check the vault and task pairing

Confirm the vault you are opening belongs to the same backup task and destination. If multiple offsite vaults exist, the key from one task will not unlock another. In Hyper Backup, review the task's destination path and compare it with the vault you are restoring. If the task was recreated or the vault was moved, the encryption metadata may no longer match.

## Verification test

Create a small test restore from the same vault using the same key. If the test restore succeeds, the credential is correct and the original failure was a typing or file-selection error. If it fails with the same rejection, stop and do not attempt repeated guesses, which can lock the task.

## Rollback and recovery

If the key is genuinely lost, the encrypted backup cannot be opened. Restore from an unencrypted copy or a secondary backup if one exists. Before changing any task settings, export and store the current key safely. For a controlled diagnosis of **synology remote backup encryption**, [ask for help](/#consult).
