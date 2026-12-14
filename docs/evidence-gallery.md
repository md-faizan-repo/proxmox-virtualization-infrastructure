# Proxmox Lab Evidence Gallery

> These are sanitized, point-in-time screenshots captured from the actual Proxmox lab during 10–11 December 2026. Browser address bars and private management IPs have been removed. Disk serial identifiers are masked. Screenshots are evidence of the UI state shown at capture time; they do not prove untested operations, continuous availability, or high availability.

## Platform and cluster

### Two-node cluster membership — 10 December 2026

![Proxmox Datacenter cluster view showing pve and pve2 as members of homelab-cluster](../screenshots/01-two-node-cluster-membership.jpg)

The Cluster page shows the homelab-cluster name and two nodes, pve and pve2, with one vote each. Private Link 0 addresses have been obscured. This screenshot documents membership only; quorum and failover behaviour must be checked separately.

### pve2 node summary — 10 December 2026

![Proxmox VE 9.1.1 summary page for node pve2](../screenshots/02-pve2-node-summary.jpg)

The summary page identifies Proxmox VE 9.1.1, Debian GNU/Linux 13, kernel 6.17.2-1-pve, an Intel Core i3-12100 CPU, and approximately 31 GiB of RAM. These are the displayed values for pve2; they should not be assumed to describe pve.

## Physical disks and local storage

### pve2 physical disk inventory — 11 December 2026

![Proxmox disk inventory showing the NVMe system disk and two 1 TB Linux RAID member disks](../screenshots/03-pve2-physical-disk-inventory.jpg)

The Disks view shows the NVMe system device and two 1 TB SATA disks identified as Linux RAID members. Model and capacity information are retained; hardware serial identifiers are masked. The UI SMART status is a point-in-time health indicator, not a substitute for a completed extended self-test.

### Original local Directory storage — 10 December 2026

![Proxmox storage edit dialog showing HDD-RAID as a local Directory storage at mnt hdd-storage](../screenshots/04-local-directory-storage-before-nfs.jpg)

This capture shows the original HDD-RAID Directory storage configured at /mnt/hdd-storage, with the Shared option unchecked. It is historical evidence of the node-local storage configuration before NFS sharing was added.

## Shared NFS results

### Both shared NFS pools registered — 11 December 2026

![Datacenter Storage table showing both NFS-PVE-RAID5 and NFS-PVE2-RAID0 as shared and enabled](../screenshots/05-two-shared-nfs-storages.jpg)

The Datacenter → Storage table shows NFS-PVE-RAID5 and NFS-PVE2-RAID0 as NFS storage entries with Shared and Enabled set to Yes. The original Directory storage entries are still present and are not represented as shared.

### ISO files visible from pve2 — 11 December 2026

![Create Virtual Machine wizard on pve2 showing ISO files listed from NFS-PVE-RAID5](../screenshots/06-iso-visible-from-second-node.jpg)

The Create VM wizard is open on pve2, with NFS-PVE-RAID5 selected as the ISO storage. Debian, Kali Linux, and Ubuntu ISO images appear in the selection list. This is evidence that ISO content on that NFS storage was visible from the second node. It does not prove that a VM disk can be created, started, or migrated on the storage.

## Original storage design goal

### Original five-disk storage sketch — 11 December 2026

![Original sketch comparing the current per-server RAID pools with the requested single five-disk shared storage design](../screenshots/07-original-storage-design-goal.jpg)

The sketch records the original request: use all five drives as one shared cluster storage pool. The implemented design is different: three drives remain in the RAID 5 pool on pve, two drives remain in the RAID 0 pool on pve2, and each pool is shared separately over NFS. The sketch is retained as requirement history, not as evidence that a single five-disk filesystem was built.
