# PDSIZE (System Variable)

Sets the display size of point objects.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 0 (5% of the viewport height) |
| **Since** | 0.5.9 |

## Values
| Value | Meaning |
|---|---|
| 0 | Points are 5% of the viewport height. The size stays the same on screen when you zoom. |
| Greater than 0 | An absolute size in drawing units. |
| Less than 0 | A percentage of the viewport height. For example, -10 means 10%. |

## Notes
- The size has no effect when [`PDMODE`](PDMODE-System-Variable) is 0 (dot).
- All points in the drawing change at once when you change the value.
- [`DDPTYPE`](DDPTYPE-Command) and [`PTYPE`](PTYPE-Command) set this value from a dialog.

## Related

[`PDMODE`](PDMODE-System-Variable) · [`DDPTYPE`](DDPTYPE-Command) · [`PTYPE`](PTYPE-Command) · [`POINT`](POINT-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
