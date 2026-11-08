# REVCLOUDCREATEMODE (System Variable)

Sets the shape a new revision cloud starts from in REVCLOUD.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 1 (Rectangular) |
| **Since** | 2026.44.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Freehand |
| 1 | Rectangular |
| 2 | Polygonal |

## Notes
- Choosing Rectangular, Polygonal or Freehand inside [`REVCLOUD`](REVCLOUD-Command) also changes this variable, so the next cloud starts the same way.
- Any other value is refused and you are asked again.

## Related

[`REVCLOUD`](REVCLOUD-Command) · [`REVCLOUDGRIPS`](REVCLOUDGRIPS-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
