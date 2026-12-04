# Architecture and VM Inventory

## Node overview

The Proxmox Datacenter screenshot shows a node named `pve` running Proxmox VE 9.1.1. The left navigation tree and Search view provide the VM, storage, and zone names recorded below.

The screenshot is a point-in-time view. It confirms the inventory entries visible at capture time; it does not prove that every guest is currently running or that every service inside a guest is healthy.

## Virtual machine inventory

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

The IDs are recorded exactly as shown. When adding a guest, document its ID, exact name, purpose, operating system where safe to publish, and whether it is a template or service VM.

## Resource relationships

```mermaid
flowchart TB
    NODE["Proxmox node: pve"]
    NODE --> SVC["Infrastructure services"]
    NODE --> CON["Application workloads"]
    NODE --> K8S["Kubernetes practice"]
    NODE --> TPL["Reusable template"]

    SVC --> DNS["200 · technitium-dns"]
    SVC --> GIT["201 · gitlab-server"]
    SVC --> RUN["202 / 403 · GitLab Runner VMs"]

    CON --> ECL["301 · eclipse"]
    CON --> BETA["401 · docker-beta"]
    CON --> PROD["402 · docker-prod"]

    K8S --> CP["302 · local-k8s-master-1"]
    K8S --> WK["303 · local-k8s-worker-1"]

    TPL --> UB["1000 · ubuntu-template"]
```

These groupings classify VMs by name and lab purpose. They do not represent network connectivity or service dependencies.

## Proxmox objects visible in the screenshot

| Object type | Displayed name |
|---|---|
| Node | `pve` |
| Zone | `localnetwork` |
| Storage | `HDD-RAID` |
| Storage | `local` |
| Storage | `local-lvm` |

The screenshot does not confirm the underlying RAID level, physical disk health, filesystem, or storage backend behind `HDD-RAID`.

## Safe inventory commands

Run on the Proxmox node with an account that has appropriate read permissions:

```bash
# List QEMU virtual machines and their current state.
qm list

# Inspect a VM's status (replace 200 with the target VM ID).
qm status 200

# Read a VM configuration; review before sharing publicly.
qm config 200

# List configured Proxmox storage and usage.
pvesm status
```

Review output before publishing it. VM configuration can contain internal identifiers, paths, bridge names, and other environment-specific details.
