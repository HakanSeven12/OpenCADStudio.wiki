# MESHSMOOTH (Command)

Converts solids, surfaces, regions, 3D faces, polygon meshes and polyface meshes to mesh objects.

| | |
|---|---|
| **Command** | `MESHSMOOTH` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. Select the objects to convert, then press Enter.

## Notes
- Each object is replaced by a mesh with its layer and colour.
- Solids, surfaces and regions are tessellated as [`MESHOPTIONS`](MESHOPTIONS-Command) sets; the mesh gets the smoothness level [`FACETERSMOOTHLEV`](FACETERSMOOTHLEV-System-Variable).

## Related

[`MESHOPTIONS`](MESHOPTIONS-Command) · [`MESHSMOOTHMORE`](MESHSMOOTHMORE-Command) · [`CONVTOSOLID`](CONVTOSOLID-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
