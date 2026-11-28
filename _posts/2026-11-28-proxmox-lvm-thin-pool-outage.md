---
layout: post
title: "When My Proxmox Thin Pool Filled Up"
subtitle: "Three VMs still showed as running. One guest had 64 GB free; the thin pool underneath it had none."
date: 2026-11-28 00:20:00 +0100
tags: [storage, reliability, alerting]
description: "A full LVM thin pool froze three of my Proxmox VMs for about seven hours. Here is what the guest metrics missed and how recovery played out."
---

Atlas is my home server. It runs Proxmox, which lets me run several virtual machines on one host. One VM runs my coding tools and builds, another hosts a staging shop, and a third runs a background poller. A fourth serves [local language models for my coding agents](/posts/atlas-agentic-ops/). Each VM sees its own virtual disks, but Proxmox can store those disks in the same pool. All four had a disk on the pool that filled.

## The problem

On November 24, the development VM stopped responding, the shop returned a 502, and the poller stopped polling. Proxmox still listed all three as `running`. How could the host report that the VMs were running while the services inside them had stalled? And how could I get the services back without making things worse?

With LVM thin provisioning, a virtual disk presents its full logical size to the guest, but the host allocates backing blocks as writes need them. On this pool I had provisioned **444 GiB of virtual disks on 238 GiB of backing storage**. That worked as long as the guests collectively used less than the pool could supply. One guest's `df` showed 64 GB free inside its own filesystem. That was a valid reading; it couldn't tell me whether Proxmox had room to back the next write.

## Working through it

At 10:26 CET I requested reboots for the three stuck VMs. All three Proxmox API calls timed out. I took that to mean the reboots wouldn't happen.

The kernel log put the storage failure at about 04:40 CET: the pool had run out of data space and switched to returning I/O errors. QEMU paused the three guests when they hit write errors. Comparing the Proxmox VM list with QMP, QEMU's management interface, showed where `running` had misled me. Here are the two status views for the same affected guest, with identifiers omitted:

```text
qm list        → STATUS: running
QMP state      → qmpstatus: io-error
```

`qm list` was reporting that the QEMU process was alive. `qmpstatus` explained why the guest inside it wasn't making progress. The model-serving VM kept answering during the incident despite having a disk on the same pool. The failures showed up when a workload hit a write the pool couldn't accept.

The usage history showed that writing the model disk five days earlier had taken the pool from 51% to 87%. An overnight coding session then generated more Rust build output in `target/`. The build was spending the last of a budget it couldn't see. Prometheus had recorded the pool sitting above 85% for most of those five days, but the stack collecting that metric had no alert that would reach me. It was a perfectly good graph.

## The solution

First I needed room for writes. I used Ansible to check that another pool had room and move the 100 GiB model disk there while its VM was still running. Model serving stayed up, and the exhausted pool dropped to 63.7% used and returned to write mode at 12:03 CET. The playbook checked that the pool was writable before resuming the guests.

Within 2–14 seconds of resuming, all three guests shut down cleanly. Their previous-boot journals ended in `systemd-shutdown`: the power-down requests from 10:26 had finally run. I extended the playbook to handle that state, starting the stopped guests configured to start on boot, then waiting and checking QMP again. By 12:07 the services answered, about seven and a half hours after the pool filled. A repeat playbook run made no changes.

The API timeout had ended the wait without canceling the queued power-down. Recovery meant getting storage writable, resuming the guests, and checking again after those guests had time to act on the earlier requests.

I provisioned three Grafana rules with a Telegram route. The storage capacity rule checks each pool's data and metadata usage and uses the higher value: either crossing 85% is enough. The freshness rule checks the collector's own timestamp and trips when the last snapshot is more than 300 seconds old. A collector can stop updating while Prometheus continues to scrape its last export; a steady line on the graph can be stale rather than stable.

Both storage rules also treat a query with no data as alerting. That catches a different failure from stale values, though it doesn't guarantee detection of every missing individual series while others are still present. The third rule watches the development VM's root filesystem at 90%, with no data treated as OK. The rules evaluate every minute and use a five-minute pending period for threshold breaches. After deployment, Grafana showed all three rules healthy and in their normal state, and its Telegram receiver test reported success. That verified the receiver from Grafana's side; I didn't reproduce each failure to test whether it would page me.

## Conclusion

I also cleared old build output, bringing the original pool down to 50.6%. It still backs **344 GiB of virtual disks on 238 GiB of capacity**. The extra headroom buys time, and the alerts give me a chance to use it. If a VM stops responding while Proxmox says it's running, I'll check QEMU's guest state and the shared pool before asking for a reboot. Guest free space is useful for deciding what to clean up inside a VM; the pool is where I need warning before several VMs stall together.
