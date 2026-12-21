# WATERDROP (Command)

Draws the path water takes down a TIN surface from each picked point, as a 3D polyline.

| | |
|---|---|
| **Command** | `WATERDROP` |
| **Web app** | Available |
| **Since** | 2026.51 |

## Usage
1. `Specify the point to drop water at`: click on a surface. A 3D polyline is drawn on the current layer from that point down the surface.
2. Pick more points, or press Enter to end.

## Notes
- The water runs the steepest way down each triangle. Where the triangles on both sides of an edge run into it, it follows that edge (a valley) down.
- The path ends in a pit, on flat ground or where it leaves the surface's edge.
- Where surfaces overlap, the first surface of the drawing under the point is used.
- A point off every surface is reported and nothing is drawn.

## Related

`QUICKPROFILE` · [`CREATESURFACE`](CREATESURFACE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
