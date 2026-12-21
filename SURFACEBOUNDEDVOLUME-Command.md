# SURFACEBOUNDEDVOLUME (Command)

Reports the cut, fill and net volume of a volume surface inside a closed polyline.

| | |
|---|---|
| **Command** | `SURFACEBOUNDEDVOLUME` |
| **Web app** | Available |
| **Since** | 2026.51 |

## Usage
1. `Pick a point on the volume surface`: click on a TIN or grid volume surface.
2. `Select the closed polyline that bounds the volume`: pick the outline.

The cut, fill and net volume (fill minus cut) between the volume surface's base and comparison surfaces inside the outline, with the surface's cut and fill factors applied, and the plan area they cover, are written to the command line. Nothing is added to the drawing.

## Notes
- Only the part of the outline where both surfaces lie counts.

## Related

[`CREATESURFACE`](CREATESURFACE-Command) · [`SURFACEEXTRACT`](SURFACEEXTRACT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
