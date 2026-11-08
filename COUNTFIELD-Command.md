# COUNTFIELD (Command)

Places a multiline text field that shows the current count and updates with the drawing.

| | |
|---|---|
| **Command** | `COUNTFIELD` |
| **Web app** | Available |
| **Since** | 2026.44 |

## Usage
1. Start count mode with [`COUNT`](COUNT-Command) or from the Count palette, and count something.
2. Run `COUNTFIELD`.
3. Specify the start point of the text, or type an option.

## Options
| Option | What it does |
|---|---|
| **Height** (`H`) | Sets the text height. |
| **Justify** (`J`) | Sets the justification: TL, TC, TR, ML, MC, MR, BL, BC or BR. The default is TL. |

## Notes
- The command only works during count mode. Otherwise it prints an error.
- The field counts the same thing as count mode: the block (with the Match Layer, Scale or Mirror State choices) or the selected objects. If a count area is set, the field counts inside it.
- The text uses the current text style and height.
- The **Insert Count Field** button on the count toolbar and in the Count palette does the same.

## Related

[`COUNT`](COUNT-Command) · [`COUNTTABLE`](COUNTTABLE-Command) · [`UPDATEFIELD`](UPDATEFIELD-Command) · [`FIELD`](FIELD-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
