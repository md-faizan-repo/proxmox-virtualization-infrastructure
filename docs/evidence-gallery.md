# Proxmox Lab Evidence Gallery

> This page is the evidence index for the two-node Proxmox VE 9.1.1 lab. Screenshots are point-in-time evidence only; they do not prove untested operations, continuous availability, automatic failover, or high availability. Browser address bars, private node addresses, and disk serials were removed or obscured from the prepared captures where applicable.

## Screenshot upload status

The repository currently contains one historical screenshot at `screenshots/proxmox-datacenter-overview.jpg`. The ten additional captures below have been prepared and reviewed, but **their image files are not yet committed**. The filenames below are the intended paths for the screenshot files when they are uploaded. This page intentionally uses a table rather than broken Markdown image links until the files are present.

| Intended file | Evidence covered | Capture date |
|---|---|---|
| `01-two-node-cluster-membership.jpg` | Datacenter cluster view showing nodes `pve` and `pve2`; private link addresses obscured | 10 Dec 2026 |
| `02-pve2-node-summary.jpg` | Proxmox VE 9.1.1 node summary for `pve2` | 10 Dec 2026 |
| `03-pve2-physical-disk-inventory.jpg` | System NVMe and two data HDDs; serial identifiers obscured | 11 Dec 2026 |
| `04-local-directory-storage-before-nfs.jpg` | Original node-local Directory storage configuration at `/mnt/hdd-storage` | 10 Dec 2026 |
| `05-two-shared-nfs-storages.jpg` | Datacenter Storage table showing `NFS-PVE-RAID5` and `NFS-PVE2-RAID0` as shared and enabled | 11 Dec 2026 |
| `06-shared-storage-selector-on-pve2.jpg` | VM creation wizard on `pve2` showing shared storage choices | 11 Dec 2026 |
| `07-iso-visible-from-second-node.jpg` | ISO selection list visible from `pve2` with `NFS-PVE-RAID5` selected | 11 Dec 2026 |
| `08-original-storage-design-goal.jpg` | Original sketch requesting one shared five-disk pool; retained as requirement history | 11 Dec 2026 |
| `09-datacenter-storage-overview-2026-12-14.jpg` | Latest Datacenter Storage table with both NFS entries and the retained local Directory entries | 14 Dec 2026 |
| `10-pve-node-inventory-overview-2026-12-14.jpg` | Latest `pve` node inventory view showing guests and storage entries | 14 Dec 2026 |

## How to interpret this evidence

The actual implemented design keeps three HDDs in the RAID 5 pool on `pve` and two HDDs in the RAID 0 pool on `pve2`. Each filesystem is exported independently over NFS and registered as shared Proxmox storage on both nodes. The two pools remain separate filesystems; there is no single five-disk array or merged filesystem.

The ISO selection screenshot is evidence that ISO content on `NFS-PVE-RAID5` was visible from the second node at capture time. It does not prove VM disk provisioning, VM migration, container rootdir operation, backup restoration, or failover.

## Existing historical screenshot

The repository retains `screenshots/proxmox-datacenter-overview.jpg`, captured before the current two-node shared-NFS configuration. See the historical image in the [main README](../README.md).

