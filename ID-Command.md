# ID (Command)

Shows the X, Y and Z coordinates of a point you pick.

| | |
|---|---|
| **Command** | `ID` |
| **Web app** | Available |
| **Since** | 0.1.3 |

## Usage
1. Specify a point (you can use object snaps).
2. The command line shows `X = …,  Y = …,  Z = …` for that point.

## Notes
- The coordinates are given in the current UCS.
- Values are formatted with the drawing's current length units, with every place `LUPREC` sets and the zero inches whatever [`DIMZIN`](DIMZIN-System-Variable) sets (`1'-0"`).
- Press Enter or Esc to leave without picking a point.

## Related

[`DIST`](DIST-Command) · [`LIST`](LIST-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
