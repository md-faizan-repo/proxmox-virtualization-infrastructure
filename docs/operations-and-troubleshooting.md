# Operations and Troubleshooting

A repeatable checklist for routine VM and infrastructure operations in the Proxmox lab.

## Before changing a VM

1. Confirm the target VM ID and name in the Proxmox interface.
2. Confirm its purpose and whether it supports another service.
3. Check current state and recent task output.
4. Review storage availability and recent backup status where applicable.
5. Make one change at a time and record the outcome.

## VM inspection

```bash
# List VMs and current state.
qm list

# Check a VM (replace the placeholder locally).
qm status <VMID>

# Read a VM configuration.
qm config <VMID>

# Review recent system warnings.
journalctl -p warning -n 100 --no-pager
```

Replace `<VMID>` locally; do not include it as a literal command argument.

## Guest-level checks

Run inside the Linux guest:

```bash
# Check uptime and load.
uptime

# Inspect memory usage.
free -h

# Inspect filesystem usage.
df -hT

# Inspect block devices.
lsblk

# Check failed systemd units.
systemctl --failed

# Review recent system messages.
sudo journalctl -p warning -n 100 --no-pager
```

## Network troubleshooting

1. Check interface state with `ip -br address`.
2. Check the default route with `ip route`.
3. Check DNS resolution with `getent hosts example.com`.
4. Test connectivity to an approved endpoint.
5. Check the destination service and listening port.
6. Review host and guest firewall rules where authorized.

Do not publish real private addresses, hostnames, or firewall configuration.

## Storage and NFS troubleshooting

1. Inspect Proxmox storage status with `pvesm status`.
2. Check guest filesystem usage with `df -hT`.
3. Check block-device relationships with `lsblk`.
4. For LVM, inspect `pvs`, `vgs`, and `lvs`.
5. Inspect NFS mounts with `findmnt -t nfs,nfs4`.
6. Inspect local exports with `exportfs -v`.
7. Query a peer export with `showmount -e <NFS_SERVER>`.
8. Review relevant task output and system logs.
9. Do not resize, remove, or repair storage without a verified backup and a recovery plan.

Remember that a node-hosted NFS export depends on the exporting node being online. Shared registration does not provide replication or automatic failover.

## Controlled reboot of a two-node Proxmox cluster

Do not reboot both nodes simultaneously as a routine maintenance action. Reboot one node at a time:

1. Confirm no critical guest workload depends on the node being rebooted and arrange graceful guest shutdown or migration as appropriate.
2. Run `pvecm status` and confirm current quorum, expected votes, and whether a QDevice is configured and online. The QDevice status for this lab is currently **[VERIFY]**.
3. Do not assume that rebooting one node is harmless: a two-node cluster without an online QDevice can lose quorum when either node is unavailable. Resolve the quorum/maintenance plan before proceeding.
4. Reboot only one node at a time using the approved maintenance process; never reboot both simultaneously as a normal rolling-maintenance step.
5. Wait for the first node to return; verify node membership, quorum, network, NFS exports, `pvesm status`, and guest health.
6. Proceed with the second node only after the first node is healthy and the cluster is stable.

**Important dependency:** If the host exporting an NFS pool is rebooted, that pool is unavailable to both nodes during the outage. Plan guest shutdown or placement accordingly. Do not treat NFS shared storage alone as HA.

The following is a recommended pre-maintenance inspection command; it was not run in the 11 December change:

```bash
# Check cluster quorum and QDevice vote status before maintenance.
pvecm status
```

The commands in this subsection are procedural guidance, not commands recorded as executed in the 11 December change.

## VM lifecycle operations

Use the Proxmox UI for normal start, shutdown, and reboot operations. Confirm the target VM first. Prefer graceful guest shutdown; use forced stop only when the guest is unresponsive and consequences are understood.

## Incident notes template

Record the date/time and timezone, sanitized VM ID/name, symptom, checks and commands, confirmed root cause, remediation, validation, prevention, and sanitized screenshots or logs.
