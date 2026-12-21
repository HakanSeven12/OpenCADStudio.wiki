# CENTEREXE (System Variable)

Sets how far new center lines and the extension lines of new center marks reach past the geometry.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 0.12 in imperial drawings; 3.5 in metric drawings |
| **Since** | 0.9.8 |

## Values
Any finite number, as a length in drawing units.

## Notes
- The default is 3.5 when the drawing uses metric measurement or metric insertion units; otherwise it is 0.12.
- Used by [`CENTERLINE`](CENTERLINE-Command) and [`CENTERMARK`](CENTERMARK-Command). [`CENTERRESET`](CENTERRESET-Command) sets the extensions of existing center lines and center marks back to this value.
- The prompt shows the value in the drawing's units, for example `<1'-6">` in an architectural drawing. A typed value can have unit names (`1'`, `2cm`).

## Related

[`CENTERMARKEXE`](CENTERMARKEXE-System-Variable) · [`CENTERLINE`](CENTERLINE-Command) · [`CENTERMARK`](CENTERMARK-Command) · [`CENTERRESET`](CENTERRESET-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
