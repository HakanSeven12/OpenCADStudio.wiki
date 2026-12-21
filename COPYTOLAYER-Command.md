# COPYTOLAYER (Command)

<img src="images/icons/layers/copytolayer.svg" width="32" alt="">

Copies the selected objects onto the layer of an object you pick, then lets you move the copies.

| | |
|---|---|
| **Command** | `COPYTOLAYER` |
| **Ribbon** | Draw tab › Layers panel |
| **Web app** | Available |
| **Since** | 2026.44 |

## Usage
1. Select the objects to copy and press Enter. If you selected objects first, this step is skipped.
2. Select an object on the destination layer.
3. The copies are made on that layer, in the same place as the originals.
4. Specify a base point to move the copies, or press Enter to leave them where they are.
5. Specify the second point. Press Enter instead to use the first point as the displacement.

## Options
| Option | What it does |
|---|---|
| **Displacement** (`D`) | Type a displacement for the copies. Press Enter for no move. |
| **eXit** (`X`) | Leaves the copies in place and ends. This is the default at the base point prompt. |

## Notes
- Objects on locked layers are not copied.
- Copying and moving count as one step for undo.
- The default displacement in angle brackets uses the drawing's length format ([`LUNITS`](LUNITS-System-Variable), [`LUPREC`](LUPREC-System-Variable)).

## Related

[`LAYMATCH`](LAYMATCH-Command) · [`COPY`](COPY-Command) · [`MATCHPROP`](MATCHPROP-Command) · [`LAYER`](LAYER-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
