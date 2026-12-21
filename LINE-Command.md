# LINE (Command)

<img src="images/icons/line.svg" width="32" alt="">

Draws a series of connected straight line segments; each segment is a separate line object.

| | |
|---|---|
| **Command** | `LINE` |
| **Aliases** | `L` |
| **Ribbon** | Draw tab › Draw panel |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
1. At `Specify first point:`, pick the start point. Press Enter to start from the last point you drew.
2. At `Specify next point  [Undo]:`, pick the end of the first segment.
3. Keep picking points. Each pick adds one segment.
4. Press Enter or Esc to finish, or type `C` to close the shape.

## Options
| Option | What it does |
|---|---|
| **Close** (`C`) | Draws a last segment back to the first point and ends the command. Available once a segment is drawn. |
| **Undo** (`U`) | Removes the last segment. If only the start point is placed, clears it. |
| **eXit** (`X`) | Ends the command and keeps every segment drawn. |

## Notes
- With the tangent object snap, you can start or end a segment tangent to a circle or ellipse. If both ends snap tangent, the line becomes the common tangent of the two curves.
- You can type a distance at the next-point prompt to draw a segment of that length in the direction of the cursor.
- After the command ends, one `UNDO` removes all the segments that the command drew.

## Related

[`PLINE`](PLINE-Command) · [`XLINE`](XLINE-Command) · [`RAY`](RAY-Command) · [`LENGTHEN`](LENGTHEN-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
