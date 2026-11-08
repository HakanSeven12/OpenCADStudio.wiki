# TXT2MTXTWORDWRAP (System Variable)

Sets whether TXT2MTXT runs the combined lines on as one wrapped paragraph.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | Each text object becomes its own paragraph |
| 1 | The lines are joined with spaces and wrap in a width taken from the selected objects |

## Notes
- Only used while [`TXT2MTXTCOMBINEMTEXT`](TXT2MTXTCOMBINEMTEXT-System-Variable) is 1.
- While this is 1, line spacing is always uniform.
- The Settings window of [`TXT2MTXT`](TXT2MTXT-Command) sets it too.

## Related

[`TXT2MTXT`](TXT2MTXT-Command) · [`TXT2MTXTCOMBINEMTEXT`](TXT2MTXTCOMBINEMTEXT-System-Variable) · [`TXT2MTXTLINESPACING`](TXT2MTXTLINESPACING-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
