# CMLJUST (System Variable)

Sets the justification that new multilines are drawn with.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 0 (Top) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Top: the picked points run along the top line. |
| 1 | Zero: the picked points run along the center (zero offset). |
| 2 | Bottom: the picked points run along the bottom line. |

## Notes
- [`MLINE`](MLINE-Command) reads this value and stores the justification you choose there.

## Related

[`CMLSCALE`](CMLSCALE-System-Variable) · [`CMLSTYLE`](CMLSTYLE-System-Variable) · [`MLINE`](MLINE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
