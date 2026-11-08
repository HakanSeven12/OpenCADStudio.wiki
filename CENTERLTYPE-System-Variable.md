# CENTERLTYPE (System Variable)

Sets the linetype of new center lines and center marks.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | Empty (the CENTER2 linetype) |
| **Since** | 0.9.8 |

## Values
| Value | Meaning |
|---|---|
| (empty) | Use the CENTER2 linetype. |
| . | Use the current linetype. |
| ByLayer or ByBlock | Use that setting. |
| A linetype name | Use this linetype. It must be in the drawing or in the built-in linetype catalog; a catalog linetype is loaded into the drawing. |

## Notes
- An unknown linetype name is refused and asked for again.
- Used by [`CENTERLINE`](CENTERLINE-Command) and [`CENTERMARK`](CENTERMARK-Command).

## Related

[`CENTERLTSCALE`](CENTERLTSCALE-System-Variable) · [`CENTERLTYPEFILE`](CENTERLTYPEFILE-System-Variable) · [`CENTERLAYER`](CENTERLAYER-System-Variable) · [`CENTERLINE`](CENTERLINE-Command) · [`CENTERMARK`](CENTERMARK-Command) · [`CELTYPE`](CELTYPE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
