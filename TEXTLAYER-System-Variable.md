# TEXTLAYER (System Variable)

Sets the layer that new text and multiline text are placed on.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | "" (empty: the current layer) |
| **Since** | 2026.44 |

## Values
Type a layer name to use it. Type `.` to go back to the current layer. Names with characters that a layer name cannot have are refused.

## Notes
- Objects made with [`TEXT`](TEXT-Command) and [`MTEXT`](MTEXT-Command) go on this layer. If the layer does not exist, it is created.

## Related

[`TEXT`](TEXT-Command) · [`MTEXT`](MTEXT-Command) · [`CLAYER`](CLAYER-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
