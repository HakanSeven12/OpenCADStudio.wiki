# LUNITS (System Variable)

Sets the format used to show lengths and coordinates.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 2 (Decimal) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 1 | Scientific |
| 2 | Decimal |
| 3 | Engineering (feet and decimal inches) |
| 4 | Architectural (feet and fractional inches) |
| 5 | Fractional |

## Notes
- [`UNITS`](UNITS-Command) sets it from a dialog.
- In engineering and architectural lengths, [`DIMZIN`](DIMZIN-System-Variable) sets whether zero feet and zero inches show (`1'` or `1'-0"`).
- Architectural and fractional lengths are shown to the nearest 1/64 of a unit. Other values are shown as decimal numbers.
- Changing it can be undone.

## Related

[`LUPREC`](LUPREC-System-Variable) · [`AUNITS`](AUNITS-System-Variable) · [`AUPREC`](AUPREC-System-Variable) · [`UNITS`](UNITS-Command) · [`INSUNITS`](INSUNITS-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
