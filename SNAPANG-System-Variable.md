# SNAPANG (System Variable)

Sets the rotation angle of snap, grid, crosshair and Ortho directions in the current UCS.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Program settings |
| **Default** | 0 (degrees) |
| **Since** | 0.9.5 |

## Values
Any number of degrees. The value is wrapped into the range 0 to 360.

## Notes
- The crosshair, the grid, snap and Ortho all turn by this angle inside the current UCS plane.
- Typing `SNAPANG` asks for the angle: type a number, or pick two points and the direction from the first to the second becomes the angle, so the crosshair lines up with an existing line. Enter keeps the current angle.
- [`DSETTINGS`](DSETTINGS-Command) shows the current rotation and has a button that resets it to 0.
- The default in angle brackets uses the drawing's angle format ([`AUNITS`](AUNITS-System-Variable), [`AUPREC`](AUPREC-System-Variable)).

## Related

[`DSETTINGS`](DSETTINGS-Command) · [`ORTHOMODE`](ORTHOMODE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
