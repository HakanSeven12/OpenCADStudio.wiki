# ATTDIA (System Variable)

Sets whether inserting a block asks for attribute values in a dialog or on the command line.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 1 (Dialog) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Attribute values are asked on the command line |
| 1 | Attribute values are asked in a dialog |

## Notes
- Only attributes that are not Constant and not Preset are asked.
- When [`ATTREQ`](ATTREQ-System-Variable) is 0, no values are asked at all.

## Related

[`ATTREQ`](ATTREQ-System-Variable) · [`INSERT`](INSERT-Command) · [`ATTDEF`](ATTDEF-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
