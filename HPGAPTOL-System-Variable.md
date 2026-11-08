# HPGAPTOL (System Variable)

Sets the largest gap a hatch boundary may bridge when you pick a point inside an area that is not fully closed.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Program settings |
| **Default** | 0 (the boundary must be closed) |
| **Since** | 2026.44 |

## Values
Any number from 0 to 5000, in drawing units. 0 means only closed areas are found. A larger value lets [`HATCH`](HATCH-Command) close gaps up to that size between objects.

## Notes
- You can also change it at the [`HATCH`](HATCH-Command) prompt; the new value is kept for later boundary picks.
- A value outside the range is refused.

## Related

[`HATCH`](HATCH-Command) · [`HPNAME`](HPNAME-System-Variable) · [`HPASSOC`](HPASSOC-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
