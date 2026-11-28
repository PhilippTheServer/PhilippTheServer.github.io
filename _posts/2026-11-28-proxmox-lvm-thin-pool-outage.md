---
layout: post
title: "When My Proxmox Thin Pool Filled Up"
subtitle: "Diagnosing paused Proxmox guests and monitoring shared storage capacity"
date: 2026-11-28 00:20:00 +0100
tags: [storage, reliability, alerting]
description: "How LVM thin pool exhaustion paused Proxmox guests, how to restore writes before resuming them, and which storage metrics to alert on."
---

## Shared storage on Atlas {#given}

Atlas is my home server. It runs Proxmox and hosts a development environment, a staging shop, a background poller, and a local model server in separate VMs. Each guest has its own filesystem, but all four had a virtual disk backed by the same LVM thin pool. That arrangement lets the host allocate space to whichever disk needs it. It also means that writes from one VM can reduce the space available to the others.

## What recovery needed to accomplish {#asked}

The development environment, shop, and poller stopped responding even though Proxmox listed all three VMs as `running`. I wanted to know what that status measured and why it disagreed with what the services were doing. Recovery meant getting those services back without taking the healthy model server offline. I also wanted a warning when the shared pool was approaching its limit.

## Guest free space and thin pool capacity {#context}

With LVM thin provisioning, a guest sees its virtual disk at the configured size, while the host allocates blocks from the pool as writes need them. Atlas had **444 GiB of virtual disks on 238 GiB of backing storage**. That works while the guests collectively use less backing space than the pool can supply. When the pool fills, a guest can still have room in its filesystem for data that the host can no longer store.

In one affected guest, `df` showed 64 GB free. That was correct for the filesystem inside that VM: it still had space to allocate on its virtual disk. Whether the host could supply backing blocks for those allocations was a separate question. For that, I needed the pool's usage on the host.

## Solving

The kernel log recorded the thin pool running out of data space and switching to I/O error mode. QEMU paused the guests that encountered write errors. Proxmox's `qm list` showed their QEMU processes were still alive; QMP, QEMU's management interface, showed the guest state. For the same VM:

```text
qm list        → STATUS: running
QMP state      → qmpstatus: io-error
```

The model server kept responding with its disk on the same pool. The failure affected guests when they hit a write the pool couldn't accept. The usage history showed that writing the model disk raised pool usage from 51% to 87%; further growth from Rust build output consumed the remaining headroom. Prometheus collected pool usage, but the stack collecting it had no alert configured to reach me.

## Solution

The model disk was a candidate for relocation because its VM was still responsive and another pool had room for the 100 GiB disk. The Ansible playbook checked the destination's capacity, then used Proxmox's live disk move. The VM could keep serving requests while Proxmox copied the disk and switched it to the new pool. Usage on the original pool dropped to 63.7%, and the playbook verified that it was writable before resuming the paused guests.

All three guests shut down cleanly after resuming, and their previous-boot journals ended in `systemd-shutdown`. The Proxmox API timeout had ended the wait for each reboot without canceling its pending power-down request. A paused guest couldn't act on that request until it resumed, so seeing it resume was only an intermediate check. The extended playbook started the stopped guests configured to start at boot and checked their state again through QMP. The services responded, and a repeat run made no changes.

Grafana now routes three rules to Telegram:

- **Pool capacity:** alert when either data or metadata usage exceeds 85%.
- **Collector freshness:** alert when the last pool snapshot is more than 300 seconds old. Prometheus can still scrape an export that has stopped updating.
- **Guest capacity:** alert when the development VM's root filesystem exceeds 90%.

Threshold breaches have a five-minute pending period. The two pool rules also alert when a query returns no data. That covers an empty query result, but a single missing series can go unnoticed if the query still returns other series. Grafana showed all three rules healthy and in their normal state, and its Telegram receiver test reported success. Those checks confirmed that Grafana could evaluate the rules and that the configured receiver passed its test. They didn't establish that every live failure would trigger an alert and deliver a message.

## Conclusion

Removing old build output brought pool usage down to 50.6%, but the pool still backs **344 GiB of virtual disks on 238 GiB of capacity**. Guest filesystem usage is useful for tracking growth inside a VM; the shared pool needs its own alerts because it can fill while those filesystems still have room. If a guest stops responding while Proxmox lists it as running, I check QMP and pool writability before requesting a reboot.
