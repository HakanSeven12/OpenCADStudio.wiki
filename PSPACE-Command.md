# PSPACE (Command)

<img src="images/icons/viewport.svg" width="32" alt="">

Leaves the active layout viewport and returns to paper space on the layout sheet.

| | |
|---|---|
| **Command** | `PSPACE` |
| **Aliases** | `PS` |
| **Web app** | Available |
| **Since** | 0.1.2 |

Run `PSPACE` while you work inside a viewport on a layout tab. The viewport is no longer active and you edit the sheet again.

## Notes
- Clicking the MODEL button on the status bar while a viewport is active does the same.
- A command that is running inside the viewport is cancelled.
- The selection is cleared, and grid and snap return to the sheet's own settings.
- To go back into a viewport, use [`MSPACE`](MSPACE-Command).

## Related

[`MSPACE`](MSPACE-Command) · [`MVIEW`](MVIEW-Command) · [`CHSPACE`](CHSPACE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
