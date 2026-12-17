# Windows tools

Ten tools, Python and PowerShell. Each folder holds the tool, its `UPDATELOG.md`, and a `start.bat` launcher where double-click execution makes sense. See the [root README](../README.md) for what each one does and the conventions they follow.

| Folder | Entry point | Needs |
|---|---|---|
| `Cleanup/` | `cleaner.py` (`start.bat`) | Python 3 |
| `System/` | `ctxmenu.py` (`start.bat`) | Python 3 |
| `EnvManager/` | `envmgr.py` | Python 3 |
| `Startup/` | `startup.py` | Python 3 |
| `Evict/` | `Evict.py` | Python 3 |
| `OwnerReset/` | `Reset-OwnerForMigration.ps1` | PowerShell 5.1, elevation |
| `PowerProfile/` | `Set-PowerProfile.ps1` | PowerShell 5.1, elevation |
| `NodeDeploy/` | `Deploy-Node.ps1` | PowerShell 5.1 |
| `AppxVolume/` | `Remove-AppxVolume.ps1` | PowerShell 7, elevation |
| `SSHBootstrap/` | `Register-SSHDevice.ps1` | PowerShell 5.1 |

`start.bat` files must keep CRLF line endings — with LF, `cmd` misparses labels and multi-line `if` blocks and the script fails silently.
