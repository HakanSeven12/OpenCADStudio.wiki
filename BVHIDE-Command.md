# BVHIDE (Command)

<img src="images/icons/constrain/hide_all.svg" width="32" alt="">

In the Block Editor, makes the selected objects invisible in the current visibility state.

| | |
|---|---|
| **Command** | `BVHIDE` |
| **Ribbon** | Block Editor tab › Visibility panel |
| **Web app** | Available |
| **Since** | 2026.44 |

## Usage
1. Open a block in the Block Editor.
2. Select the objects to hide, or run `BVHIDE` and select them at "Select objects to hide:".
3. Press Enter. The objects are hidden in the current visibility state.

## Notes
- Only objects that belong to the block being edited are changed.
- If the block has no visibility parameter yet, one is added at the block's base point, which makes the block dynamic.
- Hidden objects are either left out of the editor view or shown dimmed, depending on [`BVMODE`](BVMODE-System-Variable). The **Visibility Mode** button on the same panel switches between the two.
- The ribbon button is labelled **Make Invisible**.

## Related

[`BVSHOW`](BVSHOW-Command) · [`BVSTATE`](BVSTATE-Command) · [`BEDIT`](BEDIT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
