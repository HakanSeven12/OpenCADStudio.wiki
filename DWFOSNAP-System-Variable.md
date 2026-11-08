# DWFOSNAP (System Variable)

Controls whether object snaps find geometry inside attached DWF underlays.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Not saved |
| **Default** | 1 (On) |
| **Since** | 2026.40.1 |

## Values
| Value | Meaning |
|---|---|
| 0 | Object snaps ignore the geometry of DWF underlays. |
| 1 | Object snaps can find the geometry of DWF underlays. |

## Notes
- [`UOSNAP`](UOSNAP-System-Variable) sets the PDF, DWF and DGN snap variables at once.
- The value applies to all open drawings and is kept only for the current session.

## Related

[`UOSNAP`](UOSNAP-System-Variable) · [`PDFOSNAP`](PDFOSNAP-System-Variable) · [`DGNOSNAP`](DGNOSNAP-System-Variable) · [`DWFFRAME`](DWFFRAME-System-Variable) · [`DWFATTACH`](DWFATTACH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
