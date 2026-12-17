# macOS tools

Three tools, Bash and Python. See the [root README](../README.md) for what each one does.

| Folder | Entry point | Needs |
|---|---|---|
| `DefaultApps/` | `default-apps.sh` | Xcode command line tools (`swiftc`) |
| `FinderView/` | `finder-view.sh` | system Bash 3.2 |
| `Fmc/` | `fmc.py` | Python 3, a local model CLI, `claude` |

These run under the Bash 3.2 that ships with macOS, so they avoid Bash 4 syntax such as associative arrays. `脚本编写手册.md` in this folder collects the macOS-specific pitfalls behind that choice.
