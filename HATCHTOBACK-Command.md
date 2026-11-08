# HATCHTOBACK (Command)

Sends every hatch in the current space behind all other objects.

| | |
|---|---|
| **Command** | `HATCHTOBACK` |
| **Aliases** | `HB` |
| **Web app** | Available |
| **Since** | 0.9.8 |

## Usage
Run the command. It needs no input.

All hatches in the current space move behind the other objects, and the command line reports how many were moved.

## Notes
- Hatches keep their order among themselves.
- Hatches on locked layers are not moved.
- If there are no hatches, the command says so and does nothing.
- The current selection is left as it was. The change can be undone.

## Related

[`DRAWORDER`](DRAWORDER-Command) · [`TEXTTOBACK`](TEXTTOBACK-Command) · [`HATCH`](HATCH-Command) · [`HATCHEDIT`](HATCHEDIT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
