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

## Validation before publishing

- Verify VM IDs and names against the current Proxmox UI.
- Verify storage and network details against the live configuration.
- Ensure all referenced paths exist.
- Search staged changes for secrets and private network details.
- Review the Git diff before pushing.
