# Repository Guidelines

## Structure

`hosts.example` defines the VPS inventory and all operator settings. Copy it to the ignored `hosts` file for a deployment. `playbooks/` contains entry points and `roles/` contains reusable tasks, templates, files, and handlers. Keep deployment instructions in `README.md` and detailed procedures in `docs/`.

## Style

Use two-space YAML indentation, descriptive Ansible task names, and fully qualified module names. Prefer explicit playbook steps, keep operator settings in `hosts.example`, and use handlers for service reloads. Avoid unrelated changes to host policy.

## Validation

Run `mise run check` for Ansible lint and the controller-only inventory checks. Test firewall, SSH, service, and backup changes on disposable Debian 13 hosts according to `docs/VALIDATION.md`.

## Secrets

Keep passwords, private keys, provider credentials, and Restic recovery material outside Git. Store only credential file paths in `hosts`.
