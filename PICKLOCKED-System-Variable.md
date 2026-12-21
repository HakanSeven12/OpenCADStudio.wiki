# PICKLOCKED (System Variable)

Sets whether objects on locked layers can be selected.

| | |
|---|---|
| **Type** | Integer (0–1) |
| **Saved in** | Program settings |
| **Default** | 1 (Selectable) |
| **Since** | 2026.47.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Objects on locked layers are left out of every selection. |
| 1 | They can be selected. |

## Notes
- Objects on locked layers are never edited either way; they stay visible and can be snapped to.

## Related

[`LAYLOCKFADECTL`](LAYLOCKFADECTL-System-Variable) · [`LAYLCK`](LAYLCK-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
