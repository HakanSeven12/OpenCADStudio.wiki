# CONSTRAINTBARDISPLAY (System Variable)

Controls when constraint bars are shown for geometric constraints.

| | |
|---|---|
| **Type** | Integer (bit-coded) |
| **Saved in** | Program settings |
| **Default** | 3 (both) |
| **Since** | 2026.41 |

## Values
| Value | Meaning |
|---|---|
| 0 | Neither of the options below. |
| 1 | Show the constraint bar of a constraint right after it is applied. |
| 2 | Show the constraint bars of the selected objects. |

Values add up: 3 means both.

## Notes
- [`CONSTRAINTBAR`](CONSTRAINTBAR-Command) still shows or hides bars by hand.

## Related

[`CONSTRAINTBARMODE`](CONSTRAINTBARMODE-System-Variable) · [`CONSTRAINTBAR`](CONSTRAINTBAR-Command) · [`GEOMCONSTRAINT`](GEOMCONSTRAINT-Command) · [`AUTOCONSTRAIN`](AUTOCONSTRAIN-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
