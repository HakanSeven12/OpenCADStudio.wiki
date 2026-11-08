# ELEVATION (System Variable)

Sets the current elevation, the height above the current UCS plane.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 0.0 |
| **Since** | 0.7.0 |

## Values
Any number.

## Notes
- When [`OSNAPZ`](OSNAPZ-System-Variable) is on, object snaps are placed on the current UCS plane at this elevation.
- The value can also be read by fields and by the calculator.
- New objects are not raised to this elevation yet.
- The Elevation option of [`RECTANG`](RECTANG-Command) is a separate setting of that command.

## Related

[`THICKNESS`](THICKNESS-System-Variable) · [`OSNAPZ`](OSNAPZ-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
