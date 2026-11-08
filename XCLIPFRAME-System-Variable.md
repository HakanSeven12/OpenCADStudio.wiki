# XCLIPFRAME (System Variable)

Sets whether the clip boundaries of clipped blocks and external references are shown and plotted.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 2 (Shown, not plotted) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Clip boundaries are hidden and not plotted |
| 1 | Clip boundaries are shown and plotted |
| 2 | Clip boundaries are shown but not plotted |

## Notes
- Clip boundaries are made with [`XCLIP`](XCLIP-Command).
- [`FRAME`](FRAME-System-Variable) sets this and the other frame variables together.

## Related

[`XCLIP`](XCLIP-Command) · [`FRAME`](FRAME-System-Variable) · [`WIPEOUTFRAME`](WIPEOUTFRAME-System-Variable) · [`IMAGEFRAME`](IMAGEFRAME-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
