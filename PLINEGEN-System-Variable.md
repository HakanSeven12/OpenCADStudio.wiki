# PLINEGEN (System Variable)

Drawing default for how linetype patterns run around the vertices of 2D polylines.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 0 (Off) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | The linetype pattern starts again at each vertex. |
| 1 | The linetype pattern runs on through the vertices of the whole polyline. |

## Notes
- Stored with the drawing; it does not change anything in Open CAD Studio yet. New polylines do not take their setting from it.
- To change a polyline, use the Linetype generation property in [`PROPERTIES`](PROPERTIES-Command) or the Ltype gen option of [`PEDIT`](PEDIT-Command).

## Related

[`PEDIT`](PEDIT-Command) · [`PLINE`](PLINE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
