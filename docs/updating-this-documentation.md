# Updating This Documentation

Keep this repository aligned with the real Proxmox environment.

## When adding or changing a VM

Update the inventory with:

- VM ID and exact Proxmox name.
- Purpose and owning service.
- Guest OS/version, if safe to publish.
- Storage references at a high level.
- Network role without private IP details.
- Whether it is a template, test guest, or long-running service VM.

Do not publish passwords, private IPs, tokens, or unredacted configuration.

## When documenting storage or networking changes

- Record the date and the before/after state.
- Distinguish node-local storage from Proxmox shared storage.
- Record RAID layout only after verifying the actual array.
- Keep separate NFS exports and storage pools clearly identified; do not imply they form one filesystem.
- Record whether a task was configured, verified, tested after reboot, or tested for restore.
- Do not describe NFS shared storage as replication or HA unless those capabilities have separately been configured and tested.
- Preserve old storage definitions and history until dependencies have been inspected.

## When adding a screenshot

1. Capture only the relevant UI area.
2. Crop account controls, task history, browser URL, and unrelated panels.
3. Review visible hostnames, project names, and identifiers.
4. Save the sanitized image under `screenshots/`.
5. Add a Markdown image link and caption.
6. Include the capture date if VM state or resource usage is relevant.

## Suggested commit messages

- `docs: update Proxmox VM inventory`
- `docs: document storage verification`
- `docs: add sanitized network reference`
- `docs: record GitLab Runner troubleshooting`
- `docs: document two-node NFS storage`

## Validation before publishing

- Verify VM IDs and names against the current Proxmox UI.
- Verify storage and network details against the live configuration.
- Ensure all referenced paths exist.
- Search staged changes for secrets and private network details.
- Review the Git diff before pushing.
- Confirm screenshots have been redacted before adding them.
