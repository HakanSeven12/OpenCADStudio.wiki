# SKETCHINC (System Variable)

Sets the record increment of SKETCH, the smallest distance between recorded points.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 0.1 |
| **Since** | 0.7.0 |

## Values
Any positive number, in drawing units. Zero, negative and non-numeric values are refused.

## Notes
- [`SKETCH`](SKETCH-Command) records a new point only after the cursor has moved at least this far. Smaller values give smoother, denser sketches.
- Changing the increment inside SKETCH also updates this variable.

## Related

[`SKETCH`](SKETCH-Command) · [`SKPOLY`](SKPOLY-System-Variable) · [`SKTOLERANCE`](SKTOLERANCE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
