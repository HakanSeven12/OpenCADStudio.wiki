# TXT2MTXTTEXTORDER (System Variable)

Sets the order in which TXT2MTXT joins the selected text.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 0 (Top down) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | Top to bottom; text at the same height keeps the selection order |
| 1 | The order in which you selected the objects |

## Notes
- Only used while [`TXT2MTXTCOMBINEMTEXT`](TXT2MTXTCOMBINEMTEXT-System-Variable) is 1.
- The Settings window of [`TXT2MTXT`](TXT2MTXT-Command) sets it too.

## Related

[`TXT2MTXT`](TXT2MTXT-Command) · [`TXT2MTXTCOMBINEMTEXT`](TXT2MTXTCOMBINEMTEXT-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
