# GitLab Runner Operations

The Proxmox inventory screenshot shows two guests named `gitlab-runner` (VM 202) and `gitlab-runner-2` (VM 403). Their names indicate intended roles, but the screenshot does not show registration state, executor configuration, tags, or job history.

Use the checks below on the relevant guest. Never publish runner tokens or the contents of its configuration file.

## Service and version checks

```bash
# Check the installed runner version.
gitlab-runner --version

# Check the systemd service state.
sudo systemctl status gitlab-runner

# Review runner service logs.
sudo journalctl -u gitlab-runner -n 100 --no-pager

# Follow runner logs while investigating a job.
sudo journalctl -u gitlab-runner -f
```

## Registration and connectivity checks

```bash
# Verify registered runners with GitLab.
sudo gitlab-runner verify

# List local runner registrations.
# Do not publish unredacted output.
sudo gitlab-runner list
```

A successful `gitlab-runner verify` shows that the runner can contact GitLab with its configured credentials. It does not guarantee that a particular CI job will succeed.

## Shell executor considerations

- Jobs execute commands on the runner host under the runner service account.
- Required tools must be installed on the runner host.
- File permissions and access to the Docker daemon must be reviewed.
- Shell-executor jobs are not isolated containers.
- Runner tags in `.gitlab-ci.yml` must match the tags configured for the runner.

For Docker-enabled Shell workflows, validate that Docker CLI tools and the daemon are available to the runner account. Avoid broadening socket permissions as a shortcut; Docker daemon access is privileged.

## Troubleshooting order

1. Check `systemctl status gitlab-runner`.
2. Review `journalctl -u gitlab-runner`.
3. Run `gitlab-runner verify`.
4. Confirm the runner is online and not paused in GitLab.
5. Confirm job tags match an eligible runner.
6. Check required commands and `PATH`.
7. Inspect service-account permissions.
8. Re-run a small, non-sensitive test job.

## Secret handling

Never commit `/etc/gitlab-runner/config.toml`, registration tokens, authentication tokens, private keys, or CI variable values. Use sanitized examples with placeholders only.
