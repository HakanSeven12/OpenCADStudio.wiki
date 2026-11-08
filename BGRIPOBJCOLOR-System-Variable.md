# BGRIPOBJCOLOR (System Variable)

Sets the color of parameter grips in the Block Editor.

| | |
|---|---|
| **Type** | String (color) |
| **Saved in** | Program settings |
| **Default** | 141 |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| BYLAYER | The color of the current layer |
| BYBLOCK | The drawing's foreground color |
| 1 to 255 | A color index; 7 is the foreground color |
| RGB:r,g,b | A true color, for example RGB:255,128,0 |

## Notes
- The [`BESETTINGS`](BESETTINGS-Command) dialog sets this value too.

## Related

[`BGRIPOBJSIZE`](BGRIPOBJSIZE-System-Variable) · [`BPARAMETERCOLOR`](BPARAMETERCOLOR-System-Variable) · [`BACTIONCOLOR`](BACTIONCOLOR-System-Variable) · [`BESETTINGS`](BESETTINGS-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
