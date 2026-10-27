# Uninstalling

```bash
sudo morrow uninstall --dry-run      # show what would happen, change nothing
sudo morrow uninstall                # stop apps, remove the inbox; keep data
sudo morrow uninstall --purge --backup-key ~/morrow.key.bak   # also delete data
```

| | `uninstall` | `uninstall --purge` |
| --- | --- | --- |
| Stop every running app and its log relay | yes | yes |
| Remove the boot hook (`morrow startup`), the inbox hook, inbox folder, inbox keys and deployers group | yes | yes |
| Delete the database, master key and logs | no: reinstall and `morrow init` resume with your apps and secrets | yes |
| Delete the morrow binary | no: it prints the path to delete, or uninstall the MSI/package | no |

- It asks first: `y` for a plain uninstall; for `--purge` you must type `purge`, after it lists the secured variables that become unrecoverable. `--yes` skips the question (scripts); with no input it aborts.
- `--backup-key <file>` copies the master key to a new file before purging. If the copy fails, nothing is deleted.
- It only deletes Morrow's own files. A folder that may hold other things (`MORROW_HOME`, or the binary's folder for an old install) is removed only if it ends up empty.
- If any app cannot be stopped, nothing is removed. It also refuses while `morrow apply` is running.
- Regular users cannot uninstall a system install. In per-user mode (`MORROW_HOME`) it needs no sudo and only touches that folder.

---
← [Upgrading](Upgrading) · [Troubleshooting](Troubleshooting) →
