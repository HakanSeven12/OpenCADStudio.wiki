# BVSHOW (Command)

<img src="images/icons/constrain/show.svg" width="32" alt="">

In the Block Editor, makes the selected objects visible in the current visibility state.

| | |
|---|---|
| **Command** | `BVSHOW` |
| **Ribbon** | Block Editor tab › Visibility panel |
| **Web app** | Available |
| **Since** | 2026.44 |

## Usage
1. Open a block in the Block Editor.
2. Select the objects to show, or run `BVSHOW` and select them at "Select objects to make visible:".
3. Press Enter. The objects become visible in the current visibility state.

## Notes
- Only objects that belong to the block being edited are changed.
- If the block has no visibility parameter yet, one is added at the block's base point, which makes the block dynamic.
- To see hidden objects so you can pick them, set [`BVMODE`](BVMODE-System-Variable) to 1 (show dimmed), or click **Visibility Mode** on the same panel.
- The ribbon button is labelled **Make Visible**.

## Related

[`BVHIDE`](BVHIDE-Command) · [`BVSTATE`](BVSTATE-Command) · [`BEDIT`](BEDIT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
