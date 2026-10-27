# Pick an install mode

| | System install | Per-user install |
| --- | --- | --- |
| For | Servers: apps shared by the machine, managed by admins | Your own apps on a workstation, dev boxes |
| Set up with | `sudo morrow init` | `export MORROW_HOME=~/.morrow` then `morrow init` |
| Apps run as | root / Administrator (whoever starts them) | you |
| Data | `/etc/morrow` (key), `/var/lib/morrow` (database), `/var/log/morrow` (logs); Windows: `%ProgramData%\Morrow` | everything in `$MORROW_HOME` |
| Regular users | can read (`list`, `status`, `detail`, `list-env`), cannot change anything | n/a: only you |

```bash
# System install
sudo morrow init

# Per-user install
export MORROW_HOME="$HOME/.morrow"   # put this in your shell profile
morrow init
```

Running `init` again is safe: it keeps the existing key and re-applies file permissions.

**Shell completion.** Tab completes commands, flags, app names and variable names (never values). Set it up once:

```bash
# bash (Linux)
morrow completion bash | sudo tee /etc/bash_completion.d/morrow > /dev/null
# zsh
morrow completion zsh > "${fpath[1]}/_morrow"
# fish
morrow completion fish > ~/.config/fish/completions/morrow.fish
```

```powershell
# PowerShell (Windows): add to your profile
morrow completion powershell | Out-String | Invoke-Expression
```

Open a new shell afterwards. Completion works before `init` and for regular users; it only reads names from the database.

---
[Run your first app](Run-your-first-app) →
