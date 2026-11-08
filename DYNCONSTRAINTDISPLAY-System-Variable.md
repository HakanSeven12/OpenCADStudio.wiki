# DYNCONSTRAINTDISPLAY (System Variable)

Controls whether dynamic dimensional constraints are shown.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Not saved |
| **Default** | 1 (On) |
| **Since** | 2026.39 |

## Values
| Value | Meaning |
|---|---|
| 0 | All dynamic dimensional constraints are hidden. |
| 1 | Dynamic dimensional constraints are shown, except the ones you hid one by one. |

## Notes
- Annotational dimensional constraints are not affected.
- [`DCDISPLAY`](DCDISPLAY-Command) shows or hides single constraints.
- The value applies to the current drawing while it is open. A drawing opened later starts with 1.

## Related

[`DCDISPLAY`](DCDISPLAY-Command) · [`CCONSTRAINTFORM`](CCONSTRAINTFORM-System-Variable) · [`CONSTRAINTBARDISPLAY`](CONSTRAINTBARDISPLAY-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
