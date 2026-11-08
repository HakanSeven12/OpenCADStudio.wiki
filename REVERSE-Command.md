# REVERSE (Command)

<img src="images/icons/line.svg" width="32" alt="">

Reverses the direction of lines, polylines, splines and helices.

| | |
|---|---|
| **Command** | `REVERSE` |
| **Ribbon** | Draw tab › Modify panel (expanded) |
| **Web app** | Available |
| **Since** | 0.1.4 |

## Usage
1. Select the objects, or start the command and select them at the prompt.
2. Press Enter. Each supported object is reversed in place.

## Notes
- Lines swap their start and end points.
- Polylines keep their arcs and widths; the start and end widths of each segment swap with the direction.
- Splines reverse their control points and fit points. Helices reverse their turn.
- Other object types are ignored. Objects on locked layers are skipped.
- Reversing changes how linetype patterns run and where commands that use the start point begin.

## Related

[`PEDIT`](PEDIT-Command) · [`SPLINEDIT`](SPLINEDIT-Command) · [`JOIN`](JOIN-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
