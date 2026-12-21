# DONUTID (System Variable)

Sets the default inside diameter of new donuts.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Not saved |
| **Default** | 0.5 |
| **Since** | 0.9.8 |

## Values
Any finite number that is zero or larger. A value of 0 makes a filled circle.

## Notes
- [`DONUT`](DONUT-Command) offers this value as its first default.
- When you draw a donut, the diameters you enter become the new defaults.
- If the inside diameter is larger than the outside diameter, the two are swapped.
- The value is kept only for the current session.
- The prompt shows the value in the drawing's units, for example `<1'-6">` in an architectural drawing. A typed value can have unit names (`1'`, `2cm`).

## Related

[`DONUTOD`](DONUTOD-System-Variable) · [`DONUT`](DONUT-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
