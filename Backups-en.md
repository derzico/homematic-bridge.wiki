# Protected backups

[Deutsch](Backups) | [English](Backups-en)

## Daily server timer

Templates: `ops/systemd/homematic-bridge-backup.service` and `.timer`. Default installation paths are /root/homematic-bridge and /root/homematic-bridge-backups/scheduled; adjust before installation if needed. The server timer runs daily at 03:15 Europe/Berlin and keeps 14 completed backups. Persistent scheduling catches a missed run. No Mac/Codex schedule is needed.

Install both units in /etc/systemd/system, verify them using systemd-analyze, reload systemd, and run the backup service once. Enable the timer only after that service succeeds: `systemctl enable --now homematic-bridge-backup.timer`. Check `systemctl list-timers homematic-bridge-backup.timer` and `systemctl show homematic-bridge-backup.service -p Result -p ExecMainStatus`. To disable: `systemctl disable --now homematic-bridge-backup.timer`.

The service permits writes only to the backup destination and local Unix sockets for Docker metadata; it does not connect to devices or restart the bridge. Failures are visible in systemd/journal; external notifications are not configured. See the [official systemd timer documentation](https://github.com/systemd/systemd/blob/main/man/systemd.timer.xml).

A closed WAL-mode SQLite database without any sidecars may use an immutable read-only fallback when opening it normally would require writing an index. Source identity/size/timestamps and sidecar absence are rechecked afterward; changes abort publication. Active WAL databases never bypass locks or ignore WAL.

## Manual backup and verification

Run the standalone Python 3.11+ tool from the installation:

```sh
python3 ops/backup.py create --root /path/to/homematic-bridge --destination /path/to/protected-backups --keep 14 --container homematic-bridge
python3 ops/backup.py verify /path/to/bridge-backup-....tar.gz.json
```

It copies code, configuration, certificates and persistent data without restarting the bridge or issuing device commands. Git, virtual environments, logs and caches are excluded. SQLite is copied through its read-only backup API, including WAL data. The archive and each file are checksum-verified. Directory mode is 0700, archive/manifest mode is 0600. Concurrent backups are blocked, and retention only prunes this tool's completed pairs after a successful new copy. Old deployment rollback directories are untouched.

Backups contain secrets and are not encrypted: never publish them or use an unprotected destination. Docker runtime metadata is restricted to image ID and build commit; the actual Docker image is not included. A same-container backup protects against update/operator errors, not loss of the Proxmox host/container/disk. Arrange a separate encrypted or Proxmox backup destination explicitly.

Individual file copies and SQLite snapshots are consistent, but the entire running installation is not a single atomic filesystem snapshot. Restore into a private test directory first; do not blindly overwrite live credentials/data. Automatic production restoration and device/siren tests are not offered. Set the actual recurring schedule explicitly for the installation; server-native execution is independent of Mac/Codex, while a Codex automation needs the Mac and SSH connection available.
