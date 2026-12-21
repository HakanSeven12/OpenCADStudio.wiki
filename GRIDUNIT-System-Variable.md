# GRIDUNIT (System Variable)

Sets the X and Y spacing of the grid in the current viewport.

| | |
|---|---|
| **Type** | Point (X,Y) |
| **Saved in** | Drawing |
| **Default** | 10,10 |
| **Since** | 2026.44 |

## Values
Enter two positive numbers separated by a comma (for example `10,5`), or one positive number for both directions.

## Notes
- Each drawing keeps its own spacing, and so does each viewport in it. A new drawing starts at 10, or with the spacing of its template.
- When a drawing stores no grid spacing (0), the grid follows the snap spacing.
- The Drafting Settings dialog ([`DSETTINGS`](DSETTINGS-Command)) sets the same spacing.

## Related

[`GRIDMODE`](GRIDMODE-System-Variable) · [`GRID`](GRID-Command) · [`DSETTINGS`](DSETTINGS-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
