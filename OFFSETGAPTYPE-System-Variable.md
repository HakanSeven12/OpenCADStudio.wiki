# OFFSETGAPTYPE (System Variable)

Sets how the corners are closed when a polyline is offset outward.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 0 (extend) |
| **Since** | 2026.44.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | The segments are extended until they meet. |
| 1 | The corners are filleted (rounded with an arc). |
| 2 | The corners are chamfered (cut with a straight line). |

## Notes
- Used by [`OFFSET`](OFFSET-Command). A value outside 0 to 2 is refused.

## Related

[`OFFSET`](OFFSET-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
