# SCALEPICKMODE (System Variable)

Sets how SCALE reads a point picked at its scale factor prompt.

| | |
|---|---|
| **Type** | Integer (0–1) |
| **Saved in** | Program settings |
| **Default** | 0 |
| **Since** | 2026.48.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | The distance from the base point to the picked point is the factor. |
| 1 | That distance divided by half the larger side of the selection's extents is the factor. |

## Related

[`SCALE`](SCALE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
