# HATCHLAYER (System Variable)

Sets the layer that new hatches are placed on.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | "." (use the current layer) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| . | New hatches go on the current layer. An empty value means the same. |
| layer name | New hatches go on this layer. If the layer does not exist, it is created when the first hatch is placed. |

## Notes
- If the value is not a valid layer name, new hatches go on the current layer.
- Type `HATCHLAYER` with no value to see the current setting and enter a new one.

## Related

[`DIMLAYER`](DIMLAYER-System-Variable) · [`XREFLAYER`](XREFLAYER-System-Variable) · [`TEXTLAYER`](TEXTLAYER-System-Variable) · [`MLEADERLAYER`](MLEADERLAYER-System-Variable) · [`HATCH`](HATCH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
