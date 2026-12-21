# SURFACESMOOTH (Command)

Adds a smoothed copy of a TIN surface as a new surface.

| | |
|---|---|
| **Command** | `SURFACESMOOTH` |
| **Web app** | Available |
| **Since** | 2026.51 |

## Usage
1. `Pick a point on the surface`: click on the surface to smooth.
2. `Number of smoothing passes`: type a whole number, or press Enter for 3.

A new surface named after the source with "smoothed" is added on the current layer. The source surface does not change.

## Notes
- Each pass moves every inner point halfway to the mean height of the points joined to it. Points stay where they are in plan.
- Points on the surface's edge keep their heights.

## Related

[`SURFACESIMPLIFY`](SURFACESIMPLIFY-Command) · [`CREATESURFACE`](CREATESURFACE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
