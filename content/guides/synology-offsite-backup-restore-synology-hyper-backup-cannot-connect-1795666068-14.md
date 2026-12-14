---
title: "Hyper Backup Cannot Connect: Isolate the Remote Vault Reachability Failure"
description: "Fix a Synology Hyper Backup task that fails to connect to an offsite vault. Check DNS, ports, credentials, and run a controlled reachability test before changing the task."
seo_title: "Synology Hyper Backup Cannot Connect: Diagnose Remote Vault Reachability"
seo_description: "Fix a Synology Hyper Backup task that fails to connect to an offsite vault. Check DNS, ports, credentials, and run a controlled reachability test before changing the task."
keywords:
  - "synology hyper backup cannot connect"
date: 2026-12-14T09:10:10+08:00
publishDate: 2026-12-14T09:10:10+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

Your offsite Hyper Backup task stops at the connection step, and you need to prove whether the NAS can reach the remote vault before you change anything else.

## Confirm the failure point

Open Hyper Backup, select the task, and click Run. Watch the status column. If it fails within seconds with a connection or network error, the NAS is not reaching the vault at all. If it fails after a delay with an authentication or version message, skip to the credential check below. Record the exact error text; it tells you which layer failed.

## Check name resolution and ports

From the NAS, open Control Panel > Terminal & SNMP and enable SSH if needed, then connect and run `ping <vault-hostname>`. A reply confirms basic reachability; a timeout means DNS or routing is broken. Next run `nc -zv <vault-host> 6281` for a Synology remote vault, or the port your provider documents. A successful connection reports open; refused or timed out means a firewall, NAT, or ISP block. Confirm the destination address in the task matches the vault exactly, including any subfolder.

## Verify credentials and vault state

Re-enter the vault username and password in the task settings, then save. On the remote side, confirm the vault is running and the shared folder still exists. If the remote device was rebooted or its IP changed, update the destination address.

## Run the verification test

Create a small test task pointing to the same vault with a single tiny folder. If it connects, the original task's settings are the problem; if it also fails, the network path is. This separates task configuration from infrastructure.

## Rollback note

Before editing the original task, export its settings. If a change makes things worse, restore the exported configuration and re-run the test task to confirm the vault is still reachable.

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

If these checks do not isolate the cause, [ask for help](/#consult) with the exact error text and test results. A **synology hyper backup cannot connect** failure is usually resolved once you know whether DNS, port, or credentials failed.
