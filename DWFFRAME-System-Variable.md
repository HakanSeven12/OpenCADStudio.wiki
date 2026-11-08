# DWFFRAME (System Variable)

Controls whether the frames of DWF underlays are shown and plotted.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 2 (Shown, not plotted) |
| **Since** | 2026.40.1 |

## Values
| Value | Meaning |
|---|---|
| 0 | Frames are hidden and not plotted. |
| 1 | Frames are shown and plotted. |
| 2 | Frames are shown but not plotted. |

## Notes
- [`FRAME`](FRAME-System-Variable) sets this variable together with the other frame variables.
- Changing it redraws the DWF underlays in the drawing.

## Related

[`FRAME`](FRAME-System-Variable) · [`PDFFRAME`](PDFFRAME-System-Variable) · [`DGNFRAME`](DGNFRAME-System-Variable) · [`IMAGEFRAME`](IMAGEFRAME-System-Variable) · [`DWFOSNAP`](DWFOSNAP-System-Variable) · [`DWFATTACH`](DWFATTACH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
