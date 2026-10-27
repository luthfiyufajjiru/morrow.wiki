# Upgrading

Replace the binary and run `sudo morrow init` once. Database migrations run automatically on every command. Installs from before Morrow kept data in system folders (data next to the binary, e.g. `/usr/local/bin/morrow.db`) keep working from the old location until that `init`, which moves the database and key to the new folders and copies the logs. Restart running apps afterwards so they write to the new log folder, then delete the old `logs/`.

---
← [Keys, backups and recovery](Keys-backups-and-recovery) · [Uninstalling](Uninstalling) →
