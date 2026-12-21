# EDGESURF (Command)

Creates a polygon mesh between four edges that meet end to end.

| | |
|---|---|
| **Command** | `EDGESURF` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. Select the four edges one after another.

## Notes
- The first edge runs the mesh's M direction ([`SURFTAB1`](SURFTAB1-System-Variable) divisions); the two edges touching it run the N direction ([`SURFTAB2`](SURFTAB2-System-Variable) divisions).

## Related

[`REVSURF`](REVSURF-Command) · [`RULESURF`](RULESURF-Command) · [`TABSURF`](TABSURF-Command) · [`SURFTAB1`](SURFTAB1-System-Variable)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
