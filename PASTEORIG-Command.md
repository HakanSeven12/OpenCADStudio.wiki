# PASTEORIG (Command)

Pastes the copied objects at the same coordinates they had when you copied them.

| | |
|---|---|
| **Command** | `PASTEORIG` |
| **Ribbon** | Draw tab › Clipboard panel |
| **Web app** | Available |
| **Since** | 0.1.3 |

## Usage
1. Copy or cut objects with [`COPYCLIP`](COPYCLIP-Command) or [`CUTCLIP`](CUTCLIP-Command).
2. Switch to the drawing or space you want to paste into.
3. Start `PASTEORIG`. The objects are pasted at once, with no point to pick.

## Notes
- The command line reports how many objects were pasted.
- If the clipboard is empty, an error is shown and nothing changes.
- You can undo the paste.

## Related

[`PASTECLIP`](PASTECLIP-Command) · [`PASTEBLOCK`](PASTEBLOCK-Command) · [`COPYCLIP`](COPYCLIP-Command) · [`CUTCLIP`](CUTCLIP-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
