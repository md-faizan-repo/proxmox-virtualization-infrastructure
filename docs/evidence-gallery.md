# Proxmox Lab Evidence Gallery

> These screenshots are point-in-time evidence from the Proxmox VE lab on 10–14 December 2026. Browser address bars were cropped and disk serial numbers/private node addresses were obscured where visible. The images document only the UI state shown; they do not prove untested operations, continuous availability, automatic failover, or high availability.

## Cluster and node views

### Two-node cluster membership — 10 December 2026

![Proxmox Datacenter cluster view showing pve and pve2 as members of homelab-cluster](../screenshots/01-two-node-cluster-membership.jpg)

The cluster view shows nodes `pve` and `pve2`. Addresses in the node-link column have been obscured.

### pve2 node summary — 10 December 2026

![Proxmox VE 9.1.1 node summary](../screenshots/02-pve2-node-summary.jpg)

The summary identifies the pve2 host's Proxmox version, Debian release, kernel, CPU, and memory at capture time.

### pve2 physical disk inventory — 11 December 2026

![Proxmox disk inventory showing system NVMe and data HDDs](../screenshots/03-pve2-physical-disk-inventory.jpg)

The disk view shows the system NVMe and two 1 TB SATA RAID members. Serial identifiers are masked. SMART status is point-in-time information, not a guarantee against future failure.

## Local and shared storage

### Original node-local Directory storage — 10 December 2026

![HDD-RAID Directory storage configuration before NFS](../screenshots/04-local-directory-storage-before-nfs.jpg)

The original `HDD-RAID` Directory storage points to `/mnt/hdd-storage` and is not marked shared.

### Both NFS storage pools — 11 December 2026

![Datacenter Storage showing both NFS pools as shared and enabled](../screenshots/05-two-shared-nfs-storages.jpg)

The table shows `NFS-PVE-RAID5` and `NFS-PVE2-RAID0` marked Shared and Enabled. The pools remain separate filesystems.

### Shared storage choices on pve2 — 11 December 2026

![Create VM storage selection showing shared NFS storage entries on pve2](../screenshots/06-shared-storage-selector-on-pve2.jpg)

The VM creation wizard on pve2 displays the shared storage choices.

### ISO files visible from pve2 — 11 December 2026

![ISO selection wizard showing ISO files from NFS-PVE-RAID5 on pve2](../screenshots/07-iso-visible-from-second-node.jpg)

ISO files are listed while `NFS-PVE-RAID5` is selected on pve2. This confirms cross-node ISO visibility at capture time; it does not prove VM disk provisioning, migration, or failover.

## Original requirement and latest GUI state

### Original five-disk storage goal — 11 December 2026

![Original storage design sketch](../screenshots/08-original-storage-design-goal.jpg)

This sketch records the original request for one shared five-disk pool. The implemented result is two separate pools—three-disk RAID 5 on pve and two-disk RAID 0 on pve2—each shared independently using NFS.

### Datacenter storage overview — 14 December 2026

![Current Datacenter Storage table with local and shared storage entries](../screenshots/09-datacenter-storage-overview-2026-12-14.jpg)

This newer screenshot shows the two shared NFS entries alongside the retained node-local Directory storage entries.

### pve node inventory view — 14 December 2026

![pve node resource and storage inventory in the Proxmox GUI](../screenshots/10-pve-node-inventory-overview-2026-12-14.jpg)

This screenshot provides an additional view of the guests and storage entries visible under the pve node in the cluster tree.
