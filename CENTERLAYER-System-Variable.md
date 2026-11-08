# CENTERLAYER (System Variable)

Sets the layer that new center lines and center marks are placed on.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | . (use the current layer) |
| **Since** | 0.9.8 |

## Values
| Value | Meaning |
|---|---|
| . | Use the current layer. |
| A layer name | Use this layer. If the drawing does not have it yet, it is created. |

## Notes
- An empty value is refused.
- Used by [`CENTERLINE`](CENTERLINE-Command) and [`CENTERMARK`](CENTERMARK-Command). The center layer control on the ribbon shows the same value.

## Related

[`CENTERLTYPE`](CENTERLTYPE-System-Variable) · [`CENTERLTSCALE`](CENTERLTSCALE-System-Variable) · [`CENTERLINE`](CENTERLINE-Command) · [`CENTERMARK`](CENTERMARK-Command) · [`CLAYER`](CLAYER-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
