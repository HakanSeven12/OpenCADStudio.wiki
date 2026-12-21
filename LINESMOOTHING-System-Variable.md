# LINESMOOTHING (System Variable)

Controls whether lines are drawn with soft edges or with sharp pixels.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 1 (on) |
| **Since** | 2026.49 |

## Values
| Value | Meaning |
|---|---|
| 0 | Off: lines are drawn with sharp pixels, so a thin line is exactly one pixel wide. |
| 1 | On: line edges are smoothed (anti-aliased). |

## Notes
- The setting applies to every open drawing and is kept with the program settings.
- The **Smooth lines** checkbox in Options › Display sets it.

## Related

[`LWDISPLAY`](LWDISPLAY-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
