# NFS Shared Storage Change — 11 December 2026

**Related documentation:** [Full Proxmox VE build and storage runbook](proxmox-build-runbook.md) · [Evidence gallery](evidence-gallery.md)

## Change summary

Two-node NFS shared storage was configured for a Proxmox VE 9.1.1 cluster.

- Node labels: `pve` and `pve2`.
- Each node retains its own local `/mnt/hdd-storage` filesystem.
- The `pve` local pool is a 3-disk RAID 5 array backed by `/dev/md0`, LVM, and ext4.
- The `pve2` local pool is a 2-disk RAID 0 array backed by `/dev/md0`, LVM, and ext4.
- Each node exports its local filesystem over NFS to the two cluster node addresses. Private addresses are redacted in this document.
- Two NFS storage definitions were added: `NFS-PVE-RAID5` and `NFS-PVE2-RAID0`.
- Both NFS definitions were active on both nodes and marked shared in the Proxmox interface.

The pools remain independent. No physical disk relocation, filesystem merge, RAID spanning across hosts, storage replication, VM-disk migration, or HA configuration was performed as part of this documented change.

## 1. Old vs. new summary

### Hosts and cluster

- **Before:** The documentation screenshot dated 4 December 2026 showed one node, `pve`, and a set of guest inventory entries.
- **After:** On 11 December 2026, the live UI showed a two-node cluster with `pve` and `pve2`, both running Proxmox VE 9.1.1.
- Private management addresses were used during configuration but are intentionally replaced here with placeholders.
- The existing guest IDs and names in the repository are retained as historical inventory. This change does not assert that every guest is currently running.

### Storage

- **Stayed:** The local RAID-backed filesystems remain physically attached to their original host and mounted at `/mnt/hdd-storage` on that host.
- **pve:** Three disks in RAID 5; approximately 1.8 TB was reported for the pool by Proxmox.
- **pve2:** Two disks in RAID 0; approximately 1.8 TB was reported for the pool by Proxmox.
- **Added:** `NFS-PVE-RAID5` exports the pve pool to both nodes.
- **Added:** `NFS-PVE2-RAID0` exports the pve2 pool to both nodes.
- **Retained:** `HDD-RAID` (directory storage on pve) and `HDD-RAID-pve2` (directory storage on pve2) remain defined. Each is node-local, not shared, and appeared disabled on the other node.
- The old storage definitions were not removed and no VM disk migration is recorded.

### Networking and services

- NFS server package `nfs-kernel-server` is installed on both hosts.
- `nfs-common` was already installed on both hosts.
- Each export grants read-write access to the two specific cluster node addresses; those addresses are redacted below.
- NFSv4.2 was observed in the temporary mount output from both directions.
- No firewall rule changes are recorded.
- No changes to Proxmox hostnames, bridges, VLANs, SDN, DNS, or routing are recorded in this NFS change.

### Migration and validation

- Temporary mounts succeeded in both directions and were subsequently unmounted and their temporary directories removed.
- The two Proxmox NFS storage definitions were enabled and visible on both nodes.
- `pvesm status` showed both NFS entries active on each node.
- From the `pve2` VM creation wizard, ISO files were listed while `NFS-PVE-RAID5` was selected.
- No VM virtual disk test, backup/restore test, container rootdir test, reboot persistence test, or HA failover test is recorded.

## 2. Command runbook

The commands below are limited to commands actually run in this change and supported by the terminal outputs shown in the conversation. Placeholders replace private host addresses. Expected results are summarized rather than fabricated as exact terminal output.

### Inspect

```bash
# Confirm NFS server service state on each host.
systemctl status nfs-server

# Inspect current export configuration.
cat /etc/exports

# Confirm exports advertised by the remote node.
showmount -e <PEER_NODE_IP>

# Check current Proxmox storage status.
pvesm status
```

**Observed signals:** NFS server service reported `active (exited)`; the export list showed `/mnt/hdd-storage` for each node address; final `pvesm status` showed both NFS entries active on both nodes.

### Configure

Executed on both nodes:

```bash
# Install the NFS server.
apt install nfs-kernel-server -y

# Ensure NFS client utilities are available.
apt install nfs-common -y

# Re-read and apply export definitions.
exportfs -ra

# Display active export definitions.
exportfs -v
```

The actual export entry used on each server was equivalent to the following sanitized example. Replace the placeholders with the relevant server and peer addresses locally; do not publish the real values:

```text
/mnt/hdd-storage <NODE_1_IP>(rw,sync,no_subtree_check,no_root_squash) <NODE_2_IP>(rw,sync,no_subtree_check,no_root_squash)
```

**Expected signal:** `exportfs -v` lists `/mnt/hdd-storage` for both intended node addresses.

**Security note:** `no_root_squash` permits remote root access to the export. This was the option used in the lab. Keep the export restricted to trusted node addresses and review whether a more restrictive permission model is appropriate before extending the environment.

### Temporary mount tests

Executed on `pve` to test the pve2 export:

```bash
mkdir -p /mnt/nfs-test-pve2
mount -t nfs <NODE_2_IP>:/mnt/hdd-storage /mnt/nfs-test-pve2
df -h /mnt/nfs-test-pve2
findmnt /mnt/nfs-test-pve2
umount /mnt/nfs-test-pve2
rmdir /mnt/nfs-test-pve2
```

Executed on `pve2` to test the pve export:

```bash
mkdir -p /mnt/nfs-test-pve
mount -t nfs <NODE_1_IP>:/mnt/hdd-storage /mnt/nfs-test-pve
df -h /mnt/nfs-test-pve
findmnt /mnt/nfs-test-pve
umount /mnt/nfs-test-pve
rmdir /mnt/nfs-test-pve
```

**Observed signals:** Both mounts appeared in `df -h` and `findmnt`, with NFSv4.2 shown in the mount options. The temporary mounts were then removed.

### Verify

```bash
# List remote export information.
showmount -e <PEER_NODE_IP>

# Verify local Proxmox storage state.
pvesm status
```

**Observed signal:** Both NFS storage IDs were reported `active` on both nodes. The Proxmox UI marked them as shared and enabled. ISO files were visible from the pve2 VM creation wizard when `NFS-PVE-RAID5` was selected.

### Troubleshooting

- The first `cat /etc/exports` inspection showed only commented examples; the active export line was then added.
- On pve, the first export line was accidentally prefixed by `#`. Removing that comment marker made the line active.
- NFS server service startup logged an export-file warning before the export line was configured. The export file was subsequently populated and `exportfs -ra` completed without a displayed error.
- The startup output also contained `nfsdctl: lockd configuration failure`; no further investigation of that message is recorded. The later NFS export listing and mount tests succeeded.
- No firewall troubleshooting commands or firewall changes are recorded.

### Rollback notes

No destructive rollback was performed. If a future operator needs to reverse this NFS configuration, first confirm no guests or jobs are using the NFS storage. Then remove the relevant Proxmox NFS storage definitions through the UI or supported Proxmox storage tooling, and only afterward remove the NFS export entries and reload exports. Do not unmount active storage or remove local directory storage definitions without checking VM and container references. Preserve the local RAID, LVM, filesystem, and data.

## 3. Sanitized configuration snippets

### Export definition

The actual host addresses are redacted:

```text
/mnt/hdd-storage <NODE_1_IP>(rw,sync,no_subtree_check,no_root_squash) <NODE_2_IP>(rw,sync,no_subtree_check,no_root_squash)
```

Each host exported its local `/mnt/hdd-storage` directory. The peer values differ only in which nodes are allowed; both trusted node addresses were included in both files.

### Proxmox storage intent

The following is a documentation summary of the GUI configuration, not a copied `storage.cfg` file:

| ID | Type | Server | Export | Nodes | Shared |
|---|---|---|---|---|---|
| `NFS-PVE-RAID5` | NFS | `<NODE_1_IP>` | `/mnt/hdd-storage` | Both nodes | Yes |
| `NFS-PVE2-RAID0` | NFS | `<NODE_2_IP>` | `/mnt/hdd-storage` | Both nodes | Yes |

The selected content types were Disk image, ISO image, Container template, Backup, and Container. The UI was used to create these entries; the exact final raw `/etc/pve/storage.cfg` text was not captured in the conversation and is therefore not reproduced.

### Mount test examples

```bash
# From one node, mount the peer's export for a temporary test.
mount -t nfs <PEER_NODE_IP>:/mnt/hdd-storage <TEMPORARY_MOUNTPOINT>
```

### [VERIFY] items

- Exact final `/etc/pve/storage.cfg` stanza for each NFS storage.
- Whether both exports and the NFS client mounts remain correct after a controlled reboot of each host.
- VM disk and container rootdir provisioning to both NFS storage IDs.
- Backup write and restore verification.
- Current contents and references using the older node-local directory storage IDs.
- Whether the lockd startup warning has any operational impact in this environment.

## 4. Screenshot proof plan

The screenshots were provided in this conversation on 11 December 2026. They are not yet included as repository files. Save sanitized versions locally using the names below and add them under `screenshots/`.

| Filename | Folder | Capture date | Caption / proof | Redaction check |
|---|---|---|---|---|
| `nfs-add-storage-dialog-raid5.png` | `screenshots/` | 11 Dec 2026 | Add-NFS dialog showing the RAID5 NFS storage ID, server, export, and node selection | Blur server IP; check browser URL and any internal DNS labels |
| `nfs-storage-first-pool-active.png` | `screenshots/` | 11 Dec 2026 | Datacenter Storage view after the first NFS pool was added and visible on both nodes | Crop browser URL and unrelated guest/task panels; review storage IDs for internal naming |
| `nfs-storage-datacenter-both-pools.png` | `screenshots/` | 11 Dec 2026 | Datacenter storage table with both NFS entries enabled and marked shared | Crop or blur private server IPs if present; review account identity and task panel |
| `nfs-pve2-vm-wizard-storage-list.png` | `screenshots/` | 11 Dec 2026 | VM creation wizard on pve2 showing NFS storage choices | Blur browser address bar/private IP and any account details |
| `nfs-pve2-iso-list-from-shared-storage.png` | `screenshots/` | 11 Dec 2026 | ISO list displayed while shared NFS-PVE-RAID5 is selected | Blur browser address bar/private IP; verify filenames do not reveal sensitive project data |

The 4 December historical screenshot already in the repository should remain unchanged. New images must be reviewed and sanitized before adding.

## 5. Next validation tasks

These are not completed in this change and should be recorded only after execution:

1. Create a disposable test VM with its disk on `NFS-PVE-RAID5`; verify its disk is present and usable from the second node.
2. Repeat a controlled test for `NFS-PVE2-RAID0`.
3. Run a test backup to each NFS pool and verify a restore.
4. Reboot one node at a time using an orderly maintenance process; after each reboot, verify cluster quorum, NFS exports, `pvesm status`, and guest health before rebooting the second node.
5. Review old directory storage references before retiring or removing those entries.
6. Keep independent backups for the RAID 0 pool; RAID 0 has no disk redundancy.

This runbook records the change state and observed proof, not a claim that all production-readiness tests have passed.
