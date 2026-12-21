# SURFACECATCHMENT (Command)

Draws the outline of the area whose water runs to the same place as the water dropped at a point.

| | |
|---|---|
| **Command** | `SURFACECATCHMENT` |
| **Web app** | Available |
| **Since** | 2026.51 |

## Usage
1. `Pick the point the water starts from`: click on a surface. The outline is drawn on the current layer as closed 3D polylines and the command ends.

## Notes
- The area is the watershed the dropped water runs into: every triangle whose water ends in the same pit or flat, or leaves by the surface's edge (see SURFACEWATERSHEDS).

## Related

[`SURFACEWATERSHEDS`](SURFACEWATERSHEDS-Command) · [`WATERDROP`](WATERDROP-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
