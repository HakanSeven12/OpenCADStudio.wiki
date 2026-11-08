# MLEADERLAYER (System Variable)

Sets the layer that new multileaders are placed on.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | . (the current layer) |
| **Since** | 2026.44 |

## Values
A layer name, or `.` for the current layer. An empty value also means the current layer.

## Notes
- If the named layer does not exist, it is created when the next multileader is made.
- The Layer option of [`MLEADER`](MLEADER-Command) and the layer box on the ribbon set the same value.

## Related

[`MLEADER`](MLEADER-Command) · [`DIMLAYER`](DIMLAYER-System-Variable) · [`TEXTLAYER`](TEXTLAYER-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
