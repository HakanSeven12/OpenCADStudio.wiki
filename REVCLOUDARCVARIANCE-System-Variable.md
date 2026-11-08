# REVCLOUDARCVARIANCE (System Variable)

Sets whether the arcs of a revision cloud have different lengths.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | ON (1) |
| **Since** | 2026.44.0 |

## Values
| Value | Meaning |
|---|---|
| 0 (OFF) | All arcs have the same length. |
| 1 (ON) | Arc lengths vary at random between two thirds and four thirds of the arc length. |

## Notes
- You can type 0, 1, ON or OFF.
- The arc length comes from [`REVCLOUDAPPROXARCLEN`](REVCLOUDAPPROXARCLEN-System-Variable).

## Related

[`REVCLOUD`](REVCLOUD-Command) · [`REVCLOUDAPPROXARCLEN`](REVCLOUDAPPROXARCLEN-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
