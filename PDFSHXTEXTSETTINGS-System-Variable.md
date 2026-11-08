# PDFSHXTEXTSETTINGS (System Variable)

Makes the next PDF text recognition open its settings first.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 0 (Off) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | [`PDFSHXTEXT`](PDFSHXTEXT-Command) asks for objects right away. |
| 1 | The next [`PDFSHXTEXT`](PDFSHXTEXT-Command) opens the recognition settings first. |

## Notes
- The setting works once: when the settings open, the value goes back to 0.
- You can type 0, 1, ON or OFF. The value is shown as a number.

## Related

[`PDFSHXTEXT`](PDFSHXTEXT-Command) · [`PDFSHXLAYER`](PDFSHXLAYER-System-Variable) · [`PDFSHXBESTFONT`](PDFSHXBESTFONT-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
