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

## Screenshot checklist

Before uploading:

- Crop account menus and task-history panels if they are not relevant.
- Check UI/browser details for internal hostnames or public IPs.
- Check for usernames, email addresses, API tokens, session IDs, or private project names.
- Blur or crop sensitive rows; do not rely on a README disclaimer to protect exposed credentials.
- Add a caption explaining what the screenshot demonstrates and when it was captured.

The reference screenshot in this repository is cropped to show the Proxmox node inventory, VM names, storage labels, and zone entry. It omits the lower task-history panel and top-right account controls.

## Safe examples

Use placeholders:

```text
<PROXMOX_NODE>
<VM_ID>
<PRIVATE_DNS_SERVER>
<INTERNAL_DOMAIN>
<GITLAB_URL>
<CI_RUNNER_TAG>
```

Placeholders are examples, not valid configuration values.

## Least privilege and operations

- Use named accounts where possible and grant only required permissions.
- Treat Docker daemon access as privileged access.
- Restrict access to runner configuration and credentials.
- Keep host and guest operating systems patched through a tested process.
- Back up important guest data and configuration before high-impact changes.
- Test restores periodically; an untested backup is not a verified recovery path.
