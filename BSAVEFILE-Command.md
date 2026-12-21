# BSAVEFILE (Command)

<img src="images/icons/blocks/insert.svg" width="32" alt="">

Writes the block that is open in the Block Editor to a drawing file of its own.

| | |
|---|---|
| **Command** | `BSAVEFILE` |
| **Ribbon** | Block Editor tab › Open and Save panel |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. With a block open in the Block Editor, run `BSAVEFILE`.
2. Pick the folder and file name. The dialog starts in the `BLOCKNAVIGATE` folder, else in the library folder of the Blocks palette, else in the folder of the drawing, with the block's name as the file name.
3. Choose DWG or DXF and save.

## Notes
- The file holds the block as it stands in the editor, changes not saved with [`BSAVE`](BSAVE-Command) included.
- The editor stays open, and the block definition in the drawing is not changed.
- The file of a drawing that is open cannot be overwritten.

## Related

[`BSAVEAS`](BSAVEAS-Command) · [`BSAVE`](BSAVE-Command) · [`WBLOCK`](WBLOCK-Command) · [`BEDIT`](BEDIT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
