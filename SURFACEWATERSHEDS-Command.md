# SURFACEWATERSHEDS (Command)

Draws the outline of each watershed of a TIN surface as a closed 3D polyline.

| | |
|---|---|
| **Command** | `SURFACEWATERSHEDS` |
| **Web app** | Available |
| **Since** | 2026.51 |

## Usage
1. `Pick a point on the surface`: click on the surface. The outlines are drawn on the current layer and the command ends.

## Notes
- A watershed is the part of the surface whose water runs to the same place: a pit, flat ground, or anywhere off the surface's edge (all the water that leaves by the edge is one watershed).
- Water is followed from the middle of each triangle, as WATERDROP follows it.

## Related

[`WATERDROP`](WATERDROP-Command) · [`SURFACESMOOTH`](SURFACESMOOTH-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
