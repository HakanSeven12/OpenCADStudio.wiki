# GCSMOOTH (Command)

<img src="images/icons/constrain/smooth.svg" width="32" alt="">

Joins the end of an open spline to the end of another curve with curvature continuity.

| | |
|---|---|
| **Command** | `GCSMOOTH` |
| **Ribbon** | Parametric tab › Geometric panel |
| **Web app** | Available |
| **Since** | 2026.41 |

## Usage
1. Select first spline curve endpoint: click near the end of an open spline.
2. Select second curve endpoint: click near the end of a line, arc, polyline segment or another open spline.

The spline is adjusted so its end meets the other curve's end and blends into it smoothly.

## Notes
- The first object must be an open spline. Closed splines are refused.
- Both curves must be different objects and lie on the same plane.
- You can select the spline and then the target curve first, and start the command; the constraint is applied at once.
- After a rejected pick, the command shows the reason and asks again.

## Related

[`GCTANGENT`](GCTANGENT-Command) · [`GCCOINCIDENT`](GCCOINCIDENT-Command) · [`GEOMCONSTRAINT`](GEOMCONSTRAINT-Command) · [`SPLINE`](SPLINE-Command) · [`GCSHOW`](GCSHOW-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
