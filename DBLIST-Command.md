# DBLIST (Command)

Lists basic data for every object in the drawing on the command line.

| | |
|---|---|
| **Command** | `DBLIST` |
| **Web app** | Available |
| **Since** | 0.6.9 |

## Usage
1. Start the command. No selection is needed.

For each object the command line shows its type, handle, layer, color and linetype, followed by details such as coordinates when available. The last line gives the number of objects.

## Notes
- Use [`LIST`](LIST-Command) to list only selected objects.
- Points are given in the current UCS, and lengths and angles in the drawing's units, as in `LIST`.
- In a large drawing the list can be very long.

## Related

[`LIST`](LIST-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
