# CONVTOSOLID (Command)

Converts closed meshes, polygon meshes and polyface meshes to 3D solids.

| | |
|---|---|
| **Command** | `CONVTOSOLID` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. Select the meshes, then press Enter.

## Notes
- [`SMOOTHMESHCONVERT`](SMOOTHMESHCONVERT-System-Variable) chooses smooth or faceted, optimized or not (also from the Convert Mesh panel).
- A mesh with holes is left as it is; close it with [`MESHCAP`](MESHCAP-Command) first.
- [`DELOBJ`](DELOBJ-System-Variable) decides whether the meshes are kept.

## Related

[`CONVTOSURFACE`](CONVTOSURFACE-Command) · [`MESHCAP`](MESHCAP-Command) · [`SMOOTHMESHCONVERT`](SMOOTHMESHCONVERT-System-Variable)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
