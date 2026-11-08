# WINDOWAREACOLOR (System Variable)

Sets the fill color of the window selection area (dragged left to right).

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 0 (Theme color) |
| **Since** | 2026.36 |

## Values
| Value | Meaning |
|---|---|
| 0 | The accent color of the current theme |
| 1-255 | That color index |

## Notes
- [`WINDOWSAREACOLOR`](WINDOWSAREACOLOR-System-Variable) is the same setting under another name.
- The "Window selection color" setting in the [`OPTIONS`](OPTIONS-Command) window sets it too.
- The area is only filled while [`SELECTIONAREA`](SELECTIONAREA-System-Variable) is 1.

## Related

[`WINDOWSAREACOLOR`](WINDOWSAREACOLOR-System-Variable) · [`CROSSINGAREACOLOR`](CROSSINGAREACOLOR-System-Variable) · [`SELECTIONAREA`](SELECTIONAREA-System-Variable) · [`SELECTIONAREAOPACITY`](SELECTIONAREAOPACITY-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
