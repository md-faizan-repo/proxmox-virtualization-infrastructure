# Proxmox Lab Evidence Gallery

The screenshots below are from the Proxmox UI and the original storage-design sketch shared during the lab work. Browser address bars and private management addresses were removed or masked. Disk serial identifiers were masked before publication.

## Platform and cluster

### Two-node cluster membership — 10 December 2026

![Proxmox Datacenter showing pve and pve2 as cluster nodes](../screenshots/01-two-node-cluster-membership.jpg)

This screenshot documents the cluster view showing the `pve` and `pve2` node names. It is a point-in-time UI capture, not a quorum/failover test.

### Proxmox node summary — 10 December 2026

![Proxmox node summary with version and host resource information](../screenshots/02-proxmox-node-summary.jpg)

The visible summary includes the Proxmox VE 9.1.1 manager version, CPU details, memory, and boot-disk usage for the node shown. Do not assume the same hardware values apply to both nodes.

## Physical disks and local storage

### pve2 physical disk inventory — 11 December 2026

![Proxmox disk inventory showing the two RAID member disks and system NVMe](../screenshots/03-pve2-physical-disk-inventory.jpg)

The disk inventory shows the NVMe system device and two 1 TB SATA disks identified as Linux RAID members. Hardware serial identifiers have been masked.

### Local Directory storage before NFS — 11 December 2026

![Proxmox storage summary for the pve2 local HDD-RAID-pve2 Directory storage](../screenshots/04-local-directory-storage-before-nfs.jpg)

This is the pre-shared-storage local Directory storage state for `HDD-RAID-pve2`. It is retained as historical evidence; it was not deleted when NFS storage was added.

## Shared NFS results

### Both shared NFS pools registered — 11 December 2026

![Datacenter storage table showing NFS-PVE-RAID5 and NFS-PVE2-RAID0](../screenshots/05-two-shared-nfs-storages.jpg)

The table shows both NFS entries as enabled and shared, alongside the existing local storage entries.

### ISO files visible from pve2 — 11 December 2026

![VM creation wizard on pve2 showing the shared NFS storage and ISO list](../screenshots/06-iso-visible-from-second-node.jpg)

This is the practical proof that ISO content stored on `NFS-PVE-RAID5` was visible from the `pve2` VM creation wizard. It does not by itself prove a VM disk can be created, started, or migrated on NFS.

## Original storage-design goal

### Original sketch shared before the NFS implementation — 11 December 2026

![Original sketch comparing current per-server RAID pools with the requested single five-disk storage goal](../screenshots/07-original-storage-design-goal.jpg)

The sketch records the original desired outcome: all five disks forming one shared cluster storage. The final implementation is deliberately documented separately: the three-disk RAID 5 and two-disk RAID 0 remain independent pools, each shared with both nodes through NFS. The sketch is evidence of the original requirement, not evidence that one five-disk filesystem was created.
