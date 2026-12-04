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

## Storage troubleshooting

1. Inspect Proxmox storage status with `pvesm status`.
2. Check guest filesystem usage with `df -hT`.
3. Check block-device relationships with `lsblk`.
4. For LVM, inspect `pvs`, `vgs`, and `lvs`.
5. Review relevant task output and system logs.
6. Do not resize, remove, or repair storage without a verified backup and a recovery plan.

## VM lifecycle operations

Use the Proxmox UI for normal start, shutdown, and reboot operations. Confirm the target VM first. Prefer graceful guest shutdown; use forced stop only when the guest is unresponsive and consequences are understood.

## Incident notes template

Record the date/time and timezone, sanitized VM ID/name, symptom, checks and commands, confirmed root cause, remediation, validation, prevention, and sanitized screenshots or logs.
