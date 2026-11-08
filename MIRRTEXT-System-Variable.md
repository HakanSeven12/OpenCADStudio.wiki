# MIRRTEXT (System Variable)

Controls whether MIRROR reverses text or keeps it readable.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 0 (Off) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Mirrored text keeps reading left to right; only its position is mirrored. |
| 1 | Text is mirrored like any other object and reads backwards. |

## Notes
- Used by [`MIRROR`](MIRROR-Command).
- Changing it can be undone.

## Related

[`MIRROR`](MIRROR-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
