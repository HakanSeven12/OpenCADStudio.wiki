# PICKADD (System Variable)

Sets whether clicking an object adds it to the selection or replaces the selection.

| | |
|---|---|
| **Type** | Integer (0–2) |
| **Saved in** | Program settings |
| **Default** | 2 (Add) |
| **Since** | 0.8.6-watchdog-test |

## Values
| Value | Meaning |
|---|---|
| 0 | A click replaces the selection. Shift+click adds an object, or removes it if it is already selected. |
| 1 | Picks add to the set and Shift removes objects. SELECT saves the set as Previous. |
| 2 | Same as 1 and leaves objects visibly selected when SELECT ends. |

## Notes
- Set it in [`OPTIONS`](OPTIONS-Command), Selection Modes: "Use Shift to add to selection". The box is checked when the value is 0.

## Related

[`PICKDRAG`](PICKDRAG-System-Variable) · [`PICKBOX`](PICKBOX-System-Variable) · [`PICKSTYLE`](PICKSTYLE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
