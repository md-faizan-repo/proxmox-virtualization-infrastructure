<div align="center">

# Proxmox Virtualization & Infrastructure Lab

**A practical infrastructure operations environment built on Proxmox VE**

Linux · Virtualization · Storage · Networking · DNS · CI/CD Infrastructure

</div>

---

## Overview

This repository documents a self-hosted Proxmox VE environment used to operate Linux virtual machines and supporting infrastructure services for system administration and DevOps practice.

The lab brings together virtual machines for private DNS, GitLab, CI/CD runners, Docker workloads, Kubernetes practice, and reusable VM templates. The repository focuses on the way the environment is organized and operated: VM inventory, storage objects, networking references, runner operations, and troubleshooting.

> **Scope:** This project documents the virtualization and infrastructure environment. It deliberately excludes hardware specifications, private IP addresses, credentials, tokens, private keys, and sensitive network configuration.

## Proxmox Datacenter — Real Environment Reference

The following is a real screenshot from the Proxmox VE interface. It shows the node view, VM inventory, storage entries, and the `localnetwork` zone as they appeared when captured. The task-history panel and account controls have been cropped out.

![Proxmox Datacenter overview showing the node, VM inventory, storage entries and localnetwork zone](screenshots/proxmox-datacenter-overview.jpg)

*Reference captured on 4 December 2026. This is a point-in-time view; VM states, resource usage, and names may change as the lab evolves.*

## Environment Inventory

The VM IDs and names below are transcribed from the screenshot. The role descriptions are based on the VM names and known lab use; they should not be interpreted as proof that every service is currently running.

| VM ID | VM name | Lab purpose |
|---:|---|---|
| 200 | `technitium-dns` | Private DNS service |
| 201 | `gitlab-server` | GitLab server |
| 202 | `gitlab-runner` | CI/CD runner environment |
| 301 | `eclipse` | General-purpose lab VM; workload details are not specified here |
| 302 | `local-k8s-master-1` | Kubernetes control-plane practice node |
| 303 | `local-k8s-worker-1` | Kubernetes worker practice node |
| 401 | `docker-beta` | Docker-based beta workload environment |
| 402 | `docker-prod` | Docker-based production-like lab environment |
| 403 | `gitlab-runner-2` | Additional GitLab Runner environment |
| 1000 | `ubuntu-template` | Ubuntu VM template for repeatable provisioning |

The screenshot also shows the Proxmox node `pve`, a zone entry named `localnetwork`, and storage entries named `HDD-RAID`, `local`, and `local-lvm`.

## High-Level Resource Map

This diagram represents the resources visible in the Proxmox inventory. It is an inventory map, **not** a network traffic diagram.

```mermaid
flowchart TB
    PVE["Proxmox VE node: pve"]

    PVE --> DNS["VM 200<br/>Technitium DNS"]
    PVE --> GIT["VM 201<br/>GitLab Server"]
    PVE --> RUN1["VM 202<br/>GitLab Runner"]
    PVE --> LAB["VM 301<br/>Eclipse"]
    PVE --> K8SCP["VM 302<br/>Kubernetes master practice"]
    PVE --> K8SW["VM 303<br/>Kubernetes worker practice"]
    PVE --> BETA["VM 401<br/>Docker Beta"]
    PVE --> PROD["VM 402<br/>Docker Prod"]
    PVE --> RUN2["VM 403<br/>GitLab Runner 2"]
    PVE --> TEMPLATE["VM 1000<br/>Ubuntu template"]

    PVE --> STORAGE["Storage entries<br/>HDD-RAID · local · local-lvm"]
    PVE --> ZONE["Zone entry<br/>localnetwork"]
```

## What This Lab Covers

### Virtual Machine Operations
- Create, configure, start, stop, and inspect Linux virtual machines.
- Separate reusable VM templates from service-specific guests.
- Allocate VM resources according to workload requirements.
- Review VM state and configuration before making changes.

### Linux Infrastructure
- Administer Debian and Ubuntu guests.
- Manage SSH access, systemd services, packages, logs, and filesystem usage.
- Troubleshoot service availability and guest-level connectivity.
- Keep guest configuration documented and reproducible.

### Storage Management
- Review Proxmox storage objects and their availability.
- Understand the relationship between Proxmox storage definitions and guest disks.
- Practice LVM-backed guest storage management.
- Validate storage status before provisioning or changing VM disks.

### Networking and DNS
- Operate private DNS for lab services.
- Review Proxmox network objects and guest connectivity.
- Troubleshoot name resolution, routes, interfaces, and service reachability.
- Keep internal addressing and DNS records out of public documentation.

### CI/CD Infrastructure
- Operate dedicated GitLab Runner virtual machines.
- Register and validate runners.
- Execute CI/CD jobs in the lab environment.
- Use runner logs and job output to investigate execution and Docker build issues.

### Container and Kubernetes Workloads
- Provide virtualized environments for Docker-based workloads.
- Maintain separate lab environments for beta and production-like exercises.
- Provide Kubernetes practice guests for control-plane and worker-node activities.

## Documentation

| Document | Contents |
|---|---|
| [Architecture and VM Inventory](docs/architecture-and-inventory.md) | Node overview, VM inventory, and resource roles |
| [Storage and Networking](docs/storage-and-networking.md) | Storage objects, zone reference, and safe verification commands |
| [GitLab Runner Operations](docs/gitlab-runner.md) | Runner checks, service operations, and troubleshooting |
| [Operations and Troubleshooting](docs/operations-and-troubleshooting.md) | VM, Linux, storage, network, and log inspection |
| [Security and Publication Checklist](docs/security-and-publication.md) | Safe handling of secrets and screenshots |
| [Contributing / Updating the Lab Notes](docs/updating-this-documentation.md) | How to keep the inventory and evidence current |

## Operational Principles

- Verify the target VM ID and name before every lifecycle operation.
- Keep templates separate from service VMs.
- Make changes in a controlled order and verify the result.
- Use read-only inspection commands before applying configuration changes.
- Keep passwords, runner tokens, SSH private keys, API tokens, and environment files out of Git.
- Record the date and context of screenshots because VM state and resource usage are time-sensitive.
- Use lab labels such as `docker-prod` as environment names; do not imply public production hosting unless that is accurate.

## Repository Structure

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
│   └── updating-this-documentation.md
└── screenshots/
    └── proxmox-datacenter-overview.jpg
```

---

**Maintainer:** [Mohammed Faizan](https://github.com/md-faizan-repo)  
**Focus:** Proxmox VE · Linux Infrastructure · Virtualization · Networking · DNS · CI/CD Operations
