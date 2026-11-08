# CELTSCALE (System Variable)

Sets the linetype scale that new objects get.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 1.0 |
| **Since** | 0.1.3 |

## Values
Any positive number. Zero and negative values are refused.

## Notes
- The final dash size of an object is its own linetype scale multiplied by [`LTSCALE`](LTSCALE-System-Variable).
- Set it by typing `CELTSCALE`, or with [`SETVAR`](SETVAR-Command).

## Related

[`LTSCALE`](LTSCALE-System-Variable) · [`CELTYPE`](CELTYPE-System-Variable) · [`LINETYPE`](LINETYPE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
