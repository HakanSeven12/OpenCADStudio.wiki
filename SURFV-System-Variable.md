# SURFV (System Variable)

Sets the surface density in the N direction when PEDIT smooths a polygon mesh.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 6 |
| **Since** | 0.7.0 |

## Values
A whole number from 0 to 200. When the mesh is smoothed, values below 2 are used as 2.

## Notes
- Used by the Smooth surface option of [`PEDIT`](PEDIT-Command) on 3D polygon meshes. Higher values give a smoother, denser mesh.
- Also set in Options › 3D Modeling.

## Related

[`SURFU`](SURFU-System-Variable) · [`SURFTYPE`](SURFTYPE-System-Variable) · [`PEDIT`](PEDIT-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
