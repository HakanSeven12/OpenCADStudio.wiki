# SURFACERAISE (Command)

Raises or lowers a whole TIN surface, as an edit kept in the surface's definition.

| | |
|---|---|
| **Command** | `SURFACERAISE` |
| **Web app** | Available |
| **Since** | 2026.51 |

## Usage
1. `Pick a point on the surface`: click on the surface.
2. `Raise the surface by`: type the height to add (a negative value lowers it), or press Enter for 1.

The edit is added to the end of the surface's definition and the surface is rebuilt. Undo removes it.

## Notes
- Refused surfaces are left unchanged, as for SURFACEADDPOINT.

## Related

[`SURFACEADDPOINT`](SURFACEADDPOINT-Command) · [`SURFACEDELETEPOINT`](SURFACEDELETEPOINT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
