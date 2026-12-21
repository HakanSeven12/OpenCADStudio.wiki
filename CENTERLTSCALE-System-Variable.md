# CENTERLTSCALE (System Variable)

Sets the linetype scale of new center lines and center marks.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 1.0 |
| **Since** | 0.9.8 |

## Values
Any positive number. Zero and negative values are refused.

## Notes
- Used by [`CENTERLINE`](CENTERLINE-Command) and [`CENTERMARK`](CENTERMARK-Command).
- The prompt shows the value with all the decimal places that LUPREC sets, for example `<1.0000>`.

## Related

[`CENTERLTYPE`](CENTERLTYPE-System-Variable) · [`CENTERLAYER`](CENTERLAYER-System-Variable) · [`CENTERLINE`](CENTERLINE-Command) · [`CENTERMARK`](CENTERMARK-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
