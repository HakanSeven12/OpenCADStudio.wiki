# REGION (Command)

Turns closed planar shapes, or connected planar edges that form closed loops, into region objects.

| | |
|---|---|
| **Command** | `REGION` |
| **Ribbon** | Draw tab › Draw panel |
| **Web app** | Available |
| **Since** | 0.7.0 |

## Usage
1. Select objects and press Enter. If objects are already selected, the command runs at once.
2. A region is created for each closed shape and for each closed loop formed by the selected open objects.

## Notes
- Closed shapes are closed planar objects, for example circles and closed polylines.
- Open objects such as lines and arcs must lie in one plane and meet end to end to form a closed loop.
- Objects that are already regions are skipped.
- New regions go on the current layer.
- The command line reports how many regions were created.
- [`DELOBJ`](DELOBJ-System-Variable) decides whether the source objects are deleted. When it is 0, they are kept.
- The command can be undone in one step.

## Related

[`BOUNDARY`](BOUNDARY-Command) · [`UNION`](UNION-Command) · [`SUBTRACT`](SUBTRACT-Command) · [`EXTRUDE`](EXTRUDE-Command) · [`PRESSPULL`](PRESSPULL-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
