# DGNFRAME (System Variable)

Controls whether the frame of attached DGN underlays is shown and plotted.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 0 (Hidden) |
| **Since** | 2026.40.1 |

## Values
| Value | Meaning |
|---|---|
| 0 | The frame is hidden and not plotted. |
| 1 | The frame is shown and plotted. |
| 2 | The frame is shown but not plotted. |

## Notes
- [`FRAME`](FRAME-System-Variable) sets this together with the other frame variables.
- The change can be undone.

## Related

[`FRAME`](FRAME-System-Variable) · [`PDFFRAME`](PDFFRAME-System-Variable) · [`DWFFRAME`](DWFFRAME-System-Variable) · [`DGNATTACH`](DGNATTACH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
