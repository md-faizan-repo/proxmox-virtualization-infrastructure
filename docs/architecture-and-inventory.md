# Architecture and VM Inventory

## Current node overview — 11 December 2026

The lab contains two Proxmox VE 9.1.1 nodes in the cluster. Their private management addresses are intentionally omitted from this public document.

| Node label | Proxmox version | Local disk pool | Shared NFS storage ID |
|---|---|---|---|
| `pve` | 9.1.1 | 3-disk RAID 5; approximately 1.8 TiB usable | `NFS-PVE-RAID5` |
| `pve2` | 9.1.1 | 2-disk RAID 0; approximately 1.8 TiB usable | `NFS-PVE2-RAID0` |

Both nodes export their local `/mnt/hdd-storage` filesystem over NFS. Each export is registered in Proxmox as a shared NFS storage and is accessible from both nodes. The storage pools remain separate; no filesystem aggregation or RAID spanning the two hosts has been configured.

```mermaid
flowchart TB
    A["Proxmox node: pve"]
    B["Proxmox node: pve2"]
    C["Local RAID 5 pool<br/>3 disks"]
    D["Local RAID 0 pool<br/>2 disks"]
    E["NFS-PVE-RAID5"]
    F["NFS-PVE2-RAID0"]

    A --> C --> E
    B --> D --> F
    A --> F
    B --> E
```

This is an access diagram, not an HA or replication diagram. When the exporting host is offline, its local pool is not available over NFS to either node.

## Earlier inventory snapshot — 4 December 2026

The historical Proxmox screenshot in `screenshots/proxmox-datacenter-overview.jpg` showed node `pve` and the guest inventory below. It is retained to preserve the original lab history. The image predates the current two-node NFS storage state.

## Virtual machine inventory (historical capture)

| VM ID | VM name | Documented purpose |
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

These IDs and names are retained from the prior capture. Current runtime state and service health must be checked in the live UI or with Proxmox commands.

## Storage definitions: old and current

| Storage ID | Type | Node scope / observed state on 11 Dec 2026 |
|---|---|---|
| `HDD-RAID` | Directory | Node-local to `pve`; active on `pve`, disabled on `pve2` |
| `HDD-RAID-pve2` | Directory | Node-local to `pve2`; active on `pve2`, disabled on `pve` |
| `NFS-PVE-RAID5` | NFS | Shared; active on both nodes |
| `NFS-PVE2-RAID0` | NFS | Shared; active on both nodes |

The original directory storage entries were not deleted. This avoids silently discarding storage definitions that may still be referenced by existing VM disks, container root filesystems, ISO images, backups, or templates. Review actual usage before modifying them.

## Safe inventory commands

Run on a Proxmox node with appropriate permissions:

```bash
# List QEMU virtual machines and their current state.
qm list

# Inspect an individual VM state.
qm status <VMID>

# Read a VM configuration; review before sharing publicly.
qm config <VMID>

# List configured Proxmox storage and usage.
pvesm status
```

Review command output before publishing. VM configuration can contain internal identifiers, paths, bridge names, and other environment-specific details.
