# Context-Aware Linux Bash Prompt

A lightweight, color-coded Bash prompt for Linux system administrators, database administrators, developers, and anyone managing multiple servers. Identify production environments at a glance, monitor disk utilization, and see useful context as you navigate the filesystem.

## Preview

```text
┌─[10:57:23] ubuntu@webserver [PROD] [SSH] ✓ [DISK:42%] [REBOOT]
├─ /var/www/example.com/html [WP] [git:main*]
└─$ 
```

```text
┌─[10:58:12] root@dbserver [PROD] [SSH] ✗ 1 [DISK:96%]
├─ /var/lib/mysql [MySQL Data]
└─# 
```

The examples above are plain text; the actual prompt uses ANSI colors.

## Features

- Three-line layout with time, username, hostname, and full working directory.
- Bold red root username and prominent production environment warning.
- SSH session indicator and previous command exit status.
- Always-visible disk utilization with escalating warning colors.
- Directory-aware colors and application-specific context labels.
- WordPress detection in installation directories and their descendants.
- Git branch or detached HEAD identifier, with `*` for uncommitted changes.
- Python virtual environment and Conda indicators.
- Docker, Podman, and LXC container detection using common marker files.
- Kubernetes configuration directory indicator.
- Directory permission and missing-directory warnings.
- Ubuntu/Debian reboot-required indicator.
- No additional prompt framework required.

## Requirements

- Bash 4 or newer.
- GNU coreutils (`df`) and `awk`.
- A UTF-8 terminal with 256-color support.
- Git is optional and is used only when installed.

Designed for Linux, particularly Ubuntu and Debian. Other GNU/Linux distributions may work, but distribution-specific indicators can differ. Not intended for Zsh, Fish, or POSIX `sh`.

## Installation

Save the prompt script from this repository as `bash_prompt`. From the repository directory, run:

```bash
cp bash_prompt ~/.bash_prompt
```

If you already have a `~/.bash_prompt`, back it up before replacing it.

Add the following to the end of `~/.bashrc`, after any existing prompt configuration:

```bash
if [[ -f ~/.bash_prompt ]]; then
    source ~/.bash_prompt
fi
```

Validate and activate the configuration:

```bash
bash -n ~/.bash_prompt && source ~/.bash_prompt
```

New interactive Bash sessions will load the prompt automatically.

## Server environment configuration

Set the environment explicitly on each server. For example, on a production server:

```bash
echo PROD | sudo tee /etc/server-environment
sudo chmod 644 /etc/server-environment
```

| Value | Indicator | Color | Purpose |
| --- | --- | --- | --- |
| `PROD` | `[PROD]` | Red background | Production |
| `STAGE` | `[STAGE]` | Orange background | Staging |
| `DEV` | `[DEV]` | Green background | Development |
| `TEST` | `[TEST]` | Blue background | Testing |
| `LAB` | `[LAB]` | Purple background | Home lab |
| `DR` | `[DR]` | Teal background | Disaster recovery |
| Missing or invalid | `[UNCLASSIFIED]` | Yellow text | Environment not configured |

The file is read on each prompt refresh. Environment names are case-insensitive. The label is manually assigned; it does not automatically detect production workloads and is not a security control.

## Disk utilization

The disk indicator displays the percentage used on the filesystem containing the current working directory, not necessarily the root filesystem.

| Utilization | Color | Meaning |
| --- | --- | --- |
| 0–79% | Green | Normal |
| 80–89% | Yellow | Warning |
| 90–94% | Orange | High utilization |
| 95% or higher | Bold red | Critical |
| Unavailable | Gray | `[DISK:N/A]` |

Verify the reading with:

```bash
df -h .
```

This is an interactive indicator, not a background disk monitoring or alerting service.

## Directory-aware colors

| Directory | Color | Context |
| --- | --- | --- |
| `/etc` | Red | System configuration |
| `/etc/mysql` | Red | `[MySQL Config]` |
| `/etc/apache2`, `/etc/httpd` | Red | `[Apache]` |
| `/etc/nginx` | Red | `[Nginx]` |
| `/var/www` | Purple | Web applications; `[WP]` when detected |
| `/var/log` | Orange | System logs |
| `/var/log/mysql` | Orange | `[MySQL Logs]` |
| `/var/lib/mysql` | Cyan | `[MySQL Data]` |
| `/var/lib/docker` | Blue | `[Docker Data]` |
| `/home` | Green | User home directories |
| `/root` | Red | Root home directory |
| `/tmp`, `/var/tmp` | Yellow | Temporary files |
| `/opt`, `/srv`, `/usr` | Blue | Applications and services |
| `/mnt`, `/media` | Purple | Mounted storage |
| `/boot`, `/proc`, `/sys`, `/dev` | Red | Sensitive system directories |
| Other directories | Cyan | Default |

## Context indicators

| Indicator | Meaning |
| --- | --- |
| `[SSH]` | SSH environment variables detected |
| `✓` | Previous command succeeded |
| `✗ 1` | Previous command failed with exit status 1 (number varies) |
| `[WP]` | WordPress installation detected in current or parent directory |
| `[git:main]` | Current Git branch |
| `[git:main*]` | Git working tree has changes |
| `[venv]` | Python virtual environment active |
| `[conda]` | Conda environment active |
| `[Docker]`, `[Podman]`, `[LXC]` | Container marker detected |
| `[K8s]` | Current directory is within a `.kube` directory |
| `[NO-WRITE]` | Current directory fails a write or search permission check |
| `[DELETED]` | Current directory path is no longer accessible as a directory |
| `[REBOOT]` | `/run/reboot-required` exists |

## System-wide installation (optional)

On Ubuntu or Debian, install a shared copy:

```bash
sudo install -o root -g root -m 0644 bash_prompt /etc/bash_prompt
```

Add this to `/etc/bash.bashrc`:

```bash
if [[ -f /etc/bash_prompt ]]; then
    source /etc/bash_prompt
fi
```

Individual users' `~/.bashrc` files may override the shared prompt. Review existing prompt settings before deployment, particularly for root accounts.

## Customization

Edit the ANSI color definitions, directory matching rules, disk thresholds, or environment labels in `bash_prompt`. The `PS1` construction near the end of the script controls the layout.

After editing your personal copy, reload it:

```bash
bash -n ~/.bash_prompt && source ~/.bash_prompt
```

## Troubleshooting

**Prompt does not update:** Verify that you are running Bash and that the prompt hook is active:

```bash
echo "$BASH_VERSION"
echo "$PWD"
declare -p PROMPT_COMMAND PS1
```

**Production flag missing:** Check `cat /etc/server-environment` and ensure the file is readable.

**Disk indicator unavailable:** Run `df --output=pcent -- "$PWD"` to check GNU `df` support and filesystem accessibility.

**Colors or symbols display incorrectly:** Check terminal color support and UTF-8 locale settings with `echo "$TERM"` and `locale`.

**Prompt is slow:** Git status and disk utilization run on every prompt refresh. Large repositories and slow network mounts may introduce delays. WordPress detection is cached until the directory changes; starting a new shell or changing directories refreshes that detection.

## Compatibility and limitations

The script assigns `PROMPT_COMMAND=__smart_prompt`, replacing existing prompt hooks. If you use shell history synchronization, terminal integrations, or another prompt framework, merge the hooks deliberately rather than overwriting them. To preserve the previous command's exit status, the smart prompt must receive that status before another hook changes it.

Directory and Git names are rendered using Bash shell-escaped formatting (`printf %q`), so paths containing spaces or special characters may display with escaping. Context labels are informational and do not guarantee application health, container identity, or filesystem safety.

## Uninstall

Remove the sourcing block from `~/.bashrc` (or `/etc/bash.bashrc` for a system-wide installation), then start a new shell. Remove the installed prompt file if no longer needed. The optional `/etc/server-environment` file can also be removed if it is not used by other tools.

## Contributing

Bug reports, compatibility feedback, and improvements are welcome through GitHub issues and pull requests. Please include your Linux distribution, Bash version, and relevant terminal details when reporting a problem.

## License

See the repository's license file, if provided. No license is specified by this README.
