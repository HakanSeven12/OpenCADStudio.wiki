# REGENALL (Command)

Regenerates the drawing; currently does the same as `REGEN`.

| | |
|---|---|
| **Command** | `REGENALL` |
| **Aliases** | `REA` |
| **Web app** | Available |
| **Since** | 0.1.3 |

`REGENALL` runs the same regeneration as [`REGEN`](REGEN-Command): the display geometry of the whole drawing is rebuilt from the drawing data, and fields set to update on regeneration are updated.

## Notes
- The command line shows "REGEN: regenerated model."
- The drawing itself is not changed and no undo step is recorded.

## Related

[`REGEN`](REGEN-Command) · [`REDRAWALL`](REDRAWALL-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
