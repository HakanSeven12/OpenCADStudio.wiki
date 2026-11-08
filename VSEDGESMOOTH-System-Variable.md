# VSEDGESMOOTH (System Variable)

Sets the crease angle below which mesh edges are not drawn in the shaded-with-edges visual styles.

| | |
|---|---|
| **Type** | Real (degrees) |
| **Saved in** | Program settings |
| **Default** | 1 |
| **Since** | 2026.44.0 |

The accepted range is 0 to 180 degrees. Edges where the faces meet at a flatter angle than this are hidden.

## Notes
- Used by Flat Shaded + Edges and Gouraud Shaded + Edges. See [`VSCURRENT`](VSCURRENT-System-Variable).

## Related

[`VSCURRENT`](VSCURRENT-System-Variable) · [`VSEDGECOLOR`](VSEDGECOLOR-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
