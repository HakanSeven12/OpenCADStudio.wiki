# MESHEXTRUDE (Command)

Extrudes mesh faces.

| | |
|---|---|
| **Command** | `MESHEXTRUDE` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. Pick the faces of one or more meshes, then press Enter.
2. Specify the height.

## Notes
- Adjacent faces extrude together, with walls only along their outer boundary. Each corner moves along the mean normal of the picked faces at it.

## Related

[`MESHSPLIT`](MESHSPLIT-Command) · [`MESHMERGE`](MESHMERGE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
