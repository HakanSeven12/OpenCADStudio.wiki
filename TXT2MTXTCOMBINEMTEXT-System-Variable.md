# TXT2MTXTCOMBINEMTEXT (System Variable)

Sets whether TXT2MTXT combines the selected text into one multiline text object.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (Combine) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | Each text object becomes its own multiline text object |
| 1 | All selected text becomes one multiline text object |

## Notes
- The Settings window of [`TXT2MTXT`](TXT2MTXT-Command) (the SEttings option) sets it too.
- The other TXT2MTXT variables only matter while this is 1.

## Related

[`TXT2MTXT`](TXT2MTXT-Command) · [`TXT2MTXTTEXTORDER`](TXT2MTXTTEXTORDER-System-Variable) · [`TXT2MTXTWORDWRAP`](TXT2MTXTWORDWRAP-System-Variable) · [`TXT2MTXTLINESPACING`](TXT2MTXTLINESPACING-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
