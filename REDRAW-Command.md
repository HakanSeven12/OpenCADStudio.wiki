# REDRAW (Command)

Refreshes the display of the current viewport without changing the drawing.

| | |
|---|---|
| **Command** | `REDRAW` |
| **Aliases** | `R` |
| **Web app** | Available |
| **Since** | 0.1.3 |

## Usage
1. Run the command. There are no prompts.

## Notes
- Only the current viewport is redrawn. Use [`REDRAWALL`](REDRAWALL-Command) to redraw every viewport.
- The drawing data is not touched and no undo step is recorded. To rebuild the display geometry, use [`REGEN`](REGEN-Command).
- The command line shows "REDRAW: viewport refreshed."

## Related

[`REDRAWALL`](REDRAWALL-Command) · [`REGEN`](REGEN-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
