# ANGDIR (System Variable)

Sets whether positive angles run counterclockwise or clockwise.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 0 (Counterclockwise) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Counterclockwise |
| 1 | Clockwise |

Any value other than 0 counts as clockwise.

## Notes
- Directions you type, and directions the program shows, follow this setting. Angle sizes do not change.
- The Clockwise box in the [`UNITS`](UNITS-Command) dialog sets this value.

## Related

[`ANGBASE`](ANGBASE-System-Variable) · [`AUNITS`](AUNITS-System-Variable) · [`AUPREC`](AUPREC-System-Variable) · [`UNITS`](UNITS-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
