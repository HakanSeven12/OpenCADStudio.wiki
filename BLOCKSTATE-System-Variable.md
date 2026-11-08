# BLOCKSTATE (System Variable)

Tells whether a block or external reference is being edited in place.

| | |
|---|---|
| **Type** | On/Off (0/1) read-only |
| **Saved in** | Not saved |
| **Default** | 0 (No) |
| **Since** | 2026.40.1 |

## Values
| Value | Meaning |
|---|---|
| 0 | No in-place edit is active |
| 1 | An in-place edit started with REFEDIT is active |

## Notes
- [`REFEDIT`](REFEDIT-Command) starts an in-place edit.

## Related

[`REFEDIT`](REFEDIT-Command) · [`BLOCKEDITOR`](BLOCKEDITOR-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
