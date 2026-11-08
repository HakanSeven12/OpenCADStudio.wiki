# FBXEXPORT (Command)

Exports the 3D objects of the drawing to a binary FBX file for visualization tools.

| | |
|---|---|
| **Command** | `FBXEXPORT` |
| **Web app** | In the web app the file is downloaded by the browser instead of saved to a folder you pick. |
| **Since** | 2026.44 |

## Usage
1. Type `FBXEXPORT`.
2. In the save dialog, pick a file name (`.fbx`).
3. The file is written in the background. The command line shows `FBXEXPORT: exported to "<path>"`.

## Notes
- Every 3D object shown in the drawing (solids, surfaces, meshes) is exported, at full resolution. There is no selection step.
- Each object becomes its own model with a material in its display color.
- The Z axis stays up. The file's unit scale comes from the drawing units ([`INSUNITS`](INSUNITS-System-Variable)); a unitless metric drawing is taken as millimeters, an imperial one as inches.
- If the drawing has no 3D objects, you see `FBXEXPORT: no 3D mesh data in this drawing.`
- `EXPORTFBX` does the same thing.

## Related

[`EXPORTSTL`](EXPORTSTL-Command) · [`EXPORTSTEP`](EXPORTSTEP-Command) · [`EXPORT`](EXPORT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
