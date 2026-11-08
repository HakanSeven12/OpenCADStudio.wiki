# REDRAWALL (Command)

Refreshes the display of every viewport without changing the drawing.

| | |
|---|---|
| **Command** | `REDRAWALL` |
| **Aliases** | `RA` |
| **Web app** | Available |
| **Since** | 0.9.5 |

## Usage
1. Run the command. There are no prompts.

## Notes
- All viewports are redrawn. Use [`REDRAW`](REDRAW-Command) to redraw only the current one.
- The drawing data is not touched and no undo step is recorded.
- The command line shows "REDRAWALL: viewports refreshed."

## Related

[`REDRAW`](REDRAW-Command) · [`REGEN`](REGEN-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
