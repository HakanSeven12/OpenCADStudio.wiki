# OLEHIDE (System Variable)

Controls which OLE objects are shown.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 0 (all shown) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | All OLE objects are shown. |
| 1 | Only OLE objects in paper space are shown. |
| 2 | Only OLE objects in model space are shown. |
| 3 | No OLE objects are shown. |

## Notes
- Applies to every open drawing. A value outside 0 to 3 is refused.

## Related

[`INSERTOBJ`](INSERTOBJ-Command) · [`OLEFRAME`](OLEFRAME-System-Variable) · [`OLEQUALITY`](OLEQUALITY-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
