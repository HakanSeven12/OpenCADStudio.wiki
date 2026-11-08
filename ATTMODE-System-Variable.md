# ATTMODE (System Variable)

Sets how block attributes are displayed in the drawing.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 1 (Normal) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Off: no attributes are shown |
| 1 | Normal: visible attributes are shown; invisible ones stay hidden |
| 2 | On: all attributes are shown, including invisible ones |

## Notes
- [`ATTDISP`](ATTDISP-System-Variable) sets this value and redraws the drawing.
- The attribute display list on the Insert ribbon tab shows and sets this value.

## Related

[`ATTDISP`](ATTDISP-System-Variable) · [`ATTMODE0`](ATTMODE0-System-Variable) · [`ATTMODE1`](ATTMODE1-System-Variable) · [`ATTMODE2`](ATTMODE2-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
