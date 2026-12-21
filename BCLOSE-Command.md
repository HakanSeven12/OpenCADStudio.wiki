# BCLOSE (Command)

<img src="images/icons/mt_cancel.svg" width="32" alt="">

Closes the Block Editor, asking whether to save the changes first.

| | |
|---|---|
| **Command** | `BCLOSE` |
| **Aliases** | `BC` |
| **Ribbon** | Block Editor tab › Close panel |
| **Web app** | Available |
| **Since** | 2026.44 |

## Usage
1. Run the command while a block is open in the Block Editor.
2. If the block has unsaved changes, the **Block - Save Parameter Changes?** dialog asks what to do:
   - **Save the changes** saves the block definition and closes the editor.
   - **Discard the changes** throws the edits away and closes the editor.
   - **Cancel** keeps the Block Editor open.
3. If there are no changes, the editor closes right away.

## Notes
- The dialog shows how many references of the block are in the drawing, as saving can change them.
- When the editor closes, you return to the space and view you were in before you opened it.
- If no Block Editor is open, the command reports it and does nothing.
- The green check button on the toolbar at the right edge of the Block Editor saves the block and closes the editor in one click, without the dialog. In a nested Block Editor it returns to the parent block.

## Related

[`BEDIT`](BEDIT-Command) · [`BSAVE`](BSAVE-Command) · [`BSAVEAS`](BSAVEAS-Command) · [`BTESTBLOCK`](BTESTBLOCK-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
