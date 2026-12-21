# VIEWUPDATE (Command)

Draws every drawing view on the layouts again from the current 3D model.

| | |
|---|---|
| **Command** | `VIEWUPDATE` |
| **Ribbon** | Model tab › Drawing Views panel |
| **Web app** | Available |
| **Since** | 2026.52 |

## Usage
Type `VIEWUPDATE`. Every base, projected and section view, and every cutting line, is drawn again from the 3D solids as they are now. The command line reports how many views it drew.

## Notes
- A view keeps its place on the sheet: the model point at its insertion point stays where it was, so dimensions placed on the sheet stay meaningful.
- A cutting line follows its parent view when the parent was moved.
- One undo step.

## Related

[`VIEWBASE`](VIEWBASE-Command) · [`VIEWPROJ`](VIEWPROJ-Command) · [`VIEWSECTION`](VIEWSECTION-Command) · [`VIEWDETAIL`](VIEWDETAIL-Command) · [`VIEWUPDATEAUTO`](VIEWUPDATEAUTO-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
