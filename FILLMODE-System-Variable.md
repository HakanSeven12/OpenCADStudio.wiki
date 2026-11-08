# FILLMODE (System Variable)

Controls whether hatches, solid fills and wide polylines are drawn filled.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 1 (On) |
| **Since** | 0.6.9 |

## Values
| Value | Meaning |
|---|---|
| 0 | Hatches, wipeouts and 2D solids are not filled, 3D faces are not filled, and wide polylines are drawn as outlines. |
| 1 | These objects are drawn filled. |

## Notes
- The drawing is redrawn at once when the value changes.
- SETVAR also accepts ON/OFF and TRUE/FALSE.

## Related

[`TEXTFILL`](TEXTFILL-System-Variable) · [`HATCH`](HATCH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
