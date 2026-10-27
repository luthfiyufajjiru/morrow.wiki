# Let a pipeline set secrets it cannot read

A deploy pipeline often needs to rotate a secret (`API_TOKEN`) without being an admin, and should not be able to read secrets back. Morrow's **inbox** does this:

1. The pipeline encrypts the value with the install's **public** key and drops it in a write-only folder. It cannot decrypt it again, list the folder or read anyone's files.
2. An admin process (`morrow apply`, run automatically by a systemd unit or scheduled task) checks **who wrote the file** (the OS records the owner; it cannot be faked), that this user was **granted** that variable of that app, and that the value has the **granted format**. Then it stores the value encrypted with the master key, like `set-env --secured`, and restarts the app if asked.

### Admin: one-time setup

```bash
# 1. Enable the inbox (creates the folder, a key pair, the 'morrow-deploy' group
#    and the auto-apply hook). On Windows the group is "Morrow Deployers".
sudo morrow init --enable-inbox

# 2. Put the pipeline's account in the group (it must log in again afterwards)
sudo usermod -aG morrow-deploy ci                     # Windows: net localgroup "Morrow Deployers" ci /add

# 3. Grant exactly the variables it may set, per app, with a value format
sudo morrow grant ci --app api --vars API_TOKEN,STRIPE_KEY            # format: token (default)
sudo morrow grant ci --app api --vars LOG_LEVEL --format 'enum:info|warn|error'
sudo morrow grant ci --app api --vars UPSTREAM_URL --format url

morrow grants                                        # who may set what
sudo morrow revoke ci --app api --vars STRIPE_KEY    # or without --vars: everything for that app
```

**Auto-apply.** On Linux with systemd, `init --enable-inbox` installs `morrow-inbox.path`, which runs `morrow apply` as soon as a file arrives. On Windows it creates the scheduled task `Morrow\Inbox`, which runs every minute as SYSTEM. Elsewhere (or with `--inbox-hook=false`) run `sudo morrow apply` yourself, from cron, or from launchd.

### Pipeline: submitting

```bash
# Read the value from the pipeline's own environment (bare KEY): it never appears
# in the process list or shell history.
API_TOKEN="$CI_API_TOKEN" morrow submit-env api API_TOKEN --restart

# KEY=VALUE also works, but the value is visible to `ps` while it runs.
morrow submit-env api LOG_LEVEL=warn

# See what happened (never shows values)
morrow inbox
```

`submit-env` checks the grant and format right away, so mistakes fail in the pipeline instead of later. `--restart` restarts the app after the values are applied, if it is running.

### What is checked, and what is not

| Check | Blocks |
| --- | --- |
| Grant (name allowlist, per app) | any variable or app not explicitly granted |
| Built-in name denylist, even if granted | `PATH`, `LD_*`, `DYLD_*`, `NODE_OPTIONS`, `PYTHON*`, `PERL*`, `RUBY*`, `JAVA_TOOL_OPTIONS`, `_JAVA_OPTIONS`, `BASH_ENV`, `IFS`, `GODEBUG`, `DOTNET_STARTUP_HOOKS`, `COMSPEC`, `PATHEXT`, `MORROW_*`, ... |
| Value format | `token` (default): 8-512 chars of `A-Z a-z 0-9 . _ ~ + / = -`, so no spaces, quotes or `$(...)`. Also `int`, `bool`, `url` (https, no embedded credentials), `enum:a\|b`, `regex:<pattern>` (whole value must match), `any` |
| Every value | no control characters or newlines, valid UTF-8, at most 4 KiB |
| Every file | must be a plain file (no symlinks or hard links), at most 64 KiB, sealed for this install, unchanged, and not seen before (no replays) |

> **Limit.** Apps on a system install run as root/Administrator. These checks stop the known ways an environment variable makes programs run other code, but Morrow cannot know what *your* app does with a value. If it treats a granted variable as a file path to load or a command to run, a malicious value could still run as root. Grant only data-like variables (tokens, passwords, URLs, flags) and use the strictest format that fits. Run apps that accept submitted variables with `--user` (see [Run your first app](Run-your-first-app)) so such a value runs as that unprivileged account, not as root.

---
← [Who can do what](Who-can-do-what) · [Keys, backups and recovery](Keys-backups-and-recovery) →
