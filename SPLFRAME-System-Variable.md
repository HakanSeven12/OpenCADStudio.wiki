# SPLFRAME (System Variable)

Controls whether the control frame of spline-fit 3D polylines is drawn.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 0 (Off) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Only the smooth curve is drawn. |
| 1 | The frame through the control vertices is drawn as well. |

## Notes
- Only 0 or 1 is accepted; any other value is refused and you are asked again.
- The control vertices stay snap points either way.

## Related

[`PEDIT`](PEDIT-Command) · [`SPLINESEGS`](SPLINESEGS-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
