# DIMJOGANG (System Variable)

Sets the angle of the jog in jogged radius dimensions.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing (in the dimension style) |
| **Default** | The current dimension style's value |
| **Since** | 2026.48.0 |

## Values
An angle in degrees, from 5 to 90, whatever the drawing's angle unit. Arithmetic works (`=90/2`), and an angle unit name converts (`50g` is 45).

## Notes
- Type `DIMJOGANG` with a value, or set it through [`SETVAR`](SETVAR-Command), to override the current dimension style for the dimensions drawn next. The override is dropped when another dimension style becomes current.
- Type `DIMJOGANG` with no value to see the value in effect and enter a new one.
- [`DIMSTYLE`](DIMSTYLE-Command) changes the style itself; [`DIMOVERRIDE`](DIMOVERRIDE-Command) changes dimensions already drawn.

## Related

[`DIMSTYLE`](DIMSTYLE-Command) · [`DIMOVERRIDE`](DIMOVERRIDE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
