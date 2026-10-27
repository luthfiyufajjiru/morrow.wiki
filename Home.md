# Morrow

**Morrow** is a daemonless, single-binary process manager for Linux and Windows: PM2-style commands, no Node.js runtime. It runs apps in the background with rotating logs, keeps environment variables encrypted, lets regular users read but not change anything on a system install, and lets CI/CD pipelines set secrets they can never read.

This guide walks through everything Morrow does, from the first `init` to letting a CI/CD pipeline set secrets it can never read. Commands are shown for Linux/macOS; on Windows, run the `sudo` lines from an **Administrator terminal** without the `sudo`.

## Guide
1. [Pick an install mode](Pick-an-install-mode)
2. [Run your first app](Run-your-first-app)
3. [Environment variables and secrets](Environment-variables-and-secrets)
4. [Who can do what](Who-can-do-what)
5. [Let a pipeline set secrets it cannot read](Let-a-pipeline-set-secrets-it-cannot-read)
6. [Keys, backups and recovery](Keys-backups-and-recovery)
7. [Upgrading](Upgrading)
8. [Uninstalling](Uninstalling)
9. [Troubleshooting](Troubleshooting)
10. [FAQ](FAQ)

## Get it
- Downloads: [Releases](https://github.com/luthfiyufajjiru/morrow/releases) (Linux binaries for amd64/arm64/armv7, Windows MSI installers)
- Source, build instructions and command reference: [README](https://github.com/luthfiyufajjiru/morrow#readme)
