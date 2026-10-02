# Protected backups

[Deutsch](Backups) | [English](Backups-en)

Run the standalone Python 3.11+ tool from the installation:

```sh
python3 ops/backup.py create --root /path/to/homematic-bridge --destination /path/to/protected-backups --keep 14 --container homematic-bridge
python3 ops/backup.py verify /path/to/bridge-backup-....tar.gz.json
```

It copies code, configuration, certificates and persistent data without restarting the bridge or issuing device commands. Git, virtual environments, logs and caches are excluded. SQLite is copied through its read-only backup API, including WAL data. The archive and each file are checksum-verified. Directory mode is 0700, archive/manifest mode is 0600. Concurrent backups are blocked, and retention only prunes this tool's completed pairs after a successful new copy. Old deployment rollback directories are untouched.

Backups contain secrets and are not encrypted: never publish them or use an unprotected destination. Docker runtime metadata is restricted to image ID and build commit; the actual Docker image is not included. A same-container backup protects against update/operator errors, not loss of the Proxmox host/container/disk. Arrange a separate encrypted or Proxmox backup destination explicitly.

Individual file copies and SQLite snapshots are consistent, but the entire running installation is not a single atomic filesystem snapshot. Restore into a private test directory first; do not blindly overwrite live credentials/data. Automatic production restoration and device/siren tests are not offered. Set the actual recurring schedule explicitly for the installation; server-native execution is independent of Mac/Codex, while a Codex automation needs the Mac and SSH connection available.
