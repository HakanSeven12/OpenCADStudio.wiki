# PDFFRAME (System Variable)

Controls whether the frames of PDF underlays are shown and plotted.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 1 (shown and plotted) |
| **Since** | 0.9.7 |

## Values
| Value | Meaning |
|---|---|
| 0 | PDF underlay frames are hidden and not plotted. |
| 1 | PDF underlay frames are shown and plotted. |
| 2 | PDF underlay frames are shown but not plotted. |

## Notes
- [`FRAME`](FRAME-System-Variable) sets all frame variables at once.
- Changing it can be undone.

## Related

[`FRAME`](FRAME-System-Variable) · [`IMAGEFRAME`](IMAGEFRAME-System-Variable) · [`DWFFRAME`](DWFFRAME-System-Variable) · [`DGNFRAME`](DGNFRAME-System-Variable) · [`PDFATTACH`](PDFATTACH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
