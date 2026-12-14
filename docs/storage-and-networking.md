# Storage and Networking

This document separates the earlier single-node inventory snapshot from the verified two-node shared-NFS configuration recorded on 11 December 2026. For the full setup sequence, RAID/LVM commands, and evidence, see the [Proxmox VE Build and Storage Runbook](proxmox-build-runbook.md) and [Evidence Gallery](evidence-gallery.md).

## Current storage architecture

Two Proxmox VE 9.1.1 nodes are configured:

| Node | Local pool | Filesystem path | Proxmox shared storage ID |
|---|---|---|---|
| `pve` | 3-disk RAID 5 | `/mnt/hdd-storage` | `NFS-PVE-RAID5` |
| `pve2` | 2-disk RAID 0 | `/mnt/hdd-storage` | `NFS-PVE2-RAID0` |

Each node exports its own local storage filesystem by NFS. Both exports allow the two cluster node addresses; the actual private addresses are omitted here. The Proxmox NFS definitions are configured with both nodes selected and marked shared.

**These are two independent storage pools.** They do not form one merged filesystem or one combined RAID array. Total usable capacity shown in the Proxmox interface is approximately 3.6 TB across the two pools, subject to filesystem and reporting units.

### Shared access relationships

```mermaid
flowchart LR
    PVE["pve"]
    PVE2["pve2"]
    S1["NFS-PVE-RAID5"]
    S2["NFS-PVE2-RAID0"]
    PVE --> S1
    PVE --> S2
    PVE2 --> S1
    PVE2 --> S2
```

The NFS server for each pool runs on the node that physically hosts that pool. If that host is rebooting, shut down, disconnected, or its NFS service is unavailable, the associated NFS storage is unavailable to both nodes for that period. This configuration does not provide HA or replication.

## RAID and data safety notes

- The `pve` pool was verified as a 3-disk RAID 5 array on `/dev/md0`, with LVM and an ext4 filesystem mounted at `/mnt/hdd-storage`.
- The `pve2` pool was verified as a 2-disk RAID 0 array on `/dev/md0`, with LVM and an ext4 filesystem mounted at `/mnt/hdd-storage`.
- RAID 0 has no redundancy: loss of either member disk can make the whole array unavailable and cause data loss.
- No backup-restore test or independent off-host backup validation is recorded in this change log.

## Existing directory storage definitions retained

| Storage ID | Type | Scope | Observed state on `pve` | Observed state on `pve2` |
|---|---|---|---|---|
| `HDD-RAID` | Directory | `pve` only | Active | Disabled |
| `HDD-RAID-pve2` | Directory | `pve2` only | Disabled | Active |

The original entries remain configured. Do not delete or disable them until the use of existing VM disks, container root directories, ISO files, templates, backups, and other contents has been checked.

## Shared NFS storage IDs

| Storage ID | NFS server role | Exported directory | Nodes |
|---|---|---|---|
| `NFS-PVE-RAID5` | `pve` | `/mnt/hdd-storage` | Both nodes |
| `NFS-PVE2-RAID0` | `pve2` | `/mnt/hdd-storage` | Both nodes |

Both storage definitions were enabled, shown as shared, and reported active on both nodes by `pvesm status`. The enabled content types selected in the Proxmox interface were Disk image, ISO image, Container template, Backup, and Container.

## What was verified

1. NFS server packages were installed on both nodes.
2. Both exports were configured for the two node addresses.
3. `exportfs -ra` and `exportfs -v` confirmed the exports on both hosts.
4. `showmount -e` from each node listed the other node's export.
5. A temporary NFS mount was mounted and inspected in each direction using `df -h` and `findmnt`.
6. Temporary test mounts and their directories were removed after testing.
7. Two NFS storage definitions were added through Proxmox Datacenter → Storage → Add → NFS.
8. `pvesm status` showed both NFS storages active on both nodes and marked shared.
9. On `pve2`, the VM creation wizard listed ISO files while `NFS-PVE-RAID5` was selected. This is evidence that ISO content was visible from the second node.

Not yet verified: VM disk creation/use on NFS, container rootdir operation, backup jobs and restore, reboot persistence, storage failover behavior, or HA.

## Read-only verification commands

```bash
# Check Proxmox storage availability.
pvesm status

# Inspect configured Proxmox storage definitions.
cat /etc/pve/storage.cfg

# Show mounted NFS filesystems.
findmnt -t nfs,nfs4

# Show exports configured on the local node.
exportfs -v

# Show which exports an NFS server advertises.
showmount -e <NFS_SERVER>
```

Sanitize server addresses and internal paths before publishing command output.

## Earlier storage/network inventory reference

The 4 December 2026 screenshot showed the earlier storage labels `HDD-RAID`, `local`, and `local-lvm`, plus a zone entry named `localnetwork`. That screenshot does not establish the current NFS architecture, RAID levels, VLANs, bridge membership, or subnet design.

## Network verification

Use live checks before documenting network topology:

```bash
# List interfaces and addresses.
ip -br address

# Show routes.
ip route

# Show bridge ports.
bridge link

# Show VLAN information where supported.
bridge vlan show

# Read Proxmox host network configuration.
# Sanitize addresses and interface names before sharing.
cat /etc/network/interfaces
```

Do not publish private IP ranges, internal DNS records, host mappings, or firewall policy.

## DNS validation

From a Linux guest:

```bash
# Inspect the guest resolver configuration.
resolvectl status

# Query a public test name using the configured resolver.
getent hosts example.com
```
