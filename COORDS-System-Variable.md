# COORDS (System Variable)

Controls how the coordinate display on the status bar is updated.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 2 (Polar while picking) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Static: shows the last picked point and changes only when you pick. |
| 1 | Live: shows the absolute cursor position all the time. |
| 2 | Like 1, but while a command asks for a point after a first point, it shows distance and angle from the last point. |

## Notes
- Click the coordinate display on the status bar to step through 0, 1 and 2.
- Other integers are accepted and behave like 1.

## Related

[`DYNMODE`](DYNMODE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
