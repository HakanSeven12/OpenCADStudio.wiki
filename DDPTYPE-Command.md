# DDPTYPE (Command)

Same as `PTYPE`.

| | |
|---|---|
| **Command** | `DDPTYPE` |
| **Web app** | Available |
| **Since** | 0.5.9 |

`DDPTYPE` runs [`PTYPE`](PTYPE-Command).

The Point Style dialog shows the point shapes in a grid, and sets the point size relative to the screen or in absolute units. Click a shape, then use the arrow keys to move through the grid. The keys stop at the edges of the grid. After you type a size, the arrow keys stay with the size field until you click a shape again. Nothing changes in the drawing until **OK**.

In absolute units, the size is a length in the drawing unit (`2cm`). Relative to the screen, it is a percent of the screen height: arithmetic works (`=10/2`), but not a unit name. When the text does not read, the box shows a red edge.

## Related

[`PTYPE`](PTYPE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
