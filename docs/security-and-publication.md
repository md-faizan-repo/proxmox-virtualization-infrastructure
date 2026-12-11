# Security and Public Repository Hygiene

This repository documents infrastructure without exposing access credentials or private network details.

## Never commit

- Proxmox passwords, API tokens, or authentication tickets.
- SSH private keys, certificates containing private keys, or runner registration tokens.
- Unredacted GitLab Runner configuration files.
- `.env` files or CI/CD variable values.
- VPN credentials, firewall secrets, or internal service passwords.
- Private IP-to-hostname mappings, internal DNS zone exports, or company network details.
- Logs or screenshots containing session identifiers, tokens, or personal account information.
- Raw NFS export files or Proxmox storage configuration without reviewing and redacting addresses and internal paths.

## Screenshot checklist

Before uploading:

- Crop account menus and task-history panels if they are not relevant.
- Check browser address bars for management IPs, internal hostnames, or URLs.
- Check for usernames, email addresses, API tokens, session IDs, or private project names.
- Blur or crop sensitive rows; do not rely on a README disclaimer to protect exposed credentials.
- Review VM names and ISO filenames for sensitive business or customer information.
- Add a caption explaining what the screenshot demonstrates and when it was captured.

The original repository screenshot is a cropped historical view. New screenshots documenting NFS must be separately sanitized before publication.

## Safe examples

Use placeholders:

```text
<PROXMOX_NODE>
<NODE_1_IP>
<NODE_2_IP>
<PEER_NODE_IP>
<VM_ID>
<PRIVATE_DNS_SERVER>
<INTERNAL_DOMAIN>
<GITLAB_URL>
<CI_RUNNER_TAG>
```

Placeholders are examples, not valid configuration values.

## NFS publication caution

The NFS export configuration used in this lab includes `no_root_squash`. That allows remote root on an allowed client to act as root against the export. The published example therefore replaces the client addresses with placeholders and should not be copied unchanged into an untrusted network.

Restrict NFS access to trusted host addresses, use appropriate network controls, and review the required UID/GID and permission model before extending the setup.

## Least privilege and operations

- Use named accounts where possible and grant only required permissions.
- Treat Docker daemon access as privileged access.
- Restrict access to runner configuration and credentials.
- Keep host and guest operating systems patched through a tested process.
- Back up important guest data and configuration before high-impact changes.
- Test restores periodically; an untested backup is not a verified recovery path.
- RAID is not a backup. In particular, RAID 0 has no disk-failure redundancy.
