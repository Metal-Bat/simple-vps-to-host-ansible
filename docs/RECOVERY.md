# Encrypted configuration backups

The Restic job backs up `/etc`, excluding its own credential directory. Arrange separate backups for application data, user files, or other volumes. Use an off-host repository and keep recovery credentials independently accessible.

## Set up the repository

After applying the VPS baseline, set `vps_backup_enabled: true` in `hosts` and run this from the controller:

```sh
ansible-playbook playbooks/backup-setup.yml --limit vps-01 --ask-become-pass
```

Ansible defaults to `/var/backups/restic` on the VPS and creates the repository there when needed. Set `vps_backup_repository` in `hosts` to use a different path or an off-host Restic backend URL. A local repository is lost if the VPS disk is lost. Configure any storage backend credentials separately.

Ansible prompts for the encryption password on the controller. Use the existing password for an initialized repository and keep a recovery copy of it. The playbook writes root-only credential files, enables the backup timers, and takes a backup. Existing credential files must match the configured location and password.

## Use pre-provisioned credential files

1. On the VPS, configure a root-owned regular file at `/etc/vps-maintenance/repository` with the Restic repository location, and a separate file named `password` in the same directory. Use mode `0600` for both. Supply any backend credentials separately.
2. Initialize the repository if it is new:

   ```sh
   sudo restic --repository-file /etc/vps-maintenance/repository \
     --password-file /etc/vps-maintenance/password init
   ```

3. In `hosts`, set `vps_backup_enabled: true` under `vps.vars`, then run:

   ```sh
   ansible-playbook playbooks/maintenance.yml
   ansible-playbook playbooks/backup.yml
   ```

4. On the VPS, check `sudo journalctl -u vps-backup.service` and confirm the Restic snapshot exists. The service records a successful backup only after Restic completes.

## Rehearse a restore

Use a disposable machine or a private staging directory. List snapshots and restore one to a staging path before selecting files to recover.

```sh
sudo restic --repository-file /etc/vps-maintenance/repository \
  --password-file /etc/vps-maintenance/password snapshots
sudo restic --repository-file /etc/vps-maintenance/repository \
  --password-file /etc/vps-maintenance/password restore latest --target /var/tmp/vps-restore
```

Inspect the restored files, ownership, permissions, and service configuration before applying them. Recreate the Restic credential files from your independent copy.

## Expire older snapshots automatically

After reviewing the deletion preview below, set `vps_backup_retention_enabled: true` in `hosts` and reapply `playbooks/maintenance.yml`. The default Sunday cleanup keeps 7 daily, 4 weekly, and 6 monthly snapshots, plus the most recent snapshot. Restic selects the most recent snapshot within each retained period, so a snapshot can satisfy more than one rule.

The timer runs only with backups enabled and after a successful backup is recorded. It applies the policy to snapshots for the backup host with the `vps-config` tag and `/etc` path. It prunes unreferenced data after removing snapshots. If you share a repository, make sure each VPS uses a distinct hostname or set a unique `vps_backup_host_id`. Keep using the same ID for subsequent backups and retention. Use a repository credential that can delete snapshots. [Restic retention policies](https://restic.readthedocs.io/en/stable/060_forget.html)

Preview what would be removed on the VPS. Replace the host ID with your configured `vps_backup_host_id` if you set one.

```sh
sudo restic --repository-file /etc/vps-maintenance/repository \
  --password-file /etc/vps-maintenance/password forget \
  --host "$(hostname)" --tag vps-config --path /etc \
  --keep-last 1 --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --dry-run
```

After enabling the timer, inspect the job with `sudo journalctl -u vps-backup-retention.service`. The configuration backup covers `/etc`. Docker volumes and the K3s datastore need their own backups.
