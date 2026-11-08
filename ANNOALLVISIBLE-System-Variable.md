# ANNOALLVISIBLE (System Variable)

Shows or hides annotative objects that do not support the current annotation scale.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 1 (On) in model space; 0 (Off) in a paper layout |
| **Since** | 0.9.2 |

## Values
| Value | Meaning |
|---|---|
| 0 | Only annotative objects that support the current annotation scale are shown |
| 1 | All annotative objects are shown |

You can also type ON, OFF, TRUE or FALSE.

## Notes
- Model space and each paper layout keep their own value.
- The status bar has a button that switches this value.

## Related

[`CANNOSCALE`](CANNOSCALE-System-Variable) · [`ANNOAUTOSCALE`](ANNOAUTOSCALE-System-Variable) · [`ANNOSCALE`](ANNOSCALE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
