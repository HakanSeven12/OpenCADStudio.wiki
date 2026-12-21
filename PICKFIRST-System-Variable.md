# PICKFIRST (System Variable)

Sets whether objects can be selected before a command starts.

| | |
|---|---|
| **Type** | Integer (0–1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.47.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Select objects after starting a command; a click outside a command selects nothing. |
| 1 | Objects selected first are what the next command works on. |

## Notes
- Set it in [`OPTIONS`](OPTIONS-Command), Selection: "Noun/Verb Selection".

## Related

[`PICKADD`](PICKADD-System-Variable) · [`PICKAUTO`](PICKAUTO-System-Variable) · [`PICKDRAG`](PICKDRAG-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
