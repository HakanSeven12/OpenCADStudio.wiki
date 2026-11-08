# OBJIMPORT (Command)

Imports a polygon mesh from a Wavefront OBJ file into the current drawing.

| | |
|---|---|
| **Command** | `OBJIMPORT` |
| **Web app** | Available |
| **Since** | 0.1.4 |

## Usage
1. Run the command. A file dialog opens.
2. Pick an OBJ file.
3. The mesh is added to the drawing, named after the file.

## Notes
- The import can be undone.
- If the file cannot be read, an error is shown on the command line.

## Related

[`IMPORT`](IMPORT-Command) · [`STLOUT`](STLOUT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
