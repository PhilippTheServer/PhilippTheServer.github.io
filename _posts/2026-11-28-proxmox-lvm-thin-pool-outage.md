---
layout: post
title: "When My Proxmox Thin Pool Filled Up"
subtitle: "Three VMs still showed as running. One guest had 64 GB free; the thin pool underneath it had none."
date: 2026-11-28 00:20:00 +0100
tags: [storage, reliability, alerting]
description: "A full LVM thin pool froze three of my Proxmox VMs for about seven hours. Here is what the guest metrics missed and how recovery played out."
---

On November 24, three VMs on my Proxmox host stopped doing useful work. My development VM was unreachable, a shop returned a 502, and a background poller stopped polling. Proxmox's `qm list` still called all three `running`. One guest had 64 GB free according to `df`. The LVM thin pool underneath it had no space left.

All three observations were correct. I had been relying on the first two to tell me about the third.

## The problem

A thin-provisioned virtual disk presents its full logical size to the guest, but the host allocates backing blocks as they are needed. On this pool I had provisioned **444 GiB of virtual disks on 238 GiB of backing storage**. That worked as long as the guests collectively used less than the pool could supply. Each guest's `df` could tell me how much room it had inside its own filesystem. None of them could tell me whether the host could back the next write.

Five days before the outage, writing a model disk took the pool from 51% to 87%. An overnight coding session then generated more Rust build output in `target/`. The build had plenty of room from the guest's point of view. From the host's, it was spending the last of a budget it couldn't see.

At about 04:40 CET, the kernel switched the pool to out-of-data-space error mode. QEMU paused the three guests that hit write errors and reported `io-error` through QMP. `qm list` still showed the VMs as running because their QEMU processes were alive. Here is a sanitized summary of the two status views for an affected guest, with identifiers omitted:

```text
qm list        → STATUS: running
QMP state      → qmpstatus: io-error
```

The model-serving VM kept answering during the incident, despite having a disk on the same pool. A full pool doesn't flip every guest's power switch at once; the failures show up when workloads hit the unavailable writes.

Prometheus already had a time series for pool usage. The monitoring stack that collected it had no alert rule that would reach me. The pool had spent most of five days above 85%, so this was a warning I could have acted on. It was also a perfectly good graph.

## Working through it

At 10:26 I requested reboots for the three stuck VMs. The Proxmox API calls timed out. I read that as the reboots having failed. The timeout meant Proxmox had stopped waiting; it didn't mean the guests would never receive the power-down requests.

The first thing I needed was room for writes. I used Ansible to check the destination had room and live-relocate the 100 GiB model disk to another pool. Model serving stayed up, and the exhausted pool dropped to 63.7% used and returned to write mode at 12:03. The playbook checked the pool before resuming the guests: pressing resume while the backing store still can't accept writes just puts the guests back in front of the same failure.

Within 2–14 seconds of resuming, all three guests shut down cleanly. Their previous-boot journals ended in `systemd-shutdown`: the power-down requests from 10:26 had finally run. I extended the playbook to handle that state, starting the stopped guests configured to start on boot, then waiting and checking QMP again. By 12:07 the services answered, about seven and a half hours after the pool filled. A repeat playbook run made no changes.

The practical lesson for me was to treat a timed-out power request as unresolved. I now check why a guest is paused before issuing one, and check a resumed guest again after it has had time to process pending events. The disk move made sense here because I had a suitable disk to relocate and verified room for it elsewhere. The order of operations matters more than the particular move.

## The solution

I provisioned three Grafana rules with a Telegram route. The storage capacity rule checks each pool's data and metadata usage and uses the higher value: either crossing 85% is enough. The freshness rule checks the collector's own timestamp and trips when the last snapshot is more than 300 seconds old. A collector can stop updating while Prometheus continues to scrape its last export; a steady line on the graph can be stale rather than stable.

Both storage rules also treat a query with no data as alerting. That catches a different failure from stale values, though it doesn't guarantee detection of every missing individual series while others are still present. The third rule watches the development VM's root filesystem at 90%, with no data treated as OK. The rules evaluate every minute and use a five-minute pending period for threshold breaches. After deployment, Grafana showed all three rules healthy and in their normal state, and Telegram's API accepted a receiver test. That verified the configured route as far as the API; it wasn't a live test of every failure condition.

## Conclusion

I also cleared old build output, bringing the original pool down to 50.6%. It still backs **344 GiB of virtual disks on 238 GiB of capacity**. The extra headroom buys time, and the alerts give me a chance to use it. The capacity I need to watch is the one the guests share, even when every guest reports room of its own.
