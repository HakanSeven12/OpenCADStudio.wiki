# DDEDIT (Command)

Edits the text of a single-line text, multiline text, attribute, dimension or leader in place.

| | |
|---|---|
| **Command** | `DDEDIT` |
| **Aliases** | `ED` |
| **Web app** | Available |
| **Since** | 0.1.4 |

## Usage
1. Select one text object first, or start the command and select it at the prompt.
2. Edit the text in the editor that opens.

## Notes
- Single-line text, attributes, dimension text overrides and tolerances open a plain text box.
- Multiline text and multileaders open the multiline text editor.
- Picking a leader edits the text it annotates.
- If the one selected object has no text, the command reports that it is not text.

## Related

[`TEXTEDIT`](TEXTEDIT-Command) · [`MTEXT`](MTEXT-Command) · [`TEXT`](TEXT-Command) · [`DIMTEDIT`](DIMTEDIT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
