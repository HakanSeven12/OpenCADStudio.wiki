# SURFACEMODELINGMODE (System Variable)

Sets whether new surfaces are procedural or NURBS surfaces.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Not saved |
| **Default** | 0 |
| **Since** | 2026.47 |

## Values
| Value | Meaning |
|---|---|
| 0 | Procedural surfaces |
| 1 | NURBS surfaces |

## Notes
- Surfaces made by [`SURFNETWORK`](SURFNETWORK-Command), [`SURFPATCH`](SURFPATCH-Command), [`SURFBLEND`](SURFBLEND-Command), [`SURFOFFSET`](SURFOFFSET-Command) and [`SURFFILLET`](SURFFILLET-Command) follow it.
- The value is kept for the current session only.

## Related

[`SURFNETWORK`](SURFNETWORK-Command) · [`SURFPATCH`](SURFPATCH-Command) · [`SURFBLEND`](SURFBLEND-Command) · [`CONVTONURBS`](CONVTONURBS-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
