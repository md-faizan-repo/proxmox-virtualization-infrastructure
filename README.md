<div align="center">

# Proxmox Virtualization & Infrastructure Lab

**A practical infrastructure operations environment built on Proxmox VE**

Linux · Virtualization · Storage · Networking · DNS · CI/CD Infrastructure

</div>

---

## Overview

This repository documents a self-hosted Proxmox VE lab used for Linux system administration, virtualization, storage, networking, DNS, and DevOps practice.

The environment now contains two Proxmox VE 9.1.1 nodes in a cluster. Each node retains its own local disk pool, and both pools are exported over NFS and registered as shared Proxmox storage so either node can access both NFS-backed pools.

The lab also contains guests used for private DNS, GitLab, CI/CD runners, Docker workloads, Kubernetes practice, and reusable VM templates. Guest names and IDs below are inventory references, not proof that every guest is currently running or that every service is healthy.

> **Publication scope:** Private addresses, internal DNS names, credentials, tokens, keys, and sensitive network configuration are intentionally omitted. Node and storage labels are retained where useful for understanding the architecture.

## Current architecture — 11 December 2026

| Node | Proxmox version | Local disk pool | Shared NFS storage ID |
|---|---|---|---|
| `pve` | 9.1.1 | 3-disk RAID 5, approximately 1.8 TiB usable | `NFS-PVE-RAID5` |
| `pve2` | 9.1.1 | 2-disk RAID 0, approximately 1.8 TiB usable | `NFS-PVE2-RAID0` |

Both NFS storage IDs are configured as shared storage and were reported active by `pvesm status` on both nodes. The two NFS pools remain separate filesystems; they are **not** one merged volume or a single RAID set.

### Shared storage map

```mermaid
flowchart TB
    PVE["Proxmox node: pve"]
    PVE2["Proxmox node: pve2"]

    RAID5["Local pool on pve<br/>3 disks · RAID 5"]
    RAID0["Local pool on pve2<br/>2 disks · RAID 0"]

    NFS5["NFS-PVE-RAID5<br/>Shared Proxmox storage"]
    NFS0["NFS-PVE2-RAID0<br/>Shared Proxmox storage"]

    PVE --> RAID5 --> NFS5
    PVE2 --> RAID0 --> NFS0
    PVE --> NFS0
    PVE2 --> NFS5
```

The diagram shows the NFS storage access relationships. It does not imply automatic failover, storage replication, or high availability. If a node hosting an exported filesystem is unavailable, that node's NFS pool is unavailable to both nodes until the export is restored.

## Storage status verified

On 11 December 2026, `pvesm status` on both nodes showed:

| Storage ID | Backend | pve | pve2 | Shared |
|---|---|---|---|---|
| `NFS-PVE-RAID5` | NFS | Active | Active | Yes |
| `NFS-PVE2-RAID0` | NFS | Active | Active | Yes |
| `HDD-RAID` | Directory (node-local) | Active | Disabled | No |
| `HDD-RAID-pve2` | Directory (node-local) | Disabled | Active | No |

The node-local directory storage definitions were retained during this change. They have not been removed or migrated. Existing VM disks and other data should be reviewed before changing or deleting those definitions.

A practical ISO availability check was also completed from the `pve2` VM creation wizard: the ISO selection list displayed ISO files while the selected storage was `NFS-PVE-RAID5`. This confirms the shared ISO content was visible from the second node at the time of the screenshot.

## Historical reference — 4 December 2026

The earlier repository screenshot remains as a historical point-in-time view of the original single-node inventory and storage labels:

![Historical Proxmox Datacenter overview](screenshots/proxmox-datacenter-overview.jpg)

*Captured 4 December 2026. This image predates the two-node shared-NFS configuration documented above and should not be read as the current storage topology.*

## Lab proof screenshots

The repository now includes sanitized UI evidence for the two-node cluster, physical-disk inventory, local storage, both shared NFS pools, and ISO visibility from the second node. See the [Evidence Gallery](docs/evidence-gallery.md) for captions and context.

## Environment inventory

The VM IDs and names below are retained from the earlier inventory capture. The role descriptions are based on names and known lab use; they do not prove current runtime state.

| VM ID | VM name | Lab purpose |
|---:|---|---|
| 200 | `technitium-dns` | Private DNS service |
| 201 | `gitlab-server` | GitLab server |
| 202 | `gitlab-runner` | CI/CD runner environment |
| 301 | `eclipse` | General-purpose lab VM; workload details not specified |
| 302 | `local-k8s-master-1` | Kubernetes control-plane practice node |
| 303 | `local-k8s-worker-1` | Kubernetes worker practice node |
| 401 | `docker-beta` | Docker-based beta workload environment |
| 402 | `docker-prod` | Docker-based production-like lab environment |
| 403 | `gitlab-runner-2` | Additional GitLab Runner environment |
| 1000 | `ubuntu-template` | Ubuntu VM template |

## What this lab covers

### Virtualization and Linux infrastructure
- Create, configure, inspect, and operate Linux virtual machines.
- Maintain reusable VM templates and service-specific guests.
- Manage Linux packages, SSH, systemd, logs, filesystems, and services.

### Storage
- Local RAID-backed disk pools, LVM logical volumes, and ext4 filesystems.
- NFS exports and shared Proxmox storage definitions.
- Storage status and content availability verification.
- Storage safety, backup planning, and node-local versus shared storage distinctions.

### Networking and DNS
- Private DNS for lab services.
- Proxmox network objects and guest connectivity.
- Name resolution, routes, interfaces, and reachability troubleshooting.
- Sanitized internal network documentation.

### CI/CD, containers, and Kubernetes
- GitLab Runner VM operations and CI/CD job execution.
- Docker workload environments and image builds.
- Kubernetes control-plane and worker-node practice environments.

## Documentation

| Document | Contents |
|---|---|
| [Architecture and VM Inventory](docs/architecture-and-inventory.md) | Two-node topology, preserved guest inventory, and scope |
| [Proxmox VE Build and Storage Runbook](docs/proxmox-build-runbook.md) | Platform setup notes, disk checks, RAID/LVM build sequence, cluster, NFS, and validation |
| [Evidence Gallery](docs/evidence-gallery.md) | Sanitized screenshots from the lab build and shared-storage verification |
| [Storage and Networking](docs/storage-and-networking.md) | Local RAID pools, NFS exports, shared storage IDs, and verification |
| [GitLab Runner Operations](docs/gitlab-runner.md) | Runner checks and troubleshooting |
| [Operations and Troubleshooting](docs/operations-and-troubleshooting.md) | VM, Linux, storage, network, NFS, and reboot checks |
| [Security and Publication Checklist](docs/security-and-publication.md) | Secret handling and screenshot review |
| [Contributing / Updating the Lab Notes](docs/updating-this-documentation.md) | How to keep the inventory and evidence current |
| [11 December 2026 NFS Change Runbook](docs/nfs-shared-storage-change-2026-12-11.md) | Historical change summary, executed commands, config snippets, verification, and evidence plan |

## Operational principles

- Verify the target node, VM ID, storage ID, and current state before changing anything.
- Use read-only checks before configuration changes.
- Keep the two NFS pools distinct; do not describe them as one combined filesystem.
- Do not remove the old node-local storage entries until their VM disk and file usage is understood.
- Keep independent backups, especially for data stored on the RAID 0 pool.
- NFS sharing does not itself provide storage replication or VM high availability.
- Keep passwords, tokens, keys, runner configuration, and private network details out of Git.
- Use labels such as `docker-prod` as lab names, not as claims of public production hosting.

## Repository structure

```text
proxmox-virtualization-infrastructure/
├── README.md
├── .gitignore
├── docs/
│   ├── architecture-and-inventory.md
│   ├── storage-and-networking.md
│   ├── gitlab-runner.md
│   ├── operations-and-troubleshooting.md
│   ├── security-and-publication.md
│   ├── updating-this-documentation.md
│   └── nfs-shared-storage-change-2026-12-11.md
└── screenshots/
    ├── proxmox-datacenter-overview.jpg
    ├── 01-two-node-cluster-membership.jpg
    ├── 02-pve2-node-summary.jpg
    ├── 03-pve2-physical-disk-inventory.jpg
    ├── 04-local-directory-storage-before-nfs.jpg
    ├── 05-two-shared-nfs-storages.jpg
    ├── 06-iso-visible-from-second-node.jpg
    └── 07-original-storage-design-goal.jpg
    ├── 01-two-node-cluster-membership.jpg
    ├── 02-pve2-node-summary.jpg
    ├── 03-pve2-physical-disk-inventory.jpg
    ├── 04-local-directory-storage-before-nfs.jpg
    ├── 05-two-shared-nfs-storages.jpg
    ├── 06-iso-visible-from-second-node.jpg
    └── 07-original-storage-design-goal.jpg
```

---

**Maintainer:** [Mohammed Faizan](https://github.com/md-faizan-repo)  
**Focus:** Proxmox VE · Linux Infrastructure · Virtualization · Storage · Networking · DNS · CI/CD Operations
