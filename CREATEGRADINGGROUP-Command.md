# CREATEGRADINGGROUP (Command)

Creates a grading group, empty or holding the gradings you select.

| | |
|---|---|
| **Command** | `CREATEGRADINGGROUP` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. `Select gradings to group or press Enter for an empty group`: select gradings and press Enter, or press Enter at once for an empty group.
2. `Press Enter to create the grading group`.

## Notes
- The group is named `Grading Group <n>`; the command line reports how many members it has.
- Gradings in one group come from one site.
- Gradings themselves cannot be created yet; they come with drawings that already have them. [`CREATEDETACHEDGRADINGSURF`](CREATEDETACHEDGRADINGSURF-Command) makes a surface from a group.

## Related

[`CREATEDETACHEDGRADINGSURF`](CREATEDETACHEDGRADINGSURF-Command) · [`CREATESITE`](CREATESITE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
