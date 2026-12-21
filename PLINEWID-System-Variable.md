# PLINEWID (System Variable)

Sets the default width of new polylines.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Not saved |
| **Default** | 0.0000 |
| **Since** | 2026.50 |

## Values
Any finite number that is zero or larger, in drawing units. 0 draws thin polylines.

## Notes
- [`PLINE`](PLINE-Command) starts with this width.
- The Width and Halfwidth options of PLINE set it too: the last width you enter becomes the new default.
- The value is kept only for the current session.
- The prompt shows the value in the drawing's units, for example `<1'-6">` in an architectural drawing. A typed value can have unit names (`1'`, `2cm`).

## Related

[`PLINE`](PLINE-Command) · [`TRACEWID`](TRACEWID-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
