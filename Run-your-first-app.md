# Run your first app

```bash
# Register: morrow flags (like -w) go BEFORE the app name;
# everything after the executable is passed to your app unchanged.
sudo morrow create -w /srv/api api /usr/bin/python3 main.py --port 8080

sudo morrow start api          # starts it in the background, detached from your terminal
morrow list                    # name, status, PID (no sudo needed)
morrow status api
morrow detail api              # full config; add --json for scripts
sudo morrow logs api -n 100    # last 100 lines; -f to follow
sudo morrow restart api
sudo morrow stop api
sudo morrow delete api         # add -f to stop it first if it is running
```

Change the command or working directory later with `update`:

```bash
sudo morrow update -w /srv/api-v2 api /usr/bin/python3 main.py --port 9090
sudo morrow update -w "" api /usr/bin/python3 main.py   # -w "" clears the working directory
```

**Working directory (`-w`).** Apps that read relative paths (`config.yml`, `.env`, a Python venv) need it. Without `-w`, the app inherits the directory you ran `morrow start` from, which changes from run to run.

**Logs.** Each app's stdout and stderr go to `<logs>/<app>.log`, rotated at 10 MB (3 old files kept, gzipped, 28 days). A small relay process per app does this; it also marks the app `stopped` when it exits.

**Crashes and reboots.** Morrow does not restart crashed apps or start apps at boot yet. If an app died, `morrow list` shows it as `stopped` (Morrow checks whether the recorded PID is still alive), and `sudo morrow start api` starts it again.

---
← [Pick an install mode](Pick-an-install-mode) · [Environment variables and secrets](Environment-variables-and-secrets) →
