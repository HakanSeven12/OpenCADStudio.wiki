# SSLOCATE (System Variable)

Controls whether the sheet set of a drawing is found and opened when the drawing is opened.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | The sheet set is not looked for. |
| 1 | When you open a drawing that is a sheet of a sheet set, the sheet set is found and opened too. |

## Notes
- The sheet set file is looked for at its stored path, then next to the drawing. The result is in [`SSFOUND`](SSFOUND-System-Variable).
- Whether the Sheet Set Manager is shown at the same time is set by [`SSMAUTOOPEN`](SSMAUTOOPEN-System-Variable).

## Related

[`SSMAUTOOPEN`](SSMAUTOOPEN-System-Variable) · [`SSFOUND`](SSFOUND-System-Variable) · [`SHEETSET`](SHEETSET-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
