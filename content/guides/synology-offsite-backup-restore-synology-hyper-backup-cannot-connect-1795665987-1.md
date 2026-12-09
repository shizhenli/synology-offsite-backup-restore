---
title: "Hyper Backup Cannot Connect: Diagnose the Offsite Vault Reachability"
description: "Troubleshoot a Synology Hyper Backup task that fails to connect to an offsite vault. Check network reachability, authentication, and service status, then verify with a test."
seo_title: "Hyper Backup Cannot Connect: Diagnose Offsite Vault Reachability"
seo_description: "Troubleshoot a Synology Hyper Backup task that fails to connect to an offsite vault. Check network reachability, authentication, and service status, then verify with a test."
keywords:
  - "synology hyper backup cannot connect"
date: 2026-12-09T11:09:31+08:00
publishDate: 2026-12-09T11:09:31+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

## Check network reachability first

Your offsite Hyper Backup task stops at the connection step, so treat this as a reachability problem before touching backup settings. On the NAS, open Control Panel > Network > Network Interface and confirm the default gateway is present and the interface shows connected. Then use Package Center > Hyper Backup > Connection Test to the remote destination. If the test times out, the NAS cannot reach the remote host; if it returns an authentication error, the path is open but credentials are rejected. When the test reports a DNS failure, set a public DNS server under Network > General and retry. This is the most common reason a **synology hyper backup cannot connect** to an offsite vault.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

## Verify the remote vault service

On the destination NAS or server, confirm Hyper Backup Vault is installed and running, and that the shared folder used as the vault still exists with the same name. Check Control Panel > Security > Firewall on both ends: the backup port (usually 6281) must be allowed. If the remote side uses a reverse proxy or DDNS, confirm the hostname resolves to the current public IP from the source NAS using ping or nslookup. A stale DDNS record is a frequent cause of connection timeouts after an ISP address change.

## Run a verification test

Create a small test task pointing to the same vault with a new folder name. If it connects, the original task's stored destination or credentials are stale; edit the task and re-enter the password. If the test also fails, the issue is network or service-level, not task-specific.

## Rollback and recovery note

Before editing the original task, export its configuration. If a re-entered password or changed destination breaks the task, delete the test task and restore the exported settings to return to the prior state. For hands-on diagnosis of a persistent offsite connection failure, [ask for help](/#consult).
