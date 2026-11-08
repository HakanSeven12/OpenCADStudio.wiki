# DONUTOD (System Variable)

Sets the default outside diameter of new donuts.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Not saved |
| **Default** | 1.0 |
| **Since** | 0.9.8 |

## Values
Any finite number larger than zero.

## Notes
- [`DONUT`](DONUT-Command) offers this value as its default outside diameter.
- When you draw a donut, the diameters you enter become the new defaults.
- If the inside diameter is larger than the outside diameter, the two are swapped.
- The value is kept only for the current session.

## Related

[`DONUTID`](DONUTID-System-Variable) · [`DONUT`](DONUT-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
