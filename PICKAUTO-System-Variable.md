# PICKAUTO (System Variable)

Sets how a press on empty space or on an object starts a selection window.

| | |
|---|---|
| **Type** | Integer (bit sum, 0–7) |
| **Saved in** | Program settings |
| **Default** | 5 |
| **Since** | 2026.47.0 |

## Values
Add the values of the behaviours you want.

| Value | Meaning |
|---|---|
| 1 | A click on empty space starts a selection window (implied windowing). |
| 2 | Pressing on an object and dragging starts a window too. |
| 4 | Pressing and dragging draws a lasso instead of a rectangle. |

## Notes
- The three switches are in [`OPTIONS`](OPTIONS-Command), Selection.

## Related

[`PICKADD`](PICKADD-System-Variable) · [`PICKDRAG`](PICKDRAG-System-Variable) · [`PICKFIRST`](PICKFIRST-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
