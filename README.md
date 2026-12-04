# hostctl

![Version](https://img.shields.io/badge/version-v2026.12.04-informational)
[![ShellCheck](https://github.com/mews-se/hostctl/actions/workflows/shellcheck.yml/badge.svg)](https://github.com/mews-se/hostctl/actions/workflows/shellcheck.yml)
![Shell: Bash](https://img.shields.io/badge/shell-bash-4EAA25.svg?logo=gnubash&logoColor=white)
![Platform: Debian based](https://img.shields.io/badge/platform-Debian%20based-A81D33.svg?logo=debian&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

One command to update, inspect and manage your Debian hosts. hostctl is an
interactive Bash menu for post-install setup and day-to-day maintenance of
Debian, DietPi and Raspberry Pi systems. Risky changes are validated before
they go live, and a failed action drops you back to the menu instead of
killing the script.

## Features

### System
- System update and distribution upgrade
- Reboot-required detection
- DietPi distribution upgrade helper (Bookworm → Trixie)
- Self-update from GitHub: `git pull` in a clone, otherwise a download with
  syntax validation and confirmation
- Old kernel cleanup that restores APT's kernel protection on DietPi

### Setup and configuration
- Passwordless sudo configuration with `visudo` validation
- SSH hardening with effective-configuration validation and rollback
- Ed25519 SSH key generation
- SSH key distribution to other hosts via `ssh-copy-id`
- Atomic `.bashrc` recreation and interactive `.bash_aliases` merge
- UFW firewall baseline (SSH allowed; PiVPN and SNMP ports auto-allowed when configured)
- WiFi power save disable for wireless hosts (persistent via a udev rule and a systemd unit)

### Services and applications
- Profile-based SNMPD installation, configuration, and removal
- Docker repository, installation, and removal tools
- Docker maintenance: prune unused data and update Docker Compose stacks
- PiVPN installation, client generation, and removal
- Wake-on-LAN tools
- Fastfetch repository and updater integration
- geodebtest integration: Debian mirror benchmark (clone/update and run; can apply the chosen mirror to the APT sources)
- Observium stack deployment: writes a Compose file and `.env` for the
  [docker-observium](https://github.com/mews-se/docker-observium) image and can start it

### Status and recovery
- Health check: configuration state, services, disk usage, failed systemd
  units, CPU temperature, WiFi power save, and pending package updates
- Configuration backup and restore helpers with automatic pruning
- Profile information and important-path reporting

The menu is grouped into these four sections. Everything is logged to
`~/hostctl.log`.

## Profiles

A profile is selected when the script starts:

- `x64`
- `x64-brk`
- `pi`
- `pi-brk`

Profiles set the SNMP community and where the SNMP hardware information comes
from: DMI for the `x64` profiles, the device tree for the `pi` profiles.
Pressing Enter takes the default detected from the architecture, `pi` on ARM
and `x64` otherwise.

## Requirements

- Debian or DietPi
- Bash
- systemd
- An interactive terminal
- Network access for package installation and remote installers
- A normal local user with sudo access

The script installs its required Debian packages during startup. Run it through
`sudo` from the account that should receive the shell files, SSH key, generated
scripts, and log file.

## Installation and usage

```bash
git clone https://github.com/mews-se/hostctl.git
cd hostctl
sudo ./hostctl.sh
```

Select the appropriate profile, then choose individual actions from the
sectioned menu. Each action is self-contained and can be run independently;
a failed or cancelled action returns to the menu without terminating the
script.

## Safety behavior

### Configuration changes

Security-sensitive configuration is backed up before replacement.

- Sudoers candidates are validated before installation.
- SSH candidates are checked with both `sshd -t` and `sshd -T`.
- A failed SSH restart restores the previous configuration.
- Failed SNMP reloads restore the previous configuration.
- Restore operations validate supported configuration files before replacing
  the live version.

Timestamped backups are stored beside their corresponding files. The five
newest backups are kept per file; older ones are pruned automatically.

### Remote installers

The DietPi upgrade helper and the PiVPN installer are downloaded to secure
temporary files instead of being piped directly into Bash.

Before execution, the script:

1. Verifies Bash syntax.
2. Displays the download URL.
3. Displays the SHA-256 digest.
4. Requests confirmation before running the file as root.

### Self-update

When the script runs from a git clone, as in the installation above, the
self-update action discards local edits to the clone and runs
`git pull --ff-only`.

A standalone copy instead downloads the latest `hostctl.sh` from the `main`
branch, verifies Bash syntax, shows the current and new version, and requires
confirmation. The replacement is an atomic rename, so the running instance is
unaffected until restarted.

### Kernel cleanup

DietPi deletes APT's `01autoremove`, so `apt autoremove` no longer knows which
packages are kernels and tries to remove the running one. Declining that
removal leaves the kernel marked as manually installed, and from then on
autoremove never touches it. The cleanup action first writes
`/etc/apt/apt.conf.d/99local-kernels` with the kernel list from
`01autoremove`, after which APT keeps the running, newest and previous kernel
on its own.

It then lists the installed kernels by version. The running and the newest
kernel are never offered for removal, and a removal that would also take a
metapackage along is refused. Kernels left marked as manually installed can
be handed back to autoremove.

### Docker removal

Docker removal purges the Docker packages, removes the Docker APT repository
files and the `docker` group, and permanently deletes:

```text
/var/lib/docker
/var/lib/containerd
```

The action requires typing `REMOVE` before deletion begins. When the packages
and data directories are already gone, it only cleans up the leftovers after a
plain yes/no.

### SNMPD removal

SNMPD removal stops and disables the service and purges the package and its
configuration after confirmation. Timestamped `snmpd.conf` backups are kept,
and `lm-sensors` is left installed.

### PiVPN on DietPi

PiVPN's installer is written for Raspberry Pi OS. On DietPi, hostctl prints
two hints before it starts: answer No to unattended upgrades, as DietPi masks
the apt-daily timers, and on a Raspberry Pi answer Yes to DHCP reservation,
as PiVPN would otherwise try to set a static IP with nmcli.

### PiVPN removal

PiVPN removal runs PiVPN's own interactive uninstaller (`pivpn -u`) in a
pseudo-terminal, the same way the installer is run. The uninstaller asks
which dependencies to remove and deletes the VPN server configuration.

## Docker maintenance

The Docker maintenance action offers:

- **Prune**: shows current Docker disk usage, then removes stopped containers,
  unused networks, dangling images, and build cache. Optionally also removes
  all unused images.
- **Compose stack update**: discovers Docker Compose files up to three levels
  under the user's home directory, `/opt`, and `/srv`, then pulls images and
  restarts every stack after one confirmation.

## Logs

The main script writes its log to:

```text
~/hostctl.log
```

The file is created and appended as the invoking user rather than as root.
When the log exceeds 1 MB it is rotated to `~/hostctl.log.old`, keeping one
previous generation.

## After running

- Start a new shell session after changing `.bashrc` or `.bash_aliases`.
- Log out and back in after joining the `docker` group.
- Review the reboot-required result after system upgrades.
- Test SSH access in a second session before closing the current connection.
- Restart the script after a self-update to run the new version.

## License

MIT License
