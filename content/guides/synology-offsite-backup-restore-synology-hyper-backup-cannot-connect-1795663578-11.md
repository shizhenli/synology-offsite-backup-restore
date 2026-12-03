---
title: "Synology Hyper Backup Cannot Connect: Diagnose the Remote Vault Failure"
description: "Troubleshoot a Synology Hyper Backup task that fails to connect to an offsite vault. Check network, credentials, and service status with clear steps and a verification test."
seo_title: "Synology Hyper Backup Cannot Connect: Diagnose the Remote Vault Failure"
seo_description: "Troubleshoot a Synology Hyper Backup task that fails to connect to an offsite vault. Check network, credentials, and service status with clear steps and a verification test."
keywords:
  - "synology hyper backup cannot connect"
date: 2026-12-03T11:09:35+08:00
publishDate: 2026-12-03T11:09:35+08:00
draft: false
categories:
  - "Backup & Restore"
category_slug: "backup-restore"
---

Your offsite Hyper Backup task stops at the connection step, and you need to confirm why the remote vault is unreachable before changing anything. The goal is to restore the expected outcome: the hyper backup task fails to connect, so you can fix the actual cause rather than guess.

## Check Network Reachability

From the NAS, open Control Panel > Terminal & SNMP and enable SSH, or use a local shell. Run `ping <vault-host>` and `telnet <vault-host> <port>`. A successful ping confirms DNS and routing; a failed telnet means the port is blocked or the service is down. If ping fails, check the NAS default gateway and DNS settings under Control Panel > Network > General.

## Verify Vault Service and Credentials

On the remote Synology, open Hyper Backup Vault and confirm the service is running and the shared folder exists. In the backup task settings, re-enter the destination username and password; a rejected login often appears as a generic connection error. Check that the remote firewall allows the vault port and that the account has read/write permission on the target share.

## Confirm Task Settings

Open the backup task and review the destination address, port, and encryption key. A changed IP or expired certificate on the remote side will block the handshake. If you recently updated DSM, confirm the vault package is compatible.

## Verification Test

Create a small test backup task to the same vault using the same credentials. If the test connects, the original task settings are corrupt; recreate the task. If the test also fails, the issue is network or vault-side.

## Rollback Note

Before recreating the task, export its settings. If a new task fails, restore the previous configuration to avoid losing the backup schedule. For guided diagnosis, [ask for help](/#consult).

![A Synology backup task and a restored sample folder](/images/service-detail-960.webp "Synology backup restore verification")

If the **synology hyper backup cannot connect** error persists after these checks, capture the exact error code and timestamp, then review the vault logs.
