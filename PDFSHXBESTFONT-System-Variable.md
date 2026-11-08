# PDFSHXBESTFONT (System Variable)

Controls whether PDFSHXTEXT compares every font and keeps the one that matches best.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 0 (Off) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | The first font that reaches the recognition threshold is used. |
| 1 | Every enabled font is compared and the best match is kept. |

## Notes
- Takes `1` / `0` or `ON` / `OFF`. The command line shows the value as `ON` or `OFF`.
- The settings of [`PDFSHXTEXT`](PDFSHXTEXT-Command) set the same option.

## Related

[`PDFSHXTEXT`](PDFSHXTEXT-Command) · [`PDFSHXLAYER`](PDFSHXLAYER-System-Variable) · [`PDFSHXTEXTSETTINGS`](PDFSHXTEXTSETTINGS-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
