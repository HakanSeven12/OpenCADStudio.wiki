# PICKDRAG (System Variable)

Chooses how to start and finish an automatic selection area.

| | |
|---|---|
| **Type** | Integer (0–2) |
| **Saved in** | Program settings |
| **Default** | 2 |
| **Since** | 0.8.6-watchdog-test |

## Values
| Value | Meaning |
|---|---|
| 0 | Pick two corners with separate clicks. |
| 1 | Press, drag and release to select an area. |
| 2 | Allow both gestures, according to PICKAUTO. |

With PICKAUTO bit 4 set, dragging from empty space draws a lasso. With PICKAUTO set to 1 and PICKDRAG set to 2, click both corners for classic Window or Crossing selection.

## Related

[`PICKADD`](PICKADD-System-Variable) · [`PICKAUTO`](PICKAUTO-System-Variable) · [`PICKBOX`](PICKBOX-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
