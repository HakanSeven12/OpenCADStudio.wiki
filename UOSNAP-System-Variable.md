# UOSNAP (System Variable)

Turns object snaps to the geometry inside PDF, DWF and DGN underlays on or off, all at once.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Not saved |
| **Default** | 1 (On) |
| **Since** | 0.1.4 |

## Values
| Value | Meaning |
|---|---|
| 0 | Snaps do not find underlay geometry |
| 1 | Snaps find the geometry of every underlay kind |
| 2 | Read-only: the three underlay kinds have different settings |

## Notes
- Setting 0 or 1 sets [`PDFOSNAP`](PDFOSNAP-System-Variable), [`DWFOSNAP`](DWFOSNAP-System-Variable) and [`DGNOSNAP`](DGNOSNAP-System-Variable) together. You cannot set 2.
- The underlay snap list on the Insert ribbon tab shows and sets it.
- The value is not kept between sessions; it starts at 1.

## Related

[`PDFOSNAP`](PDFOSNAP-System-Variable) · [`DWFOSNAP`](DWFOSNAP-System-Variable) · [`DGNOSNAP`](DGNOSNAP-System-Variable) · [`UOSNAP0`](UOSNAP0-System-Variable) · [`UOSNAP1`](UOSNAP1-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
