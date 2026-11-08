# CONSTRAINTSOLVEMODE (System Variable)

Controls whether objects keep their size when constraints are solved after an edit.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.41 |

## Values
| Value | Meaning |
|---|---|
| 0 | The solver does not try to keep the size of objects. |
| 1 | The solver tries to keep the existing size of objects and moves them instead. |

## Related

[`GEOMCONSTRAINT`](GEOMCONSTRAINT-Command) · [`DIMCONSTRAINT`](DIMCONSTRAINT-Command) · [`AUTOCONSTRAIN`](AUTOCONSTRAIN-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
