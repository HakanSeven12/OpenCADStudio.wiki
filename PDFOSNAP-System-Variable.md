# PDFOSNAP (System Variable)

Controls whether object snaps find the geometry inside PDF underlays.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Not saved |
| **Default** | 1 (On) |
| **Since** | 2026.39 |

## Values
| Value | Meaning |
|---|---|
| 0 | Object snaps ignore the geometry of PDF underlays. |
| 1 | Object snaps find the geometry of PDF underlays. |

## Notes
- The Enable Snap button on the ribbon tab of a selected PDF underlay switches it.
- [`UOSNAP`](UOSNAP-System-Variable) sets it together with the DWF and DGN switches.
- The value lasts for the current session only.

## Related

[`UOSNAP`](UOSNAP-System-Variable) · [`DWFOSNAP`](DWFOSNAP-System-Variable) · [`DGNOSNAP`](DGNOSNAP-System-Variable) · [`PDFATTACH`](PDFATTACH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
