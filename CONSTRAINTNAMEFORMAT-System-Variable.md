# CONSTRAINTNAMEFORMAT (System Variable)

Sets what the text of dynamic dimensional constraints shows.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Not saved |
| **Default** | 2 (Name and value) |
| **Since** | 2026.39 |

## Values
| Value | Meaning |
|---|---|
| 0 | The parameter name only. |
| 1 | The value only. |
| 2 | Name and value, as `name=value`. |

## Notes
- The setting belongs to the open drawing tab and goes back to 2 when a drawing is opened again.
- Changing it updates the text of all dynamic dimensions at once.

## Related

[`DIMCONSTRAINT`](DIMCONSTRAINT-Command) · [`DYNCONSTRAINTDISPLAY`](DYNCONSTRAINTDISPLAY-System-Variable) · [`DCFORM`](DCFORM-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
