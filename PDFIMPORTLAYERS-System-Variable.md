# PDFIMPORTLAYERS (System Variable)

Sets which layers PDFIMPORT puts the imported objects on.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Not saved |
| **Default** | 0 (PDF layers) |
| **Since** | 2026.39 |

## Values
| Value | Meaning |
|---|---|
| 0 | The PDF's own layers, named `PDF_` and the layer name. Content outside them goes to layers for each kind of object. |
| 1 | One layer for each kind of object: geometry, solid fills, text and images. |
| 2 | The current layer. |

## Notes
- The PDF Import Settings dialog of [`PDFIMPORT`](PDFIMPORT-Command) sets the same option.
- The value lasts for the current session only.

## Related

[`PDFIMPORT`](PDFIMPORT-Command) · [`PDFIMPORTMODE`](PDFIMPORTMODE-System-Variable) · [`PDFIMPORTFILTER`](PDFIMPORTFILTER-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
