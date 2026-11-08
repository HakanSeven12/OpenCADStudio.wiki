# CONSTRAINTBARMODE (System Variable)

Sets which kinds of geometric constraints show in constraint bars.

| | |
|---|---|
| **Type** | Integer (bit-coded) |
| **Saved in** | Program settings |
| **Default** | 4095 (all kinds) |
| **Since** | 2026.41 |

## Values
| Value | Meaning |
|---|---|
| 1 | Horizontal |
| 2 | Vertical |
| 4 | Perpendicular |
| 8 | Parallel |
| 16 | Tangent |
| 32 | Smooth |
| 64 | Coincident |
| 128 | Concentric |
| 256 | Collinear |
| 512 | Symmetric |
| 1024 | Equal |
| 2048 | Fix |

Values add up. The accepted range is 0 to 4095. A cleared bit hides that kind of constraint from the bars; the constraint itself stays.

## Related

[`CONSTRAINTBARDISPLAY`](CONSTRAINTBARDISPLAY-System-Variable) · [`CONSTRAINTBAR`](CONSTRAINTBAR-Command) · [`CONSTRAINTSETTINGS`](CONSTRAINTSETTINGS-Command) · [`GEOMCONSTRAINT`](GEOMCONSTRAINT-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
