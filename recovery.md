# Media server backup and recovery

Daily at 06:17 UTC, Nate's crontab runs /home/nate/server-backup/nightly. It uses Ubuntu's Restic package in a network-isolated Docker helper. The encrypted repository lives on the three-disk ZFS pool at /mnt/bulk-storage/server-recovery/restic. This is a local recovery copy for SSD loss, contingent on retaining the key. It cannot protect against loss or compromise of the whole server.

**Keep a separate secure copy of /home/nate/server-backup/key in a password manager or offline vault.** The working key is on the SSD. Never put it in this workspace. With a replacement host and the recovered key, use Restic 0.16.4 or compatible and point -r at the repository and -p at the key file. The helper scripts are also in the snapshots.

## Check the job over SSH

    cd ~/server-backup
    cat last-success
    tail nightly.log
    ./repo snapshots
    ./repo check

Run ./nightly manually for an extra backup. Failures go to the system journal under server-backup. Uptime Kuma sends Gmail alerts for a failed nightly run or when 30 hours pass since the last successful run. It checks every minute and retries once. Sunday jobs prune expired data and check the repository. Retention is 14 daily, 8 weekly and 6 monthly points. Keep Docker images 168a88cc61bd and 399babc8b495 available for the helpers. Check the job after Docker cleanup or app migrations.

## Recovery

Use ./repo ls latest to inspect paths. Restore into a new directory on the pool with ./repo restore latest --target /recovery/restore-test --include /exports. The host path is /mnt/bulk-storage/server-recovery/restore-test. Keep it private. Exports include sensitive configuration and database credentials. Stop the affected service before replacing files, save the current state, preserve ownership and verify the result before reopening access.

- /apps maps to /home/nate/docker. Prefer /exports SQLite copies for the eight databases listed in /scripts/sqlite.py. Each path under /exports maps to /home/nate/docker/config. Set the original ownership and set aside old WAL and SHM sidecars before starting.
- The three /exports SQL files are pg_dumpall exports. Restore with psql in isolated fresh PostgreSQL clusters, one per original server. Verify roles and databases before reconnecting the apps.
- /amp maps to /home/amp/.ampdata, /dockhand to the Dockhand volume, /nextcloud to /mnt/ssd/nextcloud/html. /host-etc contains selected system configuration. These are live file backups. Game saves and apps outside the database exports may need crash recovery. Symlink targets outside the backup roots are excluded.
- Excludes the media library, Nextcloud user files on bulk storage, downloads, most host settings, some caches, logs and monitoring data. This is not a full system image or offsite backup.

Two archived Docker images sit beside the repository. To recover one, pipe zstd -dc on its .tar.zst file into docker image load. These archives are outside Restic retention. The former home Hermes archive is separate from this backup.
