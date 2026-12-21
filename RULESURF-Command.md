# RULESURF (Command)

Creates a polygon mesh of straight lines between two curves.

| | |
|---|---|
| **Command** | `RULESURF` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. Select the first curve.
2. Select the second curve.

## Notes
- Both curves must be open or both closed. An open curve runs from its end nearer the pick, so picking opposite ends twists the mesh.
- [`SURFTAB1`](SURFTAB1-System-Variable) sets the number of rulings.

## Related

[`REVSURF`](REVSURF-Command) · [`TABSURF`](TABSURF-Command) · [`EDGESURF`](EDGESURF-Command) · [`SURFTAB1`](SURFTAB1-System-Variable)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
