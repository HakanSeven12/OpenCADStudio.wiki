# DIMLAYER (System Variable)

Sets the layer that new dimensions are placed on.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | "." (use the current layer) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| . | New dimensions go on the current layer. An empty value means the same. |
| layer name | New dimensions go on this layer. If the layer does not exist, it is created when the first dimension is placed. |

## Notes
- Type `DIMLAYER` with no value to see the current setting and enter a new one.
- The Dimension Layer list on the ribbon and the Quick Access Toolbar shows and sets the same value.

## Related

[`HATCHLAYER`](HATCHLAYER-System-Variable) · [`XREFLAYER`](XREFLAYER-System-Variable) · [`TEXTLAYER`](TEXTLAYER-System-Variable) · [`MLEADERLAYER`](MLEADERLAYER-System-Variable) · [`DIMCONTINUEMODE`](DIMCONTINUEMODE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
