# BPARAMETERCOLOR (System Variable)

Sets the color of parameters in the Block Editor.

| | |
|---|---|
| **Type** | String (color) |
| **Saved in** | Program settings |
| **Default** | 170 |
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

[`BACTIONCOLOR`](BACTIONCOLOR-System-Variable) · [`BGRIPOBJCOLOR`](BGRIPOBJCOLOR-System-Variable) · [`BPARAMETERSIZE`](BPARAMETERSIZE-System-Variable) · [`BESETTINGS`](BESETTINGS-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
