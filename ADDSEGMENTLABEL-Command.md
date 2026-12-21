# ADDSEGMENTLABEL (Command)

Adds a segment label to a feature line at a station along it.

| | |
|---|---|
| **Command** | `ADDSEGMENTLABEL` |
| **Web app** | Available |
| **Since** | 2026.52.0 |

## Usage
1. `Select a feature line to label`.
2. `Press Enter to add the segment label or [Station]`: press Enter, or type `S` first and enter the station of the label along the feature line (0 when not given).

## Notes
- The drawing must already hold a segment label: the new label copies its form. In a drawing without one the command stops with "The drawing has no general segment label to carry the label's form."
- The label takes the drawing's first two label styles; a drawing without them gets "Label Style 1" and "Label Style 2". It goes on the current layer.

## Related

[`CREATEFEATURELINES`](CREATEFEATURELINES-Command) · [`EDITFEATURELINE`](EDITFEATURELINE-Command) · [`ADDPARCELSEGMENTLABEL`](ADDPARCELSEGMENTLABEL-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
