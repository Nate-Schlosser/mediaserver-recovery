# Media server recovery

The Compose files are a reference for service layout, ports, volume mappings and environment variable names. Environment values, env files, commands, health checks and build definitions were omitted. Restore the original definitions from the encrypted Restic repository before deploying. Review mount points and preserve every movie version.

The backup scripts are from `/home/nate/server-backup`. The local Restic repository is `/mnt/bulk-storage/server-recovery/restic`. Its password file must be recoverable from a separate secure location. Keep the password, live configuration, database exports and user files outside GitHub.

See [recovery.md](recovery.md) for the restore procedure.
