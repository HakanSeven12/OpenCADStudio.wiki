# PICKADD (System Variable)

Sets whether clicking an object adds it to the selection or replaces the selection.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (Add) |
| **Since** | 0.8.6-watchdog-test |

## Values
| Value | Meaning |
|---|---|
| 0 | A click replaces the selection. Shift+click adds an object, or removes it if it is already selected. |
| 1 | A click adds to the selection. Shift+click removes an object. |

## Notes
- Set it in [`OPTIONS`](OPTIONS-Command), Selection Modes: "Use Shift to add to selection". The box is checked when the value is 0.
- Only 0 and 1 are accepted.

## Related

[`PICKDRAG`](PICKDRAG-System-Variable) · [`PICKBOX`](PICKBOX-System-Variable) · [`PICKSTYLE`](PICKSTYLE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
