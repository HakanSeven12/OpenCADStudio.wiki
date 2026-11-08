# FIELDDISPLAY (System Variable)

Controls whether fields are shown on a gray background.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.40.1 |

## Values
| Value | Meaning |
|---|---|
| 0 | Fields look like the rest of the text. |
| 1 | Fields are shown on a gray background. |

## Notes
- The background is shown on screen only.
- The setting applies to every open drawing; changing it redraws their fields at once.
- Fields in table cells follow it too.

## Related

[`FIELDEVAL`](FIELDEVAL-System-Variable) · [`FIELD`](FIELD-Command) · [`UPDATEFIELD`](UPDATEFIELD-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
