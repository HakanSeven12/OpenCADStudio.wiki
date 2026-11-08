# PICKDRAG (System Variable)

Sets what pressing and dragging in an empty area draws when you select objects.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 0 (Lasso) |
| **Since** | 0.8.6-watchdog-test |

## Values
| Value | Meaning |
|---|---|
| 0 | Press and drag draws a freeform lasso. |
| 1 | Press and drag draws a rectangle. |

## Notes
- Set it in [`OPTIONS`](OPTIONS-Command), Selection Modes: "Press and drag draws a rectangle instead of a lasso".
- Only 0 and 1 are accepted.

## Related

[`PICKADD`](PICKADD-System-Variable) · [`PICKBOX`](PICKBOX-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
