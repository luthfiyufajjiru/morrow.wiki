# Keys, backups and recovery

| File | What it protects | Back it up? |
| --- | --- | --- |
| `/etc/morrow/.morrow.key` (Windows: `%ProgramData%\Morrow\.morrow.key`) | all secured values | **Yes.** Without it, secured values are gone for good |
| `/etc/morrow/.morrow-inbox.key` | inbox submissions waiting to be applied | Optional; `init --enable-inbox` makes a new pair if it is lost (pending submissions are then rejected) |
| `/var/lib/morrow/morrow.db` | apps, variables, grants | Yes |

Only `morrow init` creates the master key. If it goes missing:

- `set-env --secured` fails instead of quietly creating a new key.
- `init` refuses to create a new key while secured variables exist, and lists them. **Restore the key file** to keep them, or run `sudo morrow init --force` to create a new key and delete those variables (it prints which ones to set again).

---
← [Let a pipeline set secrets it cannot read](Let-a-pipeline-set-secrets-it-cannot-read) · [Upgrading](Upgrading) →
