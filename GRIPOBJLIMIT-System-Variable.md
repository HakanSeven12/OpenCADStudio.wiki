# GRIPOBJLIMIT (System Variable)

Sets the largest number of selected objects that still show grips.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 100 |
| **Since** | 2026.37 |

## Values
A whole number from 0 to 32767. 0 means no limit.

## Notes
- When more objects than this are selected, no grips are shown.
- The Options dialog has a slider for this value up to 1000. Larger values can be set with SETVAR.

## Related

[`GRIPSIZE`](GRIPSIZE-System-Variable) · [`GRIPCOLOR`](GRIPCOLOR-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
