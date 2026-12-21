# MESHSPLIT (Command)

Splits a mesh face in two.

| | |
|---|---|
| **Command** | `MESHSPLIT` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. Pick the face to split.
2. Specify a point on one of its edges, then a point on another edge.

## Notes
- The faces beside the split edges get the new corners as well, so the mesh stays closed.

## Related

[`MESHMERGE`](MESHMERGE-Command) · [`MESHCOLLAPSE`](MESHCOLLAPSE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
