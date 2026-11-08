# USERI (System Variable)

Stores your own whole numbers in five registers, USERI1 to USERI5.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 0 |
| **Since** | 0.3.4 |

Each register takes a whole number from -32768 to 32767.

## Notes
- Type `USERI`, then the register number (1 to 5), then the value. Or type it in one line, for example `USERI 1 42`.
- Fields and [`QUICKCALC`](QUICKCALC-Command) can read the registers (USERI1 to USERI5).
- Open CAD Studio itself does not use the values.

## Related

[`USERR`](USERR-System-Variable) · [`FIELD`](FIELD-Command) · [`QUICKCALC`](QUICKCALC-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
