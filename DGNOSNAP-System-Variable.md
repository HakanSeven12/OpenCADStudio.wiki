# DGNOSNAP (System Variable)

Controls whether object snaps find the geometry inside attached DGN underlays.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Not saved |
| **Default** | 1 (On) |
| **Since** | 2026.40.1 |

## Values
| Value | Meaning |
|---|---|
| 0 | Object snaps ignore DGN underlay geometry. |
| 1 | Object snaps find DGN underlay geometry. |

## Notes
- [`UOSNAP`](UOSNAP-System-Variable) sets this together with the PDF and DWF switches.
- The Enable Snap button of the underlay ribbon tab toggles it for the selected underlay type.
- It returns to 1 when the program starts.

## Related

[`UOSNAP`](UOSNAP-System-Variable) · [`PDFOSNAP`](PDFOSNAP-System-Variable) · [`DWFOSNAP`](DWFOSNAP-System-Variable) · [`DGNATTACH`](DGNATTACH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
