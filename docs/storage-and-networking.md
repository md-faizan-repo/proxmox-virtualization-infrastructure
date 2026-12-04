# Storage and Networking

This document records storage and network objects visible in the Proxmox Datacenter screenshot and provides safe checks for verifying their actual configuration.

## Objects visible in the interface

| Type | Name shown | What the screenshot confirms |
|---|---|---|
| Storage | `HDD-RAID` | A Proxmox storage entry with this label is shown |
| Storage | `local` | A local storage entry is shown |
| Storage | `local-lvm` | A local storage entry is shown |
| Zone | `localnetwork` | A zone entry associated with node `pve` is shown |

The display name does not identify the storage backend or network design. Do not infer RAID level, disk health, volume group layout, thin-pool settings, bridge membership, VLAN IDs, or subnets from this screenshot.

## Verify storage configuration

Use read-only inspection first:

```bash
# Show configured Proxmox storage and usage.
pvesm status

# Display Proxmox storage definitions.
# Sanitize paths and identifiers before sharing output.
cat /etc/pve/storage.cfg

# Show block devices and their relationships.
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS

# Display filesystem usage.
df -hT
```

For LVM-backed storage:

```bash
# List physical volumes.
pvs

# List volume groups.
vgs

# List logical volumes and their attributes.
lvs -a -o +devices
```

Only document the verified storage type, allocation model, and redundancy configuration after checking the live system.

## Verify networking

The screenshot shows a zone named `localnetwork`; it does not reveal the network topology. Check live configuration before adding a topology diagram:

```bash
# List network interfaces and addresses.
ip -br address

# Show routes.
ip route

# Show Linux bridges and their ports.
bridge link

# Show VLAN information where supported.
bridge vlan show

# Read Proxmox host network configuration.
# Sanitize addresses, interface names, VLANs, and comments before publication.
cat /etc/network/interfaces
```

For Proxmox SDN, inspect the Datacenter SDN view and applicable zone, VNet, and subnet objects. Do not publish internal IP ranges, DNS records, or firewall rules without deliberate sanitization.

## DNS validation

From a Linux guest:

```bash
# Inspect the guest resolver configuration.
resolvectl status

# Query a public test name using the configured resolver.
getent hosts example.com

# Query a chosen resolver only when its address is safe to expose.
# Replace the placeholder locally; do not commit private addresses.
# dig @<DNS_SERVER_IP> example.com
```

## Documentation checklist

Before updating this file, verify the storage backend and content types, the actual VM disk mapping, the bridge and SDN zone/VNet relationship, VLAN/firewall use, and DNS reachability. Document confirmed facts only.
