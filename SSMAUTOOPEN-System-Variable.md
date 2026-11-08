# SSMAUTOOPEN (System Variable)

Controls whether the Sheet Set Manager opens when a drawing that belongs to a sheet set is opened.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | The sheet set is loaded, but the Sheet Set Manager is not shown. |
| 1 | The Sheet Set Manager is shown with the drawing's sheet set. |

## Notes
- Works only while [`SSLOCATE`](SSLOCATE-System-Variable) is 1 and the sheet set file is found.

## Related

[`SSLOCATE`](SSLOCATE-System-Variable) · [`SSMSTATE`](SSMSTATE-System-Variable) · [`SHEETSET`](SHEETSET-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
