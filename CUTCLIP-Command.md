# CUTCLIP (Command)

<img src="images/icons/cut.svg" width="32" alt="">

Copies the selected objects to the clipboard and removes them from the drawing.

| | |
|---|---|
| **Command** | `CUTCLIP` |
| **Aliases** | `CX` |
| **Shortcut** | Ctrl+X |
| **Ribbon** | Draw tab › Clipboard panel |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
1. Select the objects first, or start the command and select them at the prompt.
2. Press Enter to finish the selection. The objects are copied and erased.

## Notes
- The base point of the copy is the lower-left corner of the selection's bounding box. To choose the base point yourself, use [`CUTBASE`](CUTBASE-Command).
- Objects on locked layers are not cut.
- A picture of the objects (SVG) is also placed on the system clipboard, so you can paste it into other programs.
- Paste the objects back with [`PASTECLIP`](PASTECLIP-Command). [`UNDO`](UNDO-Command) restores the cut objects.

## Related

[`COPYCLIP`](COPYCLIP-Command) · [`COPYBASE`](COPYBASE-Command) · [`CUTBASE`](CUTBASE-Command) · [`PASTECLIP`](PASTECLIP-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
