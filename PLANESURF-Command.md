# PLANESURF (Command)

Creates a flat surface from two corners, or from closed planar objects.

| | |
|---|---|
| **Command** | `PLANESURF` |
| **Web app** | Available |
| **Since** | 2026.47 |

## Usage
1. Pick the first corner, then the other corner: a rectangular surface is made in the current UCS plane.
2. Or press Enter at the first prompt and select closed planar objects (circles, closed polylines, ellipses, closed splines): each becomes a planar surface.

## Notes
- The surface lies in the plane of the UCS at the first corner.
- Objects that are not closed or not flat are skipped.

## Related

[`SURFNETWORK`](SURFNETWORK-Command) · [`SURFPATCH`](SURFPATCH-Command) · [`REGION`](REGION-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
