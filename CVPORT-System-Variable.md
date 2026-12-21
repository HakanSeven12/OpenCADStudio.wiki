# CVPORT (System Variable)

Names the current viewport by its number and makes another viewport current.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Not saved |
| **Default** | 2 (the Model tab with one viewport) |
| **Since** | 2026.52.0 |

## Values
| Value | Meaning |
|---|---|
| 1 | The sheet of a paper layout is current, no viewport is entered |
| 2, 3, … | On the Model tab: the tiled viewports in pane order, from 2 |
| The viewport's id | On a paper layout: the viewport that is entered |

## Notes
- On the Model tab, setting a value makes that tiled viewport current, as moving the pointer into it does. A value outside the viewports of the current layout is refused, and nothing changes.
- On a paper layout, 1 leaves the viewport you are in, and a viewport's id enters that viewport.
- With it a script can give each viewport of a [`-VPORTS`](VPORTS-Command) layout its own view, for example `-VPORTS 2V`, `CVPORT 3`, `-VIEW SEISO`, `CVPORT 2`.
- Plugins read the same number as a host setting.

## Related

[`VPORTS`](VPORTS-Command) · [`TILEMODE`](TILEMODE-System-Variable) · [`CTAB`](CTAB-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
