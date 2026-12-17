# Toolbox

System administration tools I wrote for my own machines, kept in one repository and maintained across Windows, macOS and Arch Linux.

Every tool here started from a problem I actually hit: a user directory that kept filling up, a Windows 11 context menu I could not clean out, a drive migration that left me owning directories I could not write to, a Finder setting that silently refused to apply. They are in daily use on my own machines, and each one carries its own changelog.

## Layout

One folder per tool, grouped by operating system. Each folder holds the tool itself, an `UPDATELOG.md`, and a `start.bat` launcher where double-click execution makes sense.

```
Windows/    10 tools   Python + PowerShell
MacOS/       3 tools   Bash + Python
ArchLinux/              planned, nothing here yet
```

## Windows

| Tool | What it does | Language | Version |
|---|---|---|---|
| `Cleanup/cleaner.py` | Cleans the Windows user directory. Interactive TUI, UI in English / 日本語 / 中文. Ships a `start.bat` that detects Python and falls back to winget → direct download → the official site if it is missing. | Python | 1.04 |
| `System/ctxmenu.py` | Manages right-click menu entries for files, folders and the desktop — both shell commands and shell extensions. GUI, three languages. Includes a switch for Windows 11's classic context menu, because changes to it are otherwise invisible under the new menu. | Python | 1.05 |
| `EnvManager/envmgr.py` | View, edit, add and remove user and system environment variables. | Python | CLI |
| `Startup/startup.py` | Manages startup entries across `HKCU`/`HKLM` Run keys, the Startup folder, and per-user scheduled tasks. | Python | CLI |
| `Evict/Evict.py` | Moves development tool directories off the system drive using environment variables and configuration only — no symlinks. | Python | CLI |
| `OwnerReset/Reset-OwnerForMigration.ps1` | Post-migration repair: resets directory ownership *and* grants write permission through the ACL, which are two separate problems. Supports whole-drive scans, a non-recursive fast mode, and stale-ACE cleanup. Self-elevates through UAC. | PowerShell | 1.0 |
| `PowerProfile/Set-PowerProfile.ps1` | Interactive power and Wi-Fi power management: hibernate, fast startup, sleep and monitor timeouts, including the unattended-sleep timeout Windows hides from the control panel. Pick a preset or set each item. | PowerShell | — |
| `NodeDeploy/Deploy-Node.ps1` | Idempotent Node.js provisioning. Handles both a fresh machine (download LTS, verify SHA256, install to `D:`) and a reinstalled `C:` where the runtime already survives on `D:` and only `.npmrc` and PATH need rebuilding. Safe to re-run at any time. | PowerShell | — |
| `AppxVolume/Remove-AppxVolume.ps1` | Removes the `Program Files` folders Windows auto-generates on non-system drives for Appx packages. | PowerShell 7 | — |
| `SSHBootstrap/Register-SSHDevice.ps1` | Sets up passwordless SSH between machines the way it is done by hand: generates an ed25519 keypair, probes the target with key auth first, then installs the public key the right way for the target's account type — a Windows administrator needs `administrators_authorized_keys` with locked ACLs, not `~/.ssh/authorized_keys`. `-Serve` configures the local machine as an inbound target instead. | PowerShell | 1.1 |

## macOS

| Tool | What it does | Language |
|---|---|---|
| `DefaultApps/default-apps.sh` | Sets default applications for file types in bulk. Built on a small Swift helper around `NSWorkspace.setDefaultApplication`, compiled on first run — `duti` uses the old LaunchServices C API, which cannot set a default for a dynamic UTI (an extension nobody declares, such as `.env` or `.toml`) on current macOS and returns `error -50`. Falls back to the old interface for system-protected types, and backs up `secure.plist` before every change. | Bash + Swift |
| `FinderView/finder-view.sh` | Applies one Finder view style across all folders and toggles hidden files. Uses `plutil -replace -xml` rather than `defaults write`, because the old plist dictionary syntax stores `14` as a string where Finder expects a real; Finder then silently falls back to its minimum while `defaults read` still prints the value you set. | Bash |
| `Fmc/fmc.py` | A router between a local on-device model and `claude -p`: small talk is answered locally, questions that need the knowledge base are forwarded. Uses an explicit read-only tool allowlist, because the automatic permission mode was observed approving a destructive operation. | Python |

## Conventions

These are the rules the repository is maintained by. Most of them exist because something broke first.

- **One folder per tool**, with its own `UPDATELOG.md` — Markdown, `## <version>` sections in reverse order, changes recorded in English.
- **`start.bat` must use CRLF line endings.** With LF, `cmd` misparses `goto`, labels and multi-line `if` blocks, and the script fails silently with no error at all.
- **CLI tools enable VT100 ANSI handling on Windows and reconfigure `stdout`/`stderr` to UTF-8**, or coloured output and non-ASCII text break depending on the host console.
- **UI strings live in a single dictionary**, and every new string is added in all three languages at once.
- **PowerShell tools self-elevate through UAC** rather than failing with an access error halfway through.
- Tools that change system state **back up what they are about to overwrite** and are safe to re-run.

## Running them

Python tools need Python 3; the ones with a `start.bat` will install it if it is missing. PowerShell tools state their minimum version in a `#Requires` line at the top — most need 5.1, `Remove-AppxVolume.ps1` needs 7. macOS scripts run under the system Bash 3.2, so they deliberately avoid Bash 4 syntax such as associative arrays; `default-apps.sh` additionally needs the Xcode command line tools for `swiftc`.

Each script documents its own options in its header comment.
