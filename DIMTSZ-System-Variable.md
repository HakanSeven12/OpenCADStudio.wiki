# DIMTSZ (System Variable)

Sets the size of the oblique ticks drawn instead of arrowheads; 0 draws arrowheads.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing (in the dimension style) |
| **Default** | The current dimension style's value |
| **Since** | 2026.48.0 |

## Notes
- Type `DIMTSZ` with a value, or set it through [`SETVAR`](SETVAR-Command), to override the current dimension style for the dimensions drawn next. The override is dropped when another dimension style becomes current.
- Type `DIMTSZ` with no value to see the value in effect and enter a new one.
- [`DIMSTYLE`](DIMSTYLE-Command) changes the style itself; [`DIMOVERRIDE`](DIMOVERRIDE-Command) changes dimensions already drawn.

## Related

[`DIMSTYLE`](DIMSTYLE-Command) · [`DIMOVERRIDE`](DIMOVERRIDE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
