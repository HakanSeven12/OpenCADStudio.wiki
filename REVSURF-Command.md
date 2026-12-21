# REVSURF (Command)

Creates a polygon mesh by revolving a curve about an axis.

| | |
|---|---|
| **Command** | `REVSURF` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. Select the curve to revolve.
2. Select the line or open polyline that defines the axis. The axis points from the end nearer the pick to the other end.
3. Specify the start angle and the included angle (positive is counter-clockwise).

## Notes
- [`SURFTAB1`](SURFTAB1-System-Variable) sets the divisions around the axis, [`SURFTAB2`](SURFTAB2-System-Variable) those along the curve.

## Related

[`RULESURF`](RULESURF-Command) · [`TABSURF`](TABSURF-Command) · [`EDGESURF`](EDGESURF-Command) · [`SURFTAB1`](SURFTAB1-System-Variable)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
