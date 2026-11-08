# SPLINEFIT (Command)

<img src="images/icons/spline.svg" width="32" alt="">

Replaces a selected polyline with a smooth spline that passes through its vertices.

| | |
|---|---|
| **Command** | `SPLINEFIT` |
| **Web app** | Available |
| **Since** | 0.7.0 |

## Usage
1. Select a polyline.
2. Run `SPLINEFIT`. The polyline is replaced by a spline through its vertices, and the command line reports the number of points.

## Notes
- Select the polyline before you start the command; there is no selection prompt. If several objects are selected, only the first polyline is used.
- The polyline needs at least three vertices.
- Only the vertex positions are used. Arc segments of the polyline are not kept.
- Polylines on locked layers are skipped.
- The change can be undone.

## Related

[`SPLINE`](SPLINE-Command) · [`SPLINEDIT`](SPLINEDIT-Command) · [`PEDIT`](PEDIT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
