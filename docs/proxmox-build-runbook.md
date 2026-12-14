# Proxmox VE Lab Build and Storage Runbook

> **Evidence standard:** This runbook distinguishes commands present in the lab history from GUI operations and final states confirmed by screenshots or command output. Items marked **[VERIFY]** were not preserved with enough detail to reproduce them exactly. Do not treat a placeholder as a ready-to-run command.

## 1. Lab overview

The lab has two Proxmox VE 9.1.1 nodes in the `homelab-cluster` cluster:

| Node | Local data pool | Disk layout | Filesystem mount | Shared Proxmox storage |
|---|---|---|---|---|
| `pve` | `vg_hdd/lv_hdd` on `/dev/md0` | 3-disk RAID 5 | `/mnt/hdd-storage` | `NFS-PVE-RAID5` |
| `pve2` | `vg_hdd/lv_hdd` on `/dev/md0` | 2-disk RAID 0 | `/mnt/hdd-storage` | `NFS-PVE2-RAID0` |

Both nodes can access both NFS exports. The two pools are **separate filesystems**. The original sketch requested one five-disk shared storage pool, but the implemented design keeps the three-disk RAID 5 and two-disk RAID 0 arrays on their existing hosts and shares each pool independently over NFS.

### Current storage relationship

```mermaid
flowchart TB
    PVE["pve"]
    PVE2["pve2"]
    R5["3-disk RAID 5<br/>/dev/md0 → LVM → ext4"]
    R0["2-disk RAID 0<br/>/dev/md0 → LVM → ext4"]
    N5["NFS-PVE-RAID5"]
    N0["NFS-PVE2-RAID0"]
    PVE --> R5 --> N5
    PVE2 --> R0 --> N0
    PVE --> N0
    PVE2 --> N5
```

This is shared access, not RAID across servers, storage replication, or automatic HA. If a host that exports a pool is offline, that pool is unavailable to both nodes.

## 2. Proxmox VE installation and base host setup

### What the evidence confirms

- Proxmox VE version: **9.1.1**.
- The node summary screenshot identifies Debian GNU/Linux 13 (Trixie) and kernel `6.17.2-1-pve`.
- The `pve2` summary screenshot shows an Intel Core i3-12100, 8 logical CPUs, approximately 31.12 GiB RAM, and a 500.11 GB NVMe device.
- The Proxmox inventory shows the standard `local` Directory storage and `local-lvm` LVM-Thin storage.

### Installer details not preserved

The exact ISO download/checksum, installer partitioning choices, target-disk selection, filesystem selection, management NIC, IP configuration, gateway, DNS, and initial root-password setup were not captured in the supplied terminal history. **[VERIFY]** these details before turning this section into an exact installation reproduction guide.

No shell command was recorded for installing Proxmox VE itself. The evidence indicates installation through the Proxmox VE installer and subsequent GUI/host configuration.

### Host identity and service checks that were recorded

During hostname troubleshooting on the first host, a temporary rename attempt was made:

```bash
# This temporary name change was attempted during troubleshooting.
hostnamectl set-hostname pve1

# The host file was opened for editing.
vim /etc/hosts

# Hostname and name-resolution checks that were run.
cat /etc/hosts
hostname
hostname -f
getent hosts pve1
getent hosts pve1.adit.local
```

The final cluster node identity is `pve`, not `pve1`. The temporary rename was reverted because the node was already part of the existing cluster. The private host mapping and internal domain are intentionally not reproduced here.

Service diagnostics and recovery checks recorded during that troubleshooting:

```bash
# Inspect the core Proxmox services.
systemctl status pve-cluster
systemctl status pvedaemon
systemctl status pveproxy
systemctl status pvestatd

# Check whether the web interface port is listening.
ss -tlnp | grep 8006

# Restart the services after the observed service/IPC errors.
systemctl restart pve-cluster
systemctl restart pvedaemon
systemctl restart pveproxy
systemctl restart pvestatd

# Verify the proxy service and local API response.
systemctl --no-pager --full status pveproxy
curl -kI https://127.0.0.1:8006

# A later consolidated service check was run:
systemctl is-active pve-cluster pvedaemon pveproxy pvestatd
```

The local `curl -kI` request returned HTTP 501 for the HEAD method; the web service responded, but that response should not be described as a successful HEAD request. The later service check reported all four services active.

## 3. Disk inventory and SMART checks

The following commands appear in the supplied `pve2` terminal transcript:

```bash
# List disks with model, serial, filesystem, and mount information.
# Do not publish serial numbers from the output.
lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,FSTYPE,MOUNTPOINT

# Inspect persistent disk-by-id names.
# Redact serials before sharing output.
ls -l /dev/disk/by-id/ | grep -E 'WDC|ata-'

# Check SMART health status for each data disk.
smartctl -H /dev/sda
smartctl -H /dev/sdb

# Inspect detailed SMART attributes and error history.
smartctl -a /dev/sda
smartctl -a /dev/sdb

# Start extended drive self-tests (the transcript records both commands).
smartctl -t long /dev/sda
smartctl -t long /dev/sdb

# Check the self-test/SMART capability state.
smartctl -c /dev/sda
smartctl -c /dev/sdb

# smartmontools was checked/installed; it was already current.
apt update
apt install smartmontools -y
```

### Drive health history

- The earlier `pve2` data disk in the second slot reported an extended SMART self-test read failure. That disk was subsequently replaced.
- The replacement disk reported SMART overall-health **PASSED**, but a completed long self-test for that replacement was not captured in the final evidence. **[VERIFY]** run and record a completed extended test before treating it as fully tested.
- SMART "PASSED" is not a guarantee against future failure.
- The second host's RAID 0 has no redundancy. Failure of either member can make the whole array unavailable.

Serial numbers and WWNs are deliberately excluded from this public runbook and its screenshots.

## 4. Build the data-disk RAID and LVM layer

### RAID and LVM concepts — what each layer does

**RAID** combines multiple physical disks into one logical block device. In this lab, Linux software RAID is managed by `mdadm`, and the resulting array is exposed as `/dev/md0`. RAID affects capacity, performance, and (depending on the level) disk-failure tolerance.

| RAID level | How it works | Capacity with the lab disks | Failure tolerance | Lab use |
|---|---|---:|---|---|
| RAID 0 | Stripes data across all disks; no parity or mirror copy | 2 × 1 TB ≈ 2 TB decimal | None. Failure of either member can destroy the whole array | `pve2`, two 1 TB disks |
| RAID 5 | Stripes data and distributed parity across at least three disks | (3 − 1) × 1 TB ≈ 2 TB decimal | Can tolerate one member disk failure | `pve`, three 1 TB disks |

RAID 0 was selected on `pve2` for combined capacity, not protection. RAID 5 on `pve` reserves the equivalent of one disk for distributed parity. RAID is **not a backup**; deletion, filesystem corruption, malware, and host failure still require independent backups.

**LVM (Logical Volume Manager)** is the flexible storage-management layer placed above the RAID device. It allows Linux to allocate logical volumes from a storage pool without mapping a filesystem directly to each physical disk.

- **PV — Physical Volume:** the block device initialized for LVM. Here it is `/dev/md0`.
- **VG — Volume Group:** a storage pool made from one or more PVs. Here it is `vg_hdd`.
- **LV — Logical Volume:** a virtual block device allocated from a VG. Here it is `lv_hdd`.

The complete storage chain is:

```text
Physical HDDs
    ↓
mdadm software RAID (/dev/md0)
    ↓
LVM Physical Volume (PV)
    ↓
LVM Volume Group (VG: vg_hdd)
    ↓
LVM Logical Volume (LV: lv_hdd)
    ↓
ext4 filesystem
    ↓
/mnt/hdd-storage
    ↓
Proxmox Directory storage / NFS export
```

RAID and LVM solve different problems: RAID combines disks and may provide redundancy; LVM allocates and manages logical volumes on top of a block device. LVM by itself does not make RAID 0 redundant.

### Why these commands are used

| Command | Purpose |
|---|---|
| `mdadm --create` | Creates the software RAID array from selected physical disks |
| `pvcreate` | Labels the RAID block device as an LVM physical volume |
| `vgcreate` | Creates the named LVM storage pool |
| `lvcreate` | Allocates a logical volume from the free VG space |
| `mkfs.ext4` | Creates an ext4 filesystem on the LV; formatting is destructive |
| `mount` | Makes the filesystem accessible at a Linux directory |
| `blkid` | Reads filesystem UUIDs used for stable mounting |
| `mdadm --detail` / `cat /proc/mdstat` | Inspects RAID state and member health |
| `pvs`, `vgs`, `lvs` | Inspects the LVM PV, VG, and LV layers |

> **Destructive-command warning:** Array creation, PV/VG/LV creation, and filesystem-format commands are build-time examples. Do not rerun them on the active lab arrays. Re-running them against existing devices can destroy data. Identify disks by model/serial and stable `/dev/disk/by-id/` paths before any new build; do not assume `/dev/sdX` order.


### 4.1 `pve2` — two-disk RAID 0

The following command sequence is the recorded build sequence for `pve2`:

```bash
# Create the two-disk RAID 0 array.
# WARNING: this is a destructive build-time command; do not rerun on an existing array.
mdadm --create /dev/md0 --level=0 --raid-devices=2 --metadata=1.2 /dev/sda /dev/sdb

# Initialize the RAID device as an LVM physical volume.
pvcreate /dev/md0

# Create the data volume group.
vgcreate vg_hdd /dev/md0

# Allocate the free VG space to one logical volume.
lvcreate -l 100%FREE -n lv_hdd vg_hdd

# Create the ext4 filesystem on the logical volume.
# WARNING: formatting destroys existing data on the target LV.
mkfs.ext4 -L HDD-RAID /dev/vg_hdd/lv_hdd

# Mount the filesystem at the data-storage mount point.
mount /dev/vg_hdd/lv_hdd /mnt/hdd-storage
```

The purpose of the LVM commands is the same regardless of whether the lower block device is RAID 0 or RAID 5: `pvcreate` initializes `/dev/md0` for LVM, `vgcreate` names the pool `vg_hdd`, and `lvcreate` allocates the `lv_hdd` logical volume from that pool.

The final observed stack was:

```text
/dev/sda + /dev/sdb
        ↓
/dev/md0 (RAID 0, metadata 1.2)
        ↓
LVM PV: /dev/md0
        ↓
VG: vg_hdd
        ↓
LV: lv_hdd
        ↓
ext4 label: HDD-RAID
        ↓
/mnt/hdd-storage
```

### 4.2 Persistent RAID and filesystem mounting on `pve2`

The following array definition was added to `/etc/mdadm/mdadm.conf`:

```text
ARRAY /dev/md0 metadata=1.2 UUID=<MD_ARRAY_UUID>
```

The actual array UUID is intentionally redacted. The following command was run after updating the mdadm configuration:

```bash
update-initramfs -u -k all
```

The filesystem was also registered in `/etc/fstab` using its filesystem UUID. The recorded configuration shape was:

```text
UUID=<EXT4_FILESYSTEM_UUID> /mnt/hdd-storage ext4 defaults 0 2
```

The exact UUID is omitted. The transcript summary confirms the UUID-based mount entry; the exact shell command used to insert it is **[VERIFY]**.

### 4.3 `pve` — three-disk RAID 5

The exact original RAID 5 creation command was not preserved in the terminal history. The following is an **equivalent reconstruction example only**, based on the verified final array level and three member devices; it is not claimed to be the exact command that was run:

```bash
# EXAMPLE ONLY — destructive; do not run on the existing pve array.
mdadm --create /dev/md0 \
  --level=5 \
  --raid-devices=3 \
  --metadata=1.2 \
  <DISK_1> <DISK_2> <DISK_3>
```

The verified member names at inspection were `/dev/sda`, `/dev/sdc`, and `/dev/sdd`. Placeholders are used so the example cannot be mistaken for a safe command to rerun.

- `--level=5` selects RAID 5 with distributed parity.
- `--raid-devices=3` declares three member disks.
- `--metadata=1.2` selects mdadm metadata format 1.2.
- `/dev/md0` is the resulting software RAID block device.

The verified final state of the `pve` array was:

- Array: `/dev/md0`.
- RAID level: RAID 5.
- Members: `/dev/sda`, `/dev/sdc`, and `/dev/sdd`.
- Metadata: 1.2.
- State at inspection: active, 3 of 3 members active, no failed members.
- LVM: VG `vg_hdd`, LV `lv_hdd`.
- Filesystem: ext4 mounted at `/mnt/hdd-storage`.

**[VERIFY] Exact RAID5 creation command:** the original command line used to create the `pve` RAID5 array was not available in the preserved transcript. It is intentionally not guessed here. Do not copy the RAID0 command above and simply change its level; first confirm the historical device selection and current `mdadm` state.

The final observed RAID5 capacity was approximately 2,000 GB decimal (about 1,862.77 GiB) before filesystem/LVM reporting differences.

## 5. Proxmox Directory storage registration

The host-local ext4 filesystems were registered in Proxmox as Directory storage. The directory storage definitions were configured through the Proxmox UI; no `pvesm add` command was recorded.

| Storage ID | Path | Node restriction | Content |
|---|---|---|---|
| `HDD-RAID` | `/mnt/hdd-storage` | `pve` | ISO, backup, container rootdir, VM images, container templates |
| `HDD-RAID-pve2` | `/mnt/hdd-storage` | `pve2` | Backup, container templates, container rootdir, ISO, VM images |

The entries remain configured as node-local storage. The NFS entries were added later; no old local storage entry was deleted during that change.

## 6. Create and join the Proxmox cluster

The screenshots show the cluster creation and join operations in the Proxmox UI:

1. On `pve`, open **Datacenter → Cluster → Create Cluster**.
2. On `pve2`, use **Join Information** and **Join Cluster** to join the existing cluster.
3. The final cluster view showed two nodes: `pve` and `pve2`, with one vote each.

The exact `pvecm create` / `pvecm add` shell invocations were not captured, so they are not presented as commands used.

A later cluster-status check on 14 December 2026 reported:

- Nodes: 2.
- Expected votes: 2.
- Total votes: 2.
- Quorate: Yes.

No third QDevice was present in that output. With only two votes, a single node outage can leave the surviving node without quorum. This lab's NFS arrangement is not HA or replication.

## 7. Configure NFS on both nodes

### 7.1 Install NFS server and client utilities

These commands were run on both `pve` and `pve2`:

```bash
# Install the NFS server package.
apt install nfs-kernel-server -y

# Check/ensure NFS client utilities are installed.
apt install nfs-common -y
```

The NFS client package was already the newest version on both nodes.

### 7.2 Export each host's local data filesystem

Each server exported its own local `/mnt/hdd-storage` directory to both cluster node addresses. Private addresses are replaced with placeholders:

```text
/mnt/hdd-storage <NODE_1_IP>(rw,sync,no_subtree_check,no_root_squash) <NODE_2_IP>(rw,sync,no_subtree_check,no_root_squash)
```

The export file was edited and checked with:

```bash
vim /etc/exports
cat /etc/exports

# Reload export definitions and list the active exports.
exportfs -ra
exportfs -v
```

The first attempt on `pve` left a leading `#` on the export line; removing it activated the definition. Both hosts' final `exportfs -v` output listed the local data path for both node addresses.

**Security note:** `no_root_squash` was used in this trusted lab configuration. It allows root on an allowed client to perform root-level operations on the export. Restrict the export to trusted hosts and review the UID/GID and access model before extending this configuration to other networks.

### 7.3 Discover and test the peer exports

The following commands were run in opposite directions:

```bash
# From pve, discover the pve2 export.
showmount -e <NODE_2_IP>

# From pve2, discover the pve export.
showmount -e <NODE_1_IP>
```

Temporary mounts were tested and later removed:

```bash
# On pve: temporarily mount the pve2 export.
mkdir -p /mnt/nfs-test-pve2
mount -t nfs <NODE_2_IP>:/mnt/hdd-storage /mnt/nfs-test-pve2
df -h /mnt/nfs-test-pve2
findmnt /mnt/nfs-test-pve2
umount /mnt/nfs-test-pve2
rmdir /mnt/nfs-test-pve2

# On pve2: temporarily mount the pve export.
mkdir -p /mnt/nfs-test-pve
mount -t nfs <NODE_1_IP>:/mnt/hdd-storage /mnt/nfs-test-pve
df -h /mnt/nfs-test-pve
findmnt /mnt/nfs-test-pve
umount /mnt/nfs-test-pve
rmdir /mnt/nfs-test-pve
```

Both temporary mounts succeeded and showed NFSv4.2 in `findmnt`. They were unmounted and their temporary directories were removed.

### 7.4 Register NFS in Proxmox

Using **Datacenter → Storage → Add → NFS**, the following entries were added:

| ID | NFS server | Export | Nodes | Content selected |
|---|---|---|---|---|
| `NFS-PVE-RAID5` | `<NODE_1_IP>` | `/mnt/hdd-storage` | Both | Disk image, ISO, Container template, Backup, Container |
| `NFS-PVE2-RAID0` | `<NODE_2_IP>` | `/mnt/hdd-storage` | Both | Disk image, ISO, Container template, Backup, Container |

No final raw `storage.cfg` stanza was captured in the conversation. The exact GUI values and active status are documented instead.

## 8. Final verification and known gaps

Commands actually run after NFS setup:

```bash
# Verify storage on each node.
pvesm status

# Check Proxmox cluster status (14 Dec 2026).
pvecm status

# Inspect cluster VM resources (14 Dec 2026).
pvesh get /cluster/resources --type vm
```

Verified:
- Both NFS storage IDs were active on both nodes in `pvesm status`.
- The two storage entries were marked Shared and Enabled in the Datacenter storage view.
- From `pve2`, the VM creation wizard listed the shared NFS storages and displayed Debian, Kali Linux, and Ubuntu ISO entries while `NFS-PVE-RAID5` was selected.
- The old Directory storage entries remain in place and remain node-local.

Not yet verified:
- Creating and starting a test VM with its virtual disk on each NFS pool.
- LXC rootdir creation/operation on each NFS pool.
- Writing a backup to each NFS pool and restoring it.
- Reboot persistence of mdadm arrays, mounts, exports, and Proxmox NFS storages.
- Any automatic failover, storage replication, or HA behavior.
- Exact historical command sequence for the pve RAID5 array.
- Exact Proxmox installer settings.

## 9. Safety and repeatability

- Do **not** rerun `mdadm --create`, `pvcreate`, `vgcreate`, `lvcreate`, or `mkfs.ext4` against active production data devices. These are build-time commands and may destroy data when repeated.
- RAID 0 has no disk redundancy. Keep important data backed up independently.
- NFS shared storage does not provide replication or HA.
- The original goal sketch showed one shared five-disk storage pool. The implemented design is two shared NFS pools, one per physical host.
- Check quorum before planned maintenance. The two-node cluster has two votes and no QDevice was shown in the 14 December status output.
- Replace all placeholders locally. Do not commit private IP addresses, internal DNS zones, credentials, hardware serials, or tokens.
