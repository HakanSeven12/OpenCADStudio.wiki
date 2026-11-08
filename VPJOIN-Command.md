# VPJOIN (Command)

Joins the tiled viewports back into a single viewport.

| | |
|---|---|
| **Command** | `VPJOIN` |
| **Ribbon** | View tab › Model Viewports panel (Join) |
| **Web app** | Available |
| **Since** | 0.1.4 |

## Usage
1. Run `VPJOIN`. It runs [`VPORTS`](VPORTS-Command) with the **Single** configuration.

## Notes
- In model space, the split model viewports become one viewport.
- In a paper layout, the layout's viewports are replaced by one viewport that fills the printable area. Unlock the viewport layers first; viewports on locked layers stop the command.

## Related

[`VPORTS`](VPORTS-Command) · [`MVIEW`](MVIEW-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
