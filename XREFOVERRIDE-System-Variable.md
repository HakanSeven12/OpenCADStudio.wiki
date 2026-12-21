# XREFOVERRIDE (System Variable)

Sets whether the objects of an attached drawing reference draw with the properties of their layer.

| | |
|---|---|
| **Type** | Integer (0–1) |
| **Saved in** | Drawing |
| **Default** | 0 (Their own properties) |
| **Since** | 2026.52.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Each object of a reference keeps its own colour, linetype and lineweight. |
| 1 | Every object of a reference draws as if it were ByLayer, with the properties of its layer. |

## Related

[`XREFLAYER`](XREFLAYER-System-Variable) · [`XREF`](XREF-Command) · [`XATTACH`](XATTACH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
