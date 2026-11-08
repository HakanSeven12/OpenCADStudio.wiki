# LTSCALE (System Variable)

Sets the global linetype scale for all objects in the drawing.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 1.0 |
| **Since** | 0.1.3 |

## Values
Any number greater than 0. Zero and negative values are refused. A larger value makes dashes and gaps longer.

## Notes
- Each object's own linetype scale ([`CELTSCALE`](CELTSCALE-System-Variable) for new objects) is multiplied by this value.
- The drawing redraws its linetypes as soon as the value changes.
- Changing it can be undone.

## Related

[`CELTSCALE`](CELTSCALE-System-Variable) · [`PSLTSCALE`](PSLTSCALE-System-Variable) · [`MSLTSCALE`](MSLTSCALE-System-Variable) · [`LINETYPE`](LINETYPE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
