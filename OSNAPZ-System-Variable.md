# OSNAPZ (System Variable)

Controls whether object snaps use the Z value of the snapped object or the current elevation.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 0 (Off) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | A snapped point keeps the Z value of the object it snaps to. |
| 1 | A snapped point is placed on the current UCS plane at the current elevation ([`ELEVATION`](ELEVATION-System-Variable)). |

## Notes
- A value other than 0 or 1 is refused.

## Related

[`OSMODE`](OSMODE-System-Variable) · [`ELEVATION`](ELEVATION-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
