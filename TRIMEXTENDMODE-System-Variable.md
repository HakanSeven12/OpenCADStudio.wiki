# TRIMEXTENDMODE (System Variable)

Sets whether TRIM and EXTEND start in Quick or Standard mode.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (Quick) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | Standard: you first select the cutting or boundary edges |
| 1 | Quick: every object is a cutting or boundary edge, and you can pick at once |

## Notes
- Affects [`TRIM`](TRIM-Command) and [`EXTEND`](EXTEND-Command).

## Related

[`TRIM`](TRIM-Command) · [`EXTEND`](EXTEND-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
