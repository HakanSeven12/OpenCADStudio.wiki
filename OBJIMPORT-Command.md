# OBJIMPORT (Command)

Imports a Wavefront OBJ file into the current drawing as MESH objects, one for each object of the file.

| | |
|---|---|
| **Command** | `OBJIMPORT` |
| **Web app** | Available |
| **Since** | 0.1.4 |

## Usage
1. Run the command. A file dialog opens.
2. Pick an OBJ file.
3. Each object of the file becomes a MESH on the current layer.

## Notes
- The import can be undone.
- If the file cannot be read, an error is shown on the command line.

## Related

[`IMPORT`](IMPORT-Command) · [`STLOUT`](STLOUT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
