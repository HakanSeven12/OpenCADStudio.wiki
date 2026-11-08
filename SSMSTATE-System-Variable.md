# SSMSTATE (System Variable)

Shows whether the Sheet Set Manager is open.

| | |
|---|---|
| **Type** | On/Off (0/1), read-only |
| **Saved in** | Not saved |
| **Default** | 0 (closed) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | The Sheet Set Manager is closed. |
| 1 | The Sheet Set Manager is open. |

## Notes
- It cannot be set. Open the manager with [`SHEETSET`](SHEETSET-Command) and close it with [`SHEETSETHIDE`](SHEETSETHIDE-Command).

## Related

[`SHEETSET`](SHEETSET-Command) · [`SHEETSETHIDE`](SHEETSETHIDE-Command) · [`SSMAUTOOPEN`](SSMAUTOOPEN-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
