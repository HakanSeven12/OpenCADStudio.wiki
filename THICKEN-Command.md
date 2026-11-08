# THICKEN (Command)

Turns surfaces into 3D solids by giving them a thickness.

| | |
|---|---|
| **Command** | `THICKEN` |
| **Web app** | Available |
| **Since** | 0.7.0 |

## Usage
1. Select the surfaces to thicken, then press Enter (skipped if you selected surfaces before starting).
2. Specify the thickness: type a distance, or pick two points.

## Notes
- Only surfaces are taken; other selected objects are ignored. With no surfaces, you see "No surfaces selected."
- The thickness you enter is offered as the default next time.
- A thickness of 0 does nothing.
- The command line reports how many solids were made and any surfaces that could not be thickened.

## Related

[`CONVTOSURFACE`](CONVTOSURFACE-Command) · [`EXTRUDE`](EXTRUDE-Command) · [`PRESSPULL`](PRESSPULL-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
