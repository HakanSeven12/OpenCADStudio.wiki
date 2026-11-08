# TEXTSIZE (System Variable)

Sets the default height of new text drawn with a text style that has no fixed height.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 2.5 |
| **Since** | 0.6.9 |

## Values
Any number, in drawing units. With 0 or less, the last height used with the current text style is taken instead (or 2.5).

## Notes
- [`TEXT`](TEXT-Command) remembers the height you enter here.
- The text height box on the ribbon sets the same value, and [`SCALETEXT`](SCALETEXT-Command) offers it as its default height.
- When the drawing units change, this height is converted with them.

## Related

[`TEXT`](TEXT-Command) · [`MTEXT`](MTEXT-Command) · [`TEXTSTYLE`](TEXTSTYLE-System-Variable) · [`SCALETEXT`](SCALETEXT-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
