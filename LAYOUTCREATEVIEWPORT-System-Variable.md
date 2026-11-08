# LAYOUTCREATEVIEWPORT (System Variable)

Controls whether a layout gets a viewport the first time it is opened.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | A layout opens with no viewport. |
| 1 | A layout that has no viewport gets one when it is opened for the first time. |

## Notes
- Takes `1` / `0` or `ON` / `OFF`. The command line shows the value as `ON` or `OFF`.
- A layout that already has viewports is not changed.

## Related

[`LAYOUT`](LAYOUT-Command) · [`TILEMODE`](TILEMODE-System-Variable) · [`CTAB`](CTAB-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
