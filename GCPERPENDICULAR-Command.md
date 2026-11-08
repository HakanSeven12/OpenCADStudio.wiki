# GCPERPENDICULAR (Command)

<img src="images/icons/constrain/perpendicular.svg" width="32" alt="">

Makes the second of two objects perpendicular to the first.

| | |
|---|---|
| **Command** | `GCPERPENDICULAR` |
| **Ribbon** | Parametric tab › Geometric panel |
| **Web app** | Available |
| **Since** | 2026.41 |

## Usage
1. Select first object: pick a line segment, polyline segment, text, MText, or the major or minor axis of an ellipse or elliptical arc.
2. Select second object: pick another supported object.

## Notes
- On an ellipse, the axis nearer to where you click is used.
- You can select exactly two supported objects first and then start the command; the constraint is applied at once. Any other count is refused.
- Both objects must lie on the same plane.

## Related

[`GCPARALLEL`](GCPARALLEL-Command) · [`GCHORIZONTAL`](GCHORIZONTAL-Command) · [`GCVERTICAL`](GCVERTICAL-Command) · [`GEOMCONSTRAINT`](GEOMCONSTRAINT-Command) · [`GCSHOW`](GCSHOW-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
