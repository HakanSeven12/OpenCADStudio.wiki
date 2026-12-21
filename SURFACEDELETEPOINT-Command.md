# SURFACEDELETEPOINT (Command)

Deletes the TIN surface point nearest a pick, as an edit kept in the surface's definition.

| | |
|---|---|
| **Command** | `SURFACEDELETEPOINT` |
| **Web app** | Available |
| **Since** | 2026.51 |

## Usage
1. `Pick a point on the surface`: click near the point to delete.

The surface's point nearest the pick is deleted: the edit is added to the end of the surface's definition and the surface is rebuilt. Undo removes it.

## Notes
- Refused surfaces are left unchanged, as for SURFACEADDPOINT.

## Related

[`SURFACEADDPOINT`](SURFACEADDPOINT-Command) · [`SURFACESWAPEDGE`](SURFACESWAPEDGE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
