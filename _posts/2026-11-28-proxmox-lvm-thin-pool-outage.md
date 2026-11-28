---
layout: post
title: "When My Proxmox Thin Pool Filled Up"
subtitle: "Diagnosing paused Proxmox guests and monitoring shared storage capacity"
date: 2026-11-28 00:20:00 +0100
tags: [storage, reliability, alerting]
description: "How LVM thin pool exhaustion paused Proxmox guests, how to restore writes before resuming them, and which storage metrics to alert on."
---

## Given

Atlas is my home server and runs Proxmox. One LVM thin pool backed virtual disks for four VMs: a development environment, a staging shop, a background poller, and a local model server.

## Asked

Identify why the development, shop, and poller VMs stopped responding while Proxmox listed them as `running`. Restore their services without interrupting workloads that are still healthy, and add alerts for shared storage pressure.

## Context

LVM thin provisioning gives each guest a virtual disk at its configured size. The host allocates blocks from a shared pool as writes need them. Atlas had **444 GiB of virtual disks on 238 GiB of backing storage**. The pool could fill even if each filesystem was below its own limit: `df` showed 64 GB free in one affected guest, but it couldn't measure whether the host had blocks available for the next write.

## Solving

The kernel log recorded the thin pool running out of data space and switching to I/O error mode. QEMU paused the guests that encountered write errors. Proxmox's `qm list` showed their QEMU processes were still alive; QMP, QEMU's management interface, showed the guest state. For the same VM:

```text
qm list        → STATUS: running
QMP state      → qmpstatus: io-error
```

The model server kept responding with its disk on the same pool. The failure affected guests when they hit a write the pool couldn't accept. The usage history showed that writing the model disk raised pool usage from 51% to 87%; further growth from Rust build output consumed the remaining headroom. Prometheus collected pool usage, but the stack collecting it had no alert configured to reach me.

## Solution

The Ansible playbook checked capacity on another pool and moved the 100 GiB model disk there while the model server continued serving requests. The original pool dropped to 63.7% usage. The playbook verified that the pool was writable before resuming the paused guests.

All three guests shut down cleanly after resuming. Their previous-boot journals ended in `systemd-shutdown`, consistent with the pending power-down requests: the Proxmox API had timed out waiting for the reboots without canceling those requests. The extended playbook started the stopped guests configured to start at boot and checked their state again through QMP. The services responded, and a repeat run made no changes.

Grafana now routes three rules to Telegram:

- **Pool capacity:** alert when either data or metadata usage exceeds 85%.
- **Collector freshness:** alert when the last pool snapshot is more than 300 seconds old. Prometheus can still scrape an export that has stopped updating.
- **Guest capacity:** alert when the development VM's root filesystem exceeds 90%.

Threshold breaches have a five-minute pending period. Both pool rules also alert if their queries return no data, which may miss a single absent series when others remain. Grafana showed all three rules healthy and in their normal state, and its Telegram receiver test reported success. Those checks did not establish delivery for every live failure condition.

## Conclusion

Removing old build output brought pool usage down to 50.6%. The pool still backs **344 GiB of virtual disks on 238 GiB of capacity**. Monitor shared pool usage for capacity risk, and check QMP and pool writability before rebooting an unresponsive guest. The alerts provide time to act; the pool remains overcommitted.
