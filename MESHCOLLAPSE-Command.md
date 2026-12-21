# MESHCOLLAPSE (Command)

Merges the corners of a mesh face or edge into one point.

| | |
|---|---|
| **Command** | `MESHCOLLAPSE` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. Pick a face or an edge of a mesh.

## Notes
- A pick near an edge collapses the edge; elsewhere on a face it collapses the face. The corners meet at their middle and the faces around them follow.

## Related

[`MESHSPLIT`](MESHSPLIT-Command) · [`MESHMERGE`](MESHMERGE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
