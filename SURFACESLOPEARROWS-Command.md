# SURFACESLOPEARROWS (Command)

Draws an arrow on every triangle of a TIN surface the way water runs.

| | |
|---|---|
| **Command** | `SURFACESLOPEARROWS` |
| **Web app** | Available |
| **Since** | 2026.51 |

## Usage
1. `Pick a point on the surface`: click on the surface.
2. `Arrow length`: type the length in plan, or press Enter for 1.

A line is drawn on the current layer from the middle of every sloping triangle, downhill along its steepest slope; it falls with the triangle. Flat triangles get none.

## Related

[`SURFACESLOPEBANDS`](SURFACESLOPEBANDS-Command) · [`WATERDROP`](WATERDROP-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
