---
layout: post
title: "My Proxmox VM Got an SSD Instead of a GPU"
subtitle: "How a stale PCI address took a host thin pool offline"
date: 2026-12-07 15:31:00 +0100
tags: [linux, storage, reliability]
description: "After a chassis move, Proxmox passed a host NVMe drive to my inference VM. Recovering the thin pool took more than getting the SSD back."
---

## A chassis move for Atlas {#given}

Atlas is my home Proxmox server. It runs my [model server]({{ '/posts/atlas-agentic-ops/' | relative_url }}) and several other services in separate VMs. The model VM gets direct access to a Radeon AI PRO R9700 through PCI passthrough. The other guests get virtual disks from the host, some of them backed by an LVM thin pool on one of four M.2 SSDs. Those SSDs sit together on a PCIe carrier. In normal operation, the GPU belongs to the guest and the carrier's drives belong to the host.

That distinction determines which operating system expects to find each device. The guest runs the GPU driver and talks to the R9700 as hardware. For the other VMs' disks, the host runs the storage driver, manages the pool, and presents virtual disks to the guests. A guest using one of those virtual disks doesn't know which physical SSD holds its blocks. Passing the entire NVMe device to a guest crosses that boundary: the guest sees the drive and its existing contents, and the host loses its normal block-device access to it.

I moved the hardware into a rack chassis. I wanted the same services back once it booted, so I kept the VM configuration and the way their disks were provisioned. While troubleshooting the hardware after the move, I put the M.2 carrier in a different PCIe slot. Proxmox came up and started the model VM automatically, but the guest had no GPU. Three other guests couldn't start at all, even though I'd left their configurations alone.

## What the missing volume meant {#asked}

The three guests all failed with `no such logical volume nvme2vg/data`. That was one error repeated three times because all three depended on the same thin pool. I'd previously had [a thin pool fill up on this server]({{ '/posts/proxmox-lvm-thin-pool-outage/' | relative_url }}), but here Proxmox couldn't find the pool's logical volume in the first place. Getting the guests back meant figuring out where the backing drive had gone and whether I could safely put it back. The missing GPU looked like a separate problem until I checked what had taken its place.

There were two different meanings of “back” in that recovery. I needed the host to see and use the physical drive again, and I needed the logical volumes on it to work before the dependent guests started. The GPU had its own test: the guest needed to see the card and actually serve a completion. A device in the PCI list, a writable thin pool, and a working model server each tell you something different. The failure involved all three layers, so I couldn't stop at the first one that looked fixed.

## A PCI address describes a location {#context}

The model VM's `hostpci0` entry pointed to the GPU by its raw PCI address. In the full address `0000:03:00.0`, the fields describe the domain, bus, device, and function; `.0` is the first function. Those numbers tell Proxmox where to find a device in the current hardware layout. Nothing in that config entry says that the device it finds there ought to be a Radeon.

The carrier made the slot change matter. It's a passive board: the motherboard splits the slot's sixteen lanes into four four-lane links, a setting called *bifurcation*. Each SSD then appears as a separate PCIe device. Move the carrier and the same four drives can show up on a different set of buses. The host can still find the LVM volume group on its drive, while the VM config keeps asking for whatever is at the old GPU address.

The firmware labels the four-way split “PCIe RAID Mode” on this board. In this setup it wasn't making a RAID array. The carrier has no controller presenting one combined disk; the split lets the motherboard see the four individual drives. In the new slot they appeared on buses `01` through `04`. The address collision was therefore with one SSD, not with a controller for the whole carrier. That's why most of the drives could remain usable and I could still lose the one pool that mattered to these guests.

Several different identifiers show up in this story. The PCI address tells you where a function appears. The PCI vendor and device IDs tell you what model it reports. A drive serial is useful when you want to follow a particular SSD between slots, and LVM's metadata identifies the volume group on that drive. The VM's raw passthrough entry only knew the first of those. From its point of view, a drive at the right address was a better match than the right graphics card on a different bus.

## What was at the old GPU address {#solving}

In the new chassis, the GPU didn't show up in PCI enumeration, even after I tried other power cables and slots. The carrier also stopped showing up in its original slot after a firmware reset. Moving it and setting the new slot to `x4/x4/x4/x4` brought all four SSDs back. The important detail was where one of them came back: the SSD holding `nvme2vg` now occupied `0000:03:00.0`, the GPU's old address.

On the Proxmox host, these commands put the VM's configured address next to the device and driver actually at that address. `100` is the model VM on Atlas:

```bash
qm config 100 | grep '^hostpci0:'
lspci -Dnnk -s 0000:03:00.0
```

The line to read is `Kernel driver in use`. A device can still show up in the PCI inventory while bound to `vfio-pci`. In that state, finding the NVMe controller with `lspci` doesn't mean the host's NVMe driver can see its disk.

The host had already activated `nvme2vg` when the model VM started automatically. Proxmox used the address in `hostpci0` and bound the SSD to `vfio-pci`, the driver used here to hand the device over to the VM. That removed the drive from the host's NVMe driver. Inside the model VM, Linux discovered the disk and LVM activated the volume group. On the host, three guests were waiting for virtual disks backed by a drive the host no longer controlled.

### The disk was present at boot

The order of events was the useful clue. The host had activated the volume group about fourteen seconds before the VM took the drive. If the SSD had failed to enumerate at all, that activation couldn't have happened. And if I were only looking at Proxmox's final error, “no such logical volume” would have sounded like the pool was missing from the beginning. The host hadn't forgotten the volume group. The guest start changed which driver controlled the device after the host had already started using it.

The other clue was that the guest could recognize the volume group by name. PCI passthrough doesn't create a blank virtual disk; it exposes the PCI function of the actual NVMe device. When the guest loaded its storage driver, it read the LVM metadata that was already on the SSD and activated the same group the host had been using. Seeing `nvme2vg` inside the model VM made the connection between the two errors concrete. The missing GPU and the unavailable pool were both consequences of one start.

### Why the host couldn't use the disk when it came back

The handoff explained the missing volume, but it didn't explain why the host still couldn't use it after getting the drive back. LVM had built its device-mapper tables against `259:2`, the kernel's major and minor number for the block device at boot. Linux gave the returning SSD a different number, `259:7`. The drive was visible again, but the tables still referred to the device that had disappeared. That was why trying to activate a logical volume returned `Input/output error` even with the SSD back on the host.

The PCI address and the block device number matter at different points. The PCI address selected the device Proxmox would bind to VFIO. The block number was what the host's existing storage mappings referred to when they sent I/O down to the physical drive. Getting the same piece of hardware back, even at the same PCI address, didn't make the kernel reuse its old block number. Nor could the existing mappings switch to the new number just because LVM could once again see metadata with the familiar volume group name. The host needed to rebuild those mappings.

## Returning the drive and checking the GPU {#solution}

I shut down the model VM cleanly because its LVM had the pool open. Then I rebound the SSD to the host's `nvme` driver and deactivated and reactivated the volume group to rebuild the host mappings. Only then did I start the three guests again. The pool was writable, it didn't report `needs_check`, and its usage was unchanged at 43.84%. The guests' kernel logs showed no I/O errors after recovery.

I treated those steps as dependencies. First the guest had to release the disk while it could still close the pool normally. Then the host needed the storage driver bound again so it could see a live block device. Only once that was in place could an LVM deactivate and reactivate cycle replace the stale targets. Skipping straight to the guest start would have asked Proxmox to open the same unusable logical volumes again. There was no reason to recreate anything on the drive: the issue I could see was how the host was reaching it.

### The host commands, in recovery order

I used a clean shutdown and confirmed the model VM was stopped before touching driver bindings:

```bash
qm shutdown 100
qm status 100
```

The next block is specific to the SSD at `0000:03:00.0` on that boot. Before rebinding, confirm from the host inventory that the address belongs to the intended NVMe controller and that `vfio-pci` is still its driver. If it has already returned to `nvme`, skip the rebind. The same address that misled Proxmox can mislead you at a shell prompt.

```bash
pci=0000:03:00.0
device="/sys/bus/pci/devices/$pci"
printf 'nvme\n' > "$device/driver_override" &&
  printf '%s\n' "$pci" > /sys/bus/pci/drivers/vfio-pci/unbind &&
  printf '%s\n' "$pci" > /sys/bus/pci/drivers_probe &&
  printf '\n' > "$device/driver_override"
```

After the rebind, `lspci` should show `nvme` as the driver in use. Comparing the block inventory with the device-mapper dependencies shows whether the current disk number and the number in the storage mappings agree. On Atlas, the numbers of interest were `259:7` in the block inventory and the stale `259:2` in the mappings.

```bash
lspci -Dnnk -s "$pci"
lsblk -o NAME,MAJ:MIN,MODEL,SERIAL
dmsetup deps
```

With the right disk back and no active users of `nvme2vg`, I cycled just that volume group. Deactivation has to succeed before activation can rebuild the mappings against the returning disk.

```bash
vgchange -an nvme2vg && vgchange -ay nvme2vg
lvs -o lv_name,lv_attr,data_percent,metadata_percent nvme2vg
dmsetup status --target thin-pool --noflush
```

The pool's state and the guest logs were useful recovery checks, with different limits. A writable pool without a pending metadata check told me it had resumed operating, and the kernel logs didn't show the affected guests hitting new I/O errors. The unchanged usage figure was one more comparison with the pre-incident state. It didn't prove the contents were identical block for block, and I didn't run a full integrity check. The result I could verify was that the pool could back the three guests again.

### Checking the assumption in `hostpci0`

With the pool back, I wanted the model VM to stay down if the GPU was missing, even if the old address still led somewhere. I added a Proxmox `pre-start` hook that reads the PCI vendor and device IDs for function `.0` at the configured slot in sysfs. If the device is absent or isn't an R9700, the hook aborts that VM's start before Proxmox changes the driver. This is a check for the expected device model; two R9700s with the same IDs would both pass.

The timing of that check is more important than how it reads the IDs. A check inside the guest could report that the GPU was missing, but by then Proxmox would already have reassigned the SSD. A check run manually after a hardware change would help on that boot, then rely on me remembering it the next time Atlas powered up unattended. The hook runs where the decision is made, before the device leaves its host driver. I kept it specific to this VM's raw-address configuration. It doesn't establish that the address will stay put, check IOMMU isolation, or find a new address and rewrite the config on its own.

### Seating the cards and testing the refusal

The seating problem turned out to be mechanical. In the new chassis, the GPU and carrier brackets came to rest against the rear of the case before the cards' edge connectors were all the way into their slots. Removing the brackets let both cards seat. The GPU came back at `0000:2f:00.0`, while the SSD remained at `0000:03:00.0`. On the host, the first command below finds the R9700 by its IDs, and the second shows what the old configuration would have handed to the guest:

```bash
lspci -nn -d 1002:7551
lspci -nn -s 0000:03:00.0
```

The bracket also explains why trying more than one power cable didn't narrow the problem down as much as I'd hoped. I was changing an electrical input while leaving the mechanical fit essentially the same. A bracket that looks flush against the chassis can feel like proof that a card is seated, which is exactly backwards when the bracket is what stops it from going in. Removing the brackets confirmed the fit problem and brought the hardware back, but it also left the cards without their normal rear screw attachment. Working PCI links and properly supported cards are separate checks after a move.

That gave me a useful test of the hook before I changed the config. With the old address still in place, the VM refused to start and the hook reported the SSD's ID. After I updated `hostpci0`, the guest saw the R9700 and the model server returned a test completion. The hardware was back in service, with the old GPU address still occupied by the drive that had exposed the bug.

The corrected host setting uses the slot address without `.0` so both functions of the card, GPU and HDMI audio, go to the guest. The address and VM ID here are from Atlas:

```bash
qm set 100 --hostpci0 0000:2f:00,pcie=1
qm config 100 | grep -E '^(hostpci0|hookscript):'
qm start 100
```

Inside the guest I checked that `amdgpu` was driving the device and that ROCm could see the card before testing the model server itself:

```bash
lspci -nnk -d 1002:7551
rocm-smi
```

Those two starts verified different things. The first reproduced the address mismatch and showed that the hook could stop just the model VM before it took the drive. The second showed that the new address reached the intended device and that the software in the guest could actually use it. If I'd corrected the address first and only tried the successful start, I'd have known the GPU worked but missed the chance to see the guard reject the exact configuration that had caused the outage.

## Check the device before handing it over {#conclusion}

Next time I move PCIe hardware, I'll check the brackets before swapping power cables and compare the host's device inventory against the passthrough config before letting guests start. A missing GPU should cost me the model server until I can reseat the card. This time the VM started with an SSD it had no business seeing, and three guests that actually needed the drive stayed down. I'd rather have one explicit error at boot than go looking for another disk that never left the case.
