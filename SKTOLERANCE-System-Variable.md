# SKTOLERANCE (System Variable)

Sets how closely a sketched spline follows the sketched points.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 0.5 |
| **Since** | 0.9.7 |

## Values
A number from 0 to 1. The allowed distance between the spline and the points is this value times [`SKETCHINC`](SKETCHINC-System-Variable). Smaller values follow the points more closely.

## Notes
- Used only when [`SKPOLY`](SKPOLY-System-Variable) is 2 (splines).
- Changing the tolerance inside [`SKETCH`](SKETCH-Command) also updates this variable.

## Related

[`SKETCH`](SKETCH-Command) · [`SKPOLY`](SKPOLY-System-Variable) · [`SKETCHINC`](SKETCHINC-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
