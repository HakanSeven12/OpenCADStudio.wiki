# USERR (System Variable)

Stores your own real numbers in five registers, USERR1 to USERR5.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 0 |
| **Since** | 0.3.4 |

Each register takes any real number.

## Notes
- Type `USERR`, then the register number (1 to 5), then the value. Or type it in one line, for example `USERR 3 1.5`.
- Fields and [`QUICKCALC`](QUICKCALC-Command) can read the registers (USERR1 to USERR5).
- Open CAD Studio itself does not use the values.

## Related

[`USERI`](USERI-System-Variable) · [`FIELD`](FIELD-Command) · [`QUICKCALC`](QUICKCALC-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
