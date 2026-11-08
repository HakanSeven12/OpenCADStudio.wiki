# BLOCKEDITLOCK (System Variable)

Locks the Block Editor so that blocks cannot be opened for editing.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 0 (Unlocked) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | The Block Editor can be opened |
| 1 | The Block Editor is locked |

## Notes
- While locked, [`BEDIT`](BEDIT-Command) refuses to open and says the Block Editor is locked.
- While locked, double-clicking a block selects it and opens the Properties palette instead.

## Related

[`BEDIT`](BEDIT-Command) · [`BLOCKEDITOR`](BLOCKEDITOR-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
